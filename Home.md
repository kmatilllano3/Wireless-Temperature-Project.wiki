# Wireless-Temperature-Project wiki!

## Introduction:
This project was initially directed on creating a wireless timer for two users using Bluetooth. However, it is now redirected to creating a temperature sensor with the potential of adding more features. The project had an idea of using two Arduino boards to communicate with each other wirelessly one being a Sender and the other as a Receiver. 

## Starting out:
We have to get two Arduino boards communicating with one another before the starts working with the temperature sensor. We just created a program which toggles a LED on and off with a push of a button. We only started using one Arduino at first to see if the program worked. Then we moved on to using two Arduino boards. The boards are going to use the serial port to communicate so they will the TX and RX pins of the Arduino board will be utilized. The toggle button program will now be split into two parts, the SENDER and RECEIVER. The Sending Arduino will set a digital pin HIGH/LOW and then assign it to a variable that's going to be sent to the receiving Arduino. Once the Receiving Arduino reads the incoming variable from the Serial port it will then either turn the LED on/off after assigning one of it's digital port its respective state. 

