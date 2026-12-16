# Ethical Hacking – Tools, Techniques & Exercises

A practical knowledge base documenting tools, techniques, and concepts covered throughout my Ethical Hacking course.

This repository combines theoretical notes with practical exercises, command examples, screenshots, and observations obtained while experimenting with different cybersecurity tools.

The objective is to build a structured reference for understanding how different tools work, when they are useful, and how they can be applied during authorized security assessments.

## Repository Contents

The repository is organized by topic, following the main areas covered in the course.

```text
ethical-hacking/
│
├── README.md
│
├── 01-Footprinting&Fingerprinting/
│   ├── README.md
│   ├── OSINT.md
│   ├── network-discovery.md
│   ├── port-scanning.md
│   ├── service-enumeration.md
│   └── images/
│
├── 02-Exploitation/
│   ├── README.md
│   ├── metasploit.md
│   ├── password-attacks.md
│   ├── web-exploitation.md
│   ├── privilege-escalation.md
│   └── images/
│
├── 03-Post-exploitation/
│   ├── README.md
│   ├── meterpreter.md
│   ├── information-gathering.md
│   ├── lateral-movement.md
│   ├── data-exfiltration.md
│   ├── persistence.md
│   └── images/
│
├── 04-Covering-tracks/
│   ├── README.md
│   ├── proxies-and-anonymization.md
│   ├── logging-and-evidence.md
│   └── images/
│
└── 05-Reporting/
    ├── README.md
    ├── dradis.md
    ├── faraday.md
    └── images/
```

## Topics Covered

### 01. Footprinting & Fingerprinting
This topic covers how to build an authorized, evidence-based picture of a target environment. It includes public-source research, asset discovery, and the identification of exposed network services and technologies.

### 02. Exploitation
This topic explains how security weaknesses can affect systems and applications, and how controlled validation helps measure risk. Notes emphasize approved lab environments, impact limitation, and defensive remediation rather than operational attack instructions.

### 03. Post-exploitation
This topic examines what an authorized assessor should evaluate after a weakness has been validated: the potential scope of access, paths between systems, sensitive-data exposure, and persistence risks. It also highlights monitoring and containment.

### 04. Covering Tracks
This topic covers how network routing and log handling affect attribution and incident investigation. The focus is on understanding defensive visibility, preserving evidence, and detecting attempts to conceal activity.

### 05. Reporting
This topic is about turning assessment observations into clear, reproducible findings. It includes evidence management, collaborative workflows, risk communication, and tools that support security assessment reporting.

## Documentation Format

Each tool or technique will be documented using a consistent structure:

1. **Overview:** What the tool does and its primary purpose.
2. **Use Cases:** Where and why it is useful during a security assessment.
3. **Practical Examples:** Commands, configurations, and execution examples.
4. **Lab Results:** Observations and explanations of the results.
5. **Screenshots:** Visual evidence from practical exercises.
6. **References:** Official documentation and additional learning resources.

## Lab Environment

Practical exercises are performed using isolated virtual machines and controlled environments whenever possible.

The documentation may include:
- Linux and Windows environments.
- Kali Linux.
- VirtualBox virtual machines.
- Isolated network configurations.
- Security testing and monitoring tools.

## Disclaimer

All practical exercises and examples are intended for educational purposes and authorized security assessments.

Never use these techniques against systems, networks, or applications without explicit authorization.

## Learning Objectives

- Understand the functionality of common ethical hacking tools.
- Develop practical experience with security assessment techniques.
- Document methodologies and findings in a reproducible manner.
- Build a personal reference for future cybersecurity projects and professional activities.

---

*This repository is continuously evolving as new tools, exercises, and techniques are explored.*