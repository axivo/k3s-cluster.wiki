This wiki page will detail the hardware requirements for your K3S cluster.

## Design

The following hardware was used for K3S cluster:

- 8 x Raspberry Pi 4B with 8GB RAM
- 8 x Samsung PM883 240GB SSD, connected to same USB port
- 8 x SLK Tech [SATA to USB cable](https://www.amazon.com/gp/product/B07S9CKV7X/)
- UniFi [UDM-SE](https://store.ui.com/us/en/collections/unifi-dream-machine/products/udm-se) cloud gateway, for dedicated network management
- UniFi [USW-Pro-24-POE](https://store.ui.com/us/en/collections/unifi-switching-pro-power-over-ethernet/products/usw-pro-24-poe) switch, powering the Raspberry Pi's

Is important to understand that with every automated bare-metal infrastructure deployment, same hardware components must be present into each node. For example, you should select the same SSD size and model, same number of CPU's and memory size, etc.

The [provisioning playbook](Cluster%3A-Provisioning) features a SSD model validation, looking for an identical SSD ID present in all nodes, connected to same USB port ID. This validation is required to enable the SSD disk trimming, disabled by default in Ubuntu. Also, having a number of CPU's and memory size disparity between nodes can create performance issues.

The [cluster configuration](Cluster%3A-Configuration) allows you to modify your desired cluster capacity and other deployment related settings.
