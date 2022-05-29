# Aurduino based 2D wire bending machine
## Source: Youtube
## 2.1
|Components Required|
|----|
|[Arduino nano]— 1 no,|
|[Nema 17 stepper motor] — 2 nos,|
|[A4988 stepper driver module ]— 2 nos|
|[Filament feeder] — 1 nos,|
|[3D printed parts],|
|[1 Sqmm brass wire],|
|[3mm bearing 693ZZ]— 5 nos,|
|M4 nuts and bolts for mounting,|

## Working mechanism: 
This is a semi automatic shaping and bending machine , this machine bends the given wire in spiral shape . Here we use Arduino for the electronic connection purpose. Firstly wire will passed from a wire straining mechanism then it will be pulled by a 3d printer filament pusher mechanism driven by a stepper motor. 
then a wire guider feed wire further and a bender arm mount on shaft of other stepper motor bends the wire.
And then after bending the wire into the spiral shape we manually cut down the wire after our desired number of spiral turns. the main role of arduino in this machine is the controlling part of all the stepper motors and other electronic equipments.
### Link:https://youtu.be/HpuprEfqoEk
![wire](https://user-images.githubusercontent.com/105293949/170851605-4c06fd4c-5f52-4320-a7f2-6d44fec2ed22.jpg)




The working principle of this 3D wire bending machine: first , The wire goes through a series rollers, or straighteners. Using a stepper motor the wire is precisely fed to the wire bending mechanism which also uses a stepper motor as well as a small servo for the bending process .There’s also another stepper motor, called the Z-axis, which actually enables the machine to create three dimensional forms. Of course, the brain of the machine is an Arduino board which along with the other electronics components is attached on a custom designed PCB.As for the program, I made few custom functions for making various shapes, like a star, a cube and a simple stand, as well as a manual mode where we can make the wire forms by entering commands through the serial monitor.

![Arduino-3D-Wire-Bending-Machine-Working-Principle jpg-1024x513](https://user-images.githubusercontent.com/105293949/169653494-e850a70a-eb8e-4d7a-b659-8e79cee67b0c.jpg)


https://youtu.be/HPQbKTJPsU4
