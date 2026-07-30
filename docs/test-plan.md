# Verification Plan

The final result must include both successful and blocked tests.

| ID | Source | Destination | Expected Result | Status |
|---|---|---|---|---|
| T01 | Admin PC | Network devices through SSH | Allowed | Passed |
| T02 | Staff PC | HTTP service on MONITOR-SERVER | Allowed | Passed |
| T03 | Staff PC | Network-device management | Blocked | Passed |
| T04 | IoT device | Registration server | Allowed | Not tested |
| T05 | IoT device | Admin network | Blocked | Not tested |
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

For every completed test, record:

- source and destination;
- command or Packet Tracer action;
- observed result;
- screenshot or configuration evidence;
- explanation if the result differs from the plan.
