## Welcome to the Robot car with raspberry pi project Wiki page!

This repository provides python software and information for a remote controlled robot car consisting of a 2-motors-3-wheels-chassis, raspberry pi 3, motor control L293D, bluetooth xbox controller as remote control and an ultrasonic distance sensor.

![](https://github.com/gordonsolar/robot-car-with-raspberry-pi/blob/master/images/robot_car_chassis_200.png)

## HW componentes

1. Raspberry Pi Modell 3B with memory card powered by a power bank
2. Robot Car Chassis Kit with 3 wheels (e.g. [amazon](https://www.amazon.de/SainSmart-intelligente-Roboter-Auto-Fahrgestelle-Drehzahlgeber-Batterie-Chassis/dp/B072N7QNV9/ref=sr_1_12_sspa?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&keywords=raspberry+car&qid=1558157268&s=gateway&sr=8-12-spons&psc=1))
3. Motor controller IC L293D
(e.g. [amazon](https://www.amazon.de/gp/product/B00K67WDB6/ref=ppx_yo_dt_b_asin_title_o01_s00?ie=UTF8&psc=1))
4. Ultra sonic distance sensor modul HC-SR04
(e.g. [amazon](https://www.amazon.de/gp/product/B00BIZQWYE/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&psc=1))
5. xbox game controller bluetooth (e.g. [amazon](https://www.amazon.de/Microsoft-218441-Wireless-Controller-schwarz/dp/B01L7PQBL8/ref=sxbs_sxwds-stvp?keywords=xbox-controller+microsoft+pc&pd_rd_i=B01L7PQBL8&pd_rd_r=54dbf868-a21b-4efb-b8c1-a988397eab9b&pd_rd_w=enx0K&pd_rd_wg=dVivq&pf_rd_p=6d84c7ba-ae72-4e53-b9a4-5df18ccb370e&pf_rd_r=HD8BH0VZQBDHBP1FNJDX&qid=1558157569&s=computers))
6. IC sockets, resistor 1 and 2 kOhm, female connector strip and cable

## Wiring Diagram
![](https://github.com/gordonsolar/robot-car-with-raspberry-pi/blob/master/images/wiring_diagram.png)

## Used SW components

1. python3.6
2. python evdev module
3. python RPi.GPIO module
4. python asyncio module
5. xpadneo driver for the xbox controller

The project is tested on a raspberry pi 3B, Kernel 4.14.98-v7+, System Raspbian GNU/Linux 9 (stretch) and python3.6.

## Installation

First Python3.6 must be installed (necessary for asyncio).
The instruction [github.com/dschep](https://gist.github.com/dschep/24aa61672a2092246eaca2824400d37f) worked very well for me.

Next the xpadneo driver must be installed (necessary for _rumble_ support of the xbox controller).
Follow the instructions given in [github.com/atar-axis/xpadneo](https://github.com/atar-axis/xpadneo) and cross your fingers :-)

To install the necessary python modules, please use pip3.6.
 
Install evdev with `sudo pip3.6 install evdev`.

Install RPi.GPIO with `sudo pip3.6 install RPi.GPIO`.

## Description of the python modules in the repository

### motor_control.py
To control a dc-motor with the IC L293D and Software-PWM is very well explained in 
[www.knight-of-pi.org/simple-dc-motor-board-for-the-raspberry-pi-with-ic-l293-and-software-pulse-width-modulation](http://www.knight-of-pi.org/simple-dc-motor-board-for-the-raspberry-pi-with-ic-l293-and-software-pulse-width-modulation/). This motor control is implemented in `class Motor:`. The `class motor_control:` allows then to comfortably set the speed and direction of the car using the speed and direction parameter with range [-1, 1] for backward/forward and left/right movement.

Calling the module directly with 
`sudo python3.6 motor_control.py` will start a short test which shows the use of the module.