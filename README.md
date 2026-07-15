# IoT Facility Network Monitoring

> Work in progress — Cisco Packet Tracer project

I am building a segmented network for a small technical facility with administrative users, staff devices, guests, IoT sensors, and centralized monitoring services.

The goal is to design a smaller operational network focused on IoT segmentation, access control, device monitoring, and documented verification rather than reproducing my previous campus network project.

## Planned Architecture

```mermaid
flowchart LR
    ADMIN[Admin VLAN 10]
    STAFF[Staff VLAN 20]
    GUEST[Guest VLAN 40]
    DEV[IoT Sensors and Actuators]

    GW[Layer 3 Gateway]
    IOT[IoT VLAN 30]
    REG[IoT Registration Server]
    MON[Monitoring Services]

    ADMIN --> GW
    STAFF --> GW
    GUEST --> GW
    DEV --> IOT
    IOT --> GW
    IOT --> REG
    GW --> MON
```

## Project Goals

- Separate administrative, staff, guest, and IoT traffic.
- Provide DHCP and inter-VLAN connectivity where required.
- Restrict unnecessary access with ACLs.
- Allow administrative access to network devices through SSH.
- Register and monitor IoT devices.
- Centralize timestamps and event logs where Packet Tracer support allows.
- Verify both permitted and blocked traffic with documented tests.

## Planned Network Segments

| VLAN | Name | Subnet | Purpose |
|---:|---|---|---|
| 10 | ADMIN | `192.168.10.0/24` | Network administration |
| 20 | STAFF | `192.168.20.0/24` | Internal employee devices |
| 30 | IOT | `192.168.30.0/24` | Sensors and actuators |
| 40 | GUEST | `192.168.40.0/24` | Isolated guest access |
| 50 | SERVICES | `192.168.50.0/24` | Registration and monitoring services |

## Planned Security Policy

- Admin devices may manage network equipment.
- Staff devices may access approved internal services.
- IoT devices may communicate with required registration and monitoring services.
- Guest devices must not reach administrative, staff, service, or IoT networks.
- Unused switch ports will be disabled or assigned to an unused VLAN.
- Access rules will be checked with both successful and blocked test cases.

## Repository Structure

```text
assets/          Topology and verification screenshots
docs/            Design, addressing, and test plans
packet-tracer/   Packet Tracer project files
verification/    Final test records and evidence
```

## Current Status

The project is currently in the planning and topology-design stage.

The first implementation milestone will be a working VLAN and trunk configuration with verified addressing. Screenshots and configuration evidence will be added only after the corresponding features work.
