# IP Addressing Plan

| VLAN | Name | Network | Default Gateway | Addressing |
|---:|---|---|---|---|
| 10 | ADMIN | `192.168.10.0/24` | `192.168.10.1` | DHCP with reserved admin addresses |
| 20 | STAFF | `192.168.20.0/24` | `192.168.20.1` | DHCP |
| 30 | IOT | `192.168.30.0/24` | `192.168.30.1` | DHCP or static where required |
| 40 | GUEST | `192.168.40.0/24` | `192.168.40.1` | DHCP |
| 50 | SERVICES | `192.168.50.0/24` | `192.168.50.1` | Static |

## Planned Static Addresses

| Device | Address |
|---|---|
| IoT registration server | `192.168.50.10` |
| Monitoring and Syslog server | `192.168.50.20` |
| Network administration PC | `192.168.10.10` |
| ACCESS-SW1 management SVI | `192.168.10.2` |
| ACCESS-SW2 management SVI | `192.168.10.3` |

These addresses are implemented in the current Packet Tracer topology.
