# Rocks Command Set for Virtualization

## Reference

Some text in this document is taken directly from the following sources...

-   [KVM Roll User Guide](http://central6.rocksclusters.org/roll-documentation/kvm/6.2)
-   [Image Storage Roll User Guide](http://img-storage.readthedocs.org/en/latest/index.html)

## Cluster Commands

### rocks add cluster

Add a VM-based cluster to an existing physical cluster.

```shell
# ./setup-vcN.sh vc4
Running...
/opt/rocks/bin/rocks add cluster  ip="198.202.74.185"  gateway="198.202.74.1"  \
    vlan="1134"  fe-container="comet-ln1"  fe-name="vc4"  cluster-naming=\'true\'  \
    num-computes="3"  container-hosts="comet-01-10 comet-01-11 comet-01-12"  \
    cpus-per-compute='24\'
Creating Virtual Frontend on Physical Host comet-ln1 -->
    created frontend VM named: vc4
<-- Done.
Creating 3 Virtual Cluster nodes  -->
    created compute VM named: vm-vc4-0
    created compute VM named: vm-vc4-1
    created compute VM named: vm-vc4-2
<-- Done.
Syncing Network Configuration -->
<-- Done.
```

#### Requirements

-   Supply a non-colliding VLAN id (not checked)
-   Supply `<fe_name>` & `<fe_container>` with `cluster-naming='true'`
-   Supply valid `<container_hosts>` (not checked)

#### What it does

sub `createFrontend()` adds vlan to `<fe_name>`

```shell
# /opt/rocks/bin/rocks add host interface <fe_container> iface=vlan<vlan_id> \
    subnet='private' vlan=<vlan_id>
# /opt/rocks/bin/rocks add host vm <fe_container> membership='Frontend' \
    num-macs='2' disksize=<disk_per_frontend> vlan=<vlan_id>,0 sync-config=n \
    virt-type=hvm name=<fe_name>
# /opt/rocks/bin/rocks set host interface subnet <fe_name> eth1 public
# /opt/rocks/bin/rocks set host interface ip <fe_name> eth1 <ip>
# /opt/rocks/bin/rocks add host route <fe_name> 0.0.0.0 <gateway> netmask='0.0.0.0'
# /opt/rocks/bin/rocks set host runaction <fe_name> os
# /opt/rocks/bin/rocks set host installaction <fe_name> 'install vm frontend'
# /opt/rocks/bin/rocks set host boot <fe_name> action=install
```

sub `createComputes()` adds vlan to each `<container_host>`

```shell
# /opt/rocks/bin/rocks add host vm <container_host> membership='Hosted VM' \
    num-macs=1 cpus=<cpus_per_compute> mem=<mem_per_compute> \
    disksize=<disk_per_compute> vlan=<vlan_id> sync-config='n' \
    virt-type='hvm' name=vm-<fe_name>-<n>
# /opt/rocks/bin/rocks add host interface <container_host> iface=vlan<vlan_id> \
    subnet='private' vlan=<vlan_id>
# /opt/rocks/bin/rocks set host runaction vm-<fe_name>-<n> none
# /opt/rocks/bin/rocks set host installaction vm-<fe_name>-<n> \
    installaction=install
# /opt/rocks/bin/rocks set host boot vm-<fe_name>-<n> action=install
```

Thus to add/remove hosts from an existing cluster (based on allocation of nodes
in job from Slurm) you must add/remove VLANs to/from each `<container_host>` and
update the `<phys_node>` attribute of the existing cluster compute node.

We could(should?) add support for this in Rocks KVM roll.

### rocks list cluster

Lists a cluster, that is, for each frontend, all nodes that are associated with
that frontend are listed.

```shell
# /opt/rocks/bin/rocks list cluster vc1 status=true
FRONTEND CLIENT NODES TYPE STATUS
vc1:     ------------ VM   active
:        vm-vc1-0     VM   active
:        vm-vc1-1     VM   active
:        vm-vc1-2     VM   active
```

### rocks remove cluster

Remove a virtual cluster.

```shell
# /opt/rocks/bin/rocks remove cluster vc4
Removing vlan 1134  on host  comet-01-11
Removing vlan 1134  on host  comet-01-12
Removing vlan 1134  on host  comet-ln1
Removing vlan 1134  on host  comet-01-10
Removing hosts:  vm-vc4-0 vm-vc4-1 vm-vc4-2 vc4
Syncing configuration
Error running: echo "/sbin/service network restart  > /dev/null 2>&1" |ssh -T -x comet-01-11 bash > /dev/null 2>&1
comet-01-11 returned error code 256
Error running: echo "/sbin/service network restart  > /dev/null 2>&1" |ssh -T -x comet-01-12 bash > /dev/null 2>&1
comet-01-12 returned error code 256
Error running: echo "/sbin/service network restart  > /dev/null 2>&1" |ssh -T -x comet-01-10 bash > /dev/null 2>&1
comet-01-10 returned error code 256
Error running: echo "/sbin/service network restart  > /dev/null 2>&1" |ssh -T -x comet-ln1 bash > /dev/null 2>&1
comet-ln1 returned error code 256
```

#### Requirements

-   Supply a valid `<fe_name>` - checked

#### What it does

-   Queries the Rocks db for all `<virt_nodes>` for `<fe_name>`, their related
`<phys_nodes>` and all tap devices on those `<phys_nodes>` used by cluster
`<virt_nodes> + <fe_name>`
-   For each tap device on each `<phys_node>`...

```shell
# /opt/rocks/bin/rocks remove host interface <phys_node> vlan<vlan_id>
# /opt/rocks/bin/rocks remove host <virt_nodes> + <fe_name>
# /opt/rocks/bin/rocks sync host network <phys_nodes> + <fe_container>
# /opt/rocks/bin/rocks sync config
```

### rocks set cluster power

Turn the power on or off for each client host in a virtual cluster. This command
will *not* affect a virtual frontend.

## VM Commands

### rocks add host vm

Add a VM specification to the database.

```shell
# /opt/rocks/bin/rocks add host vm comet-01-25 name='vm-img-stor-0' \
    disk='phy:/dev/mapper/vm-img-stor-0-vol-snap,vda,virtio' \
    disksize='36' mem='1024' virt-type='hvm' cpus='1' membership='hosted vm'
added VM vm-img-stor-0 on physical node comet-01-25
```

### rocks create host vm

Create a VM slice on a physical node. This command will configure a VM and
install it. This can be used for the initial setup of a VM or to reconfigure an
existing VM.

NOTE: *reconfigure* appears to be broken

```shell
# /opt/rocks/bin/rocks add host vm comet-01-72 name='vm-compute-01-72' membership='compute'
added VM vm-compute-01-72 on physical node comet-01-72

# /opt/rocks/bin/rocks list host vm vm-compute-01-72 state=true
SLICE MEM   CPUS MAC               HOST        VIRT-TYPE
0     1024  1    ca:5f:a8:00:00:11 comet-01-72 hvm

# /opt/rocks/bin/rocks create host vm vm-compute-01-72 mem='4096' cpus='24'

# /opt/rocks/bin/rocks list host vm vm-compute-01-72 state=true
SLICE MEM   CPUS MAC               HOST        VIRT-TYPE
0     1024  1    ca:5f:a8:00:00:11 comet-01-72 hvm
```

### rocks dump host vm

Dump host VM information as Rocks commands.

```shell
# /opt/rocks/bin/rocks dump host vm nucleus
/opt/rocks/bin/rocks set host vm nucleus physnode='comet-ln1' \
    disk='file:/state/partition1/kvm/disks/nucleus.vda,vda,virtio' \
    disksize='36' mem='4096' slice='0' virt-type='hvm'
```

### rocks list host vm

Lists the VM configuration for hosts.

```shell
# /opt/rocks/bin/rocks list host vm vc1 \
    $(/opt/rocks/bin/rocks list cluster vc1 | /bin/awk '/^:/ {printf "%s ",$2}') \
    status=true
VM-HOST   SLICE MEM   CPUS MAC               HOST        VIRT-TYPE STATUS
vc1:      0     1024  1    ca:5f:a8:00:00:00 comet-ln1   hvm       active
vc1:      ----- ----- ---- ca:5f:a8:00:00:01 ----------- --------- ------
vm-vc1-0: 0     1024  4    ca:5f:a8:00:00:02 comet-01-01 hvm       active
vm-vc1-1: 0     1024  4    ca:5f:a8:00:00:03 comet-01-02 hvm       active
vm-vc1-2: 0     1024  4    ca:5f:a8:00:00:04 comet-01-03 hvm       active
```

### rocks list host vm nas

Lists the nas of each vm

```shell
# rocks list host vm nas vm-img-stor-0
NAS              ZPOOL
comet-image-32-6 tank
```

### rocks move host vm

Move a VM from its current physical node to another.

### rocks pause host vm

Pauses a VM slice on a physical node.

```shell
# /opt/rocks/bin/rocks list host vm vm-vc1-2 status=true
SLICE MEM   CPUS MAC               HOST        VIRT-TYPE STATUS
0     1024  4    ca:5f:a8:00:00:04 comet-01-03 hvm       active

# /opt/rocks/bin/rocks pause host vm vm-vc1-2

# /opt/rocks/bin/rocks list host vm vm-vc1-2 status=true
SLICE MEM   CPUS MAC               HOST        VIRT-TYPE STATUS
0     1024  4    ca:5f:a8:00:00:04 comet-01-03 hvm       paused
```

### rocks remove host

```shell
# /opt/rocks/bin/rocks list host vm vm-img-stor-0 status=true
SLICE MEM   CPUS MAC               HOST        VIRT-TYPE STATUS
0     1024  1    ca:5f:a8:00:00:11 comet-01-25 hvm       nostate

# /opt/rocks/bin/rocks remove host vm-img-stor-0

# /opt/rocks/bin/rocks list host vm-img-stor-0
Error: cannot resolve host "vm-img-stor-0"
[host]...
```

### rocks remove host vm

Remove only some information (regarding a virtual machine) from the database for
the supplied hosts. This command should not be used to delete a virtual machine
from the rocks DB (it is only for internal use). Use rocks remove host instead.

### rocks report host vm config

Reports the XML Configuration for VM that will be handed to libvirt for startup.

```shell
# /opt/rocks/bin/rocks report host vm config nucleus
```

```xml
<domain type='kvm'>
  <name>nucleus</name>
  <os>
    <type>hvm</type>
    <boot dev='network'/>
    <boot dev='hd'/>
    <bootmenu enable='yes'/>
  </os>
  <memory>4194304</memory>
  <vcpu>4</vcpu>
  <cpu mode='host-passthrough'/>
  <features>
    <acpi/>
    <apic/>
    <pae/>
  </features>
  <devices>
    <emulator>/usr/libexec/qemu-kvm</emulator>
    <interface type='direct'>
      <source dev='peth2.1136' mode='bridge'/>
      <mac address='ca:5f:a8:00:00:0f'/>
      <model type='virtio' />
    </interface>
    <interface type='bridge'>
      <source bridge='eth1'/>
      <mac address='ca:5f:a8:00:00:10'/>
      <model type='virtio' />
    </interface>
    <disk type='file' device='disk'>
      <driver name='qemu' type='raw'/>
      <source file='/state/partition1/kvm/disks/nucleus.vda'/>
      <target dev='vda' bus='virtio'/>
    </disk>
    <graphics type='vnc' port='-1' keymap='en-us'/>
    <console tty='/dev/pts/0'/>
  </devices>
</domain>
```

### rocks report host vm virt_type

Output the type of virtualization used for a VM (with KVM it is always equal to
hvm).

```shell
# /opt/rocks/bin/rocks report host vm virt_type nucleus
hvm
```

### rocks report vm nextmac

Outputs the next free MAC address that can be used for a VM.

```shell
# /opt/rocks/bin/rocks report vm nextmac
ca:5f:a8:00:00:11
```

### rocks restore host vm

Restore a VM on a physical node. This command restores a previously saved VM.

```shell
# /opt/rocks/bin/rocks list host vm vm-vc1-1 status=true
SLICE MEM   CPUS MAC               HOST        VIRT-TYPE STATUS
0     1024  4    ca:5f:a8:00:00:03 comet-01-02 hvm       nostate

# /opt/rocks/bin/rocks restore host vm vm-vc1-1

# /opt/rocks/bin/rocks list host vm vm-vc1-1 status=true
SLICE MEM   CPUS MAC               HOST        VIRT-TYPE STATUS
0     1024  4    ca:5f:a8:00:00:03 comet-01-02 hvm       active
```

### rocks resume host vm

Resume a paused VM slice on a physical node.

```shell
# /opt/rocks/bin/rocks list host vm vm-vc1-2 status=true
SLICE MEM   CPUS MAC               HOST        VIRT-TYPE STATUS
0     1024  4    ca:5f:a8:00:00:04 comet-01-03 hvm       paused

# /opt/rocks/bin/rocks resume host vm vm-vc1-2

# /opt/rocks/bin/rocks list host vm vm-vc1-2 status=true
SLICE MEM   CPUS MAC               HOST        VIRT-TYPE STATUS
0     1024  4    ca:5f:a8:00:00:04 comet-01-03 hvm       active
```

### rocks save host vm

Save a VM on a physical node. This command saves a currently running VM, then
halts the VM. This saved state can be used to restart the VM with the command
'rocks restore host vm'.

```shell
# /opt/rocks/bin/rocks save host vm vm-vc1-0
# /opt/rocks/bin/rocks save host vm vm-vc1-1
# /opt/rocks/bin/rocks save host vm vm-vc1-2
# /opt/rocks/bin/rocks list host vm vc1 \
    $(/opt/rocks/bin/rocks list cluster vc1 | /bin/awk '/^:/ {printf "%s ",$2}') \
    status=true
VM-HOST   SLICE MEM   CPUS MAC               HOST        VIRT-TYPE STATUS
vc1:      0     1024  1    ca:5f:a8:00:00:00 comet-ln1   hvm       active
vc1:      ----- ----- ---- ca:5f:a8:00:00:01 ----------- --------- -------
vm-vc1-0: 0     1024  4    ca:5f:a8:00:00:02 comet-01-01 hvm       nostate
vm-vc1-1: 0     1024  4    ca:5f:a8:00:00:03 comet-01-02 hvm       nostate
vm-vc1-2: 0     1024  4    ca:5f:a8:00:00:04 comet-01-03 hvm       nostate
```

### rocks set host vm

Change the VM configuration for a specific VM.

### rocks set host vm nas

Set the external nas used by a virtual host for its disk

```shell
# /opt/rocks/bin/rocks add host vm comet-01-72 name='vm-compute-01-72' membership='compute'
added VM vm-compute-01-72 on physical node comet-01-72

# /opt/rocks/bin/rocks set host vm nas vm-compute-01-72 nas=comet-image-32-6 zpool=tank

# /opt/rocks/bin/rocks list host vm nas vm-compute-01-72
NAS              ZPOOL
comet-image-32-6 tank
```

### rocks set host vm cdrom

Add a CDROM image to the virtual machine specified. The machine must be
restarted to make this effective

```shell
# /opt/rocks/bin/rocks set host vm cdrom vc1 \
    cdrom='/state/partition1/isos/kernel-6.2-0.x86_64.disk1.iso'
```

### rocks start host vm

Boots a VM slice on a physical node. If kvm_autostart == true make the VM start
automatically when the physical container boot.

```shell
# /opt/rocks/bin/rocks list host vm vm-vc1-2 status=true
SLICE MEM   CPUS MAC               HOST        VIRT-TYPE STATUS
0     1024  4    ca:5f:a8:00:00:04 comet-01-03 hvm       nostate

# /opt/rocks/bin/rocks start host vm vm-vc1-2

# /opt/rocks/bin/rocks list host vm vm-vc1-2 status=true
SLICE MEM   CPUS MAC               HOST        VIRT-TYPE STATUS
0     1024  4    ca:5f:a8:00:00:04 comet-01-03 hvm       active
```

### rocks stop host vm

Destroy a VM slice on a physical node.

```shell
# /opt/rocks/bin/rocks list host vm vm-vc1-2 status=true
SLICE MEM   CPUS MAC               HOST        VIRT-TYPE STATUS
0     1024  4    ca:5f:a8:00:00:04 comet-01-03 hvm       active

# /opt/rocks/bin/rocks stop host vm vm-vc1-2

# /opt/rocks/bin/rocks list host vm vm-vc1-2 status=true
SLICE MEM   CPUS MAC               HOST        VIRT-TYPE STATUS
0     1024  4    ca:5f:a8:00:00:04 comet-01-03 hvm       nostate
```

## VLAN Commands

### rocks report host vlan

Print the command necessary to start the vlan interface needed by virtual
machines on a vm-containers and on frontends. VLan used by virtual machines now
are not anymore under Red Hat network manager control, but they are managed by
rocks.

```shell
# /opt/rocks/bin/rocks report host vlan comet-ln1
<file name="/etc/libvirt/networking/vlan.conf">

ip link show peth2.1131 &gt; /dev/null 2&gt;&amp;1 ||vconfig add peth2 1131 &amp;&amp; ifconfig peth2.1131 up &amp;&amp; ip link set arp off dev peth2.1131;
ip link show peth2.1132 &gt; /dev/null 2&gt;&amp;1 ||vconfig add peth2 1132 &amp;&amp; ifconfig peth2.1132 up &amp;&amp; ip link set arp off dev peth2.1132;
ip link show peth2.1133 &gt; /dev/null 2&gt;&amp;1 ||vconfig add peth2 1133 &amp;&amp; ifconfig peth2.1133 up &amp;&amp; ip link set arp off dev peth2.1133;
ip link show peth2.1136 &gt; /dev/null 2&gt;&amp;1 ||vconfig add peth2 1136 &amp;&amp; ifconfig peth2.1136 up &amp;&amp; ip link set arp off dev peth2.1136;
</file>
```

```shell
# ssh comet-ln1 'cat /etc/libvirt/networking/vlan.conf'

ip link show peth2.1131 > /dev/null 2>&1 ||vconfig add peth2 1131 && ifconfig peth2.1131 up && ip link set arp off dev peth2.1131;
ip link show peth2.1132 > /dev/null 2>&1 ||vconfig add peth2 1132 && ifconfig peth2.1132 up && ip link set arp off dev peth2.1132;
ip link show peth2.1133 > /dev/null 2>&1 ||vconfig add peth2 1133 && ifconfig peth2.1133 up && ip link set arp off dev peth2.1133;
ip link show peth2.1136 > /dev/null 2>&1 ||vconfig add peth2 1136 && ifconfig peth2.1136 up && ip link set arp off dev peth2.1136;
```

### rocks set host interface vlan

### rocks sync host vlan

Start the vlan interface needed by virtual machines on a vm-containers and on
frontends.

```shell
# /opt/rocks/bin/rocks sync host vlan comet-ln1
```

## Utility Commands

### rocks check host services

Check that all required services are up and running.

### rocks list host interface disablekvm

Lists all the host interfaces with their respective disable_kvm flag

### rocks set host interface disablekvm

Change the disablekvm interface flag. This flag is used to disable the automatic
generation of KVM bridged configuration when starting a viratul machine. If a
given interface has this flag true it will not appear on the host at the first
restart. This functionality can be used in conjunction with the plugins of rocks
report host vm config

## Default Rocks VM plugins

### plugins for rocks dump host vm

See...

```shell
/opt/rocks/lib/python2.6/site-packages/rocks/commands/dump/plugin_host_vm_nas.py
/opt/rocks/lib/python2.6/site-packages/rocks/commands/dump/plugin_host_vm.py
```

### plugins for rocks remove host vm

See...

```shell
/opt/rocks/lib/python2.6/site-packages/rocks/commands/remove/host/plugin_vm.py
```

### plugins for rocks start host vm

See...

```shell
/opt/rocks/lib/python2.6/site-packages/rocks/commands/start/host/vm/plugin_allocate.py
/opt/rocks/lib/python2.6/site-packages/rocks/commands/start/host/vm/plugin_preboot_discargecache.py
```

### plugins for rocks stop host vm

See...

```shell
/opt/rocks/lib/python2.6/site-packages/rocks/commands/stop/host/vm/plugin_disallocate.py
```

## rocks DB Extentions for VM

See...

```shell
/opt/rocks/lib/python2.6/site-packages/rocks/db/vmextend.py
```

## Rocks DB VM related tables

```shell
# /opt/rocks/mysql/bin/mysql --defaults-extra-file=/root/.rocks.my.cnf \
>     -u root cluster \
>     -e "select * from clusters; select * from vm_nodes; select * from vm_disks;"
/opt/rocks/mysql/bin/mysql: Unknown OS character set 'ISO-8859-15'.
/opt/rocks/mysql/bin/mysql: Switching to the default character set 'latin1'.
+--------------+--------+-----------+
| cluster_name | vlanid | node_name |
+--------------+--------+-----------+
| vc1          |   1131 | vc1       |
| vc1          |   1131 | vm-vc1-0  |
| vc1          |   1131 | vm-vc1-1  |
| vc1          |   1131 | vm-vc1-2  |
| vc2          |   1132 | vc2       |
| vc2          |   1132 | vm-vc2-0  |
| vc2          |   1132 | vm-vc2-1  |
| vc2          |   1132 | vm-vc2-2  |
| vc3          |   1133 | vc3       |
| vc3          |   1133 | vm-vc3-0  |
| vc3          |   1133 | vm-vc3-1  |
| vc3          |   1133 | vm-vc3-2  |
| nucleus      |   1136 | nucleus   |
+--------------+--------+-----------+
+-----+----------+------+------+-------+-----------+------------------------------------------------------+
| ID  | PhysNode | Node | Mem  | Slice | Virt_Type | cdrom_path                                           |
+-----+----------+------+------+-------+-----------+------------------------------------------------------+
|  83 |       74 |  159 | 1024 |     0 | hvm       |                                                      |
|  84 |        2 |  160 | 1024 |     0 | hvm       |                                                      |
|  85 |        3 |  161 | 1024 |     0 | hvm       |                                                      |
|  86 |        4 |  162 | 1024 |     0 | hvm       |                                                      |
|  91 |       74 |  167 | 1024 |     0 | hvm       |                                                      |
|  92 |        5 |  168 | 1024 |     0 | hvm       |                                                      |
|  93 |        6 |  169 | 1024 |     0 | hvm       |                                                      |
|  94 |        7 |  170 | 1024 |     0 | hvm       |                                                      |
|  95 |       74 |  171 | 1024 |     0 | hvm       | /state/partition1/isos/kernel-6.2-0.x86_64.disk1.iso |
|  96 |        8 |  172 | 1024 |     0 | hvm       |                                                      |
|  97 |        9 |  173 | 1024 |     0 | hvm       |                                                      |
|  98 |       10 |  174 | 1024 |     0 | hvm       |                                                      |
| 100 |       74 |  176 | 4096 |     0 | hvm       |                                                      |
| 112 |       26 |  188 | 1024 |     0 | hvm       |                                                      |
| 113 |       73 |  189 | 1024 |     0 | hvm       |                                                      |
+-----+----------+------+------+-------+-----------+------------------------------------------------------+
+-----+---------+----------+-----------------------------+------------------------+--------+--------+------+
| ID  | Vm_Node | VBD_Type | Prefix                      | Name                   | Device | Mode   | Size |
+-----+---------+----------+-----------------------------+------------------------+--------+--------+------+
|  83 |      83 | file     | /state/partition1/kvm/disks | vc1.vda                | vda    | virtio |   36 |
|  84 |      84 | phy      | /dev/mapper                 | vm-vc1-0-vol-snap      | vda    | virtio |   36 |
|  85 |      85 | phy      | /dev/mapper                 | vm-vc1-1-vol-snap      | vda    | virtio |   36 |
|  86 |      86 | phy      | /dev/mapper                 | vm-vc1-2-vol-snap      | vda    | virtio |   36 |
|  91 |      91 | file     | /state/partition1/kvm/disks | vc2.vda                | vda    | virtio |   36 |
|  92 |      92 | file     | /scratch/kvm/disks          | vm-vc2-0.vda           | vda    | virtio |   36 |
|  93 |      93 | file     | /scratch/kvm/disks          | vm-vc2-1.vda           | vda    | virtio |   36 |
|  94 |      94 | file     | /scratch/kvm/disks          | vm-vc2-2.vda           | vda    | virtio |   36 |
|  95 |      95 | file     | /state/partition1/kvm/disks | vc3.vda                | vda    | virtio |   36 |
|  96 |      96 | file     | /scratch/kvm/disks          | vm-vc3-0.vda           | vda    | virtio |   36 |
|  97 |      97 | file     | /scratch/kvm/disks          | vm-vc3-1.vda           | vda    | virtio |   36 |
|  98 |      98 | file     | /scratch/kvm/disks          | vm-vc3-2.vda           | vda    | virtio |   36 |
| 100 |     100 | file     | /state/partition1/kvm/disks | nucleus.vda            | vda    | virtio |   36 |
| 112 |     112 | phy      | /dev/mapper                 | vm-img-stor-0-vol-snap | vda    | virtio |   36 |
| 113 |     113 | file     | /kvm/disks                  | vm-compute-01-72.vda   | vda    | virtio |   36 |
+-----+---------+----------+-----------------------------+------------------------+--------+--------+------+
```
