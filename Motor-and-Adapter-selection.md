# 7.1 MOTOR SIZING CALCULATIONS
## 7.1.1 ROTATING BIN MOTOR CALCULATIONS:
* Mass of the hexagon base plate = 1.19 * 57.6 = 68.544 gms
* Mass of the outer hexagon walls = 1.19 * 160 = 190.4 gms
* Mass of the nylon central core = 1.15 * 131.3 = 151 gms
* Max payload waste weight = 150 gms
* Total operational mass = 68.544 + 190.4 + 151 + 150 = 560 gms
* Total operational force = 0.56 * 9.81 = 5.49 N
* Maximum radius of the hexagonal structure = 85 mm
* Static torque due to extreme unbalanced payload = 0.150 * 9.81 * 85 = 125 N-mm
* Dynamic acceleration torque required for Geneva wheel indexing = 134 N-mm
* Total net running torque required = 125 + 134 = 259 N-mm
* TOTAL TORQUE (INCLUDING F.O.S = 1.5) = 259 * 1.5 = 388.5 N-mm

THEREFORE: THE MOTOR SELECTED IS A NEMA-17 STEPPER MOTOR WHICH
PRODUCES A HOLDING TORQUE OF 4.2 KG-CM (420 N-mm) AND HAS A CURRENT
RATING OF 1.2A.
## DROP FLAP SERVO MOTOR CALCULATIONS:
* Total mass of the drop flap and payload to be lifted = 200 gms
* Total weight force = 0.2 * 9.81 = 1.96 N
* Torque required at structural pivot arm axis = 115 N-mm (1.17 kg-cm)
* TOTAL TORQUE (INCLUDING F.O.S = 1.5) = 1.17 * 1.5 = 1.75 kg-cm

THEREFORE: THE MOTOR SELECTED IS AN MG995R HIGH-TORQUE SERVO MOTOR
WHICH CAN PRODUCE A TORQUE OF 10 KG-CM AND HAS A PEAK STALL CURRENT
RATING OF 1.2A.

# 7.2 ADAPTER CALCULATIONS:
* Stepper Motor Peak Current = 1.20 A
* Servo Motor Peak Stall Current = 1.20 A
* ESP32 Logic and Sensor Rail Current = 0.30 A
* Total Combined Peak Current System Draw = 1.20 + 1.20 + 0.30 = 2.70 A
* Applying a 25% safety headroom calculation = 2.70 * 1.25 = 3.375 A
* Total Peak Power Operating Wattage Value = 12V * 2.70A = 32.4W

BASED ON THE POWER VALUE CALCULATIONS, A 12V-4A ADAPTER IS SUITABLE TO
RUN THE MOTORS AND LOGIC SYSTEM SIMULTANEOUSLY.