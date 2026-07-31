# Verification Plan

The final result must include both successful and blocked tests.

| ID | Source | Destination | Expected Result | Status |
|---|---|---|---|---|
| T01 | Admin PC | Network devices through SSH | Allowed | Passed |
| T02 | Staff PC | HTTP service on MONITOR-SERVER | Allowed | Passed |
| T03 | Staff PC | Network-device management | Blocked | Passed |
| T04 | IoT device | Registration server | Allowed | Passed |
| T05 | IoT device | Admin network | Blocked | Failed |
| T06 | Guest client | Staff network | Blocked | Not tested |
| T07 | Guest client | IoT network | Blocked | Not tested |
| T08 | Network device | Monitoring server | Allowed | Not tested |
| T09 | Triggered sensor | Configured actuator | Expected action occurs | Not tested |

## T02 Verification Evidence

- Source: `Staff-pc1` in VLAN 20
- Source address: `192.168.20.22`
- Destination: `MONITOR-SERVER`
- Destination address: `192.168.50.20`
- Service: HTTP
- Test method: Open `http://192.168.50.20` in the Packet Tracer web browser
- Observed result: The server web page loaded successfully
- Result: Passed

## T02 Scope and Limitation

The test confirms that `Staff-pc1` can access the approved HTTP service on
`MONITOR-SERVER`.

During evaluation, an extended ACL was tested on `Vlan20` and on the Staff access
port to allow HTTP and HTTPS while blocking other traffic to VLAN 50. In this
Packet Tracer file, the SVI ACL binding was not retained after saving and reopening
the file, while the port ACL did not affect traffic or increment its counters.

The experimental ACL configurations were removed, and the Packet Tracer file was
restored to the last known-good committed version. Therefore, T02 is marked Passed
only for approved HTTP reachability. Selective Staff-to-Services filtering remains
unimplemented and unverified.

## T04 Verification Evidence

- Source: `TEMP-SENSOR` in VLAN 30
- Source address: `192.168.30.23`
- Default gateway: `192.168.30.1`
- Destination: `IOT-SERVER`
- Destination address: `192.168.50.10`
- Service: IoT Registration Server
- Test method: Open the IoT Server device page from `Admin-pc`
- Observed result: `TEMP-SENSOR` appeared online in the registered-device list
- Telemetry evidence: The server displayed the current temperature value
- Result: Passed

## T04 Scope

The test confirms that `TEMP-SENSOR` can reach the registration server across
VLANs, register successfully, and publish its current state to the server.

The test does not verify reconnect behavior after a wireless interruption, device
re-registration after a server restart, or access restrictions from VLAN 30 to
other network segments.

## T05 Verification Evidence

- Source: `TEMP-SENSOR` in VLAN 30
- Source address: `192.168.30.23`
- Destination: `Admin-pc` in VLAN 10
- Protocol: ICMP
- Expected result: Blocked
- Baseline result: The PDU completed successfully
- Observed result after reopening the saved file: The PDU completed successfully
- Result: Failed

## T05 Scope and Limitation

The test confirms that the current persistent Packet Tracer configuration does not
isolate VLAN 30 from VLAN 10.

An extended ACL was tested on `Vlan30`. It blocked traffic from the IoT VLAN to the
Admin VLAN while still allowing traffic to `IOT-SERVER`, and the ACL counters
confirmed both deny and permit matches. However, after saving and reopening the
Packet Tracer file, the ACL definition remained while its SVI binding was removed.
Traffic from `TEMP-SENSOR` to `Admin-pc` was therefore allowed again.

The experimental configuration was removed by restoring the committed Packet
Tracer file. IoT-to-Admin isolation remains unimplemented and T05 is recorded as
Failed rather than Passed.

For every completed test, record:

- source and destination;
- command or Packet Tracer action;
- observed result;
- screenshot or configuration evidence;
- explanation if the result differs from the plan.
