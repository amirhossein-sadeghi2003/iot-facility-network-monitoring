# IoT Facility Network Monitoring

Cisco Packet Tracer implementation of a segmented facility network with IoT devices, wireless access, centralized services, sensor-to-actuator automation, and restricted SSH management.

The project models a small technical facility rather than a large campus network. Its main focus is separating user and device traffic, connecting IoT sensors through a registration server, verifying automated responses, and documenting both permitted and blocked access.

![Logical network topology](assets/logical-topology.png)

*Logical topology showing the core and access switching layers, VLAN-based endpoints, wireless access points, servers, sensors, and actuators.*

## Implemented Network

The current topology includes:

- one Cisco 3560 multilayer core switch;
- two Cisco 2960 access switches;
- trunk links carrying VLANs 10, 20, 30, 40, and 50;
- inter-VLAN routing through switched virtual interfaces on the core switch;
- DHCP pools for Admin, Staff, IoT, and Guest clients;
- separate wireless access for IoT and Guest devices;
- an IoT registration server and a monitoring server receiving Syslog from `CORE-SW`;
- local SSH management on all three switches;
- an SSH access policy that permits management only from the Admin VLAN.

## Network Segments

| VLAN | Name | Subnet | Purpose |
|---:|---|---|---|
| 10 | ADMIN | `192.168.10.0/24` | Administrative clients and network management |
| 20 | STAFF | `192.168.20.0/24` | Internal staff devices |
| 30 | IOT | `192.168.30.0/24` | Wireless sensors and actuators |
| 40 | GUEST | `192.168.40.0/24` | Guest wireless clients |
| 50 | SERVICES | `192.168.50.0/24` | IoT registration and monitoring services |

The core switch provides the default gateway for each VLAN using the `.1` address of the corresponding subnet.

## IoT Monitoring and Automation

The IoT devices connect through `IOT-AP` and register with the server in the Services VLAN.

![IoT monitoring topology](assets/iot-monitoring-topology.png)

*IoT subsystem containing the registration server, wireless sensors, and automated actuators.*

The implemented automation rules are:

| Sensor condition | Automated action |
|---|---|
| Temperature rises above `25°C` | Cooling fan changes to `High` |
| Temperature falls below `22°C` | Cooling fan turns `Off` |
| Motion is detected | Security light turns `On` |
| Motion is no longer detected | Security light turns `Off` |
| Smoke level rises above `10` | Fire alarm turns `On` |
| Smoke level falls below `5` | Fire alarm turns `Off` |

Different activation and deactivation thresholds are used for the temperature and smoke rules to avoid rapid state changes near a single threshold.

The smoke scenario was tested inside a dedicated physical environment using an Old Car as a controllable smoke source. The alarm activated when the smoke level exceeded the configured threshold and returned to the off state after the source was disabled and the smoke level decreased.

## SSH Management Security

Management addresses are assigned in the Admin VLAN:

| Device | Management address |
|---|---|
| `CORE-SW` | `192.168.10.1` |
| `ACCESS-SW1` | `192.168.10.2` |
| `ACCESS-SW2` | `192.168.10.3` |
| `ADMIN-PC` | `192.168.10.10` |

SSH version 2 and local authentication are enabled on all three switches.

A standard ACL named `ADMIN-SSH` is applied inbound to the VTY lines:

```text
ip access-list standard ADMIN-SSH
 permit 192.168.10.0 0.0.0.255
 deny any
```

Verification confirmed that:

- `ADMIN-PC` could establish SSH sessions with all three switches;
- a Staff VLAN client could initially access switch management before the ACL was applied;
- after applying the ACL, Staff SSH attempts were refused on all three switches;
- normal ICMP connectivity remained available, confirming that the policy restricted VTY management rather than general routed traffic.

Lab usernames and passwords are intentionally omitted from the public configuration snapshots and documentation.

## Verification Status

All entries in the verification plan have been evaluated.

Verified results include:

- Admin SSH access to all three switches and blocked Staff SSH management;
- Staff access to the approved HTTP service on `MONITOR-SERVER`;
- IoT device registration and telemetry visibility on `IOT-SERVER`;
- runtime blocking of IoT-to-Admin traffic;
- runtime blocking of Guest access to the Staff and IoT networks;
- Syslog delivery from `CORE-SW` to `MONITOR-SERVER`, retained after saving and reopening the project;
- smoke-triggered fire-alarm activation and clearing.

The IoT and Guest ACL policies behaved correctly during runtime, but Packet
Tracer `9.0.0.0810` did not retain their `ip access-group` bindings after the
project was saved, closed, and reopened. Those tests are therefore recorded as
`Runtime verified; not persistent`, rather than fully passed.

Detailed methods, observed results, limitations, and evidence images are available
in [`docs/test-plan.md`](docs/test-plan.md).

## Repository Structure

```text
assets/          Logical topology and IoT subsystem screenshots
configs/         Public-safe switch and IoT configuration snapshots
docs/            Addressing information, design notes, and verification plan
packet-tracer/   Cisco Packet Tracer project file
verification/    Recorded implementation and test evidence
```

## Current Limitations and Next Steps

This repository is a completed Packet Tracer lab prototype with several explicit
simulation and test limitations:

- Packet Tracer `9.0.0.0810` retains the extended ACL definitions but removes their
  SVI `ip access-group` bindings after Save/Reopen, so persistent enforcement for
  T05, T06, and T07 is not demonstrated;
- T02 verifies Staff HTTP reachability only; selective Staff-to-Services filtering
  remains unimplemented;
- centralized logging has been verified from `CORE-SW`, but not from both access
  switches or under server failure, packet loss, high event volume, or long-term
  retention;
- IoT reconnect behavior after a wireless interruption or server restart has not
  been tested;
- unused switch-port hardening remains outside the current scope.

Useful follow-up work would be to reproduce the ACL policies on a platform that
preserves SVI bindings, extend Syslog coverage to the access switches, and test
IoT reconnect and recovery behavior.

The simulation file is available at:

```text
packet-tracer/iot-facility-network-v1.pkt
```
