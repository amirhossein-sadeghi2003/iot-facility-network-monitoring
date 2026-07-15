# Verification Plan

The final result must include both successful and blocked tests.

| ID | Source | Destination | Expected Result | Status |
|---|---|---|---|---|
| T01 | Admin PC | Network devices through SSH | Allowed | Not tested |
| T02 | Staff PC | Approved services | Allowed | Not tested |
| T03 | Staff PC | Network-device management | Blocked | Not tested |
| T04 | IoT device | Registration server | Allowed | Not tested |
| T05 | IoT device | Admin network | Blocked | Not tested |
| T06 | Guest client | Staff network | Blocked | Not tested |
| T07 | Guest client | IoT network | Blocked | Not tested |
| T08 | Network device | Monitoring server | Allowed | Not tested |
| T09 | Triggered sensor | Configured actuator | Expected action occurs | Not tested |

For every completed test, record:

- source and destination;
- command or Packet Tracer action;
- observed result;
- screenshot or configuration evidence;
- explanation if the result differs from the plan.
