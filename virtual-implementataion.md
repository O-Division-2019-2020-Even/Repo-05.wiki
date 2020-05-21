# Virtual implementation..
# 1. 3D modelling

## * Subsystem 1: Movement unit

![cshape](https://user-images.githubusercontent.com/59927949/79254835-f3e69c80-7ea2-11ea-9562-15e6b50191f8.PNG)

## * Subsystem 2: Sensing unit 

 ![indicate](https://user-images.githubusercontent.com/59927949/79254065-ccdb9b00-7ea1-11ea-9f8e-0e6b3ba1fe00.PNG)


## * Assembly of subsytems


![assembly](https://user-images.githubusercontent.com/59927949/79255631-378dd600-7ea4-11ea-8c65-5b8630f99d46.PNG)

# 2. Electronic circuit diagrams 

## subsystem 1: Movement unit

![dcmotor](https://user-images.githubusercontent.com/59927949/79257284-0b278900-7ea7-11ea-9158-8ad96c78abb6.png)
## subsystem 2: sensing unit 
![ultrasonic](https://user-images.githubusercontent.com/59927949/79257650-90ab3900-7ea7-11ea-9429-5166cd847c8a.PNG)

## subsystem 3: indicating unit

![leds](https://user-images.githubusercontent.com/59927949/79258092-41193d00-7ea8-11ea-819f-f955d87aa7e6.PNG)
#  Flow chart
## subsystem 1: Movement unit
![flowchart_3](https://user-images.githubusercontent.com/59943303/79318746-01446b00-7f25-11ea-9b9c-176d6a37f953.PNG)
## subsystem 2: sensing unit

![obstacle_detction_flowchart](https://user-images.githubusercontent.com/59943303/79318969-584a4000-7f25-11ea-8726-ef46bae649ca.PNG)
## Overall Flowchart:
![flowchart](https://user-images.githubusercontent.com/59927949/79450809-11cb1300-8003-11ea-8b82-c3b90b63c07c.PNG)
![Finalised_flowchart](https://user-images.githubusercontent.com/59943303/82561076-5ad92e80-9b90-11ea-960b-8f037b96117a.PNG)

# Bill of materials
##  subsystem 1: Movement unit
| Part Name|Material used |Specification of part|Quantity required|Fabrication process |
|----------|-------------------------------------------|----------------------|----------------|--------------------|
|Dc geared motor|-|12v,60 rpm|6|-|
|Chassis|foam sheet|26cm * 20cm * 8cm|1|shaping|
|Housing microcontroller| acrylic sheet|26cm * 5cm * 8cm|2|laser cuting|
|  |acrylic sheet|18cm* 5cm* 8cm|2||
|Ultra sonic sensor|-|-|1|-|
|C-shaped legged arm|acrylic sheet|7cm radius|6|laser cutting|
|Relay module|-|2-channel relay module|3|-|
|Shaft|nylon rod|cylindrical shaped|6|lathe maching|
|Nuts and bolts|metal|-|26|fixing pupose|
|Microcontroller|-|arduino megha 2560|1|-|
|Breadboard|-|440pts|1|-|
|Jumper wires|-|male to male and female to male wires|10 each|-|
|Screw terminal |-|-|1|-|
|L clamps|metals|-|24|attaching purpose|
|Motor clamps|metals|-|6|attaching of motors|

## Motor Sizing
### For the application of Land Dwelling Bot.We need 6 DC motors where in 3 DC motors run at a paticular time other three DC motor are stationary .
### Torque required for three DC motor is given by:
## torque=(mgD)/2
### 'm' is the total mass of the Bot=2.8 kg
### 'g' is the acceleration due to gravity=10 metre per seconds square
###  'D' is the diameter of the DC motor=0.05 m
###  Load Torque is given by  =(2.8 * 10 * 0.05)/2=0.7
### By using the chart of DC geared motor specification 
### Rate of Torque at 12v for 0.7 Torque load is given by= Rate RPM at 12 v is 200 rpm
###  As when 200 rpm is dividede into 3 DC motors then approximate rpm for each DC motor = 60 rpm.

# 3D Modelling Link.
https://github.com/O-Division-2019-2020-Even/Repo-05/blob/master/New%20Assembly.iam