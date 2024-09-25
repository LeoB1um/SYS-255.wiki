# Introduction
This Lab is about doing the basic setup for a DHCP server on our Linux machine. 

### what is DHCP?

DHCP or Dynamic Host Configuration Protocol is a way to lease out IP addresses to devices on your network, removing the requirement that you need to configure everything manually. This is extremely useful especially as your network gets exponentially larger. If everything was done with static IPs there is a higher likelihood of human error and is extremely time consuming. The way DHCP works is similar to the three way handshake TCP does. First a system must discover a DHCP server with a broadcast. Then the DHCP server will give out an offer for an IP address. The system will then send out another broadcast accepting this offer with the DHCP server finally sending over the leased IP. This process can be remembered easily with the acronym DORA.

### Basic procedures 
This lab assumes that you have a fully setup Rocky Linux 8 system which should have been configured in [[Lab 3]]. To start install the DHCP-server package on your system. Then find the configuration file that has been added to your system(further detail in the commands section). Configure your DHCP system. If it is confusing there is a very helpful configuration help file that has a bunch of examples of how things can be done. This can be found in the config file itself. Once configured, enable the DHCP Daemon and add DHCP to your firewall as a permanent service to make sure that DHCP will run on boot. Then, reload your firewall. Once this is done you can now move to the machines you want to be on DHCP and ensure that they are given an IP (I.E. if they were statically set, you can change them to a dynamic IP).

### Things related to DHCP

`DHCP relay`

A DHCP relay is a device that extends the reach of a DHCP server. It does this by forwarding any DHCP packets that it receives on its subnet to the DHCP server on the network. This removes the need to have the DHCP server directly connected at layer 2 to every subnet on your network. This works because a Router can act as a DHCP relay.

`dynamic DNS`

Dynamic DNS is a system that automatically updates IP addresses associated with domain names in real time. This is great in tandem with DHCP because it means that anything on your network can have a DHCP IP since the back-end will always ensure that if someone enters a domain that it will resolve to the correct address.

`bootp`

Bootp or Bootstrap Protocol is the predecessor to DHCP. It was the original method of assigning IP address over a network connection. However it can only assign Static IPv4 address. DHCP improves on this by using Lease times to determine if an IP can be reassigned and it can do IPv6 which will hopefully be adopted sometime in the future.

# Commands 
All of the commands here **REQUIRE** root access. Some of the commands may be structured differently for different Linux Distros. This server was setup on Rocky Linux 8. 

`sudo dnf -y install dhcp-server`
- `sudo` or `superuser do` is your one way trip to running root level commands. You can technically avoid having to run sudo before every command by doing the command `sudo su` or `sudo -i` beforehand. Check [[Lab 3]] for more information.
- `dnf` is your package manager. Its job is to handle installations. It is also the next generation of `yum`.
- the `-y` in this command will automatically say yes to any yes/no questions that may appear during the installation.
- `install` is the task you want `dnf` to perform.
- `dhcp-server` is the package you are installing.

`vi /etc/dhcp/dhcpd.conf`
- `vi` is the prefix used to open the **vim** file editor in Rocky Linux 8. You can also use `nano`, another text editor, but I experienced some visual bugs with it.
- `/etc/...` is the file-path used to open your DHCP config file. In this you will be able to add the basic code that tells your DHCP server how to function. This can include information about domains, domain name servers, the IP range you will be using, and default and max lease times. There is a lot more that you can include, I personally am not that knowledgeable about it yet, but I would also be stuck writing a list many pages long. This file also contains the file-path for the example file.

`sudo systemctl ...`
 - `systemctl` is the command used to manage and moniter system services.
 - By adding `start dhcpd` to the end of this command you can start the DHCP Daemon. A Daemon is a background process that doesn't interact with the user.
-  By adding `status dhcpd` you can see the current operational status of your DHCP Daemon.
- By adding `enable dhcpd` allows you to actually use the process to do things, in this case, manage DHCP on our LAN.
- These commands are not exclusive to `dhcpd`. This is simply one Daemon. These commands will do the same thing with any other Daemon you may have installed on your system.

`sudo firewall-cmd ..`
- `firewall-cmd` is a command that allows you to manage the Firewall Daemon directly. This Daemon is what allows processes to communicate on your network or will block things from speaking with your Linux system. 
- By adding `--list-all` you will be able to see all the different services that are currently on your Firewall. It is helpful when making sure that you have correctly added a service to your firewall.
- By adding `--add-service=<service>` you can add any service to your firewall, like DHCP. You can also add `--permanent` to ensure that the service you added persists through restarts of your system.
- By adding `--reload` you allow any previously added services to be registered by the firewall.

`cat /var/lib/dhcpd/dhcpd.leases`
- `cat` just prints text from files directly to your command line. 
- `/var/lib/dhcpd/dhcpd.leases` is the file-path for your dhcp lease logs.

# Troubleshooting 
My first issue was human error. I was under the assumption that I was on CentOS 7, which predecessor to Rocky Linux. This lab was originally done on CentOS and was what I remembered from the breakdown of the lab. I also managed to forget to read the first explanation which told me that I was running Rocky Linux 8.6. The reason why this is important is because some of the command syntax is different in Rocky. The first being the installation for the DHCP package. In CentOS it slightly more straight forward with the whole command being `sudo yum install dhcp`. I did manage to somehow accidentally install the correct DHCP package before realizing I was on Rocky. Point being, always closely read your instructions.

The second thing I struggled with was attempting to add custom DHCP lease times. Adding them to your config code is really simple, you just add two lines, one being `default-lease-time` and the other being `max-lease-time`. The first thing I struggled with was figuring out what unit of time the lease time ran on. There wasn't much information on this at all, but through trial and error I found that it runs on seconds. The second thing involved me not closely reading instructions. I could not figure out how to get my custom lease times to work. After asking someone I decided to try just reloading the file, which worked. Then as I was writing this I found that there was a box that illustrated this very issue. Thanks a lot me.




