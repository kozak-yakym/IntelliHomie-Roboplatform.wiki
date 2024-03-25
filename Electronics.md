[Table of content](https://github.com/kozak-yakym/IntelliHomie-Roboplatform/wiki)

# Electronics
- **Function:** Powers the robot's hardware and enables communication between different components.
- **Interaction:** Interfaces with the Firmware to translate software commands into hardware actions.

# Story
![image](https://github.com/kozak-yakym/IntelliHomie-Roboplatform/assets/32223243/9ab7697f-0e56-4f26-b5f1-fa76c90d8b28)

In the heart of a bustling tech bazaar, nestled between stands of shimmering gadgets and whispering wires, I found my treasure—a Clementoni Cyber Robot 2.0. It was a marvel, a compact machine of endless possibilities, and it was mine.

At first, all was well. I programmed it with ease, its buttons clicking satisfyingly under my fingers. The printed circuit board affixed to its back became my canvas, and I painted with lines of code. It was wonderful.

But then, as I delved deeper, connecting to its soul via Bluetooth with the proprietary Android app, the first signs of trouble stirred. Initially, it was a dance of delight, the robot responding to my every command with the grace of a seasoned performer. Yet, in a sudden twist of fate, it fell silent. No longer did it connect to the app; no longer did it heed the buttons' call.

Armed with my knowledge of electronics, I dissected its circuitry. Beyond the motor drivers lay two modules—a likely audio module with an SPI interface, and the central controller with Bluetooth. Simple though the board was, it held its secrets tight, with no documentation to unveil its mysteries.
![image](https://github.com/kozak-yakym/IntelliHomie-Roboplatform/assets/32223243/7987b316-cab6-4c8d-be63-681b77587b6f)

![image](https://github.com/kozak-yakym/IntelliHomie-Roboplatform/blob/develop/Schematics/intellihomie-cyberrobot-mod/CyberRobot_Sketch.jpg)

I could have sought the datasheet for the microcontroller, but that path seemed fruitless. Instead, I yearned to enhance, to upgrade. My choice fell upon the ESP32-CAM module. To replicate the original functionality, more pins were needed, and perhaps one day, a GPIO expander would join the ensemble. But for now, a simple schematic in KiCAD was my starting point—a blueprint for a swift launch into my grand project: an intelligent gateway for a robotic fleet within a smart home.

The previous functionality of the robot would be mirrored, save for the connection to the original app—its API remained elusive, and reverse engineering was a road too long. Instead, I envisioned additions: a servo for head rotation, an ultrasonic sonar like its robotic kin, and an infrared projector for the camera's night vision.

My immediate plans? To equip my robot with a lithium-polymer battery and a charging station—perhaps contact, like the robotic vacuums, to avoid the tangle of wires. However, the contactless future beckons me, and we'll see how soon I accept this challenge.

# New schematics diagram

![image](https://github.com/kozak-yakym/IntelliHomie-Roboplatform/assets/32223243/69b9771c-df81-42da-81f3-d7f954ce32ff)

You can find my more detailed diagram in pdf format at [this link](https://github.com/kozak-yakym/IntelliHomie-Roboplatform/blob/develop/Schematics/intellihomie-cyberrobot-mod/intellihomie-roboplatform-schematics.pdf).
Also, the repository contains the source files of the project in KiCAD.


