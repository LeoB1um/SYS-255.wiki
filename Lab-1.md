This lab is my journal entry of what I did to set up the first VM on Vcenter, wks01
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

