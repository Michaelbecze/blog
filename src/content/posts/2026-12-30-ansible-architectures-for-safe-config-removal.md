---
title: "Ansible Architectures for Safe Config Removal"
date: 2026-12-30
tags: ["Ansible", "Networking", "Automation", "NX-OS"]
description: "Three ways to structure network automation so that adding and removing config stays safe: full config replace, roles that own a slice of config, and controllers."
---

Configuring the network is the easy part. The hard part is building Ansible pipelines that are easy to maintain, add to and remove from. Removing configuration has been one of the hardest parts of automation for me, and there are several ways to do it. Here are three architectures that make maintenance and safe removal easier, and when I would use each. I plan to go through the first two in more depth with a lab, but for now I just want to lay out the architecture. I might get to the controller option with Nexus Dashboard at some point. I have been working a lot with NX-OS, IOS-XE and Arista so far, and I plan to do further testing with SONiC and SR Linux.

---

## Option 1: Build the whole config and replace it every time
Every push sends the entire configuration to the device. Changing a single variable in a host_vars file triggers the same build and push. The device applies only the difference, so nothing extra is needed to remove config. If it is no longer in the build, it is gone. This is great because there is one source of truth. The drawback is that this works best on greenfield deployments where everything can be automated from day 1. It is harder to adopt on an existing network, because you first have to get every line of the current config into your templates and variables.

**With CLI and Jinja templates.** This is my preferred way to do it, if the device supports a config replace. Jinja is easy to work with and easy to understand. You see the entire configuration in readable CLI, and you can diff it against what is on the switch before you apply it. From Ansible, `nxos_config` with `replace: config` and `replace_src` does the replace, and `--diff` shows the change. IOS-XR and Arista EOS have the same option in their own modules, `iosxr_config` and `eos_config`. IOS-XE unfortunately does not: `ios_config` has no `replace: config`. This has been a huge source of irritation for me. You can use `ios_config` to do block replacements, but it is not the same.

The template has to match the format of the running config, or the replace finds a difference on every run. Typical causes are default lines that NX-OS hides or shows, the order of `feature` lines, and passwords and SNMP keys that the switch stores encrypted or hashed. Fix the template until a run with no variable changes produces an empty diff.

**With Ansible modules and `state: overridden`.** This can work, but it gets messy. I have run into a few limits:

- **Missing features.** At some point a module won't support what you need, and you have to fall back to a CLI command. That creates a one-off that is hard to troubleshoot.
- **Loops destroy each other.** With `overridden`, each pass through a loop replaces the result of the last. To avoid it, you have to build a list of every item first and hand it to the module in one call.
- **Not every `overridden` deletes.** In `cisco.nxos`, `nxos_interfaces` with `overridden` shuts down and resets interfaces that aren't listed. It leaves SVIs in the config. Removing those takes `purged`, and `purged` only removes the interfaces you list, so you still have to work out which SVIs are extra.
- **It can lock you out.** The same module also treats `mgmt0` as an unlisted interface and resets it, which cuts off the connection you are using. Always include `mgmt0` in the list.
- **No `overridden` at all.** `nxos_vxlan_vtep_vni` and `nxos_evpn_vni` only support `present` and `absent`. For these modules you are forced to add them in one step and then remove them in another.

**Cautions for option 1:**
- You must own the whole config. That includes management access, users and the management route. If the template misses any of them, the replace can lock you out. Take a checkpoint you can roll back to before every push.
- It fits greenfield, or devices that only your automation touches. It doesn't fit a switch that other people or tools also configure.

---

## Option 2: Build roles that manage their own slice of config
This works for brownfield, because it works with the existing configuration and doesn't overwrite the whole running config. You build roles that push their configuration with modules or CLI commands, using a state of `replaced` or `merged`, depending on the situation. The important rule is not to overwrite config you don't own.

`replaced` and `merged` don't remove items that are missing from your list, so for config that changes often, the role needs its own **remove** step. For the remove step, I typically pull the current config off the device, then remove anything that is not in the vars file being pushed. The resource modules' `gathered` state returns the current config as structured data, so you don't have to parse CLI. For example, take a role that pushes VLANs from a `group_vars` file:

1. Read the existing VLANs from the device with `nxos_vlans` and `state: gathered`.
2. Compare them to the VLANs in the vars file.
3. Remove the ones that are on the device but not in the vars.
4. Add the VLANs that are in the vars.

This approach lets a role be selective about what it adds and what it removes. There are other methods you could try. One is a state file tracked in git that records what the automation pushed last time, so you don't have to read the device on every run. Terraform works this way. I have not tried it yet, but I would like to experiment with it. A few rules keep the read-and-compare approach safe:

- **Limit the scope.** Only touch things the role owns, and pick a clear marker for that. A VLAN mapped to a VNI, or a VRF that has a VNI, is a tenant object. A plain VLAN 99 is not. Without a marker, "remove what isn't in the vars" deletes config that someone else made.
- **Guard against empty vars.** If the vars file loads empty or wrong, "remove everything not in vars" removes everything. Add an `assert` that the list isn't empty.
- **Limit how much one run can remove.** Fail the play if a run would remove more than a few objects, unless you pass a variable that allows it. A mistake in one vars file then can't take out a whole fabric.
- **Remove in the right order.** Remove dependents first, then what they depend on: SVIs, then NVE and EVPN VNIs, then VLANs, then the VRF under BGP, then the VRF itself. Add in the opposite order.
- **Preview first.** Run the first real change with `--check --diff`. Set `check_mode: false` on the task that reads from the device, so the compare step has real data to work with in check mode.

---

## Option 3: Bring in a controller
Network controllers such as Arista CloudVision and Cisco Nexus Dashboard have configuration management built in. When you push configuration through a controller, the controller holds the intended state and decides what gets pushed and what gets removed. It also flags changes made on the switch outside the controller.

Your automation then talks to the controller instead of the switches. Ansible has collections for both, such as `arista.cvp` and `cisco.dcnm`. The controller becomes the source of truth, so changes made outside it get flagged or overwritten. In exchange, you depend on one vendor's platform and its licensing.

---

## Which one I would use

| Situation | Option |
|---|---|
| Greenfield, and only automation touches the devices | 1: full config replace |
| Brownfield, or other people and tools also configure the devices | 2: roles that own a slice of config |
| You already run a controller, or the team wants a GUI and drift reporting | 3: controller |
