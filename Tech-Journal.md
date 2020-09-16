# Welcome to my SEC335 Tech Journal
---
09/16/2020
---
### **nmap & fping commands**
##### fping
`fping -g 192.168.7.0/24` Scans a network and determines if a host is alive or not. \
##### Some useful nmap commands below:
`nmap -sS` Simple Scan - This is the default scan for nmap, it only sends SYN packets so it is pretty quick and stealthy. \
`nmap -sT` TCP connect - This is similar to a default TCP SYN scan but rather than only sending a SYN flag to each port, it completes 3 way handshake. \
`nmap -sF` FIN scan    - This scan sends packets to each port using only the FIN flag, assuming if it gets a response then the port is closed. \
`nmap -iL` input file  - This allows you to input from a list of hosts/networks \
`nmap -sV` service v.x - This option will probe open ports to determine the service and its version \
`nmap -p` specify port - This allows you to specify ports/port ranges. \
`nmap -O` OS detection - This enables OS detection

