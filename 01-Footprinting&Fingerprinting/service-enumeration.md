# Service Discovery and Fingerprinting

## Overview

Service discovery is the process of identifying active hosts, exposed network services, and the software versions running on a target system. It helps build an understanding of the target's attack surface and identify services that may require further investigation.

Fingerprinting involves interacting with audited systems or analyzing network traffic that is not publicly available.

There are two approaches:

- **Active fingerprinting:** Packets are sent directly to the target, and its responses are analyzed.
- **Passive fingerprinting:** No direct communication with the target is initiated. Instead, existing network traffic is analyzed.

For this summary I'll work differently, instead of showing a command and apicture showing it's execution. I'll use multiple tools to fingerprint a target in the [Practice] section at the end of the file.

## Objectives

- Identify active hosts on a network.
- Discover exposed services and open ports.
- Identify service names and versions.
- Capture service headers (banners).
- Gather information that can support operating system fingerprinting and vulnerability identification.

## Tools

| Tool | Category | Purpose |
|---|---|---|
| Nmap | Active fingerprinting | Host discovery, port scanning, service and version detection, OS fingerprinting |
| Nessus | Active fingerprinting | Network scanning and vulnerability identification |
| OpenVAS | Active fingerprinting | Network scanning and vulnerability identification |
| p0f | Passive fingerprinting | Identify systems through passive traffic analysis |
| tcpdump | Passive analysis | Capture and inspect network packets |
| Wireshark | Passive analysis | Analyze network traffic and protocol behavior |

## 1. Active Fingerprinting with Nmap

Nmap can identify open ports and attempt to determine which services and versions are running on them.

### Service and version detection

The `-sV` option instructs Nmap to identify services running on discovered open ports. This is done through:

- Banner grabbing.
- Heuristics.
- Protocol-specific behavior.

Example:

```bash
nmap -sV <target-ip>
```

Scan selected ports:

```bash
nmap -sV -p 22,80,443 <target-ip>
```

### Operating system detection

Nmap can also estimate the target operating system by analyzing how it responds to different probes, by analyzing characteristics such as:

- Initial TTL values.
- TCP window size.
- Responses to protocol behavior.

Example:

```bash
sudo nmap -O <target-ip>
```

### Aggressive scan

The `-A` option enables Nmap's aggressive scan functionality, combining several detection techniques.

```bash
sudo nmap -A <target-ip>
```

Use this option only when the additional probing is appropriate for the lab and its scope.

## 2. Passive Fingerprinting

Passive fingerprinting does not require sending probes directly to the target. Instead, it relies on traffic observed on the local network.

### tcpdump

Capture packets on a selected network interface:

```bash
sudo tcpdump -i <interface>
```

Capture traffic involving a particular host:

```bash
sudo tcpdump -i <interface> host <target-ip>
```

### Wireshark

Wireshark provides a graphical interface for inspecting captured network traffic. It can help examine packet headers, protocol exchanges, and characteristics that may reveal information about communicating systems.

### p0f

p0f is a passive operating system fingerprinting tool. It analyzes network traffic characteristics to infer information about remote systems without actively probing them.

## Practice

For the practice I'll keep expanding on Nmap capabilities:

1. Select a target: Machine at 192.168.0.100
2. Scan services and OS version:
`sudo nmap -sV -O 192.168.0.100`
![alt text](images/nmapOSandServices.png)
Nmap was able to identify the service version of multiple running services but unfortunately the OS version remains unkown.

**Note:** when not specified, nmap performs a -sS scan. Thus, the result is based on the output of these scan. The flags `-sS or -sT` and `-sU` can be used to widen the scope of the scanned ports on the machine. Or one could specifically indicate those desired ports with the `-p` flag.
![alt text](images/nmapOSandServices2.png)

## References

- [Nmap Documentation](https://nmap.org/book/man.html)
- [Wireshark Documentation](https://www.wireshark.org/docs/)
- [tcpdump Manual](https://www.tcpdump.org/manpages/tcpdump.1.html)
- [p0f](https://lcamtuf.coredump.cx/p0f3/)
