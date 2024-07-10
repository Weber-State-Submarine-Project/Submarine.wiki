We created a servo action node that listens to the topic servo_position to perform an action. It takes in a float value from -1.0 to 1.0 to move the servo to a position relative to its duty cycle.

If you would like to test the servo components, plug into GPIO pin 12, and build and run both servo, and servo_client. Please note that the user must have installed RPI.GPIO.

Currently the Servo Node is hard coded for pin 12, which is PWM. We will need to be able to control 2 Servos. Will need to adjust for this.


Notes:
[Servo Node](https://robotics.stackexchange.com/questions/105554/how-to-use-raspberry-pi-gpio-ports-in-ros-2)