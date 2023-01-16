## Installation
### Useful Links

[Download](https://alpinelinux.org/downloads/)

[Installation](https://wiki.alpinelinux.org/wiki/Installation)

[Alpine Package Keeper](https://wiki.alpinelinux.org/wiki/Alpine_Package_Keeper#Upgrade_a_Running_System)


Login pwd - root
```
setup-alpine
```
The [setup-alpine](https://wiki.alpinelinux.org/wiki/Alpine_setup_scripts#setup-alpine) script offers the following configuration options:

> * Keyboard Layout (Local keyboard language and usage mode, e.g. us and variant of us-nodeadkeys.)
> * Hostname (The name for the computer.)
> * Network (For example, automatic IP address discovery with the "DHCP" protocol.)
> * DNS Servers (Domain Name Servers to query. For privacy reasons it is NOT recommended to route every local request to servers like google's   8.8.8.8 .)
> * Setup root password
> * Timezone
> * Proxy (Proxy server to use for accessing the web. Use "none" for direct connections to the internet.)
> * Mirror (From where to download packages. Choose the organization you trust giving your usage patterns to.)
> * SSH (Secure SHell remote access server. "Openssh" is part of the default install image. Use "none" to disable remote login, e.g. on laptops.)
> * NTP (Network Time Protocol client used for keeping the system clock in sync with a time server. Package "chrony" is part of the default install image.)
> * Disk Mode (Select between diskless (disk="none"), "data" or "sys", as described above.)

### Rebooting and testing the new system
The relevant commands for this are `poweroff` or `reboot`. 

### Enable community repository

```
## uncomment community repository
vi /etc/apk/repositories
```

Remote repositories change as packages are added and upgraded. To get the latest list of available packages, use the update command. The command downloads the APKINDEX.tar.gz from each repository and stores it in the local cache, typically /var/cache/apk/, /var/lib/apk/ or /etc/apk/cache/.

```
apk update
```

### Enable QEMU Guest Agent on VM
[Reference](https://www.ssh.nu/post/proxmox-alpine/)
#### 1. Check if QEMU guest agent is enabled in the VM options.
#### 2. Verify QEMU config in VM
In the VM check `cat /etc/conf.d/qemu-guest-agent` if the output looks like below QEMU is not configured correctly

```
# Specifies the transport method used to communicate to QEMU on the host side
# Default: virtio-serial
#GA_METHOD="virtio-serial"

# Specifies the device path for the communications back to QEMU on the host
# Default: /dev/virtio-ports/org.qemu.guest_agent.0
#GA_PATH="/dev/virtio-ports/org.qemu.guest_agent.0"
```
To address the issue reconfiguration is required, check the device to add with the below command ;
``` 
To check the device ls /dev/vport*
```
add the device to config file
```
echo 'GA_PATH="/dev/vport{*}p1"' >> /etc/conf.d/qemu-guest-agent
```
#### 3. Finally enable QEMU agent to start at boot
```
rc-update add qemu-guest-agent
```

## Docker Installation

The Docker package is in the 'Community' repository. See [Repositories](https://wiki.alpinelinux.org/wiki/Repositories "Repositories") how to add a repository.

```
apk add --update docker docker-compose
```

Connecting to the Docker daemon through its socket requires you to add yourself to the `docker` group.

```
addgroup username docker
```

To start the Docker daemon at boot, see [Alpine\_Linux\_Init\_System](https://wiki.alpinelinux.org/wiki/Alpine_Linux_Init_System "Alpine Linux Init System").

```
rc-update add docker boot
service docker start
```

### Isolate containers with a user namespace

```
adduser -SDHs /sbin/nologin dockremap
addgroup -S dockremap
echo dockremap:$(cat /etc/passwd|grep dockremap|cut -d: -f3):65536 >> /etc/subuid
echo dockremap:$(cat /etc/passwd|grep dockremap|cut -d: -f4):65536 >> /etc/subgid
```


add to **/etc/docker/daemon.json**

```
{  
        "userns-remap": "dockremap"
}
```


_You may also consider these options : '_

```
       "experimental": false,
       "live-restore": true,
       "ipv6": false,
       "icc": false,
       "no-new-privileges": false
```


You'll find all possible configurations here[\[1\]](https://docs.docker.com/engine/reference/commandline/dockerd/#daemon-configuration-file).

Example: How to install docker from Arch
----------------------------------------

[https://wiki.archlinux.org/index.php/Docker](https://wiki.archlinux.org/index.php/Docker)

"WARNING: No {swap,memory} limit support"
-----------------------------------------

You might encounter this message when executing `docker info`. To correct this situation, we have to enable the `cgroup_enable=memory swapaccount=1`

#### Alpine 3.8

It may not have been the case before, but with Alpine 3.8, you must config cgroups properly

_**Warning**_: This seems _not_ to work with Alpine 3.9 and Docker 18.06. Follow the instructions for grub or extlinux below instead.

```
echo "cgroup /sys/fs/cgroup cgroup defaults 0 0" >> /etc/fstab
```


```
cat >> /etc/cgconfig.conf <<EOF
mount {
cpuacct = /cgroup/cpuacct;
memory = /cgroup/memory;
devices = /cgroup/devices;
freezer = /cgroup/freezer;
net_cls = /cgroup/net_cls;
blkio = /cgroup/blkio;
cpuset = /cgroup/cpuset;
cpu = /cgroup/cpu;
}
EOF
```


**How to use docker**
---------------------

The best documentation on using Docker and creating containers is at the main docker site. Adding anything to it here would be redundant.

**[http://docs.docker.com/](http://docs.docker.com/)**

If you create an account at docker.com, you can browse through user images and learn from the syntax in contributed dockerfiles.

Official Docker image files are denoted on the website by a blue ribbon.

See also
--------

*   [Creating and Hosting an Alpine Linux Package Repository for Docker Packages](https://www.erianna.com/creating-a-alpine-linux-repository/)
*   [Running Alpine in a Docker Container](https://wiki.alpinelinux.org/wiki/Running_Alpine_in_a_Docker_Container "Running Alpine in a Docker Container")
*   [Installing bash](https://www.cyberciti.biz/faq/alpine-linux-install-bash-using-apk-command/)
*   [Set default shell](https://wiki.alpinelinux.org/wiki/Change_default_shell)