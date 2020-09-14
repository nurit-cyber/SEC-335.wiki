# Live Hosts

    nmap [IP/CIDR] -T[0-5] -vv -Pn -sU  
    nmap [IP/CIDR] -T[0-5] -vv -Pn -sV

- _-T[0-5]_: speed of the scan as 0 as the slowest and 5 as the fastest
- _-v_: verbosity (_-vv_ is even more verbose than _-v_)
- _-Pn_: treats hosts as if they are all online, which may speed up the scan as it skips discovery
- _-sU_: UDP scan (I found this one to be the fastest and cleanest to read)
- _-sV_: probe ports to determine service
- _-sS_: TCP SYN (the output was not as clean as _-sU_, but it searches for TCP ports)

# -iL

![image](https://user-images.githubusercontent.com/54545478/93117056-38fa3f00-f68c-11ea-8ab4-59f956b36f59.png)

    nmap -iL [file name]
    nmap -iL [file name] -sS -v -p 80  

- _-iL_: input file of hosts to run the scan against  
- _-sS_: TCP SYN
- _-p_: port numbers to scan

# OS Detection

    sudo nmap [IP/CIDR] -T5 -v -sV -O

- _-O_: enables OS detection
- _-A_: enables OS detection, version detection, script scanning, and traceroute

# Port Scanning

    nmap [IP/CIDR] -T5 -v -sV -p [#/#-#]

- _-sV_ probe open ports to determine service/version information