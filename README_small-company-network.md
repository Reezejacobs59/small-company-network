# Small Company Wired & Wireless Network Lab

A small-business network built in **Cisco Packet Tracer**, combining wired and wireless devices behind a company router with a simulated ISP connection.

## Overview

The network models a typical small office: staff computers and a server on a switch, a router providing the connection to an ISP, and a wireless access point so mobile devices can join the same LAN.

## Topology

| Component | Details |
|---|---|
| Company router | Cisco 2811 (`Company router1`), LAN address `192.168.0.1/22` |
| ISP router | Cisco 2811 (`ISP router1`), address `200.1.1.1/22` |
| Router-to-router link | FastEthernet (Fa0/1 on the company router to Fa0/0 on the ISP router) |
| Core switch | Connects the router (Fa0/10), access point (Fa0/9), and all wired hosts |
| Wired hosts | 4 desktop PCs (PC0 to PC3), 3 laptops (Laptop0 to Laptop2) |
| Server | Server-PT at `192.168.1.1/22` |
| Wireless | Access Point-PT serving a tablet (Tablet PC0) and a smartphone (Smartphone0) |

## What this project demonstrates

- Connecting a LAN to a simulated ISP through a router
- Using a **/22 subnet** (`255.255.252.0`) so the LAN has room for more hosts than a /24, which is why the router (`192.168.0.1`) and server (`192.168.1.1`) sit in the same network
- Mixing **wired and wireless** clients on one network using an access point
- Cabling a switch port by port (Fa0/1 to Fa0/10) and checking link status lights

## Tools

- Cisco Packet Tracer

## How to open it

1. Open the `.pkt` file in Cisco Packet Tracer.
2. Use the PCs' Command Prompt to run `ping` between devices, the server, and the router.

## Screenshot

Add your topology screenshot here: `![Topology](images/small-company-network.png)`

## Author

Baden Reece Jacobs
