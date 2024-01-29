## Given
. Diameter of the hole = 5mm=0.5cm

. Radius of the hole = 2.5mm=0.25cm

. density of the acrylic sheet = 1.15gcm^-3

. density of the foam sheet = 0.015gcm^-3

. Mass of the two Servo motor = 36*2=72g 

. density of the plywood = 0.4gcm^-3  
       
. Length of the acrylic sheet = 457.2mm=45.72cm

. Breadth of the acrylic sheet = 304.8mm=30.48cm

. thickness of the acrylic sheet = 4mm=0.4cm

. Thickness of the window 20mm=2cm

. length of the window = 457.2mm=45.72cm

. Breadth if the window = 304.8mm=30.48cm

. Speed of the Servo motor = 180rpm

. Length pf the foam sheet = 318.4mm=31.84cm

. Breadth of the foam sheet = 318.4mm=31.48cm

. Thickness of the foam sheet = 2.5mm=0.25cm

## Calculation of acrylic sheet

l=45cm

w=30cm

h=0.4cm

Volume

v=l * w * h

v=45 * 30 * 0.4

v=540cm^3

Mass

m=Density*volume

m=1.15 * 540

m=621g

## Calculation of plywood

l=45cm

w=30cm

h=2cm

Volume

v=l * w * h

v=45 * 30 * 2

v=2700cm^3

Mass

m=Density*volume

m=0.4*2700 

m=1080g

## Calculation of foam sheet
V=l * b * h

V=31*20*0.25

V=155cm^3

Mass

m=Density * Volume

m=0.015 * 318cm^3

m=2.325g

## Total mass
TM=mass of acrylic sheet + mass of foam sheet + mass of the plywood + two Servo motor

TM=621+1080+2.325+72

TM=1775.3g

TM=1.7753kg
  
## Force Calculation

F=μk * m * g

F=0.4 * 1.7753 * 9.8

F=6.9591kgms⁻¹

F=6.9591 * 9.806

F=68N

Torque

T=F*r

T=68 * 0.25

T=1.7Nm

Considering Safety factor = 1.7 * 1.5
                          =2.5kg/cm

Corresponding each motor rpm = 180rpm

## Adaptor calculation
|Components|quantity|Voltage|Current|Total Current|
|----------|--------|--------|------|---------|
|Arduino mega|1|12 V|320mA|0.38A|
|Servo motor 180rpm|2|12 V|400mA|0.40A|

## Power
Total Current=0.78A

Power=V * I

Power=12*0.78

|Power=9W|
|---|



