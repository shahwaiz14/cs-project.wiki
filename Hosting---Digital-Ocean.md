1. I first created my account on digitalocean.com
2. Then we used the IP address given to ssh into Digital Ocean.
3. We set up a virtual environment and installed the Web Server Gateway Interface.
4. We then downloaded flask, and created a python fill app.py which includes python functions for routing.
5. We then linked the namecheap account to the digital ocean by logging in to our account, clicking “Domain List”, and selecting “manage” for our domain in the list. We then scrolled down to the “Nameservers” section and selected “Custom DNS” in the drop-down menu, added the following three nameservers (one per line): ns1.digitalocean.com, ns2.digitalocean.com, ns3.digitalocean.com.
6.After saving those changes, we switched over to our Digital Ocean account and selected “Networking” from the menu bar at the top. We then entered our domain name into the box and clicked “Add domain”. 
7. Henceforth, we created a new record and changed the CNAME. We then added the DNS record; henceforth, the website can be accessed using our IP address, www.scoredeal.me, and scoredeal.me.

