# Port Scanning

## Overview

Port scanning is a fingerprinting technique used to identify open, closed, or filtered ports on a target system. It helps determine which network services may be accessible and provides an initial view of the target's exposed attack surface.

TCP ports are 16-bit numbers, providing 65,536 possible port values. They can be classified into three ranges:

| Port range | Classification | Examples |
|---|---|---|
| 0–1023 | Well-known ports | FTP (21), SSH (22), Telnet (23), SMTP (25), HTTP (80), HTTPS (443) |
| 1024–49151 | Registered ports | SOCKS (1080), MySQL (3306), RDP (3389) |
| 49152–65535 | Ephemeral ports | Dynamically assigned client-side ports |

## Objectives

- Identify active hosts and exposed ports.
- Understand the different TCP and UDP scanning techniques.
- Interpret the possible states returned by a port scan.
- Analyze how firewalls affect scanning results.
- Use Nmap to perform different types of port scans.

## Tools

Tools for host discovery and scanning:

| Tool | Purpose |
|---|---|
| Nmap | Host discovery and port scanning |
| SuperScan | Host discovery |
| Hping | Host discovery and packet-based testing |
| UnicornScan | Host discovery and scanning |
| Fping | Host discovery using ICMP |
| ARPScan | ARP-based host discovery |

Though, I'll only explore Nmap this time.

## 1. Host Discovery

Before scanning ports, it is useful to identify which hosts are active on the network.

### Ping sweep

A ping sweep checks multiple IP addresses to identify responding hosts.

Nmap example:

```bash
nmap -sn <network-range>
```

For example, in a lab network:

```bash
nmap -sn 192.168.56.0/24
```

### ARP sweep

ARP scanning can be used to discover hosts on a local network segment.

Example:

```bash
sudo arp-scan --localnet
```

## 2. Understanding Port States

Nmap can report several possible port states:

| State | Meaning |
|---|---|
| Open | An application is listening on the port. |
| Closed | No application is listening on the port. |
| Filtered | A firewall or filtering mechanism prevents Nmap from determining whether the port is open. |
| Unfiltered | The port is accessible to the probe, but its open or closed state cannot be determined by that scan. |
| Open\|Filtered | Nmap cannot determine whether the port is open or filtered. |
| Closed\|Filtered | Nmap cannot determine whether the port is closed or filtered. |

The distinction is important: a port that does not respond is not necessarily closed.

## 3. TCP Scanning Techniques

TCP communication commonly uses a three-way handshake:

1. SYN
2. SYN/ACK
3. ACK

Different scanning techniques use TCP flags and responses to infer the state of a port.

### TCP Connect Scan (`-sT`)

This scan establishes a complete TCP connection.

Characteristics:

- Completes the TCP connection.
- Can leave traces in application or system logs.
- Does not require administrative privileges.
- Less efficient than a SYN scan.

Example:

```bash
nmap -sT <target-ip>
```

### TCP SYN Scan (`-sS`)

Also known as a half-open scan, this technique does not complete the normal TCP handshake.

Characteristics:

- Sends a SYN packet.
- An open port responds with SYN/ACK.
- A closed port responds with RST.
- Does not complete the connection.
- Requires administrative privileges.

Example:

```bash
sudo nmap -sS <target-ip>
```

### TCP FIN, NULL and XMAS Scans

These techniques send TCP packets with different flag configurations.

| Scan | Nmap option | Packet characteristics |
|---|---|---|
| FIN | `-sF` | FIN flag enabled |
| NULL | `-sN` | No TCP flags enabled |
| XMAS | `-sX` | FIN, PSH and URG flags enabled |

Under the expected TCP behavior described by RFC 793:

- An **open port** does not respond.
- A **closed port** responds with RST.

These scans can therefore return `open|filtered` or `closed` states.


Examples:

```bash
sudo nmap -sF <target-ip>
sudo nmap -sN <target-ip>
sudo nmap -sX <target-ip>
```

### TCP ACK Scan (`-sA`)

An ACK scan sends TCP packets with only the ACK flag enabled.

Its main purpose is **firewall rule mapping**, rather than directly identifying open ports.

Typical interpretations:

- A RST response indicates an unfiltered port.
- An ICMP destination-unreachable response or no response can indicate filtering.

Possible states:

- Filtered
- Unfiltered

Example:

```bash
sudo nmap -sA <target-ip>
```

## 4. UDP Scan (`-sU`)

UDP scanning identifies services that communicate over UDP.

The technique sends a UDP packet to each selected target port. The response helps determine the port state.

| Response | Interpretation |
| --- | --- |
| UDP response | Open |
| ICMP destination unreachable, type 3 code 3 | Closed |
| ICMP destination unreachable, type 3 codes 0, 1, 2, 9, 10 or 13 | Filtered |
| No response | Open\|Filtered |

Characteristics:

- Requires administrative privileges.
- Can be slower because of ICMP rate limiting.
- Useful for identifying UDP services, including services that may be used by malware and trojans.

Example:

```bash
sudo nmap -sU <target-ip>
```

Scan selected UDP ports:

```bash
sudo nmap -sU -p 53,123,161 <target-ip>
```

## 5. IDLE Scan (`-sI`)

The IDLE scan is a technique designed to scan a target without directly revealing the scanner's IP address in the target's scan traces.

It uses a third-party host, called a **zombie**, to perform the scan indirectly.

Characteristics:

- Uses a zombie host as an intermediary.
- Requires the zombie to receive no unrelated traffic during the scan.
- Can identify open ports without directly exposing the scanner's IP address in the target's traces.
- Can return `open` or `closed|filtered` states.

Example syntax:

```bash
sudo nmap -Pn -sI <zombie-ip> <target-ip>
```

## 6. Useful Nmap Options

| Option | Description |
|---|---|
| `-sP` | Ping scan; host discovery only (legacy option in the slides) |
| `-sn` | Ping sweep / host discovery without port scanning |
| `-Pn` | Skip host discovery and treat targets as online |
| `-s<type>` | Select the scan type |
| `-p <ports>` | Specify the ports to scan |
| `-sV` | Attempt to identify service versions |
| `-O` | Operating system detection |
| `-A` | Aggressive scan |
| `-T<0-5>` | Adjust scan speed; `-T0` is the slowest timing template |

### Example: Combined scan

A practical example combining port scanning, service detection, and OS detection:

```bash
sudo nmap -sS -sV -O -p 1-1000 <target-ip>
```

A more comprehensive scan using the aggressive option:

```bash
sudo nmap -A <target-ip>
```

## Practical Exercises

### Exercise 1: Host discovery

1. Identify the IP range used by your isolated lab. In my case 192.168.0.0/24. 
2. Performing a ping sweep scan with:

`sudo nmap -sn 192.168.0.0/24`
![alt text](images/pingScan.png)
3. Identify the responding hosts:
    - The responding host are:
        - 192.168.0.100 (unkown yet)
        - 192.168.0.101 (Unkown yet)
        - 192.168.0.1 (Kali)
4. Compare the results with ARP-based discovery where applicable.
Host discovery using arp:

`sudo arp-scan -I eth1 --localnet`

![alt text](images/arpscan.png)

Resulting in two identified hosts. 

### Exercise 2: TCP scan comparison

1. Select a lab target: 192.168.0.100
2. Perform a TCP Connect scan.
![alt text](images/tcpconnectscan.png)
3. Perform a TCP SYN scan.
![alt text](images/tcpSYNscan.png)
4. Compare the responses and the traffic generated:

Responses are the same regarding open ports and services, time is slightly greater in TCP SYN scan. Though, these is just a minor difference occured due to possible rate limiting or the environment's network conditions sinc usually the TCP Syn scan `-sS` is faster because it does not complete the TCP handshake.
5. Use Wireshark or tcpdump to inspect the packets:

While performing the scans I set wireshark to capture packets to analyze of they differ. For the complete TCP scan option we can see that for one of the discovered open ports (443) the full handhshake was completed.
![alt text](images/tcpConnectWireshark.png)
On the other hand, the TCP SYN scan did not complete the TCP handshake for the same port: 
![alt text](images/tcpSYNWireshark.png)

### Exercise 3: UDP scanning

1. Scan selected UDP ports:
![alt text](images/udpscan.png)
2. Record the returned port states and compare the results with the TCP scan:
The new UDP scan has discovered new open ports and services that were not presented by the TCP scan such as: 123, 137, 1025, 1900, 3456. Taking a close look we observe the ports state, not all of them indicate an open port 100% as written in the UDP scan section.
For example, ports 445 and 500 did not respond, causing nmap to report them with an **open|filtered** state.

## References

- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Nmap Port Scanning Techniques](https://nmap.org/book/man-port-scanning-techniques.html)
- [ARPScan](https://github.com/royhills/arp-scan)
