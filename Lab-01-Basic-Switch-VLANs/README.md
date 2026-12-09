# Lab 1: Basic Switch Configuration and VLANs

## Objective
Configure a Cisco 2960 switch, create VLANs, assign access ports, and observe how VLANs separate network traffic.

## Topology
- 1 Cisco 2960 switch
- 2 PCs
- PC0 connected to Fa0/1
- PC1 connected to Fa0/2

## VLAN Configuration

| VLAN | Name | Switch Port |
|---|---|---|
| 10 | SALES | Fa0/1 |
| 20 | IT | Fa0/2 |

## IP Addressing

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.10.10 | 255.255.255.0 |
| PC1 | 192.168.20.10 | 255.255.255.0 |

## Verification
- Created VLAN 10 and VLAN 20.
- Configured Fa0/1 and Fa0/2 as access ports.
- Saved the switch configuration.
- Verified VLAN membership using `show vlan brief`.
- PC0 pinged its own IP address successfully.
- PC0 ping to PC1 failed, as expected, because the PCs are in different VLANs and no inter-VLAN routing is configured.

## What I Learned
VLANs logically separate devices into different Layer 2 broadcast domains. Devices in different VLANs require a Layer 3 device, such as a router or Layer 3 switch, to communicate.

## Tools
Cisco Packet Tracer

## Status
Completed
