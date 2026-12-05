---
title: "Running Cisco Nexus Dashboard 3.2.2 on Proxmox"
date: 2026-12-04
tags: ["Cisco", "Nexus Dashboard", "Proxmox", "Homelab"]
image: "assets/nexus-dashboard-proxmox-login.png"
description: "How to run Cisco Nexus Dashboard 3.2.2m as a single node VM on Proxmox, including the PCI slot fix that gets the mgmt0 and fabric0 NICs and the management bond working."
---

I am starting to work on some DC automation and wanted Cisco Nexus Dashboard (ND) in my lab, but my hypervisor is Proxmox. Cisco supports ND on VMware ESXi and supported KVM environments, not Proxmox, so there is no official procedure. This post covers how I got ND 3.2.2m running as a single node VM.

### The Problem

ND boots and takes its management IP, but the management bond comes up with no members. `bond1` shows NO-CARRIER, the NICs keep their default Linux names, such as `enp6s18`, instead of `mgmt0` and `fabric0`, and nothing on the console tells you why.

ND names its NICs with udev rules that match PCI addresses. For a virtio NIC, 00:03.0 becomes `mgmt0` and 00:04.0 becomes `fabric0`. Proxmox places NICs at different addresses, so ND never renames them and the bond has nothing to attach.

I tried to fix this from inside the appliance first, with a udev rule written from rescue mode. The rule worked in a test, but the file was gone after a reboot. The root filesystem looks like an overlay that is rebuilt on every boot, so anything added under /etc doesn't survive.

I was able to find the fix on the Proxmox side after reading a couple of articles (see below). I used the `pc` (i440fx) machine type and defined both NICs as raw QEMU args at addresses `0x3` and `0x4`. That matches ND's built-in rules, and nothing inside the appliance has to change. The PCI-slot approach comes from [a community build guide on GitHub](https://github.com/adarshanegithub/nexus-dashboard-proxmox), which credits a Cisco Community thread. A [write-up on ipnet.xyz](https://ipnet.xyz/2026/01/installing-cisco-nexus-dashboard-on-proxmox/) renames the NICs from rescue mode instead. It was written for ND 4.1.1g, and the same kind of rename did not survive a reboot for me on 3.2.2m.

### Step 1: Before You Start

Here is what I had in place before touching the VM:

- **Image:** the Linux KVM qcow2 from Cisco (`nd-dk9.3.2.2m.qcow2` here), copied to the Proxmox host, for example with `scp` to `/var/tmp/`. The community guide puts the file at roughly 15 GB, so check `df -h` on the target path first.
- **Sizing:** the community guide cites Cisco's 3.2.2 KVM requirements as 16 vCPU, 64 GB RAM and about 550 GB of disk over two volumes, on SSD or NVMe storage with 20 ms or lower latency.
- **Storage:** room for a 45 GB boot disk and a 500 GB data disk. Run `pvesm status`, and `lvs` on LVM-thin, to check. Thin provisioning lets you over-commit, but a thin pool that reaches 100% stalls the import and puts every other VM on that pool at risk. Keep `Data%` under about 90%.
- **Bridges:** one for management and one for data. The examples use `vmbr0` and `vmbr1`.
- **IP plan:** a management IP, mask and gateway; three more unused management IPs in the same subnet for the persistent IPs; a data IP on a separate subnet; two data persistent IPs; and NTP and DNS servers reachable by IP address.

### Step 2: Create the VM and Import the Boot Disk

Start by setting a few variables. The rest of the commands use them, you can insert these vars in the commands below as needed or set them as Vars in the shell.

```
VMID=200                                  # any free VM ID in Proxmox
STORAGE=local-lvm                         # SSD-backed storage for both disks
IMAGE=/var/tmp/nd-dk9.3.2.2m.qcow2        # where you copied the qcow2
```

Next, create the VM with **no network devices**. The NICs are added by hand in Step 3.

```
qm create $VMID --name nd --memory 65536 --cores 16 --cpu host \
  --machine pc --numa 0 --balloon 0 \
  --scsihw virtio-scsi-single --serial0 socket --vga std
```

Import the boot disk **before** creating the data disk, so the boot disk becomes `vm-${VMID}-disk-0`. If you create the data disk first, it takes that name and the boot disk ends up as `disk-1`.

```
qm disk import $VMID $IMAGE $STORAGE
qm config $VMID
```

`qm config` should now show `unused0: <storage>:vm-<VMID>-disk-0`. Attach it, add the data disk and set the boot order:

```
qm set $VMID --scsi0 $STORAGE:vm-${VMID}-disk-0,ssd=1,discard=on
qm set $VMID --scsi1 $STORAGE:500,ssd=1,discard=on
qm set $VMID --boot order=scsi0
```

A few notes on this config:

- The CPU type has to be `host`. The community guide says ND needs AVX, which the default emulated CPU doesn't expose.
- The machine type is `pc` (i440fx), not `q35`. That is what the community guide uses and what worked for me.
- Ballooning is off because the community guide says it conflicts with the PCI addressing in the next step.
- Use the disk name that `qm config` shows. It can differ from the example if the storage already holds other volumes.
- Let the import finish and return to the prompt on its own, and don't press Ctrl+C. A pause at 100% is normal while the disk flushes. A long hang usually means the thin pool is full.
- The 500 GB data disk is thin-provisioned, so it can exceed the pool size, but ND will eventually write a lot to it. Keep an eye on `lvs` as the cluster forms.

### Step 3: Add the NICs at PCI Slots 0x3 and 0x4

This is the step that fixes the problem. Instead of letting Proxmox create the NICs, I define them as raw QEMU arguments at the two addresses ND expects.

First, two small scripts on the Proxmox host. Each one attaches a tap interface to a bridge when the VM starts. Replace `vmbr0` and `vmbr1` with your management and data bridges if they differ.

```
cat > /etc/nd-mgmt <<'EOF'
#!/bin/sh
ip link set $1 master vmbr0
ip link set $1 up
EOF

cat > /etc/nd-fabric <<'EOF'
#!/bin/sh
ip link set $1 master vmbr1
ip link set $1 up
EOF

chmod +x /etc/nd-mgmt /etc/nd-fabric
```

Next, set the args. The whole `qm set` is one line. The two MAC addresses (`BC:24:11:A1:B2:C3` and `BC:24:11:D4:E5:F6`) are examples, so replace them with your own if you want they just need to be unique.

```
qm set $VMID --args "-netdev type=tap,id=net0,ifname=tap${VMID}i0,script=/etc/nd-mgmt,downscript=no -device virtio-net-pci,mac=BC:24:11:A1:B2:C3,netdev=net0,bus=pci.0,addr=0x3,id=net0,rx_queue_size=1024,tx_queue_size=256,host_mtu=1500 -netdev type=tap,id=net1,ifname=tap${VMID}i1,script=/etc/nd-fabric,downscript=no -device virtio-net-pci,mac=BC:24:11:D4:E5:F6,netdev=net1,bus=pci.0,addr=0x4,id=net1,rx_queue_size=1024,tx_queue_size=256,host_mtu=1500"
```

Then check the config and start the VM:

```
qm config $VMID
qm start $VMID
bridge link show | grep tap${VMID}
```

### Step 4: First Boot and Console Setup

On the Proxmox host, open the serial console with `qm terminal $VMID` and exit with Ctrl+O. The Proxmox web console works too. First boot takes 10+ minutes with long idle stretches, so don't interrupt it.

When the first-boot prompt appears, the wizard asks for the following:

1. The admin password. This is the `rescue-user` console login. The community guide says it is also the initial web login.
2. The management IP and mask, and the gateway.
3. "Is Cluster Leader?" Answer **y**. A single node is its own leader.
4. A confirmation of the settings, then wait for the system to initialize.

Once it settles, log in on the console as `rescue-user` and verify the NICs and the bond:

```
ip link
cat /proc/net/bonding/bond1
```

I want to see `mgmt0` and `fabric0` instead of `enp...` names, with `bond1` showing carrier and `mgmt0` as its member. From a machine on the management network, `https://<management-ip>` should then respond. This is what `ip link` should look like when it is working:

![Output of ip link on the ND console showing mgmt0 and fabric0 as members of bond1 and bond0, with all interfaces up](/blog/assets/nexus-dashboard-proxmox-ip-link.png)


### Step 5: Web Bootstrap

Log in to the web at `https://<management-ip>` as `admin` with the console password. You can now begin the initial setup of the dashboard.


### Wrapping Up

That is everything it took to get the NICs and the management bond working for ND on Proxmox. I am able to log in to the dashboard and onboard some switches to a fabric.

![Nexus Dashboard Fabric Controller inventory showing two spines and two leaf switches in the DC-KAZOO fabric, all in Normal mode and In-Sync](/blog/assets/nexus-dashboard-proxmox-inventory.png)

### Sources

- [nexus-dashboard-proxmox build guide (GitHub)](https://github.com/adarshanegithub/nexus-dashboard-proxmox): the PCI-slot approach, the three persistent IPs, and the bootstrap settings.
- [Installing Cisco Nexus Dashboard on Proxmox (ipnet.xyz)](https://ipnet.xyz/2026/01/installing-cisco-nexus-dashboard-on-proxmox/): the rescue-mode rename approach, written for ND 4.1.1g.
- Cited by the GitHub guide: a [Cisco Community thread](https://community.cisco.com/t5/cisco-software-discussions/nexus-dashboard-on-proxmox/td-p/5261138) and [Cisco's 3.2.2 KVM deployment guide](https://www.cisco.com/c/en/us/td/docs/dcn/nd/3x/deployment/cisco-nexus-dashboard-and-services-deployment-guide-321/nd-deploy-kvm-322.html).
