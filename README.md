# Analog Thermometer

In previous projects, you have learned:

* How to drive a TFT display powered by ST7735
* How to read a DHT22 temperature and humidity sensor

Now, let's make it a little more interesting! Have you seen one of those analog thermometers with a needle pointing to a temperature reading? Let's make one!

![analog_thermometer](./analog_thermometer.jpeg)

The most common way to control such a needle is to use a servo. What you were given is a 180-degree 9-gram servo, the most common one in the Arduino community. Now your job is to wire up the servo and control the position of the needle based on the current temperature. The servo's range is 180 degrees, let's map that to a temperature range. Pick a range that's reasonable for your environment.

To learn about servos, there are so many great tutorials online. So I'm not going to repeat them. [Here](https://dronebotworkshop.com/servo-motors-with-arduino/) is one from one of my favorite sites on microcontrollers. Bottom line, load up the `Sweep` example under `Servo` from your Arduino IDE and you are in business in 2 minutes!
