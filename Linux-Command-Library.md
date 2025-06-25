### **_ls_**

- `ls -l`  lists files in a current or specified directory in vertical format and includes some details

- `ls -lah`  - lists files (including hidden files) in a current or specified directory with human readable file sizes

[Google!](https://www.google.com)


# Popular Linux Networking Commands

This document provides a comprehensive list of popular Linux networking commands, including their explanations and practical examples.

## 1. ping
**Description**: Tests connectivity between the local host and a remote host by sending ICMP echo request packets.

**Example**:
```
ping -c 4 google.com
```
This sends 4 packets to google.com and displays the response times.

## 2. traceroute
**Description**: Traces the route packets take to a network host, showing each hop along the path.

**Example**:
```
traceroute google.com
```
This displays the path and transit delays of packets to google.com.

## 3. netstat
**Description**: Displays network connections, routing tables, interface statistics, and more.

**Example**:
```
netstat -tuln
```
Lists all listening TCP and UDP ports on the system.

## 4. ss
**Description**: A modern replacement for netstat, used to display socket statistics and network connections.

**Example**:
```
ss -tuln
```
Shows listening TCP and UDP sockets, similar to netstat.

## 5. ifconfig
**Description**: Displays or configures network interface parameters (older tool, often replaced by `ip`).

**Example**:
```
ifconfig eth0
```
Shows the configuration details for the eth0 network interface.

## 6. ip
**Description**: A versatile tool for configuring and displaying network interfaces, routes, and addresses.

**Example**:
```
ip addr show
```
Lists all network interfaces and their IP addresses.

## 7. nslookup
**Description**: Queries DNS to obtain domain name or IP address mappings.

**Example**:
```
nslookup google.com
```
Returns the IP address associated with google.com.

## 8. dig
**Description**: A DNS lookup utility that provides detailed information about DNS records.

**Example**:
```
dig google.com
```
Displays detailed DNS information for google.com, including A records.

## 9. curl
**Description**: Transfers data to or from a server, supporting multiple protocols like HTTP, FTP, etc.

**Example**:
```
curl -O https://example.com/file.txt
```
Downloads file.txt from the specified URL.

## 10. wget
**Description**: A command-line tool for downloading files from the web via HTTP, HTTPS, or FTP.

**Example**:
```
wget https://example.com/file.txt
```
Downloads file.txt to the current directory.

## 11. arp
**Description**: Displays or modifies the Address Resolution Protocol (ARP) cache, mapping IP addresses to MAC addresses.

**Example**:
```
arp -n
```
Shows the ARP table without resolving hostnames.

## 12. route
**Description**: Displays or manipulates the IP routing table.

**Example**:
```
route -n
```
Shows the routing table with numerical addresses.

## 13. iptables
**Description**: Configures the Linux kernel firewall rules for packet filtering and NAT.

**Example**:
```
iptables -L
```
Lists all current firewall rules.

## 14. tcpdump
**Description**: Captures and analyzes network packets on a specified interface.

**Example**:
```
tcpdump -i eth0
```
Captures packets on the eth0 interface.

## 15. nmap
**Description**: A network scanning tool for discovering hosts and services on a network.

**Example**:
```
nmap 192.168.1.0/24
```
Scans the 192.168.1.0/24 subnet for active hosts.

## 16. hostname
**Description**: Displays or sets the system's hostname.

**Example**:
```
hostname
```
Shows the current hostname of the system.

## 17. whois
**Description**: Queries the WHOIS database for domain registration details.

**Example**:
```
whois google.com
```
Retrieves registration information for google.com.

## 18. scp
**Description**: Securely copies files between hosts over SSH.

**Example**:
```
scp file.txt user@remote:/path/to/destination
```
Copies file.txt to a remote server.

## 19. ssh
**Description**: Connects to a remote host securely using the SSH protocol.

**Example**:
```
ssh user@remote_host
```
Establishes an SSH connection to remote_host as user.

## 20. telnet
**Description**: Connects to a remote host or service using the Telnet protocol (unencrypted, use with caution).

**Example**:
```
telnet 192.168.1.1 80
```
Attempts to connect to port 80 on 192.168.1.1.

## 21. mtr
**Description**: Combines ping and traceroute to continuously monitor network performance.

**Example**:
```
mtr google.com
```
Continuously tracks the network path and latency to google.com.

## 22. nc (netcat)
**Description**: A versatile networking tool for reading from and writing to network connections.

**Example**:
```
nc -l 12345
```
Listens for incoming connections on port 12345.

## 23. iperf
**Description**: Measures network performance, including bandwidth and latency, between two hosts.

**Example**:
```
iperf -s
```
Starts an iperf server to listen for connections.

These commands cover a wide range of networking tasks on Linux, from diagnostics to file transfers and network configuration. Always ensure you have appropriate permissions when running these commands, especially those requiring root access.
---

# Popular Linux Networking Commands

This document provides a comprehensive list of popular Linux networking commands, including explanations, multiple examples, and references to reputable internet resources for further reading.

## 1. `ping`
### Explanation
The `ping` command is used to test the reachability of a host on an IP network by sending ICMP Echo Request packets and waiting for Echo Reply packets. It measures round-trip time and packet loss.

### Examples
- **Check connectivity to a website**:
  ```bash
  ping -c 4 google.com
  ```
  Sends 4 packets to google.com and displays results.

- **Ping with a specific interval**:
  ```bash
  ping -i 0.5 -c 6 example.com
  ```
  Sends 6 packets to example.com with a 0.5-second interval between packets.

- **Ping with verbose output**:
  ```bash
  ping -v -c 3 8.8.8.8
  ```
  Pings Google's DNS server (8.8.8.8) 3 times with verbose output.

### References
- [Linux man page for ping](https://man7.org/linux/man-pages/man8/ping.8.html)
- [GeeksforGeeks: ping command](https://www.geeksforgeeks.org/ping-command-in-linux-with-examples/)

## 2. `netstat`
### Explanation
The `netstat` command displays network connections, routing tables, interface statistics, masquerade connections, and multicast memberships. It is useful for monitoring network activity.

### Examples
- **List all open ports and connections**:
  ```bash
  netstat -tulnp
  ```
  Shows listening ports (`-t` for TCP, `-u` for UDP, `-l` for listening, `-n` for numerical addresses, `-p` for program names).

- **Display routing table**:
  ```bash
  netstat -r
  ```
  Shows the kernel routing table.

- **Show all active connections**:
  ```bash
  netstat -a
  ```
  Lists all active connections, including listening and non-listening sockets.

### References
- [Linux man page for netstat](https://man7.org/linux/man-pages/man8/netstat.8.html)
- [Tecmint: netstat command examples](https://www.tecmint.com/20-netstat-commands-for-linux-network-management/)

## 3. `ifconfig`
### Explanation
The `ifconfig` command is used to configure and display network interface parameters. It can enable/disable interfaces, assign IP addresses, and display interface status.

### Examples
- **Display all network interfaces**:
  ```bash
  ifconfig
  ```
  Lists all active network interfaces and their configurations.

- **Assign an IP address to an interface**:
  ```bash
  sudo ifconfig eth0 192.168.1.100 netmask 255.255.255.0
  ```
  Assigns the IP address 192.168.1.100 to the eth0 interface.

- **Enable an interface**:
  ```bash
  sudo ifconfig eth0 up
  ```
  Activates the eth0 interface.

### References
- [Linux man page for ifconfig](https://man7.org/linux/man-pages/man8/ifconfig.8.html)
- [Linuxize: ifconfig command](https://linuxize.com/post/ifconfig-command-in-linux/)

## 4. `ip`
### Explanation
The `ip` command is a modern replacement for `ifconfig` and other legacy tools. It is used to show and manipulate routing, devices, policy routing, and tunnels.

### Examples
- **Display IP addresses for all interfaces**:
  ```bash
  ip addr show
  ```
  Lists IP addresses assigned to all network interfaces.

- **Add an IP address to an interface**:
  ```bash
  sudo ip addr add 192.168.1.200/24 dev eth0
  ```
  Adds the IP address 192.168.1.200 with a /24 subnet to eth0.

- **Show routing table**:
  ```bash
  ip route show
  ```
  Displays the routing table.

### References
- [Linux man page for ip](https://man7.org/linux/man-pages/man8/ip.8.html)
- [Linux Handbook: ip command](https://linuxhandbook.com/ip-command/)

## 5. `traceroute`
### Explanation
The `traceroute` command tracks the path packets take from the source to a destination host, showing each hop along the route and the time taken.

### Examples
- **Trace the route to a website**:
  ```bash
  traceroute google.com
  ```
  Displays the route packets take to reach google.com.

- **Use ICMP instead of UDP**:
  ```bash
  traceroute -I example.com
  ```
  Uses ICMP packets to trace the route to example.com.

- **Limit the number of hops**:
  ```bash
  traceroute -m 10 8.8.8.8
  ```
  Traces the route to 8.8.8.8 with a maximum of 10 hops.

### References
- [Linux man page for traceroute](https://man7.org/linux/man-pages/man8/traceroute.8.html)
- [GeeksforGeeks: traceroute command](https://www.geeksforgeeks.org/traceroute-command-in-linux-with-examples/)

## 6. `dig`
### Explanation
The `dig` (Domain Information Groper) command is used to query DNS servers for information about host addresses, mail exchanges, and other DNS records.

### Examples
- **Query A record for a domain**:
  ```bash
  dig google.com A
  ```
  Retrieves the A record (IPv4 address) for google.com.

- **Query MX records**:
  ```bash
  dig example.com MX
  ```
  Retrieves mail exchange (MX) records for example.com.

- **Short output format**:
  ```bash
  dig +short google.com
  ```
  Displays only the IP addresses for google.com.

### References
- [Linux man page for dig](https://man7.org/linux/man-pages/man1/dig.1.html)
- [DigitalOcean: dig command](https://www.digitalocean.com/community/tutorials/how-to-use-dig-to-query-dns)

## 7. `nslookup`
### Explanation
The `nslookup` command queries DNS servers to obtain domain name or IP address mappings or other DNS records. It is an alternative to `dig`.

### Examples
- **Lookup IP address for a domain**:
  ```bash
  nslookup google.com
  ```
  Retrieves the IP address for google.com.

- **Query a specific DNS server**:
  ```bash
  nslookup example.com 8.8.8.8
  ```
  Queries Google's DNS server (8.8.8.8) for example.com.

- **Query MX records**:
  ```bash
  nslookup -type=MX example.com
  ```
  Retrieves MX records for example.com.

### References
- [Linux man page for nslookup](https://man7.org/linux/man-pages/man1/nslookup.1.html)
- [Tecmint: nslookup command examples](https://www.tecmint.com/nslookup-command-examples-linux/)

## 8. `curl`
### Explanation
The `curl` command transfers data to or from a server using various protocols (HTTP, HTTPS, FTP, etc.). It is commonly used to test APIs, download files, or fetch web content.

### Examples
- **Fetch a webpage**:
  ```bash
  curl https://example.com
  ```
  Retrieves the HTML content of example.com.

- **Download a file**:
  ```bash
  curl -O https://example.com/file.zip
  ```
  Downloads file.zip from example.com.

- **Send a POST request**:
  ```bash
  curl -X POST -d "key=value" https://api.example.com
  ```
  Sends a POST request with data to an API endpoint.

### References
- [Linux man page for curl](https://man7.org/linux/man-pages/man1/curl.1.html)
- [Linux Handbook: curl command](https://linuxhandbook.com/curl-command-examples/)

## 9. `wget`
### Explanation
The `wget` command is a non-interactive tool for downloading files from the web. It supports HTTP, HTTPS, and FTP protocols and can perform recursive downloads.

### Examples
- **Download a single file**:
  ```bash
  wget https://example.com/file.pdf
  ```
  Downloads file.pdf from example.com.

- **Download a website recursively**:
  ```bash
  wget -r https://example.com
  ```
  Recursively downloads the entire website.

- **Resume a partial download**:
  ```bash
  wget -c https://example.com/largefile.iso
  ```
  Resumes downloading a partially downloaded file.

### References
- [Linux man page for wget](https://man7.org/linux/man-pages/man1/wget.1.html)
- [GeeksforGeeks: wget command](https://www.geeksforgeeks.org/wget-command-in-linux-unix/)

## 10. `ss`
### Explanation
The `ss` command is a modern replacement for `netstat`. It provides detailed information about socket connections, including TCP, UDP, and UNIX sockets.

### Examples
- **List all TCP connections**:
  ```bash
  ss -t -a
  ```
  Shows all TCP sockets (`-t` for TCP, `-a` for all).

- **List listening ports**:
  ```bash
  ss -l -n
  ```
  Displays listening sockets with numerical addresses (`-l` for listening, `-n` for numerical).

- **Filter by port**:
  ```bash
  ss -t -a dst :80
  ```
  Shows TCP connections to port 80.

### References
- [Linux man page for ss](https://man7.org/linux/man-pages/man8/ss.8.html)
- [Tecmint: ss command examples](https://www.tecmint.com/ss-command-examples-in-linux/)

## 11. `tcpdump`
### Explanation
The `tcpdump` command is a packet analyzer that captures and displays network packets. It is used for troubleshooting network issues and analyzing traffic.

### Examples
- **Capture packets on an interface**:
  ```bash
  sudo tcpdump -i eth0
  ```
  Captures all packets on the eth0 interface.

- **Capture packets for a specific host**:
  ```bash
  sudo tcpdump host 192.168.1.100
  ```
  Captures packets to/from the IP address 192.168.1.100.

- **Save packets to a file**:
  ```bash
  sudo tcpdump -i eth0 -w capture.pcap
  ```
  Saves captured packets to capture.pcap.

### References
- [Linux man page for tcpdump](https://man7.org/linux/man-pages/man8/tcpdump.8.html)
- [DigitalOcean: tcpdump tutorial](https://www.digitalocean.com/community/tutorials/how-to-use-tcpdump)

## 12. `nmap`
### Explanation
The `nmap` (Network Mapper) command is a powerful tool for network discovery and security auditing. It scans hosts and networks to identify open ports, services, and vulnerabilities.

### Examples
- **Scan a single host**:
  ```bash
  nmap 192.168.1.1
  ```
  Scans the host at 192.168.1.1 for open ports.

- **Scan a network range**:
  ```bash
  nmap 192.168.1.0/24
  ```
  Scans all hosts in the 192.168.1.0/24 subnet.

- **Perform a service version scan**:
  ```bash
  nmap -sV 192.168.1.100
  ```
  Detects service versions running on open ports of 192.168.1.100.

### References
- [Linux man page for nmap](https://man7.org/linux/man-pages/man1/nmap.1.html)
- [Nmap official documentation](https://nmap.org/docs.html)
