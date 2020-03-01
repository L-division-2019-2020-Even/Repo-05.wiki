# Motor Sizing
  * Forcwe being applied to the motor is vertical  
  * Force= weight * g
  * Torque = Force * radius
  * Approximate weight = 800gram
  * Radius = 20mm
  * Force = 7.84 N
  * Torque = 0.784 N-m = 8 kg-cm
  * Net torque= torque * Factor of saftey(1.5)=
                 12 kg-cm

  Therefore we require a motor with minimum 10  rpm. 

***
# Battery Sizing

  Component|Current Drawn(mA)|Units used|Total Current(mA)
|---|---|---|---|
|Temperature Sensor|20|1|20 
|PIR Sensor|40|4|160
|DC motor|300|1|100 
|Bluetooth module|30 |1|30 
|Sound senosr|5|1|5|
|Display|40|1|40
|LDR sensor|5|3|15|
Speaker|2|1|400
Neopixel LED|60|20|1200
| | | |1970
* Battery Requirement= current drawn * time
                      = 1970 mA * 3hours
                      = 5.9 Ah
* Battery size required is 9-12volts, 5.9 Ah 
