# SEC-440-Project-4
## Setting up NAT for vyos1-nicholas.lueth:

## Reflection:
I spent a significant amount of time trying to figure out why my round robin wasn't working, and eventually through troubleshooting and identifying where the connection broke I found out that I forgot to change the translation address for one of my nat destination rules. After changing the address to the correct one, I was able to finish the lab. 