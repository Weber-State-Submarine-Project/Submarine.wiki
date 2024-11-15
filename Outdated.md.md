### R&R Trumpeter Conversion Kit 


### Servo Controller
This was orignally planned to be used to control fins for our submarine. Due to the pivot we no longer use this. However since servos are controlled via PWM, we were able to gain experience and sample code to use our ESC motors since they are also controlled via PWM. Down below is the old documentation of the Servo Controller

```
We created a servo action node that listens to the topic servo_position to perform an action. It takes in a float value from -1.0 to 1.0 to move the servo to a position relative to its duty cycle.

If you would like to test the servo components, plug into GPIO pin 12, and build and run both servo, and servo_client. Please note that the user must have installed RPI.GPIO.

Currently the Servo Node is hard coded for pin 12, which is PWM. We will need to be able to control 2 Servos. Will need to adjust for this.

Notes: [Servo Node](https://robotics.stackexchange.com/questions/105554/how-to-use-raspberry-pi-gpio-ports-in-ros-2)
```

### Garmin Speed Sensor/Arduino (Hardware)
We needed a way to measure velocity to ensure robot localization. The device spat out a analog data, which was an issue since we only had digital ports on the pi. Because of this we used a simple Arduino nano to act as a ADC for easy communication. We coded up a package that would send the velocity over the Odom topic where we could use it for localization. However we later discovered that due to the speed sensor being a water wheel, we were not nearly going fast enough to get the wheel to even spin. Therefor this lead to a failure of usage since we could not get any data from it without speeding up our boat.

![garmin_speed_sensor](https://github.com/user-attachments/assets/e5518d96-dd86-4326-9141-0ec9c3deaa33)


### Speed Sensor via Acceleration (Software)
Our orientation Sensor BNO085x also provided acceleration. Because of this we thought we could use it for robot localization. However when we tried to implement it, there was a lot of noise when we were not moving at all. This lead the boat to think it traveled far when it stayed in place. We tried to calibrate the sensor so that it would give more precise data, however we couldn't get it to calibrate following their instructions. Because of this we decided to discard the idea of using the Acceleration for robot localization. However I do believe if we incorporate a Low Pass Filter or even a Noise Filter there is a chance we could get this to work with further time.

### Positioning via Front Sonar (Software)