# Hospital Network – Cisco Packet Tracer

This project demonstrates the design and configuration of a hospital network using Cisco Packet Tracer.

The hospital network is divided into multiple departments using VLSM subnetting. It includes routing, DHCP, DNS, and web services.

![Hospital Network Topology](screenshots/hospital-network-topology.png)

## Network Departments

The main network `192.168.10.0/24` is divided into three subnets.

### Radiology Department

- Required hosts: 60
- Network address: `192.168.10.0/26`
- Subnet mask: `255.255.255.192`
- Default gateway: `192.168.10.1`
- First usable IP: `192.168.10.1`
- Last usable IP: `192.168.10.62`
- Broadcast address: `192.168.10.63`

### Outpatient Clinics

- Required hosts: 30
- Network address: `192.168.10.64/27`
- Subnet mask: `255.255.255.224`
- Default gateway: `192.168.10.65`
- First usable IP: `192.168.10.65`
- Last usable IP: `192.168.10.94`
- Broadcast address: `192.168.10.95`

### Administration Department

- Required hosts: 10
- Network address: `192.168.10.96/28`
- Subnet mask: `255.255.255.240`
- Default gateway: `192.168.10.97`
- First usable IP: `192.168.10.97`
- Last usable IP: `192.168.10.110`
- Broadcast address: `192.168.10.111`

## Servers

The Administration Department contains the network servers:

| Server | IP Address |
|---|---|
| DNS Server | `192.168.10.98` |
| Web Server | `192.168.10.99` |
| DHCP Server | `192.168.10.100` |

## Network Devices

- 1 Cisco 2911 Router
- 3 Cisco 2960 Switches
- Desktop computers
- Laptops
- DHCP Server
- DNS Server
- Web Server

## Features

- VLSM subnetting
- Multiple hospital departments
- Centralised routing
- Automatic IP addressing using DHCP
- DNS name resolution
- Internal web server
- Communication between different subnets
- ICMP connectivity testing

## IP Addressing Summary

| Department | Network | Subnet Mask | Gateway |
|---|---|---|---|
| Radiology | `192.168.10.0/26` | `255.255.255.192` | `192.168.10.1` |
| Outpatient Clinics | `192.168.10.64/27` | `255.255.255.224` | `192.168.10.65` |
| Administration | `192.168.10.96/28` | `255.255.255.240` | `192.168.10.97` |

## How to Open the Project

1. Install Cisco Packet Tracer.
2. Download `Hospital-Network.pkt`.
3. Open Cisco Packet Tracer.
4. Select **File → Open**.
5. Open the downloaded `.pkt` file.
6. Use the `ping` command or Simulation Mode to test connectivity.

## Testing

Connectivity can be tested between devices in different departments using:

```text
ping 192.168.10.98
