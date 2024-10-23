# The Howto
WIP
# Troubleshooting 
When running my realm join command I had a Kerberos authentication issue that I could not figure out. 

I first checked my date and time settings to see if my Linux system and my Active Directory were in different timezone. I spent far too long because I saw that Linux was in UTC-4 and AD was in UTC-5. However this did end up being correct because Linux was reading in EDT while AD was reading in EST with an automatic adjustment for Daylight savings time.

The next thing I tried was to manually configure Kerberos on my Linux system in the `/etc/krb5.conf` file. This didn't resolve my issue either. I also installed some dependencies that Kerberos was missing on my system however I'm not sure how necessary they were and if they contributed to solving my issue.

Going back to looking at the logs I was able to identify there was a "client gone away" error. I also saw that my domain was located in the linux logs. This means that somewhere after finding the domain, something had not been authenticated correctly. I also remembered at this point that domains in the Kerberos config were all capital letters so I decided to just try rewriting the command such that the account lookup in the domain was capital and actual domain was still lowercase. like so:

![image](https://github.com/user-attachments/assets/01dae35d-b4c4-42d0-b811-b47323f97a30)

This worked. I don't know why am going to do some research into it, Updating this section when I find out why.

