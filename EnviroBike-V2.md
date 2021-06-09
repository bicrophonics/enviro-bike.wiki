**New GPS**

requires a change in the config.json file currently for USB-GPS dongle: 
      “gps_device”:”_dev_ttyUSB0”,
      “gps_baud”:”4800”,

for new on-board GPS-module: 
      “gps_device”:”_dev_serial0”,
      “gps_baud”:”115200”,

**sound**

as long as the internal output has to be used, note that the output must be kept within ±0.5 or clipping will occur 
so not ±1.0 as usual
I noticed this both in pd and Audacity
(just another reason to switch to the USB sound card asap) 

**LEDs & Button 1. Power**

to boot: hold until LEDs come on
LED will blink fast red until RPi has fully booted
LED constant blue during normal operation
LED can be made to blink red once from a pd patch (see below) shutdown: hold until LED starts blinking red, then release
**2. LED close to GPS module**
blinks once a second while the module is still searching
blinks once every 8s once a lock has been achieved

**3. LED on Teensy**

toggles for every PM data packet received, so typically once per second 
**start script**
the start script in ~/sonic-environment has the following changes since the Mag Boxes - calls env_combo_MBRO.py instead of env_combo_OLD.py 

**pd**

to send a signal towards the Teensy write a changing value to _tmp_pd_state.txt
here’s a screenshot how this can be implemented, taken from MoSo_Christian_feedback.pd 
note that this currently only makes the power LED blink from blue to red briefly 
**signal flow**
GPS and PM data are now merged on the Teensy, then sent via the UART to the RPi
All data is received by gps.lua then forwarded to swamp_env for zone processing
Also forwarded to env_combo_MBRO.py which takes care of logging and forwarding to pd via OSC 
(this could actually be done by swamp too, so Python could be ditched. I didn’t want to change to much at once though) 

**PM sensor**

this is now hot-pluggable 

**Powerbank**

seems totally good for a whole day of operation after a week of working with it 

