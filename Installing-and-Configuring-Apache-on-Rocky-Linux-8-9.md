# introduction 

This Wiki entry is a guide on Installing and Configuring Apache on Rocky Linux 8. 

Starting off simple we are just going to do a quick config of our new Linux system. The commands to do this can be found in [[Lab 3]]. 


We are setting this systems ip to `10.0.5.10` for this project. 
___

Lastly lets secure ssh by disabling access to someone logging on to our system as the root user. 
To do this run:

`sudo su` or `sudo -i`

then

`vi /etc/ssh/sshd_config`

to open config and find the line that says `PermitRootLogin`

change the `yes` to `no` and save with `:wq`

# The Howto
Once your Rocky system is finished with its initial config (adding users, giving root access when appropriate, and network configuration) we can start configuring Apache.

>[!NOTE]
>This lab assumes you are in the root shell or are using `sudo` before most commands.

start by installing Apache with 

`dnf install httpd`

Once its done installing, start the program with:

- `systemctl start httpd` and/or
- `systemctl enable httpd` 

you can check the status of the Daemon by running 

`systemctl status httpd`

Once we have confirmed that the Daemon is running we can add it to our firewall with 

`firewall-cmd --add-service http --permanent`

(check [Lab 4](https://github.com/LeoB1um/SYS-255/wiki/Lab-4#commands) for a bit more information on `firewall-cmd`)

You can use `firewall-cmd --list-all` to check that you added httpd to your firewall. 

You may have to restart the firewall: `systemctl restart firewall-cmd` or `firewall-cmd --reload`. 

Finally to get Apache to reach the rest of your network, we need to add the ports it is going to use to communicate information. 

Since we are using http as our protocol we need to unblock port 80 and 443 on TCP. You can also add UDP, but we don't need it for this basic configuration. 

To do this run the command:

- `firewall-cmd --add-port=80/tcp --permanent` 

and 

- `firewall-cmd --add-port=443/tcp --permanent` 




# Troubleshooting
I had a bit of an issue when opening ports on the system. I was able to open them just fine, however I accidentally added an extra parameter that made it open in a specific group in Apache that would be used if my system was acting as a firewall, which its not. After realizing this I just removed the clause and got the port to open in the correct location.