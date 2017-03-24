1.Get an account on Namecheap using my .edu email. The .me domain name is free for students.
 
2. After creating the domain on Namecheap, go to your Github repo, create a new file and put the domain name in it (it should just be a single line like yourname.me). Save it as CNAME and commit it to your GitHub repo.
 
3. Go to the dashboard of Namecheap account, and go to advanced DNS setting.
 
4.Now edit the following records:
   a. Click the Add New Record button and then select A Record from the list. You’ll then want to enter @ for Host and 192.30.252.153 for IP Address. Leave the TTL as Automatic (use this setting for all three records).
   b. Add another new A Record with the same @ for the Host, but use 192.30.252.154 for the IP Address.
   c. Finally, add another new record, but select CNAME Record. For Host set www and for the IP Address use username.github.io. (with trailing period).
 