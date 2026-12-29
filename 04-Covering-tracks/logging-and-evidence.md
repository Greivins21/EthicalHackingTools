# Logging and Evidence

## Overview

Covering tracks involves techniques intended to reduce or remove traces of activity on a compromised system.

The topics covered include:

- Disabling system auditing.
- Deleting event logs.
- Rootkits.
- File hiding.
- Alternate Data Streams (ADS).
- File integrity monitoring.

Understanding these techniques is important when evaluating how an intrusion may affect system logs and forensic evidence.

## 1. Disabling Logging

Windows provides auditing functionality that records security-related events.

The `auditpol` utility can be used to manage audit policies.

The following command is an example of disabling auditing remotely:

```cmd
auditpol \\192.168.13.10 /disable
```

Disabling auditing can prevent certain activities from being recorded in the system's security logs.

## 2. Deleting Log Files

Windows event logs may contain evidence of system activity, authentication events, and security-related operations.

Several tools are associated with deleting or modifying log information.

| Tool | Purpose |
| --- | --- |
| Winzapper | Windows event log manipulation |
| Evidence Eliminator | Removal of system activity traces |
| ELSave | Windows event log management |
| Meterpreter `clearev` | Clears Windows event logs |

### ELSave

ELSave is a tool for interacting with Windows event logs.

Example from the lab material:

```cmd
elsave -s \\192.168.13.10 -l "Security" -C
```

The example targets the Security event log on a remote system.

### Meterpreter clearev

Meterpreter includes the `clearev` command for clearing Windows event logs.

```text
meterpreter > clearev
```

## 3. Rootkits

A rootkit is a collection of techniques or components designed to conceal activity or maintain privileged access within a system.

Rootkits can operate at different levels of the system architecture.

### Rootkit levels

| Level | Description |
| --- | --- |
| Hypervisor | Operates at the virtualization layer. |
| Hardware / Firmware | Operates at the hardware or firmware level. |
| Bootloader | Operates during the system boot process. |
| Library Level | Modifies or intercepts library functionality. |
| Application Level | Operates within application-level components. |
| Kernel Level | Operates within the operating system kernel. |

### Integrity checking

MD5 and Tripwire are mentioned in relation to rootkits and file integrity verification.

Integrity checking can help identify unexpected modifications to files by comparing their current state against a previously established reference.

**Tripwire** is a file integrity monitoring tool.

## 4. Hiding Files

Windows provides file attributes that can be used to mark files as hidden.

### Hidden attribute

The `attrib` command can modify file attributes.

Example:

```cmd
attrib +h <file>
```

The `+h` parameter sets the hidden attribute on the specified file.

## 5. Alternate Data Streams (ADS)

Alternate Data Streams are a feature of the NTFS file system.

They allow additional data to be associated with an existing file without appearing as a separate file in ordinary directory listings.

The following examples demonstrate creating and accessing an alternate data stream.

### Writing to an alternate data stream

```cmd
type certguide.zip > readme.txt:certguide.zip
```

This redirects the contents of `certguide.zip` into an alternate data stream associated with `readme.txt`.

### Accessing the alternate data stream

```cmd
start c:\readme.txt:certguide.zip
```

The data is accessed through the associated file and stream name.

## 6. Defensive Considerations

The techniques described above can affect the availability and reliability of forensic evidence.

Important defensive considerations include:

- Monitoring changes to audit policies.
- Forwarding event logs to centralized logging infrastructure.
- Monitoring unexpected log deletions.
- Maintaining file integrity baselines.
- Detecting unexpected hidden files and alternate data streams.
- Monitoring suspicious changes to system components.
- Maintaining evidence outside the potentially compromised host.

## Tools and Commands Summary

| Tool / Command | Purpose |
| --- | --- |
| `auditpol` | Windows auditing policy management |
| Winzapper | Event log manipulation |
| Evidence Eliminator | Removal of system activity traces |
| ELSave | Windows event log management |
| `clearev` | Meterpreter event log clearing |
| MD5 | File hash calculation |
| Tripwire | File integrity monitoring |
| `attrib +h` | Sets the hidden file attribute |
| Alternate Data Streams | Stores additional data associated with an NTFS file |

## References

- [Microsoft Audit Policy Documentation](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/basic-audit-policy-settings)
- [Tripwire](https://www.tripwire.com/)
- [Microsoft NTFS Documentation](https://learn.microsoft.com/en-us/windows-server/storage/file-server/ntfs-overview)
- [Metasploit Framework](https://www.metasploit.com/)

