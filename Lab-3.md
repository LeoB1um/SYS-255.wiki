# Introduction  
This lab the setup of our Linux system that will eventually become our DHCP server in the future. In addition this lab goes over adding our linux machine to the local domain that we setup in [[Lab 2]] as well as a wide variety of basic Linux commands(and SSH).

# Commands

`SSH`

SSH or Secure Shell allows for remote connections to be made over unsecured networks. In this lab we used it to make a connection between our windows machine and our new Linux box.

`ifconfig`

This command is the Linux version of `ipconfig`. It shows all the networking data on your device. However, it can also be used to configure your network.

`nmtui`

`nmtui` is a command used to interface with your network settings over a gui. It stands for `Network Manager Text user interface`.


The network manager is crude but pretty simple to understand. Immediately after running `nmtui` you will be greeted with a GUI. The menu will have 3 options. The first will let you edit a network connection. selecting this menu will show all available connections. Select the one you want to change and edit that connection. This is where the most work will go, setting the systems IP address, DNS server, default gateway, and domain that the system is communicating with. (this isn't a domain join) Important to note that there is a required subnet mask for the IP and it is written in as a CIDR (or a /xx) at the end of the IP. For what we are doing we also need to make sure that we check of `auto connect` and `available to all users` if its not already.

The second tab is for toggling connections on and off. This can be used to reset your network connection if `sudo systemctl restart NetworkManager.service` doesn't work.

The third tab lets you set the systems name.

`systemctl`

This command allows you to manage your system. We used this to reset our network by adding the clause `restart network` with our systemctl command.

`exit`

this command lowers your access level by one every time it is used. (ex. root -> user -> login)

`useradd`

This command allows for the creation of a new user. (syntax: useradd <username>)

`passwd`

This command allows you to create/change a password for an account(given you have the correct permissions).

`usermod`

Allows the modification of a users permissions. If your on Rocky, you can make a user a root user by using the command **usermod -aG wheel <username>**.

`pwd`

Prints your current directory.

`cd`

Allows you to change your directory. By adding a tilde (`~`) to this command you will be immediately be sent to the root directory.

`ls`

Lists all the files in the directory your currently in. Adding `-l` will give a much more detailed view of all current files in your directory. Using `-la` will list hidden files.

`man hier`

This command opens a manual which has information regarding what all the different file paths do.

`mkdir`

allows for the creation of a new directory 

`sudo` 

Allows user root privilege for one command if they are an administrator account. If you add `su` to this command you will be given permanant privilege in your current directory. If you add `-i` it will do the same thing except drop you down to the **/root** directory.

`yum`

yum is a command in red hat enterprise 5 and up that allows for getting, installing, deleting, querying, and managing official and 3rd party software packages.

`groups`

This command shows you what groups your account has been assigned too.

`whoami`

Displays current user.

`history`

Allows for the management of previously used commands.

`cat`

This command displays the contents of the specified file.

### some cool commands

`top` 

this command allows you to see all the process threads running on your machine live. This will help you figure out what program is hogging all your processing power if your OS is lagging.

`nmap`

nmap allows you to see all the devices on your network. It will also show open ports and other network vulnerabilities. This is a great way to figure out where you may need to harden your network at a base level.

`grep`

This allows you to search a specified directory for a specific string of text and will then print any entries it finds as an output. You can dump the output into a .txt file if you need it for something later, like the analysis of a hardware dump.

# Things to remember when configuring(troubleshooting)
- during the set up of your network, make sure to set a subnet mask. In my version of Linux, I had to do it through CIDR notation rather than a subnet mask. 
- Make sure your network is actually enabled since even if every thing is correct, you will not have an IP address.
- Remeber to put the box on the correct ethernet connection as we are configuring it for a specific network. If it's not on the correct network, nothing will function.