# Verification Plan

The final result must include both successful and blocked tests.

| ID | Source | Destination | Expected Result | Status |
|---|---|---|---|---|
| T01 | Admin PC | Network devices through SSH | Allowed | Passed |
| T02 | Staff PC | HTTP service on MONITOR-SERVER | Allowed | Passed |
| T03 | Staff PC | Network-device management | Blocked | Passed |
| T04 | IoT device | Registration server | Allowed | Passed |
| T05 | IoT device | Admin network | Blocked | Runtime verified; not persistent |
| T06 | Guest client | Staff network | Blocked | Runtime verified; not persistent |
| T07 | Guest client | IoT network | Blocked | Runtime verified; not persistent |
| T08 | Network device | Monitoring server | Allowed | Passed |
| T09 | Triggered sensor | Configured actuator | Expected action occurs | Passed |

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
- Runtime test method: Apply `IOT-ADMIN-BLOCK` inbound on `Vlan30` and send a Simple PDU
- Runtime result: The PDU was blocked
- Regression test: `TEMP-SENSOR` could still reach `IOT-SERVER`
- ACL evidence: The deny entry recorded 7 matches and the permit entry recorded 183 matches
- Persistence result: After saving and reopening the file, the PDU completed successfully
- Result: Runtime behavior verified; persistent enforcement not demonstrated

## T06 Verification Evidence

- Source: `Guest-laptop` in VLAN 40
- Source address: `192.168.40.21`
- Destination: `Staff-pc1` in VLAN 20
- Protocol: ICMP
- Expected result: Blocked
- Runtime test method: Apply `GUEST-ISOLATION` inbound on `Vlan40` and send a Simple PDU
- Runtime result: The PDU was blocked
- Persistence result: After saving and reopening the file, the PDU completed successfully
- Result: Runtime behavior verified; persistent enforcement not demonstrated

## T07 Verification Evidence

- Source: `Guest-laptop` in VLAN 40
- Source address: `192.168.40.21`
- Destination: `TEMP-SENSOR` in VLAN 30
- Destination address: `192.168.30.23`
- Protocol: ICMP
- Expected result: Blocked
- Runtime test method: Apply `GUEST-ISOLATION` inbound on `Vlan40` and send a Simple PDU
- Runtime result: The PDU was blocked
- Regression test: `Guest-laptop` could still reach its gateway at `192.168.40.1`
- Persistence result: After saving and reopening the file, the PDU completed successfully
- Result: Runtime behavior verified; persistent enforcement not demonstrated

## T08 Verification Evidence

- Source: `CORE-SW`
- Source address: `192.168.50.1` on `Vlan50`
- Destination: `MONITOR-SERVER`
- Destination address: `192.168.50.20`
- Service: Syslog over UDP port 514
- Baseline: The Syslog service was enabled, but the server message table was empty
- Connectivity test: `CORE-SW` successfully reached `192.168.50.20` with ICMP
- Configuration: `logging 192.168.50.20`
- Observed result: `MONITOR-SERVER` received messages from `192.168.50.1`
- Message evidence: `%SYS-5-CONFIG_I` and `%SYS-6-LOGGINGHOST_STARTSTOP`
- Persistence test: Save the switch configuration and Packet Tracer project, close the project, and reopen it
- Persistence result: `show running-config | include logging` still displayed `logging 192.168.50.20`
- Result: Passed

## T08 Scope

The test confirms that `CORE-SW` can send operational Syslog messages across VLAN
50 to the monitoring server and that the remote logging destination remains
configured after saving and reopening the Packet Tracer project.

The test does not evaluate message delivery under packet loss, server failure,
high event volume, or long-term log retention.

## T09 Verification Evidence

- Sensor: `SMOKE-SENSOR`
- Actuator: `FIRE-ALARM`
- Trigger condition: Smoke level greater than `10`
- Expected action: Set `FIRE-ALARM` to On
- Clear condition: Smoke level less than `5`
- Expected action: Set `FIRE-ALARM` to Off
- Test method: Manually change the smoke level and observe the actuator state
- Trigger result: The fire alarm turned on when the smoke level exceeded `10`
- Clear result: The fire alarm turned off when the smoke level dropped below `5`
- Result: Passed

### T09 Evidence Images

The first image shows the enabled automation conditions. The second image shows
the registered IoT devices and their current status.

![T09 automation conditions](images/test-evidence/t09-automation-conditions.png)

![T09 IoT device status](images/test-evidence/t09-iot-device-status.png)

## T09 Scope

The test confirms that the configured smoke thresholds control the fire alarm in
both directions. It does not measure response latency, repeated-trigger behavior,
or recovery after an IoT server or wireless interruption.

## SVI ACL Persistence Limitation

These tests were performed with Cisco Packet Tracer `9.0.0.0810`.

The extended ACL definitions were retained in both the running configuration and
startup configuration. During runtime, the ACLs correctly blocked the restricted
traffic and preserved the required permitted connectivity.

However, after saving, closing, and reopening the Packet Tracer project, the
`ip access-group` binding was no longer present under the affected SVI. The ACL
definition remained, but it was no longer attached to `Vlan30` or `Vlan40`.

This behavior was reproduced independently with the IoT and Guest VLAN policies.
Therefore, T05, T06, and T07 record verified runtime behavior while clearly
separating it from persistent enforcement in the saved simulator file.

The experimental ACL configurations were removed by restoring the committed
Packet Tracer file.

For every completed test, record:

- source and destination;
- command or Packet Tracer action;
- observed result;
- screenshot or configuration evidence;
- explanation if the result differs from the plan.
