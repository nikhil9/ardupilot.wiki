Version to be used --> [ops1.1](https://github.com/nikhil9/ardupilot/releases/tag/ops1.1)

**Flash instructions:**
 - Download following files from [ops1.1](https://github.com/nikhil9/ardupilot/releases/tag/ops1.1) (make sure to download both files in same directory)
   - arduplane
   - arduplane.px4
 - Feed `arduplane.px4` file to flash

This document only covers relevant advanced config changes made for ops team. For generic setup information, visit [http://ardupilot.org/plane/index.html](http://ardupilot.org/plane/index.html)

1. **Airspeed Sensor MS4525**
    - Bus --> I2C
       - Set `ARSPD_TYPE` to `1`
       - Reboot after param change
    - Bus --> CAN
       - Set `ARSPD_TYPE` to `4`
       - Set `CAN_P1_DRIVER` `1`
       - Set `CAN_D1_PROTOCOL` to `1`
       - Reboot after param change

2. **Camera Settings**
    - **ON-OFF Settings**
      - `CAM_CNTRL_LEVEL = 0` --> No on-off control
      - `CAM_CNTRL_LEVEL = 1` --> No on control, off at RTL
      - `CAM_CNTRL_LEVEL = 2` --> on-off using mavlink cmd, off at RTL
      - **Important**: In case camera is showing reverse behaviour (getting on when off command is send and vice versa) use param CAM_SET_STATE as follows
         - set `CAM_SET_STATE = 1` if camera currently is ON
         - set `CAM_SET_STATE = 0` if camera currently is OFF
    - **Trigger settings**
      - As usual while planning mission
    - **Feedback settings**
      - Connect hotshoe feedback to AUX4 with external pull-up
      - Set `CAM_FEEDBACK_PIN` to `53`
      - Set `CAM_FEEDBACK_POL` to `0`

3. **Advanced Mission settings**
 Idea behind this setup is to avoid repeat coverage of partial grid from previous mission. This mechanism will shift the last passed waypoint to the point where RTL is called. 
Following process should be followed to use this:
    * Set `MIS_ADV_EN = 1` to use this feature. Set `MIS_ADV_EN = 0` to disable this feature.
    * Reboot
    * if RTL is called in mission covering partial grid, last waypoint will be shifted in mission and waypoint number will be stored in `MIS_ADV_LAST_WP` param. when system is ready or next mission, check for param `MIS_ADV_LAST_WP`. In order to send system to this waypoint after takeoff, use following steps.
      * If using mission planner, go to `Action Tab --> Set wp` and set number corresponding to `MIS_ADV_LAST_WP`
      * If using skylink, click on waypoing corresponding to `MIS_ADV_LAST_WP` and fly here. 
    * In case of any doubt, contact me.


