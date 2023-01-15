## Alpine Linux Installation
Login pwd - root
```
setup-alpine
```

Remote repositories change as packages are added and upgraded. To get the latest list of available packages, use the update command. The command downloads the APKINDEX.tar.gz from each repository and stores it in the local cache, typically /var/cache/apk/, /var/lib/apk/ or /etc/apk/cache/.

```
apk update
```

enable community repository

```
vi /etc/apk/repositories
```
Uncomment community repository


## Docker Installation

The Docker package is in the 'Community' repository. See [Repositories](https://wiki.alpinelinux.org/wiki/Repositories "Repositories") how to add a repository.

```
apk add --update docker docker-compose
```


Connecting to the Docker daemon through its socket requires you to add yourself to the \`docker\` group.

```
addgroup username docker
```

To start the Docker daemon at boot, see [Alpine\_Linux\_Init\_System](https://wiki.alpinelinux.org/wiki/Alpine_Linux_Init_System "Alpine Linux Init System").

```
rc-update add docker boot
service docker start
```

Isolate containers with a user namespace
----------------------------------------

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