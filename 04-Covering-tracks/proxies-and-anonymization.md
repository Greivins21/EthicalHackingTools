# Proxies and Anonymization

## Overview

Proxies and anonymization techniques are used to hide the original source of network connections and route communications through intermediary systems.

The main techniques covered include:

- Application proxies.
- SOCKS proxies.
- The Tor network.
- Privoxy.
- ProxyChains.

## 1. Application Proxies

An application proxy acts as an intermediary between a client and a destination server.

Instead of establishing a direct connection with the destination, the client sends its request to the proxy, which forwards it to the server.

The response follows the reverse path:

1. The client sends a request to the proxy.
2. The proxy establishes a connection with the destination.
3. The destination processes the request.
4. The proxy forwards the response to the client.

### Types of application proxies

- **Web Proxy:** Intermediates HTTP requests and responses.
- **SMTP Proxy:** Intermediates email-related communications.

A web proxy can be used to route HTTP traffic through an intermediary server.

Example:

[ProxySite](https://www.proxysite.com/)

## 2. SOCKS Proxies

SOCKS is a protocol that allows network traffic to be forwarded through a proxy server.

Unlike application-specific proxies, SOCKS operates at a lower level and can support different types of application traffic.

### SOCKS versions

| Version | Characteristics |
| --- | --- |
| SOCKS4 | Supports TCP connections and authentication. |
| SOCKS4a | Extends SOCKS4 with DNS resolution capabilities. |
| SOCKS5 | Supports UDP, IPv6, and negotiation of authentication methods. |

### SOCKS connection process

A typical SOCKS connection involves:

1. The client establishes a connection with the SOCKS proxy.
2. The client sends a SOCKS request specifying the destination.
3. The proxy establishes a connection with the destination server.
4. The proxy returns a response to the client.
5. Data is exchanged through the proxy.

## 3. Tor (The Onion Routing)

Tor stands for **The Onion Routing**.

It is an anonymization network designed to route communications through multiple intermediary nodes rather than directly connecting the client to the destination.

This approach makes it more difficult to associate the original client with the final destination.

## 4. Privoxy

Privoxy is a web proxy associated with privacy and anonymization.

It can be used alongside anonymization networks such as Tor to provide an intermediary for web traffic.

Reference:

[Privoxy](https://www.privoxy.org/)

## 5. ProxyChains

ProxyChains is a tool that allows applications to route their connections through a chain of proxies.

Its configuration file is:

```text
/etc/proxychains.conf
```

### Proxy chaining modes

ProxyChains supports three main chaining modes:

| Mode | Description |
| --- | --- |
| Dynamic | Uses proxies in the configured order, skipping proxies that are offline. |
| Strict | Uses proxies in the configured order. All configured proxies must be online. |
| Random | Selects a random number of proxies from the configured list, according to `chain_len`. |

### DNS proxying

ProxyChains can also route DNS requests through the proxy chain.

This helps prevent DNS leaks in which DNS requests would otherwise be sent outside the configured proxy route.

## 6. Metasploit and ProxyChains

Metasploit can be configured as a SOCKS4a proxy server.

The following auxiliary module provides this functionality:

```text
auxiliary/server/socks4a
```

It can be combined with ProxyChains to route application connections through a Metasploit session.

This functionality is also relevant to pivoting through compromised systems.

## Tools Summary

| Tool / Technology | Purpose |
| --- | --- |
| Web Proxy | Intermediary for HTTP traffic |
| SMTP Proxy | Intermediary for SMTP traffic |
| SOCKS4 | TCP proxying |
| SOCKS4a | SOCKS4 with DNS resolution support |
| SOCKS5 | Supports TCP, UDP, IPv6, and authentication negotiation |
| Tor | Network anonymization |
| Privoxy | Privacy-oriented web proxy |
| ProxyChains | Routes application connections through proxy chains |
| Metasploit SOCKS4a | Provides proxy functionality through Metasploit |

## References

- [Tor Project](https://www.torproject.org/)
- [Privoxy](https://www.privoxy.org/)
- [ProxyChains](https://github.com/haad/proxychains)
- [Metasploit Framework](https://www.metasploit.com/)
