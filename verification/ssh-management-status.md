# SSH Management Verification

## Addressing

- `ADMIN-PC`: `192.168.10.10`
- `CORE-SW`: `192.168.10.1`
- `ACCESS-SW1`: `192.168.10.2`
- `ACCESS-SW2`: `192.168.10.3`

## Verified

SSH login from `ADMIN-PC` succeeded for all three switches:

    ssh -l netadmin 192.168.10.1
    ssh -l netadmin 192.168.10.2
    ssh -l netadmin 192.168.10.3

The management user entered privileged EXEC mode successfully on each device.

Initial pings to the two access-switch management addresses lost the first
packet while ARP resolution completed. The remaining replies succeeded.

## Security note

The lab credentials are configured inside the Packet Tracer topology but are
not included in the public configuration snapshots.
