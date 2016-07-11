Here we define the classes and functions that we'll be using in the project.
You know, if you have any suggestion, just post an issue!

##DiffRobot##
Inputs: 

1. port address of left motor - default: OUTPUT_A
2. port address of right motor - default: OUTPUT_B
3. diameter of the wheels
4. distance between wheels

Methods:
- go_forwards()
- go_forwards(distance)
- go_backwards()
- go_backwards(distance)
- turn_right(angle)
- turn_left(angle)
- move([distance, angle])

##EXPLOR3R##
Child class of DiffRobot.
Set diameter of the wheels to 5.5 cm and distance between wheels to 14.0 cm.

Inputs: 

1. port address of ultrasonic sensor - default: INPUT_4
2. port address of touch sensor
3. port address of color sensor


##GridRobot##
Child class of EXPLOR3R.

Attributes:
- List: Map

Inputs: 

1. port address of gyroscope sensor

Methods:
- mapping()
- next_cell_prediction()
- exploration()

###exploration()###
Pseudocode:
```python
while 1:
    z_us = ultrasonic.value()
    z_b = bumper.value()
    mapping(z_us, z_b)
    u = next_cell_prediction(z_us, z_b)
    robot.move(u)
```