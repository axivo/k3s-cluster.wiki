This wiki page will detail the cluster configuration requirements for your K3S cluster.

## Synopsis

The cluster inventory hosts, provisioning playbook and settings allow you to modify your desired cluster capacity. Prior adjusting any settings, [fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo) the repository.

## OS Installation

Each node must have Ubuntu Server 22.04+ (64-bits) OS installed, which is a requirement for [Cilium](https://cilium.io). This repository uses Raspberry Pi's as bare-metal hardware, it is recommended to install the latest Ubuntu Server LTS (64-bits) OS with Raspberry Pi Imager:

```shell
brew install --cask raspberry-pi-imager
```

On each node, under `OS Customisation: General` section, set **only** the `hostname`, `username` and `password`, as well the `locale`:

![OS Installation: Imager General](./images/cluster-configuration-imager-general.png)

Next, under `OS Customisation: Services` section, enable SSH with password authentication:

![OS Installation: Imager Services](./images/cluster-configuration-imager-services.png)

A public key will be set by the provisioning playbook, see `Validation` section below.

## Network Configuration

It is strongly recommended to set a dedicated VLAN and static IP addresses for each node.

### VLAN

In your router, set a new VLAN with IPv6 disabled:

![OS Installation: Network VLAN](./images/cluster-configuration-network-vlan.png)

Into above example, the VLAN ID is set to `4` and the subnet netmask to `25`, allowing you to set up to 125 usable hosts, used for your nodes and Kubernetes external IP services.

### Static IP Address

For each node, set a static IP address associated with the network interface MAC address:

![OS Installation: Network Static IP](./images/cluster-configuration-network-static-ip.png)

## Inventory

The cluster inventory [`hosts` file](../blob/main/inventory/cluster/hosts) contains the list of `server` and `agent` type nodes:

```
[server]
apollo
boreas
cerus

[agent]
chaos
crios
helios
hermes
hypnos

[cluster:children]
server
agent
```

The minimum combined total of nodes for a high-availability cluster is 3, you can increment the number of nodes to your desired capacity. Ideally, you should have a starting point of 6 nodes, 3 tainted `server` type nodes (running control-plane and datastore components) and 3 `agent` type nodes (where Kubernetes pods are deployed). Please review the [K3S Architecture](https://docs.k3s.io/architecture), for further details.

Presuming you run a total number of 4 nodes, the cluster inventory [`hosts` file](../blob/main/inventory/cluster/hosts) will be:

```
[server]
apollo
boreas
cerus

[agent]
chaos

[cluster:children]
server
agent
```

### Playbook Batch Size

K3S requires the generation of a [token](https://docs.k3s.io/cli/token), on the very first `server` type node where the K3S services are deployed. The token is generated and copied automatically, to the rest of nodes.

Depending on your total number of nodes, you will need to adjust the [batch size](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_strategies.html#setting-the-batch-size-with-serial) (`serial`) into [`provisioning.yaml`](../blob/main/provisioning.yaml) playbook:

```yaml
serial:
  - 1 server type node, token generated on apollo
  - 2 server type nodes, token copied to boreas, cerus
  - 5 agent type nodes, token copied to chaos, crios, helios, hermes, hypnos
```

Since the deployment requirements are different for `server` and `agent` type nodes, the batch size allows you to deploy the K3S services first on the `server` type nodes, then on the `agent` type nodes.

Presuming you run a total number of 4 nodes, the batch size will be:

```yaml
serial:
  - 1
  - 2
  - 1
```

The above configuration will deploy a high-availability K3S cluster, with 3 tainted `server` type nodes and 1 `agent` type node.

Same process must be repeated for [`reset.yaml`](../blob/main/reset.yaml) playbook. Presuming you run a total number of 4 nodes, the batch size will be:

```yaml
serial:
  - 3
  - 1
```

Since running pods on a single `agent` type node introduces a SPOF, it is recommended to disable the `tainted` control-plane feature in this scenario, allowing pods to be deployed in all nodes:

In [`main.yaml`](../blob/main/roles/k3s/defaults/main.yaml), set the `k3s_vars.controlplane.tainted` value to `false`:

```yaml
k3s_vars:
  controlplane:
    tainted: false
```

Please note this is not a best practice, the proper way is to have at least 2 additional `agent` type nodes, where pods will be deployed. This is quite important when you are required to perform a node reboot after an OS upgrade, for example. Pods will be transferred from the cordoned node, to another `agent` type node.

## Cluster Role Settings

See below the `cluster` role settings, available into [`main.yaml`](../blob/main/roles/cluster/defaults/main.yaml) variables file.

### `cluster_vars.device`

- Default value: `null`
- Description: SSD device settings, this value cannot be set.

To determine the correct SSD device values attached to nodes, login into a node and run the `lsusb` command:

```shell
~$ lsusb
Bus 003 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 002 Device 002: ID 174c:55aa ASMedia Technology Inc. ASM1051E SATA 6Gb/s bridge, ASM1053E SATA 6Gb/s bridge, ASM1153 SATA 3Gb/s bridge, ASM1153E SATA 6Gb/s bridge
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 002: ID 2109:3431 VIA Labs, Inc. Hub
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```

#### `cluster_vars.device.id`

- Default value: `2:2`
- Description: Attached SSD device ID, where the OS will be installed.

Into above example, the SSD attached to hardware device is identified as `Bus 002 Device 002` which sets the `cluster_vars.device.id` to `2:2`. To test if the value is correct, run:

```shell
~$ lsusb -s '2:2'
Bus 002 Device 002: ID 174c:55aa ASMedia Technology Inc. ASM1051E SATA 6Gb/s bridge, ASM1053E SATA 6Gb/s bridge, ASM1153 SATA 3Gb/s bridge, ASM1153E SATA 6Gb/s bridge
```

Make sure the command is executed in all nodes and the result is identical. For example, having the SSD device connected to a different USB port will result in a different `device.id`.

#### `cluster_vars.device.name`

- Default value: `ASMedia`
- Description: Attached SSD device name, where the OS will be installed.

#### `cluster_vars.hardware.product`

- Default value: `Raspberry Pi`
- Description: Hardware product used to identify the node hardware model.

To determine your hardware product, run:

```shell
~$ lshw -class system -quiet | grep product
product: Raspberry Pi 4 Model B Rev 1.5
```

### `cluster_vars.mail`

- Default value: `null`
- Description: Mail settings, this value cannot be set.

#### `cluster_vars.mail.enabled`

- Default value: `true`
- Description: Setup `postfix` mail server.

#### `cluster_vars.mail.protocols`

- Default value: `ipv4`
- Description: Mail protocols used by `postfix` mail server.

#### `cluster_vars.mail.relay`

- Default value: `null`
- Description: Mail relay, this value cannot be set.

##### `cluster_vars.mail.relay.host`

- Default value: `smtp.mail.me.com`
- Description: Mail relay host used by `postfix` mail server.

##### `cluster_vars.mail.relay.port`

- Default value: `587`
- Description: Mail relay port used by `postfix` mail server.

#### `cluster_vars.mail.user`

- Default value: `null`
- Description: Mail user, this value cannot be set.

##### `cluster_vars.mail.user.alias`

- Default value: `alias@icloud.com`
- Description: iCloud user alias used by `postfix` mail server.

Mail sent by `root` user will use this email address. For privacy reasons, the actual user alias is encrypted in this public repository.

##### `cluster_vars.mail.user.name`

- Default value: `username@icloud.com`
- Description: iCloud user name used by `postfix` mail server.

For privacy reasons, the actual user name is encrypted in this public repository.

##### `cluster_vars.mail.user.password`

- Default value: `password`
- Description: iCloud user password used by `postfix` mail server.

For privacy reasons, the actual user password is encrypted in this public repository.

Follow the Apple app-specific [password setup](https://support.apple.com/en-us/102654) instructions to generate a password, then encrypt the iCloud user password:

```shell
ansible-vault encrypt_string '<yourpassword>' --name 'cluster_vars.mail.user.password'
```

Make sure you respect the `ansible-vault` command output indentation, when you paste the encrypted string into setting.
