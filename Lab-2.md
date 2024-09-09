This lab is a continuation off [[Lab 1]] where I configure a DNS server on my LAN.
***
# Network 

Look for ad02

![image](https://github.com/user-attachments/assets/cf1a229b-087c-43cc-9e7f-b7990ee222b0)

Start with adjusting the network adapter, making sure its on the correct network(MAKE SURE TO SAVE(not automatic)). In this case it should be on your LAN network. (check the top of [[Lab 1]] to see how to get to the settings in Vcenter)

Then go to boot your system.

Upon boot you will be prompted to change the password. Set this to something secure and make sure you remember it as this will be the local admin password for the server.

Then configure your servers Ethernet-. If it doesn't pick up the connection immediately after configuration, restarting may help but looking at other problem spots like checking if you misinput some numbers in the adapter config or if you forgot to save when you changed the network adapter to communicate with your LAN network.

After connecting to the internet, change the system's name and restart. 

After the restart use `CMD` or `PowerShell` to check accounts and internet connectity with a quick `whoami` and `ping google.com`

# Active Directory Domain Services(ADDS)

Go to your server manager then do `Manage` > `Add role and Features`. Leave everything as default until you get to **Server Roles**. Once here find ADDS(2nd from the top). Make sure to include all the add-ons if you don't have them already. Continue leaving everything on default and install. This will take some time.

~~~
WIP
~~~

