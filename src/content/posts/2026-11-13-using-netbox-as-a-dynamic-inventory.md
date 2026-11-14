---
title: "Using NetBox as a Dynamic Inventory fo Ansible"
date: 2026-11-13
tags: ["Ansible", "NetBox", "Automation"]
description: "How to use NetBox as a source of truth for Ansible by building the inventory dynamically at run time, including grouping, config context, and a Jinja base config template."
---

In this post we are going to look at using NetBox as a dynamic inventory for Ansible. This allows us to pull our devices at run time, exactly as they are defined in NetBox.

As a quick refresher, Ansible uses an inventory file that defines all of the devices used in a play. Typically this is an INI or YAML file that looks something like this:

```yaml
routers:
  hosts:
    R1:
      ansible_host: 192.168.0.30
    R2:
      ansible_host: 192.168.0.31
```

As an inventory gets larger and more complex, it can become necessary to break it up into multiple files, and managing those files can become cumbersome and error prone. This is where a source of truth like NetBox can help. We eliminate the need to maintain separate inventory files for our hosts, and Ansible builds its inventory dynamically, directly from NetBox using the NetBox REST API.

We are also still able to use our existing `group_vars` and `host_vars`.

---

### Lab Topology

This is my current CML lab topology. We have two data centers, East and West, that are connected over a routed MPLS link. For this post I am mostly interested in showing how the devices are connected.

![CML lab topology showing the DC-East and DC-West spine-leaf fabrics connected through CE-01 and CE-02 across an SP-MPLS core](/blog/assets/netbox-inventory-cml-topology.png)

Here is the inventory as I have it created in NetBox. There are a few groupings I want to point out because they are important:

- Tenant
- Platform
- Role

These groups have certain variables applied to them depending on the play being run. I have found that grouping devices and assigning them roles is very important to make sure configuration is applied universally to the correct group of devices.

![NetBox device list showing the tenant, site, role, manufacturer, type, and primary IP of each of the 11 lab devices](/blog/assets/netbox-inventory-device-list.png)

---

### Setting Up a Dynamic Inventory Source

The NetBox inventory plugin is part of the `netbox.netbox` collection and needs the `pynetbox` Python library, so install both first:

```bash
ansible-galaxy collection install netbox.netbox
pip install pynetbox
```

I normally point my Ansible config file at my inventory so that I do not have to specify an inventory path at run time. Here is an example of my `ansible.cfg`:

```ini
[defaults]
inventory = netbox-inventory.yml,groups.yml
host_key_checking = False
deprecation_warnings = False
retry_files_enabled = False
transform_invalid_group_chars = ignore
```

A few notes on this file:

- `inventory` is a comma-separated list. `netbox-inventory.yml` is what connects Ansible to NetBox, and `groups.yml` adds some extra grouping on top of it, which we will look at shortly.
- `transform_invalid_group_chars = ignore` (the older name is `force_valid_group_names`) stops Ansible from rewriting group names. NetBox slugs such as `evil-corp-network` contain hyphens, which are not technically valid in group names.

Let's take a look at the NetBox inventory file. Depending on your version of the collection, the `nb_inventory` plugin may only accept file names ending in `nb_inventory.yml` or `netbox_inventory.yml` (or the `.yaml` variants). My hyphenated name works for me, but if Ansible ignores your file, try renaming it.

```yaml
---
plugin: netbox.netbox.nb_inventory
api_endpoint: http://<ip-of-netbox>:8000
validate_certs: false
token:
  type: Bearer
  value: "<API-KEY>"

interfaces: true

config_context: true
flatten_config_context: true

group_by:
  - platforms
  - tenants
  - device_roles
query_filters:
  - tenant: evil-corp-network
```

There are a few pieces of information you must gather from NetBox to make this work:

1. `api_endpoint` is the full URL of your NetBox server, including the scheme and port, for example `http://<ip-of-netbox>:8000`.
2. An API token must be generated in NetBox and used in the `token` section. You can generate one by going to Admin -> API Tokens -> Add. My token is in plain text over HTTP, which is fine for a lab. In production, use HTTPS and keep the token out of the file, for example in an environment variable or Ansible Vault.
3. Add your groupings in the `group_by` section. I group my devices by platform, tenant, and device role. This is very powerful because you can call these groups in a play or create a `group_vars` file for them. I also added a `query_filters` entry because I have several other tenants in NetBox and I only wanted devices attached to the `evil-corp-network` tenant.
4. `interfaces: true` pulls each device's interface data into its host variables.
5. `config_context` pulls each device's NetBox config context in as host variables, and `flatten_config_context` places those variables at the top level instead of nesting them under a `config_context` key. We will take a closer look at this shortly.
6. When creating a device in NetBox it is **very** important that you assign it a primary IP address. This is the address Ansible will use to log into the device. You can do this by assigning the IP to the device's interface and checking the **Make this the primary IP for the device/VM** box when creating the IP address.

![NetBox IP address form assigned to interface Ethernet0/0 with "Make this the primary IP for the device/VM" checked](/blog/assets/netbox-inventory-primary-ip.png)

---

### Groupings

In addition to the groups mentioned above, I made a `groups.yml` file that organizes some of them into a more holistic view.

One additional callout: when you use a group from NetBox, you have to use the name as it appears in the **slug**, not the display name. Names and slugs can differ (capitalization, spaces, hyphens versus underscores), so check the slug in NetBox.

For example, to call the group `spine_e` from NetBox, you would use `device_roles_spine_e`.

Here is my groups file that adds some additional organization on top of the NetBox roles:

```yaml
---
fabric:
  children:
    arista:
      children:
        device_roles_leaf_e:
          children:
            device_roles_border_leaf_e:
        device_roles_spine_e:
    cisco:
      children:
        device_roles_leaf_w:
          children:
            device_roles_border_leaf_w:
        device_roles_spine_w:

backbone:
  children:
    device_roles_agg:
```

Here is what the actual Ansible inventory looks like as it is pulled from NetBox, using `ansible-inventory --graph`. As you can see, there are a lot of options for calling different groups of devices.

```
(.venv) michael@ansible:~/arista-vxlan-fabric2$ ansible-inventory --graph
@all:
  |--@ungrouped:
  |--@fabric:
  |  |--@arista:
  |  |  |--@device_roles_leaf_e:
  |  |  |  |--@device_roles_border_leaf_e:
  |  |  |  |  |--leaf-e-3
  |  |  |  |--leaf-e-1
  |  |  |  |--leaf-e-2
  |  |  |--@device_roles_spine_e:
  |  |  |  |--spine-e-1
  |  |  |  |--spine-e-2
  |  |--@cisco:
  |  |  |--@device_roles_leaf_w:
  |  |  |  |--@device_roles_border_leaf_w:
  |  |  |  |  |--leaf-w-1
  |  |  |  |--leaf-w-2
  |  |  |--@device_roles_spine_w:
  |  |  |  |--spine-w-1
  |  |  |  |--spine-w-2
  |--@backbone:
  |  |--@device_roles_agg:
  |  |  |--CE-01
  |  |  |--CE-02
  |--@platforms_cisco-ios:
  |  |--CE-01
  |  |--CE-02
  |  |--leaf-w-1
  |  |--leaf-w-2
  |  |--spine-w-1
  |  |--spine-w-2
  |--@tenants_evil-corp-network:
  |  |--CE-01
  |  |--CE-02
  |  |--leaf-e-1
  |  |--leaf-e-2
  |  |--leaf-e-3
  |  |--leaf-w-1
  |  |--leaf-w-2
  |  |--spine-e-1
  |  |--spine-e-2
  |  |--spine-w-1
  |  |--spine-w-2
  |--@platforms_arista-eos:
  |  |--leaf-e-1
  |  |--leaf-e-2
  |  |--leaf-e-3
  |  |--spine-e-1
  |  |--spine-e-2
```

---

### Config Context

Lastly, let's look at the config context that I am using to apply a base configuration to all of the devices.

A config context is a JSON or YAML data object stored in NetBox that can be used to apply variables to a device or a group of devices. Here is the config context that is applied to every device in my lab:

```yaml
bgp_maximum_paths: 4
dns_domain: evil-corp.lab
dns_servers:
- 1.1.1.1
- 8.8.8.8
local_users:
- name: michael
  privilege: 15
  role: network-admin
  sha512: <KEY>
mgmt_gateway: 192.168.0.1
mgmt_interface: Management1
mgmt_vrf: mgmt
ntp_servers:
- 0.pool.ntp.org
- 1.pool.ntp.org
p2p_mtu: 9214
```

By using the `config_context: true` option in our inventory file, these variables are pulled in with the device. To see all of the variables a device has assigned to it, you can run `ansible-inventory --host <your-host>`. Because the output is extremely long, I am only going to post an excerpt. As expected, it looks the same, just in JSON. Note that `mgmt_ip` is not part of the config context above; it is a per-device variable.

```json
  ],
  "mgmt_gateway": "192.168.0.1",
  "mgmt_interface": "Management1",
  "mgmt_ip": "192.168.0.41/24",
  "mgmt_vrf": "mgmt",
  "ntp_servers": [
    "0.pool.ntp.org",
    "1.pool.ntp.org"
  ],
```

The last step is to take these base variables and use them in a Jinja template. Here is the template I am using to apply a base configuration to all of my Arista devices. The output is a little long, but as you can see, most of the variables defined above are rendered into configuration that can be applied to the device. `bgp_maximum_paths` and `p2p_mtu` are used in other templates.

```jinja
{% set vrf_kw = '' if mgmt_vrf == 'default' else ' vrf ' ~ mgmt_vrf %}
{% if mgmt_vrf != 'default' %}
vrf instance {{ mgmt_vrf }}
!
{% endif %}
service routing protocols model multi-agent
!
dns domain {{ dns_domain }}
{% for server in dns_servers %}
ip name-server{{ vrf_kw }} {{ server }}
{% endfor %}
!
{% for server in ntp_servers %}
ntp server{{ vrf_kw }} {{ server }}
{% endfor %}
!
spanning-tree mode mstp
!
aaa authorization exec default local
!
no aaa root
!
{% for user in local_users %}
username {{ user.name }} privilege {{ user.privilege }} role {{ user.role }} secret sha512 {{ user.sha512 }}
{% endfor %}
!
interface {{ mgmt_interface }}
   description oob_management
{% if mgmt_vrf != 'default' %}
   vrf {{ mgmt_vrf }}
{% endif %}
   ip address {{ mgmt_ip }}
!
ip routing
{% if mgmt_vrf != 'default' %}
no ip routing vrf {{ mgmt_vrf }}
{% endif %}
!
ip route{{ vrf_kw }} 0.0.0.0/0 {{ mgmt_gateway }}
!
management api http-commands
   protocol https
   no shutdown
{% if mgmt_vrf != 'default' %}
   !
   vrf {{ mgmt_vrf }}
      no shutdown
{% endif %}
!
management ssh
{% if mgmt_vrf != 'default' %}
   vrf {{ mgmt_vrf }}
      no shutdown
{% endif %}
```
