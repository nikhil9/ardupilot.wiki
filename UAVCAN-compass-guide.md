**Instructions:**
- Flash copter firmware 3.5.2 or later
- Set `CAN_P1_DRIVER` `1`
- Set `CAN_D1_PROTOCOL` to `1`
- Reboot
- Set compass orientation with param `COMPASS_ORIENT2`
- Reboot
- Calibrate
- Compass values can be seen with mavlink msg `Scaled IMU 2`
- Mission planner status tab shows values under `mag2` prefix
