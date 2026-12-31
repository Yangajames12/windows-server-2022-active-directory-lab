# Windows Server 2022 - Troubleshooting Guide

## 1. Objective

Document common Windows Server networking,
Active Directory and infrastructure troubleshooting
commands and procedures.

## 2. Network Troubleshooting Commands

### ipconfig /all

Purpose:
Displays detailed network configuration,
including IP address, subnet mask, default
gateway and DNS servers.

### ping

Purpose:
Tests network connectivity and measures
response time.

Example:

ping 192.168.10.10

### nslookup

Purpose:
Queries DNS servers to resolve domain names
into IP addresses.

Example:

nslookup corp.example.com

### hostname

Purpose:
Displays the computer's hostname.

### tracert

Purpose:
Displays the route packets take to reach
a destination.

Example:

tracert 8.8.8.8

## 3. Active Directory Troubleshooting

### dcdiag

Purpose:
Performs diagnostic tests on a Domain Controller.

### nltest

Purpose:
Provides information about domain
relationships and Domain Controller discovery.

Example:

nltest /dsgetdc:corp.example.com

### Get-Service

Purpose:
Checks Windows service status.

Example:

Get-Service NTDS,DNS,Netlogon,KDC

## 4. Common Troubleshooting Scenarios

### Scenario 1: No Network Connectivity

Investigation:
- Check network adapter status.
- Verify IP configuration.
- Check subnet mask.
- Verify default gateway where applicable.
- Test connectivity using ping.

### Scenario 2: DNS Resolution Failure

Investigation:
- Check configured DNS server.
- Run nslookup.
- Verify DNS service status.
- Check DNS records.

### Scenario 3: Domain Controller Discovery Failure

Investigation:
- Verify network connectivity.
- Check DNS configuration.
- Verify Active Directory services.
- Run nltest.
- Run dcdiag.

## 5. Troubleshooting Methodology

1. Identify the problem.
2. Gather information.
3. Establish the scope of the issue.
4. Identify possible causes.
5. Test potential solutions.
6. Implement the appropriate fix.
7. Verify the resolution.
8. Document the findings.

## 6. Skills Developed

- Windows Server troubleshooting
- Network diagnostics
- DNS investigation
- Active Directory diagnostics
- PowerShell administration
- Technical documentation
