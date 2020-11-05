# Welcome to my SEC335 Tech Journal
---
### What is the definition of a Penetration Test?
##### `A Penetration Test can be defined as a legal and authorized attempt to locate and successfully exploit computer systems for the purpose of making those systems more secure`
##### `Phases: Recon -> Scanning -> Exploit -> Maintain Access/Make Report`
---
### Black-Box:
##### `Testers have no inside knowledge of the target system(s) - The goal is to simulate an external hacking or cyber warfare attack.`
##### `Simulates a realistic scenario but can take a lot of time / cost a lot of money. If budget is low, important things could be overlooked` 
### White-Box:
##### `Testers have inside knowledge of the target systems - Often work in conjunction with system admins to conduct tests.`
##### `This is more efficient as where to test is established between both parties beforehand, although it may not be a very realistic test scenario if the target knows ahead of time and has time to prepare`
---
### Vulnerability Assessment:
##### `This is the stage when potential vulnerabilities are identified and possibly fixed before anything is tested against it.`
### Penetration Test:
##### `This is the stage when potential vulnerabilities are exploited against to identify and fix proven vulnerabilities.`
---
### Rules of Engagement
##### `This would generally consist of an agreement between the tester(s) and those with permission to approve the test against a target`
---
### Cyber Attack Method
##### `Step 1: Reconnaissance - Find your target(s). Automated network scans(usually NMAP scans), hosts, services, etc. Website research/scraping for possible passwords/social engineering opportunities. ` 
`Goals of Recon: Network Info (IPs/IP Ranges/Domain), Systems (Hostnames/IPs), Applications (Services/Apps), Security Tools (Firewalls/Endpoint Protection/Intrusion Prevention Systems), People (Admins/Engineers/Devs/Others?), Partners (Vendors/Hosting Providers)`
##### `Step 2: Probe/Scan - find the vulnerabilit(y/ies)` Try to find improper settings, missing patches, easily crack-able / reused credentials. **Nessus**'
##### `Step 3: Exploit - Take advantage of vulnerability to complete an attack` 
---
### Active VS Passive Recon
##### Active Recon is when one directly interacts with / makes a connection to the target while Passive Recon is when one uses the internet to research the available information about the target. Examples of passive recon would be looking up Name with the Internet Corp of Assigned Names and Numbers (ICANN) revealing contact names, addresses, nameservers, etc, Cross referencing IP address with the Internet Assigned Numbers Authority who is globally responsible for the coordination of IP addresses. AfriNIC(Africa), APNIC(Asia/Pacific), ARIN(North America), LACNIC(Latin America/Caribbean), RIPE(Europe/Middle East/Central Asia. 
##### This could also include "Google Hacking (WHEN YOU DONT CLICK THE URL)" where you can find info on people who work at the company / files / server details. Examples is googling `site:champlain.edu filetype:pdf` over `champlain pdf`
##### Passive Recon Tool Example: Netcraft - this website provides technical reports/breakdowns of other websites you enter so you don't make direct contact
---
### `Quiz 2`
---
### `Goals of Vulnerability Assessment`
---
* O.S. vulnerabilities
* service vulnerabilities
* improper configurations
* misconfigured authentication
* poor endpoint protection
* poor network security
* poor physical security
* poor user awareness
---
### `Types of Vulnerability Assessment`
---
* Traditional Vulnerability scan - tools that scan systems looking for OS, network, and service vulnerabilities (NMAP scripts
* Web App Vulnerability scan - due to the customization and complexity of many web apps, different testing tools and methods are used
* Physical security assessment: walk-throughs and other methods (that video on the power station)
* Social Engineering assessment: Methods to test policies, procedures, and awareness in actuality to see if there are possible human-error user action vulnerabilities
---
### `Nessus Overview`
---
##### Nessus is a Vulnerability Assessment tool. It was open source, now it is not. It's a lot faster than it was ~20 years ago.
##### Two main components:
* nessusd, the Nessus daemon that does the scanning
* nessus, the client, which controls scans and presents the vulnerability results to the user OR
* Nessus (4 and greater) which acts as the nessus client and utilizes the webserver gui. We used this.
##### Nessus works by doing a port scan, trys all the open ports it can find with various known exploits, it uses its own scripting language NASL (Nessus Attack Scripting Language)
##### Nessus Feeds are newly generated vulnerability checks (new PLUGINS) which users are allowed to use. You need to pay to get more capabilities (duh)
---
### `Remote Scan vs. Credentialed Scan`
---
##### Remote Scan is like a "black-box" test where the tester has no credentials access to the servers. They are unable to login and try to exploit vulnerabilities locally on the box so they need to try to look for vulnerabilities that can be executed remotely
##### Credentialed Scan or priveleged scan is when the scanner is provided admin or user credentials in some form (ssh, ad, etc.). The scanner logs into the system and performs local security checks, generally to ensure the company policies and configurations are aligning with compliance and other internal security policies
---
### `VA challenges on larger enterprises`
---
##### Challenges that can arise are:
* large number of hosts equating to large final report(s)
* filtering for RELAVENT vulnerabilities, sometimes a lot of unnecessary things are provided too
* Filtering for RELAVENT hosts
* Knowing who is actually responsible for hosts found with vulnerabilities
---
### `Password-Guessing Goals`
---
##### Try to acquire a few (even just 1) username and password with MINIMAL EFFORT (maybe nmap --script vuln)
##### Look for default usernames and passwords that have not been changed that were uncovered during scanning (similar to above except default ones)
---
### `Guessing techniques`
---
* Generate list of possible usernames
* generate list of possible passwords
* generate list of services to test against
---
### `Guessing tools`
---
##### Username lists can come from Recon and Scanning info including LDAP and other directories, website info, email addresses, wordlists
##### Password lists can come from downloadable dictionary files, using tool like CEWL to crawl a website and gather words/usernames/ other interesting terms which may act as the root word of a password
---
### `Wordlist mangling`
---
##### This process takes wordlists that you generate or download and "mangles" them. What this means is the words in the list have a bunch of different variations generated based off each word and a mix of words in the list to create many more possible password variations.
* leet speak
* add numbers
* add years
* mix case
* special characters
* combine words
##### In KALI, RSMangler is the tool we used to do this
---
### `Optimal services for password guessing`
---
##### RDP and SSH are great services to access for password guessing BUT they are generally:
* heavily monitered
* disconnects/timeouts (takes longer)
* automatic locking after failed number of attempts (even longer)
##### Other services are:
* FTP
* SMTP
* Simple web authentication (http?)
* SMB
* LDAP
---
### `Password Guessing tools`
---
* ncrack
* medusa
* hydra
---
### `Metasploit Overview`
---
##### Metasploit is a tool for developing and executing exploit code against a remote target machine. This is widely used to demonstrate the exploit capabilities once vulnerabilities have been announced on a system. It is widely used in the cybersecurity industry among security consultants/auditors, network/security engineers to test IDS/IPS systems, malicious folks, and MORE!
---
### `Metasploit Modularity`
---
##### There are a few basic steps for exploiting a system using the metasploit framework:
* chosing and configuring an exploit (eg. exploit/multi/handler) then setting options such as LHOST and LPORT and PAYLOAD
* chosing and configuring a payload (eg. set PAYLOAD windows/x64/meterpreter_reverse_tcp) and make sure LHOST and LPORT are pointing towards attacker
* encoding technique if you please
* msfvenom allows you to generate payloads
* searchsploit helps you search for vulnerabilities
* search also helps you search for vulnerabilities
---
### `Different module types in metasploit include:`
---
* auxilary, modules that help the attacker in various attacks like port scanning, version detection, and traffic analysis
* exploit, this code is what takes advantage of a vulnerability
* payload, this is the thing that is done after a vulnerability has been exploited against
* post, this can be various programs that can be run after a successful exploitation and remote connection is gained such as keylogger or downloading files
* encoder, this module performs encoding/encrypting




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
##### Cheat Sheet Below
![](https://github.com/benjaminfretz98/SEC335/blob/master/nmapp.JPG)
##### Man Page
![](https://github.com/benjaminfretz98/SEC335/blob/master/nmapman.JPG)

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
![](https://github.com/benjaminfretz98/SEC335/blob/master/nessus1.JPG)
![](https://github.com/benjaminfretz98/SEC335/blob/master/nessus2.png)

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
##### To begin searching and using exploits
`search <service/version>` \ search for an exploit for whatever service \
`use <path/to/exploit>` to assign the exploit using its path \
`info` shows you the information about the exploit \
`show options` shows you the optional and non-optional but necessary configurations \
`set <option> <value>` to set an option (eg. RHOSTS 192.168.10.47) \
`unset <option> <value>` to unset an option \
`exploit` or `run`
##### This shows information which has been acquired within the workspace
`hosts` *shows the host scanned* \
`services` *shows all services discovered* \
`creds` *shows any credentials discovered*
### **Cewl**
##### Grabs all words and email addresses from the website
`cewl -e(if u want emails too) -v <url> -w <writeout-file>`
### **Rsmangler**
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

---
`10/28/2020`
---
### **John the Ripper**
##### This was pretty neat! Not too tricky either. You need to have both the /etc/passwd and /etc/shadow to create the crackable hash file.
##### /etc/passwd was easier to get than /etc/shadow. There are some heavy permissions on /etc/shadow, so to scp that one I had to enable SSH on my Kali box then push the /etc/shadow file from the target box to kali instead of just trying to pull it from kali (like I did with /etc/passwd).
##### Once both files are acquired, all you need to do is create the file using 'unshadow /etc/passwd /etc/shadow > crackable_file.txt`
##### Badabing Badaboom - Now just run `john crackable_file.txt` and itll crack away!
##### Once it hits stage 3, might as well quit it'll go on forever trying things (unless this was a legit thing you want to hack then sure let it try forever)
##### To view the cracked passwords type `john crackable_file.txt --show`

##### https://www.openwall.com/john/doc/EXAMPLES.shtml
