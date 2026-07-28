# SSH Management Verification

## Addressing

- `ADMIN-PC`: `192.168.10.10`
- `Staff-pc1`: `192.168.20.22`
- `CORE-SW`: `192.168.10.1`
- `ACCESS-SW1`: `192.168.10.2`
- `ACCESS-SW2`: `192.168.10.3`

## Initial SSH verification

SSH login from `ADMIN-PC` succeeded for all three switches:

    ssh -l netadmin 192.168.10.1
    ssh -l netadmin 192.168.10.2
    ssh -l netadmin 192.168.10.3

The management user entered privileged EXEC mode successfully on each device.

Initial pings to the two access-switch management addresses lost the first
packet while ARP resolution completed. The remaining replies succeeded.

## Staff-access baseline

Before applying a management ACL, `Staff-pc1` could reach the management SVI
on `CORE-SW` and establish an SSH session:

    ping 192.168.10.1
    ssh -l netadmin 192.168.10.1

The ping completed with zero packet loss, and the SSH login reached the
`CORE-SW#` prompt. This confirmed that inter-VLAN routing alone did not prevent
Staff VLAN clients from accessing switch management services.

## Management ACL

The following standard ACL was configured on all three switches:

    ip access-list standard ADMIN-SSH
     permit 192.168.10.0 0.0.0.255
     deny any

The ACL was applied inbound to all VTY lines:

    access-class ADMIN-SSH in

This policy permits SSH management only from the Admin VLAN while leaving
ordinary routed connectivity, such as ICMP, unaffected.

## Post-change verification

From `ADMIN-PC`, SSH access remained successful to all three switches:

    ssh -l netadmin 192.168.10.1
    ssh -l netadmin 192.168.10.2
    ssh -l netadmin 192.168.10.3

From `Staff-pc1`, SSH access to all three switches was blocked:

    ssh -l netadmin 192.168.10.1
    ssh -l netadmin 192.168.10.2
    ssh -l netadmin 192.168.10.3

Packet Tracer returned:

    % Connection refused by remote host

A ping from `Staff-pc1` to `192.168.10.1` still completed with zero packet
loss, confirming that the ACL restricted VTY management access rather than
blocking general inter-VLAN communication.

ACL counters on both access switches recorded matches for the permitted Admin
traffic and the denied Staff traffic.

## Result

Test `T03`, Staff PC to network-device management, passed. SSH management is
restricted to clients sourced from `192.168.10.0/24`.

## Security note

The lab credentials are configured inside the Packet Tracer topology but are
not included in the public configuration snapshots or this verification file.
