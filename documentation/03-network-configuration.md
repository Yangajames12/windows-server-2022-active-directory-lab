# Windows Server 2022 – Network Configuration

## 1. Objective

Configure Windows Server 2022 with a static IPv4
address to provide consistent network identification
within the lab environment.

## 2. Network Configuration

| Setting | Value |
|---|---|
| Server Name | SERVER01 |
| IP Address | 192.168.10.10 |
| Subnet Mask | 255.255.255.0 |
| Prefix Length | /24 |
| Default Gateway | Not configured |
| DNS Server | Configured during AD DS setup |

## 3. Implementation Steps

1. Opened Network Connections using ncpa.cpl.
2. Accessed Ethernet adapter properties.
3. Selected Internet Protocol Version 4 (TCP/IPv4).
4. Selected manual IP configuration.
5. Entered the static IPv4 address.
6. Applied and saved the configuration.

## 4. Verification Commands

### Check IP configuration

ipconfig /all

Purpose: Displays detailed network configuration,
including IPv4 address, subnet mask and DNS settings.

### Check hostname

hostname

Purpose: Displays the computer's hostname.

### Test TCP/IP connectivity

ping 127.0.0.1

Purpose: Tests the local TCP/IP networking stack
using the loopback address.

## 5. Key Concepts Learned

- IPv4 addressing
- Static IP addressing
- Subnet masks
- Default gateways
- DNS configuration
- Network troubleshooting

## 6. Outcome

Successfully configured the server hostname and
static IPv4 address.

Verified the network configuration using Windows
command-line utilities.

## 7. Skills Practised

- Windows networking
- IPv4 configuration
- Command Prompt
- Network verification
- Basic troubleshooting
