## Problem 1: 
Most of the passwords used on each system are the same.

## Solution 1: 
This is quite an easy fix as I could just change the passwords to be longer and unique from one another.


## Problem 2: 
The second issue is related to the first issue. The password that we use for all of the systems is in plain text in our keepalived.conf file.

## Solution 2: 
We cant change the auth type to be AH (Authentication Header) Which provides more security than the PASS authentication that we are currently using.


## Problem 3: 
The traffic that is going to the web servers isn't filtered at all. A malicious actor could exploit this by committing numerous denial of service attacks. One that I think would be very effective against my configurations would be a slow loris attack. This is when a malicious actor sends a SYN, but never responds to the SYN/ACK. This type of traffic will eventually knock away legitimate traffic.

## Solution 3: 
I think incorporating some sort of traffic filtering in the proxy servers would help mitigate most of these DOS attacks. We could also set up some sort of DNS sinkhole to dispose of unwanted elegantly. 