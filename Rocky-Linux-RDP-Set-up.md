
### 1\. Add Epel Repository on Rocky Linux

The packages to install XRDP on Rocky Linux are not available via the default App stream repository of the operating system. Hence, first, we have to enable the EPEL- Extra Packages for Enterprise Linux repository using the below-given command:

```
dnf install epel-release
```


### 2\. Run system update

Issue the update command once, to refresh the system cache and update already installed Linux packages to their latest versions.

```
dnf update
```


### 3\. Install XRDP on Rocky Linux or AlmaLinux 8

As at the beginning of the article, we already have discusses that XRDP is the open-source implementation of the Microsoft RDP, it uses port number **3389** to establish a connection. And of course, it is not available out of the box like Windows on Linux system, therefore, we manually need to set it up.  Use the below-given command:

```
dnf install xrdp
```


### 4\. Start and Enable XRDP service

To make sure the Xrdp service will start automatically whenever the system boots, we have to enable the same. Therefore, first, start and then enable the service using the given command:

```
systemctl start xrdp
systemctl enable xrdp


```


To check the service is running fine without any errors, use this one:

```
systemctl status xrdp
```


![XRDP installed on Rocky Linux 8](https://www.how2shout.com/linux/wp-content/uploads/2021/10/XRDP-installed-on-Rocky-Linux-8.png "XRDP installed on Rocky Linux 8")

### 5\. Allow port 3389 in the firewall

If you have an activated firewall on your Rocky or other RHEL based Linux you are using then to connect it over Remote desktop protocol, allow port 3389 through the firewall.

```
#Add Firewall 

firewall-cmd --permanent --add-port=3389/tcp

#Reload Firewall service

firewall-cmd --reload
```


### 6\. Log out Linux session

Now, log out your current Rocky Linux session, so that we can access it on Windows using its Remote desktop application.

![Log out Rocky Linux](https://www.how2shout.com/linux/wp-content/uploads/2021/10/Log-out-Rocky-Linux.png "Log out Rocky Linux")

### 7\. Login Rocky Linux Remote Desktop

Once the connection is established you will have the Xvnc window to enter the username and password of the remote Linux operating system. **Enter** that and hit the **OK** button.

![Login remote Linux desktop XRDP](https://www.how2shout.com/linux/wp-content/uploads/2021/10/Login-remote-Linux-desktop-XRDP.png "Login remote Linux desktop XRDP")

Finally, you can use your remote Linux graphical user interface on Windows using the Remote desktop protocol.

![Rocky Linux remote desktop](https://www.how2shout.com/linux/wp-content/uploads/2021/10/Rocky-Linux-remote-desktop.png "Rocky Linux remote desktop")