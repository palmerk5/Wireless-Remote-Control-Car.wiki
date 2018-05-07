How To: Build a wireless remote control using Arduino

Hello! This is a complete guide how to create a wireless remote control car using Arduino Uno and the Arduino IDE. After following the instructions on this page you will have your very own remote control car that you built from nothing but parts! In addition the code contains special instructions that make the car drive on its own and avoid obstacles.

There are some pictures of the final product in the code section, you can use these as a guide for how to set up your own car and remote. Setting up the car may be challenging as all the components must be secure.

What you will need to complete this project includes:

- Two (2) Arduino Uno
- 433MHz Transmitter
- 433MHz Receiver
- Two (2) Continuous Servo
- Two (2) 3 AAA Battery Packs
- HC-SR04 Ultrasonic Sensor
- Five (5) Push Buttons
- Five (5) 120Ohm Resistors
- Wires
- Two (2) Breadboards
- Two (2) Printer Cords
- Lego (for front wheels)

Now, once you have gathered all of the parts build the circuits as pictured in the resources tab. These are simple and should only take a few minutes to wire up, there are a lot of components and a lot of little things that can be messed up so proceed carefully! 

For the code to work it needs a library. You will need to go http://www.instructables.com/id/Arduino-433Mhz-Wireless-Communication-Rc-Switch/ After downloading simply open the Arduino IDE and install the library into your Arduino software.

After completing the circuits and downloading the library connect each Arduino to a computer and upload the code found in the code tab. Download: Official_Receiver_387_Midterm.ino & Official_Transmittier_387_Midterm.ino ... Be careful to upload the receiver code to the receiver circuit and the transmitter code to the transmitter circuit.

Now press the buttons on the remote and watch it follow your commands! The button that is separated from the other four controls the autonomous mode. Press it and watch the car drive itself while avoiding obstacles. With a slight change in code you can control what it does in this mode as well. You can also simply change the values to make it stop when distances are closer or farther away. You can also change the speed at which the motors spin, which controls the speed of the car. 

There are some issues with the final product, these are noted under the issues tab of this project. The remote control is functional, so do not be discouraged from following through on your own project.

Here is a demo of the completed project: https://youtu.be/RfZ_gW3yCJw

Sources: http://www.electronicsmayhem.com/?p=100 http://randomnerdtutorials.com/rf-433mhz-transmitter-receiver-module-with-arduino/ https://www.amazon.com/gp/product/B01DKC2EY4/ref=oh_aui_detailpage_o07_s00?ie=UTF8&psc=1 http://www.instructables.com/id/Arduino-433Mhz-Wireless-Communication-Rc-Switch/
