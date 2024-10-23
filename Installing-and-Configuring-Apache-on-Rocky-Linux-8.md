# The Howto
WIP
# Troubleshooting
I had a bit of an issue when opening ports on the system. I was able to open them just fine, however I accidentally added an extra parameter that made it open in a specific group in Apache that would be used if my system was acting as a firewall, which its not. After realizing this I just removed the clause and got the port to open in the correct location.