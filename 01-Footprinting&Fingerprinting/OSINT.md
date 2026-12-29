# OSINT (Open Source Intelligence)

## Overview

OSINT is the disciplined collection and analysis of information that is publicly available or otherwise explicitly authorized for use. In a security assessment, it can help identify an organization’s public-facing assets, technologies, and potential exposure before any direct testing begins.

## Responsible use

- Define the organization, domains, sources, and time period covered by the authorization.
- Prefer public, relevant information and avoid collecting personal data that is not needed.
- Distinguish verified facts from assumptions and record source links and observation dates.
- Do not access accounts, bypass controls, or probe systems unless the assessment scope expressly permits it.

## What to document

Record the question being investigated, the source consulted, the relevant observation, its confidence, and any follow-up that requires owner approval. Redact secrets and personal information from notes and screenshots.

## Tools

### WHOIS

[WHOIS](https://www.whois.com/whois/) is a query protocol and associated lookup service used to retrieve registration and ownership information about domains and IP address ranges.
It can provide information such as:

- Domain registration details.
- Registrar information.
- Registration and expiration dates.
- Organization associated with an IP range.
- Network allocation information.

For example, take a look at this query information about a domain:
![alt text](images/whois1.png)
![alt text](images/whois2.png)

### MALTEGO

Maltego is an OSINT platform used to visualize relationships between different entities. It helps organize collected information into graphical representations, making it easier to understand connections between:

- Domains.
- DNS names.
- IP addresses.
- Documents.
- Organizations.
- Other publicly available information.

### Google Dorks

Google Dorks, also known as Google Hacking, use advanced search operators to find specific information indexed by search engines.

They can help identify publicly accessible documents, exposed directories, and information related to an organization.

Common Search Operators:
|Operator | Purpose|
|-|-|
|site: | Restricts results to a specific domain.|
|filetype:| Searches for specific file extensions.|
|intitle:| Searches for terms in page titles.|
|inurl:| Searches for terms in URLs.|
|intext:|Searches for terms in page content.|

Examples:

Find PDF documents indexed under a domain:

```bash
site:example.com filetype:pdf
```

![alt text](images/google_dorks1.png)

Find pages containing a particular term in their title:

```bash
site:example.com intitle:documentation
```

![alt text](images/google_dorks2.png)
Find URLs containing a specific keyword:

```bash
site:example.com inurl:portal
```

![alt text](images/google_dorks3.png)
Check out more on the [Google Hacking Database](https://www.exploit-db.com/google-hacking-database)

### Shodan

[Shodan](https://www.shodan.io/) is a search engine designed to discover internet-connected devices and services.

Unlike traditional search engines, it focuses on identifying exposed infrastructure, including servers, routers, databases, and other network-connected devices.

It can provide information such as:

- IP addresses.
- Open ports.
- Detected services.
- Service banners.
- Software versions.
- Geographic and organizational information

Example query for finding MongoDb servers in Beijing, China:

```bash
"MongoDB Server Information" port:27017 -authentication country:"CN" city:"Beijing"
```

![alt text](images/shodan.png)

Check out more query examples on [this](https://github.com/cybersnippets/Shodan-search-cheat-sheet) Shodan Cheatsheet repository.

### Other OSINTS

There are a wide variety of OSINTs out there for analysts to use. Some services like [VirusTotal](https://www.virustotal.com/gui/home/upload), [AbuseIPDB](https://www.abuseipdb.com/), [AnyRun](https://app.any.run/submissions/) provide more information for security analysts to enrich the information of those indicators of compromise in their invetigations. Some of these free to use sites provide information regarding:
    - An IP location, reputation, activity association.
    - A hash information.
    - A file information.
    - Network activity.
    - Processes triggered.
Take a look at the report provided by VirusTotal for an EICAR file (a malware detection test file)
![alt text](images/VT.png)
![alt text](images/VT2.png)
It reports 64 detection engines have flagged the file as malicious. Additionally, it provides util YARA rules for detection and feedback from the community.

Specifically, AnyRun is nice to observe the execution of suspicious files in sandbox environments. Check for example [this sample](https://app.any.run/tasks/bb8f3de3-a482-4587-b8fe-e316cc5dfed7/?_gl=1*mpjhvy*_gcl_au*Mjg0Mzc3NjYxLjE3OTczNjAyNjU.*_ga*MTgzMDA0OTU2MS4xNzk3MzYwMjUz*_ga_53KB74YDZR*czE3OTczNjAyNTIkbzEkZzEkdDE3OTczNjA2MzIkajYwJGwwJGgxOTY4MjU0MjI5) of the WannaCry ransomware:
![alt text](images/AnyrunWannacry.png)

Last but not least, the [OSINT Framework](https://osintframework.com/) site provides a great list of OSINTs and classifies them by category.

![alt text](images/OSINTFramework.png)