This is my journal entry of what I did to set up the first VM on Vcenter(for our first lab this semester)
***
Starting off we need to go to our firewall and do some initial config so we can connect all our VMs to the internet.

Starting off you want to **right click** on the FW01 VM and navigate to **Edit Settings**
![image](https://github.com/user-attachments/assets/69b7caf0-89f3-49a6-b322-21b1a269d84b)

This Lets us create a 2nd Network adapter which we need so packets can pass thru the firewall and get to our VMs.

To make a new network device go thru this tree **ADD NEW DEVICE -> NETWORK ADAPTER**
Then configure the new Network to be on a LAN network and not a WAN network like the first adapter.
(do this by clicking the dropdown menu on the bar)
![image](https://github.com/user-attachments/assets/3079f281-b25b-46ea-a8b8-73f152705008)

## you can now power on FW01

to start setting up your FW, enter 1 into console to get to the `assign interfaces` setting
![image](https://github.com/user-attachments/assets/3e7e6e0e-7142-4f43-9d65-edd3ca38dd1f)

You will be prompted by a bunch of settings. The first setting is asking to pre-config VLANS. We are not doing that right now so select `**NO**`

The next setting is about assigning your `WAN`. Set this to `em0`

The next setting is about assigning your `LAN`. Set this to `em1` then select `y` to **continue**.

If prompted with an additional interface just press enter/return to continue, ignoring it.

This is what you should see when you are finished with all the steps above
![image](https://github.com/user-attachments/assets/e8acc233-192f-4ecf-9b43-f83d2313aad3)

### basic trouble shooting for FW

If in the case that you are unsure if you have a connection you can match the mac addresses set for em0 and em1 in PFviewer after pressing one (looks like this)
![image](https://github.com/user-attachments/assets/99f93de0-6c19-4a6a-9355-513c142f8ed0)

and then go to Vcenter and match them to the network adaptors in question
![image](https://github.com/user-attachments/assets/7a15f1c7-9020-4a39-8313-60289c660384)

Make sure the MACs match otherwise your Internet will not work 👍 

you can also now visit the FW settings in a browser by accessing `https://10.0.5.2/`

## Setting IPs 

If you had no problems in the last step your ready to assign IPs to your WAN and LAN connectors.

- To start select option 2 in the control menu.
  - Select 1 again to pick the WAN interface
  - Do not use DHCP for the WAN IPv4 address
  - You are using a 24 bit subnet mask
  - For the WAN, your upstream gateway is 10.0.17.2
 - Also for the WAN, your REGULAR gateway is 10.0.17.100 (important distinction)
  - Use the gateway as your IPv4 name server as well
  - We will not be using IPv6, respond no when asked about DHCP.
  - Press <ENTER> to bypass IPv6 configuration
  - When asked about HTTP for the GUI, respond no (we want to use secure https)
- Select 2 again to configure the other Interface's IP Address
  - Select 2 to pick the LAN interface
  - We are not using DHCP  
  - My LAN IP Address is 10.0.5.2. 
  - You are using a 24 bit subnet mask
  - You do not have an upstream LAN gateway (you are the gateway for the LAN).  Press <ENTER>
No DHCP
  - Press <ENTER> to bypass IPv6 configuration
  - Do not enable a LAN DHCP Server
  - Do not revert to HTTP
> (thank you Joe Eastman for the extremly well made bullet point list)

> it needs to be .5.2 not your LAN IP

Once finished your config panel it should look like this
![image](https://github.com/user-attachments/assets/982b46d1-749d-46cc-890f-9f12b4ee416b)

you can also now open the configs in a new VM (when its set up)

# Starting the first VM (wks01)

To start, make sure that it is connected to your LAN network. (should be on WAN by default)

Then boot the VM

Then do the following steps
- Open File Explorer
- Right-click on “This PC”
- Click “Properties”
- Click on “Change Settings”
- Click “Change” next to “To rename this computer…”
- Then type: wks01-yourfirstname
- Check “firstname” to your real first name.

The next step is to make a new admin account

start by typing in the start menu, `lusrmgr.msc`
![image](https://github.com/user-attachments/assets/ce1a0e4f-4ebc-4dea-ba7f-f2ef46b1b776)

- go to users
- right click 
- click `new user`
- fill in the respective fields and click `password never expires`
- click ok

Then
- right click the new account
- click propertys
- navigate to the `Member Of` tab
- add to the local admin group
 - do this by typing in the text field, `<pc name>\Administrators` 
- press ok
- press ok

then login to your new account

you can also set a password hint by going thru the settings app

now your cmd should look a bit like this
![image](https://github.com/user-attachments/assets/f022579d-d24e-4402-915b-0ed2ccb0c1f8)

if it doesn't, look back and try to see where you went wrong.

# connecting to the internet

to start get to the network and internet settings on your system and find the `change network adapter` link

once there go to your adapter
- right click and go to properties
- double click on IPv4 
- set a static IP address for it (looks like this
![image](https://github.com/user-attachments/assets/7c21a22f-75f5-48fb-8803-ff1836fc261d)
- then press OK until you get back to control panel

At this point you should still not have wifi, which is OK. The next step is to allow access thru the firewall to your IP. Start this by visiting the firewall in a browser

The firewall has a default password which you can find on the [[Home]] page

once you get into the firewall you will be bombarded by a bunch of screens but be on the lookout for the following information boxes. When you see them, fill them in accordingly.

-System Wizard: General Information
 -Hostname: fw1-yourfirstname
 -Domain: yourfirstname.local
 -Primary DNS: 8.8.8.8
 -Secondary DNS: 1.1.1.1
-System Wizard:  Configure WAN Interface
 -RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"
 -System / User Manager:  Set Root Password
 -Up to you. If you set it, then you need to remember it!

It takes a minute to finish up everything so don't be worried if the last step takes a while

# Troubleshooting

I had a serious problem when setting up the firewall. In the assignment you are supposed to use three different IP addresses when setting up the firewall. I had some serious confusion (at least a half hour of head scratching) since I wasn't sure where to put all the different IPs (10.0.5.2, .17.2, and .17.1xx). I eventually found that I was supposed to use both of the .17 addresses in the configuration for the WAN network and the .5.2 for the LAN network. I got confused because it was stated that I interpreted the instructions as that I needed to use the .17.2 address for both WAN IP sections in the setup for the FW, and the .17.100 for my LAN. However, this doesn't work since they are on the same subnet. This took me way too long to figure out. It also was somewhat confusing when I decided to swap in the .5.2 IP for the LAN and was able to configure the FW from a browser in the wks01 VM but had no internet connection. 

SO for future refrence, the first IP in the WAN config is the one given in the spreadsheet(.17.1xx), the second is the Upstream Gateway(.17.2), and the LAN ip is the .5.2.

happy configuring :D