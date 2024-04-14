This wiki page will detail the cluster configuration requirements for your K3S cluster.

## Synopsis

The cluster inventory, provisioning playbook and related settings allows you to set the cluster deployment, matching your hardware and software needs. Prior adjusting any settings, [fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo) the repository.

### Ansible Vault

All sensitive data stored in this public repository (passwords, emails, etc.) is safely encrypted, using [Ansible Vault](https://docs.ansible.com/ansible/latest/cli/ansible-vault.html). Basically, when you run a playbook, you will use the **same global password** you've set for various encrypted settings in your configuration files.

Here it is an example, to understand the logic behind. Encrypt the `ansible_password` variable:

```shell
~$ ansible-vault encrypt_string 'this-Is-Som3-paSsw0rd' --name 'ansible_password'
New Vault password: my-Gl0bal-Passw0rd
Confirm New Vault password: my-Gl0bal-Passw0rd
Encryption successful
ansible_password: !vault |
          $ANSIBLE_VAULT;1.1;AES256
          66643330666431313331386538333366653631363466663937306261316335363739343866393364
          3931653862343333643136666466656230663830376630610a363531373736313565653332643561
          65666163383661313236646339626262336662353261373537393631643832653662366164373263
          6237653933363764330a633136316363616537373930356462363164663363323865376339636166
          37666462383031663964366561666630393535373661636335323963383034623763
```

Next, set the encrypted `ansible_password` value in [`all.yaml`](../blob/main/inventory/cluster/group_vars/all.yaml) file.

Repeat the same steps with all sensitive data stored into various variables, making sure you always use the same `my-Gl0bal-Passw0rd` Vault password.

When you execute an Ansible playbook, you will be asked for the global Vault password you've set in every encrypted variable:

```shell
$ ansible-playbook --ask-vault-pass provisioning.yaml
Vault password: my-Gl0bal-Passw0rd
```

Store the global Vault password in your Keychain, without it is impossible to decrypt the encrypted data.

## OS Installation

Each node must have Ubuntu Server 22.04+ (64-bits) OS installed, which is a requirement for [Cilium](https://cilium.io). This repository uses Raspberry Pi's as bare-metal hardware, it is recommended to install the latest Ubuntu Server LTS (64-bits) OS with Raspberry Pi Imager:

```shell
brew install --cask raspberry-pi-imager
```

On each node, under `OS Customisation: General` section, set **only** the `hostname`, `username` and `password`, as well the `locale`:

![OS Installation: Imager General](./images/cluster-configuration-imager-general.png)

Next, under `OS Customisation: Services` section, enable SSH with password authentication:

![OS Installation: Imager Services](./images/cluster-configuration-imager-services.png)

### Ansible User Configuration

Update the [`all.yaml`](../blob/main/inventory/cluster/group_vars/all.yaml) file with the `username` and `password` used in your OS installation. Use Ansible Vault to safely encrypt the `ansible_password` value:

```shell
ansible-vault encrypt_string '<yourpassword>' --name 'ansible_password'
```

Make sure you respect the `ansible-vault` command output indentation, when you paste the encrypted string into setting.

Next, generate the [SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent), which will be copied into each node:

```shell
ssh-keygen -t ed25519 -C 'your_email@example.com'
```

This command will produce one `id_ed25519` private and `id_ed25519.pub` public key:

```shell
~$ pwd
/Users/username

~$ ls -lah .ssh/
total 24
drwx------   5 username  staff   160B 25 Sep  2023 .
drwxr-xr-x  22 username  staff   704B 20 Feb 15:54 ..
-rw-------   1 username  staff   411B 25 Dec  2022 id_ed25519
-rw-r--r--   1 username  staff    98B 25 Dec  2022 id_ed25519.pub
```

By default, the Ansible playbook will look for your generated SSH key into default `/Users/username/.ssh` location. If you choose to use a different storage location, update the `cluster_vars.ssh.authorized_key` value into [`main.yaml`](../blob/main/roles/cluster/defaults/main.yaml) variables file:

```yaml
cluster_vars:
  ssh:
    authorized_key: /Users/username/Downloads/keys/id_ed25519.pub
```

## Network Configuration

It is strongly recommended to set a dedicated VLAN and static IP addresses for each node.

### VLAN

In your router, set a new VLAN with IPv6 disabled:

![OS Installation: Network VLAN](./images/cluster-configuration-network-vlan.png)

Into above example, the VLAN ID is set to `4` and the subnet netmask to `25`, allowing you to set up to 125 usable hosts, used for your nodes and Kubernetes external IP services.

### Static IP Address

For each node, set a static IP address associated with the network interface MAC address:

![OS Installation: Network Static IP](./images/cluster-configuration-network-static-ip.png)

## Ansible Inventory Configuration

The cluster inventory [`hosts`](../blob/main/inventory/cluster/hosts) file contains the list of `server` and `agent` type nodes:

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

### Ansible Playbook Batch Size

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

## Hardware Validation

This repository uses Raspberry Pi's as bare-metal hardware. To determine what hardware architecture you use, login into a node and run:

```shell
~$ arch
aarch64
```
Update the `cluster_vars.hardware.architecture` into [`main.yaml`](../blob/main/roles/cluster/defaults/main.yaml) file:

```yaml
cluster_vars:
  hardware:
    architecture: aarch64
```

To determine what hardware product you use, run:

```shell
~$ lshw -class system -quiet | grep product
    product: Raspberry Pi 4 Model B Rev 1.5
```

Update the `cluster_vars.hardware.product` into [`main.yaml`](../blob/main/roles/cluster/defaults/main.yaml) file:

```yaml
cluster_vars:
  hardware:
    product: 'Raspberry Pi'
```

If you use a SSD device attached to your hardware through USB, there is a validation step making sure the same device id and name (cable adapter chipset, impacting SSD device performance) is present in all cluster nodes. You can determine the correct USB storage device values attached to nodes by running the `lsusb` command:

```shell
~$ lsusb
Bus 003 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 002 Device 002: ID 174c:55aa ASMedia Technology Inc. ASM1051E SATA 6Gb/s bridge, ASM1053E SATA 6Gb/s bridge, ASM1153 SATA 3Gb/s bridge, ASM1153E SATA 6Gb/s bridge
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 002: ID 2109:3431 VIA Labs, Inc. Hub
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```

See below the `cluster_vars.device.id` and `cluster_vars.device.name` settings, for further details.

### SSD Device Performance

The performance of your SSD device attached to hardware through an USB cable adapter depends on both the cable adapter quality and actual disk performance. To test your SSD device performance, login to a node and run:

```shell
~$ sync; dd if=/dev/zero of=tempfile bs=1M count=1024
1024+0 records in
1024+0 records out
1073741824 bytes (1.1 GB, 1.0 GiB) copied, 5.12844 s, 209 MB/s

~$ sync; dd if=tempfile of=/dev/null bs=1M count=1024
1024+0 records in
1024+0 records out
1073741824 bytes (1.1 GB, 1.0 GiB) copied, 0.931618 s, 1.2 GB/s

~$ rm -f tempfile
```

The above listed performance numbers we're obtained using a [SLK Tech](https://www.amazon.com/gp/product/B07S9CKV7X/) cable, connected to a Samsung PM883 240GB SSD.

## Ansible Role Settings

See below the `cluster` role settings, available into [`main.yaml`](../blob/main/roles/cluster/defaults/main.yaml) variables file.

### `cluster_vars.device`

- Default value: `null`
- Description: USB storage device settings for disk trimming configuration, this value cannot be set.

#### `cluster_vars.device.id`

- Default value: `2:2`
- Description: USB storage device ID.

The SSD device attached with a cable adapter to hardware is identified as `Bus 002 Device 002`, which sets the `cluster_vars.device.id` to `2:2`. To test if the value is correct, run:

```shell
~$ lsusb -s '2:2'
Bus 002 Device 002: ID 174c:55aa ASMedia Technology Inc. ASM1051E SATA 6Gb/s bridge, ASM1053E SATA 6Gb/s bridge, ASM1153 SATA 3Gb/s bridge, ASM1153E SATA 6Gb/s bridge
```

Make sure the command is executed in all nodes and the result is identical. For example, having the SSD device connected to a different USB port will result in a different `device.id`.

#### `cluster_vars.device.name`

- Default value: `ASMedia Technology`
- Description: USB storage device name.

The SSD device cable adapter chipset is identified as `ASMedia Technology Inc. bridge`, which sets the `cluster_vars.device.name` to `ASMedia Technology`. To test if the value is correct, run:

```shell
~$ lsusb -s '2:2' | grep 'ASMedia Technology'
Bus 002 Device 002: ID 174c:55aa ASMedia Technology Inc. ASM1051E SATA 6Gb/s bridge, ASM1053E SATA 6Gb/s bridge, ASM1153 SATA 3Gb/s bridge, ASM1153E SATA 6Gb/s bridge
```

#### `cluster_vars.device.transport`

- Default value: `usb`, optional `sata`
- Description: Device transport type.

Setting the value to `sata` will disable any validation and configuration settings related to SSD devices with `usb` transport type. The Ansible provisioning will assume the OS was deployed prior, to a properly formatted internal disk.

#### `cluster_vars.hardware.product`

- Default value: `Raspberry Pi`
- Description: Hardware product used to identify the node hardware model.

To determine your hardware product, run:

```shell
~$ lshw -class system -quiet | grep product
product: Raspberry Pi 4 Model B Rev 1.5
```

### `cluster_vars.service`

- Default value: `null`
- Description: Service settings, this value cannot be set.

#### `cluster_vars.service.bluetooth`

- Default value: `null`
- Description: Settings for `bluetooth` service, this value cannot be set.

##### `cluster_vars.service.bluetooth.enabled`

- Default value: `false`, optional `true`
- Description: Setup `bluetooth` service.

#### `cluster_vars.service.cloud_init`

- Default value: `null`
- Description: Settings for `cloud-init` service, this value cannot be set.

##### `cluster_vars.service.cloud_init.enabled`

- Default value: `false`, optional `true`
- Description: Setup `cloud-init` service.

#### `cluster_vars.service.postfix`

- Default value: `null`
- Description: Settings for `postfix` service, this value cannot be set.

##### `cluster_vars.service.postfix.enabled`

- Default value: `true`, optional `false`
- Description: Setup mail server.

##### `cluster_vars.service.postfix.protocols`

- Default value: `ipv4`
- Description: Mail protocols.

##### `cluster_vars.service.postfix.relay`

- Default value: `null`
- Description: Mail relay, this value cannot be set.

###### `cluster_vars.service.postfix.relay.host`

- Default value: `smtp.mail.me.com`
- Description: Mail relay host.

###### `cluster_vars.service.postfix.relay.port`

- Default value: `587`
- Description: Mail relay port.

##### `cluster_vars.service.postfix.user`

- Default value: `null`
- Description: Mail user, this value cannot be set.

###### `cluster_vars.service.postfix.user.alias`

- Default value: `alias@icloud.com`
- Description: iCloud [user alias](https://support.apple.com/guide/icloud/add-and-manage-email-aliases-mm6b1a490a/icloud).

Mail sent by `root` user will use this email address. For privacy reasons, the actual user alias is encrypted in this public repository.

###### `cluster_vars.service.postfix.user.name`

- Default value: `username@icloud.com`
- Description: iCloud [user name](https://appleid.apple.com).

Used for login into iCloud servers. For privacy reasons, the actual user name is encrypted in this public repository.

###### `cluster_vars.service.postfix.user.password`

- Default value: `password`
- Description: iCloud [user password](https://support.apple.com/102654).

Used for login into iCloud servers. For privacy reasons, the actual user password is encrypted in this public repository.

Follow the Apple app-specific setup instructions to generate a password, then encrypt the iCloud user password:

```shell
ansible-vault encrypt_string '<yourpassword>' --name 'cluster_vars.service.postfix.user.password'
```

Make sure you respect the `ansible-vault` command output indentation, when you paste the encrypted string into setting.

#### `cluster_vars.service.snapd`

- Default value: `null`
- Description: Settings for `snapd` service, this value cannot be set.

##### `cluster_vars.service.snapd.enabled`

- Default value: `false`, optional `true`
- Description: Setup `snapd` service.

#### `cluster_vars.service.snapd`

- Default value: `null`
- Description: Settings for `snapd` service, this value cannot be set.

##### `cluster_vars.service.snapd.enabled`

- Default value: `false`, optional `true`
- Description: Setup `snapd` service.

#### `cluster_vars.service.unattended_upgrades`

- Default value: `null`
- Description: Settings for `unattended-upgrades` service, this value cannot be set.

##### `cluster_vars.service.unattended_upgrades.enabled`

- Default value: `true`, optional `false`
- Description: Setup `unattended-upgrades` service.

Enabling this feature might introduce **unexpected cluster failures**, in a production environment. Proceed with caution.

##### `cluster_vars.service.unattended_upgrades.reboot`

- Default value: `null`
- Description: Settings for `unattended-upgrades` service reboot, this value cannot be set.

###### `cluster_vars.service.unattended_upgrades.reboot.time`

- Default value: `02:00`
- Description: Time when the node will be rebooted, if required.

###### `cluster_vars.service.unattended_upgrades.reboot.timelapse`

- Default value: `10`
- Description: Timelapse in minutes, between each node reboot.

In order to avoid downtimes, each node is rebooted at different time intervals. For example, `apollo` is rebooted at 2:00am, `boreas` at 2:10am, `cerus` at 2:20am, and so on.

#### `cluster_vars.service.wifi`

- Default value: `null`
- Description: Settings for `wifi` service, this value cannot be set.

##### `cluster_vars.service.wifi.enabled`

- Default value: `false`, optional `true`
- Description: Setup `wifi` service.
