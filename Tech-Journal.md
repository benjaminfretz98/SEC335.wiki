# Welcome to my SEC335 Tech Journal
---
`09/16/2020`
---
### **nmap & fping commands**
##### fping
`fping -g 192.168.7.0/24` Scans a network and determines if a host is alive or not.
##### Some useful nmap commands below:
`nmap -sO` Good scan
`nmap -sS` Simple Scan - This is the default scan for nmap, it only sends SYN packets so it is pretty quick and stealthy. \
`nmap -sT` TCP connect - This is similar to a default TCP SYN scan but rather than only sending a SYN flag to each port, it completes 3 way handshake. \
`nmap -sF` FIN scan    - This scan sends packets to each port using only the FIN flag, assuming if it gets a response then the port is closed. \
`nmap -iL` input file  - This allows you to input from a list of hosts/networks \
`nmap -sV` service v.x - This option will probe open ports to determine the service and its version \
`nmap -p` specify port - This allows you to specify ports/port ranges. \
`nmap -O` OS detection - This enables OS detection

---
`09/23/2020`
---
### **NSE (NMAP Scripting Engine)**
##### This is an NMAP tool which has a ton of different network/host scanning and vulnerability scripts. Documentation is linked below
##### [NSE Documentation](https://nmap.org/book/nse-usage.html)

##### The general syntax is as follows:
`nmap --script <specific-script-name/or/script-category> -<other-NMAP-options> <targetIP>`
##### Here are a few examples of what I've used so far:
`nmap --script auth -T5 192.168.222.129` This is a scan specifically looking for authentication vulnerabilities (credentials/encryption/etc.) \
`nmap --script vuln -T5 192.168.222.129` This is a scan specifically looking for known vulnerabilities in services \
`nmap --script -sC -T5 192.168.222.129` This is a general scan \
`nmap --script fuzzer -T5 192.168.222.129` This scan tries to confuse services by sending unusual responses and requests

### **Nessus Vulnerability Assessment Tool**
##### This tool is super neat and so far, seems quite intuitive. The searching and filtering is not difficult to figure out, and the UI makes it obvious where to go to check out more information on a vulnerability (click it).
##### The only slight issue I ran into which I will leave a note about is - when creating a scan and attaching my custom policy, the browser would not allow me to continue. I would have to go into the cache settings and clear it before refreshing the page to fix it.

---
`09/30/2020`
---
### **Metasploit**
##### Here is the documentation https://www.kali.org/docs/tools/starting-metasploit-framework-in-kali/
##### Here are the first few commands to start it on a Kali Box
`sudo service postgresql start` \
`ss -ant` *This verifies that it is listening on port 5432* \
`sudo msfdb init` *Initiates the creation of necessary directories/databases/configurations* \
`msfconsole` *Start Metasploit Console*
##### https://www.sans.org/security-resources/sec560/misc_tools_sheet_v1.pdf
##### Below are useful WORKSPACE commands 
`workspace -a <name>` *Create a workspace* \
`workspace <name>` *Switch to workspace* \
`workspace` *Shows current workspace* 
##### This is an db_nmap scan
`db_nmap <ip-address>`
##### This shows information which has been acquired within the workspace
`hosts` *shows the host scanned* \
`services` *shows all services discovered* \
`creds` *shows any credentials discovered*
### **Cewl**
##### Grabs all words and email addresses from the website
`cewl -e(if u want emails too) -v <url> -w <writeout-file>`
### **rsmangler**
##### Using a wordlist created already with cewl, mangle it using this general command
`rsmangler --file <list> --output <mangledlist> --min 9 --max 12` 
### **Hydra** 
##### General SSH brute force syntax
`hydra -l <username> -P <passwords.txt> <ipaddress> ssh`
### **Medusa**
##### General http webserver bruteforce
`medusa -h <ipaddress> -u <username> -P <passwords.txt> -M http` 
### **General Tips**
* locations
* animals







