# TheHarvester

![image](https://user-images.githubusercontent.com/54545478/93113107-c5a1fe80-f686-11ea-9d55-2e4e7c3a60fb.png)

    theHarvester -d [domain] -b [search engine]

- _-d_: domain to search  
- _-b_: source to search from (google, googleplus, yahoo, virustotal, etc.)

This will find emails, hosts, and possibly IPs

# DNSRecon

    dnsrecon -d [domain] -a

- _-d_: domain to search
- _-a_: standard AXFER

This will help with try to perform ZoneTransfers while still displaying mail servers

# NetCraft

![image](https://user-images.githubusercontent.com/54545478/93113768-a3f54700-f687-11ea-982d-27f4cbfba79a.png)

[NetCraft](www.netcraft.com) is a website that users can enter their domain and it outputs what the site uses through their "Site Report".

# Metagoofil

![image](https://user-images.githubusercontent.com/54545478/93114638-d2275680-f688-11ea-997d-f0921820fd93.png)

Metagoofil can be frustrating to use. It has reached its EOL, and the updated version of metagoofil no longer provides HTML files to display in a browser, but instead replaced the flag with outputting the HTML into a text file. 

    sudo metagoofil -d [domain] -t [file type] -l [#] -n [#] -e [#] -o [file path] -f
    sudo metagoofil -d [domain] -t [file type] -l [#] -n [#] -o [file path] -f [file name]

- _-d_: domain to search  
- _-t_: file type to search for and download
- _-l_: limit # of files to search
- _-n_: # of files to download
- _-e_: delay time in seconds
- _-o_: output directory
- _-f_: (**old**) output file (**current**) output source htmls from search in .txt

Also, the delay may need to increase since the IP can be blocked if pinging a website too many times at once. If that happens, just use a VPN. 