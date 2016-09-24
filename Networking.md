> IMPORTANT: This section provides networking tips for configuring the cluster's two Pi 3s - it does not apply to the configuration for the third Pi 3 which is acting as a controller for the four Pi Zeros using a ClusterHat. That configuration follows.

Use standard Debian networking. This will provide static IP addresses for each cluster node.

```shell
$ cd /etc/network
$ sudo vi interfaces
```

```
auto eth0
iface eth0 inet static
  address 192.168.0.101
  netmask 255.255.255.0
  gateway 192.168.0.1
```

> The 192.168.0.101 address above should be different for each Pi.

Next disable DHCPCD and switch to Debian networking:

```shell
$ sudo systemctl disable dhcpcd
$ sudo systemctl enable networking
```

## Ad hoc networking via a Mac

You can connect (ssh) to each Pi in the cluster by using ad hoc networking on your computer.

![](./images/adhoc-networking-01.png)

Then you can `ssh` into each Pi:

```shell
$ ssh pi@192.168.0.101
```

## Computers

| Node | Use | IP
| --- | --- | --- |
| 00 | Redis | 192.168.0.100 |
| 01 | Monitor | 192.168.0.101 |
| 02 | CluterHat | 192.168.0.102 |
| 03 | Nano 1 | 192.168.0.103 |
| 04 | Nano 2 | 192.168.0.104 |
| 05 | Nano 3 | 192.168.0.105 |
| 06 | Nano 4 | 192.168.0.106 |

## ClusterHat Setup

The [ClusterHat](http://clusterhat.com) is a controller which allows the hosting of four Raspberry Pi Zeros. To do this it allows the Zeros to be networked over onboard USB connections using a bridged network.

> For more about bridged networks see [BridgeNetworkConnections](https://wiki.debian.org/BridgeNetworkConnections)

Configuring the controller for use requires modifying the networking configuration on the host Raspberry Pi (controller) and each of the connected Pi Zeros.

Firstly, setup the ClusterHat using the instructions found [here](http://clusterhat.com/setup-software)

Then perform the following post configurations.

### Controller Setup

While working with the ClusterHat I found it useful to be able to switch from DHCP and Static networking.  To facilitate this I created two files to backup the configuration for each mode.

```shell
$ cd /etc/network
$ sudo cp interfaces interfaces.dhcp
$ sudo cp interfaces interfaces.static
```

Then I edited the `interfaces.static` by simply replacing the `iface br0 inet` entry with:

```
iface br0 inet static
  bridge_ports eth0
  bridge_stp off
  bridge_waitport 0
  bridge_fd 0
  address 192.168.0.102
  broadcast 192.168.0.255
  netmask 255.255.255.0
  gateway 192.168.0.1
```

To switch between DHCP and Static I just do:

```shell
$ sudo cp interfaces.static interfaces
```

or

```shell
$ sudo cp interfaces.dhcp interfaces
```

### Pi Zeros Setup

Each Pi Zero need to be updated to create a secondary network interface to provide a static IP. A hat tip to Ken Darker for his [excellent post](https://www.kendarker.com/2016/06/29/cluster-hat-goodness).

```shell
$ cd /etc/network
$ sudo vi interfaces
```

Append:

```
auto usb0:0
allow-hotplug usb0:0
iface usb0:0 inet static
  address 192.168.0.103
  netmask 255.255.255.0
  network 192.168.0.0
  broadcast 192.168.0.255
```

> Increment above address for each new node.

This allows each Pi Zero to work in the mode (dhcp / static) specified by the host Pi.
