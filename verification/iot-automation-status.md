# IoT Automation Verification

## Verified

- Temperature-based cooling rules were created and tested.
- The temperature sensor and cooling fan were placed inside `Main Wiring Closet`.
- The temperature sensor correctly reads the physical environment temperature after the placement and environment correction.
- Motion detection successfully turns the security light on.
- Clearing motion successfully turns the security light off.
- All six IoT devices receive VLAN 30 addresses and register with the IoT server.
- The smoke test source increases the smoke detector level inside `SMOKE-TEST-ROOM`.
- A smoke level above `10` successfully turns the fire alarm on.
- After the smoke source is stopped and the environment progresses in Realtime mode, a smoke level below `5` successfully turns the fire alarm off.

## Automation Thresholds

- `TEMP-SENSOR Temperature > 25 °C` → `COOLING-FAN High`
- `TEMP-SENSOR Temperature < 22 °C` → `COOLING-FAN Off`
- `MOTION-SENSOR On = true` → `SECURITY-LIGHT On`
- `MOTION-SENSOR On = false` → `SECURITY-LIGHT Off`
- `SMOKE-SENSOR Level > 10` → `FIRE-ALARM On`
- `SMOKE-SENSOR Level < 5` → `FIRE-ALARM Off`
