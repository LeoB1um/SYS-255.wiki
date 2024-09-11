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

After the restart use `CMD` or `PowerShell` to check accounts and internet connectivity with a quick `whoami` and `ping google.com`

# Active Directory Domain Services(ADDS)

Go to your server manager then do `Manage` > `Add role and Features`. Leave everything as default until you get to **Server Roles**. Once here find ADDS(2nd from the top). Make sure to include all the add-ons if you don't have them already. Continue leaving everything on default and install. This will take some time.

Next you want to create a forest. Start this process by finding the flag in your server manager and find the task about deployment configuration. Here you will see the option to create a forest. Once there you want to create a Root Domain name (`<name>.local`) and a DSRM password. That password is your safety blanket in case everything goes up in virtual fire, so don't loose it. 

While going through the process you may encounter a warning complaining that the system cannot find a DNS server. This is because when naming your root directory you have probably used .local as your Top Level Domain instead of something public like .com or .net. In this case it is fine since everything this lab talks about is an internal domain.

After rebooting you will notice that your DNS server is now your loopback IP instead of the previously configured DNS server. At this point you should not be able to access your Firewall, so lets fix that. Since this is going to be our new DNS server, rather than just changing the preferred DNS server IP, lets make a rule that any inbound DNS requests coming into the server can be sent to the firewall to be resolved. 

# Configuring DNS
To start this process we need to create a DNS record that resolves fw01-`<yourname>`.local (in my case fw01.leo.local) to our previous preferred DNS server. Start by finding the DNS tab in `Server manager`. Once there right click on the server you are trying to configure then find the DNS manager.
![image](https://github.com/user-attachments/assets/e89b274d-3a1a-4c42-b62a-c49d12949a36)


Now that we're in the DNS manager we want to expand the forward lookup zone. In this folder find the `<name>`.local folder and right click on it. This will then expose the option `new host (A or AAAA)`. Once here fill out the empty boxes with the information it is requesting.Leave everything as default until you need to identify a network ID. Input the first three octets into the Network ID box and continue leaving everything as default. Finally go back to the fw01-`<name>` record and update its PTR record(just open the menu and close it with the `OK` button). This is what will let us resolve the IP address 10.0.5.2 (or whatever you set to be the LAN facing adapter to be) to fw01-`<name>.<name>`.local.(in my case its fw01-leo.leo.local.). Also check off `Create associated pointer(PTR) record` and then press Add host. After adding your host you will get an error. This is because we haven't made a Reverse Lookup Zone yet, so lets do that. 

To create A Reverse Lookup Zone, start by finding the aptly named `Reverse Lookup Zones` folder in your DNS Manager. Then Right Click and find `New Zone`
![image](https://github.com/user-attachments/assets/7a61354e-f057-4b40-9b89-8e4653c68df9)

Now if your PTRs do not automatically show up, you can manually put them in by right clicking and finding `New Pointer (PTR)`.

### Creating Named Domain Users
With your pointers set up we can now make users to use the connections. To start, find the `AD DS` tab in your server manager. You should see something similar to the DNS tab. Right click and find `Active Directory Users and Computers`.
![image](https://github.com/user-attachments/assets/89682a38-bfae-48cc-b45b-063097e1839b)

When in the AD Users and Computers window, add a new user by going into the drop down menu under `<yourname>`.local and right click on Users folder. Then find `New > User`.
![image](https://github.com/user-attachments/assets/08e97465-531f-42e8-93f4-e38da1bd05e7)

Create a new user and fill in the prompted boxes as needed. Then click next and uncheck `User must change password at next logon` and set a password for this account. With your new User created we want to immediately add them to the Domain Admin group as they will be our new Domain Admin. Do this by right clicking on the user and finding `Add to a group`. Then in the text box below type **Domain Admins** and press `OK`. Finally repeat these steps except don't add this one to the Domain Admin Group. Just leave it as a regular user.

### Connecting our network together
If everything has gone correctly we are now prepared to use our Windows Server as a DNS. So we should be able to set the Windows machine that we set up in [[Lab 1]] to have a Preferred DNS as the IP of our Windows Server. So instead of routing directly to our FW it will now have DNS requests go through our new DNS server, reducing the amount of traffic the FW has to deal with. 

To start joining our user system to our domain firstly we want to make sure it is named appropreately. Windows systems come with a random name. Make sure it is changed to wks01-`<yourname>`. To do this go control panel and then `Control Panel\Systems and Security\Systems`. In this then find 
![image](https://github.com/user-attachments/assets/21091f9d-5abf-4d5b-a1e7-5a1a7113785d).

Click on that and find the Change button near the bottom of the menu. 

![image](https://github.com/user-attachments/assets/8ce79bc3-630a-47bf-82bd-71e55cf0d84b)

Finally change the bottom menu to be from `Workgroup` to `Domain`. If you recall this should be the first part of your Root Domain Name (`<yourname>.local`, use the `<yourname>` part). If everything is correct you will be prompted with a windows security prompt asking for a username and password. This will be the credentials of the domain admin. When it works you should be prompted with a message that looks like this.
![image](https://github.com/user-attachments/assets/63007d5f-0c84-4701-b001-2b6d4c492627)



### Troubleshooting
The first thing I had an issue with was my internet connection. I could not for the life of me figure out why it wasn't connecting, even though I had done all the configuration correctly. It took a minute but eventually I found that when I had forgotten to change the network adapter to be communicating with the WAN to communicating to my LAN. This was a good reminder that you always have to make sure your work is saved.

The second issue I encountered was my PTRs not showing up in my reverse Lookup Zones. To remedy this I started by manually inputting the values into the Zone. This worked. I'm not sure if it was supposed to be auto detected but that's not the most important thing to think about right now.

