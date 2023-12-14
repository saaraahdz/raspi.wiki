# YELLOW SUBMARINE
Our project’s main objective is to promote the practice of water sports at the “Ria de Bilbao” through an IoT system integrated into an underwater submarine, inspired by the iconic single "Yellow Submarine" by The Beatles. The purpose of this underwater device is to collect crucial information to assess environmental conditions and provide valuable data to water sports enthusiasts.
We use web scraping techniques to obtain real-time information about the height of the water in the Ria de Bilbao from reliable web sources, as well as the incorporation of sensors to measure temperature and water movement. These sensors only activate when the submarine is submerged, ensuring accurate and efficient measurements and thus optimizing the use of the IoT battery. At night, when conditions are less conducive to water activities, the submarine emerges to recharge its battery, avoiding unnecessary measurements.
We included a light in the submarine that only turns on when it is underwater. This makes it easier to locate the device, improving the user experience and minimizing the risk of loss or damage.
We provide water sports enthusiasts with accurate and real-time information about the conditions in the Ria de Bilbao. This helps them make informed decisions about when and how to participate in their favorite sports activities.
We facilitate the collection of data for further analysis. This will allow understanding of weather patterns and water conditions over time, contributing to the continuous improvement of the sports experience.

## HTTP & sensors

For this work, we have chosen the HTTP communication protocol to communicate our systems. HTTP has a lot of resources and documentation available to implement. In addition, Python's libraries (requests for example) facilitate the implementation of HTTP requests. This protocol can be implemented securely, as well as being flexible and scalable.
A wide variety of sensors of different nature have been used:

* Moisture Sensor (GroveMoistureSensor): Analog type, connected to pin A2. It uses an analog signal to measure soil moisture, which we will use to know if the device is underwater or not.
* Light Sensor (GroveLightSensor): Analog type, connected to port A0. It provides an analog signal proportional to the intensity of ambient light, and thus knows whether it is still day or night, therefore advising to do water sports or not, depending on the risk.
* Temperature and Humidity Sensor (DHT): Digital type, connected to the D5 digital port. It uses a digital signal to transmit temperature and humidity data of the estuary.
* Ultrasonic Sensor (GroveUltrasonicRanger): Digital type, connected to digital port D16. Measure the distance, and we'll use it to see if there are variations in the water. If there is, it will mean that the movement will be produced by the fish.
* Relay (RPi. GPIO): Of type GPIO, on pin GPIO 24. It acts as a software-controlled switch to turn devices connected to it on or off. In our case, it will turn on when it is wet (under water), to find it easily.

## Code

This code is designed to operate in parallel and offers different functionalities through three interdependent modules.
This modular structure allows each component to fulfill its specific function efficiently. While the scraping module focuses on collecting web data on a timely basis, the temperature and sensor modules operate in the background, providing constant and selective monitoring based on specific environmental conditions.

**Scrappy:**
This code scraps the page "[https://www.capitan-marea. com/mareas/R%C3%ADa%20de%20Bilbao](https://www./)" to extract information about the sea level in the Ria de Bilbao at different times of the day and send this data to ThingsBoard to display the information. It runs once during compilation, extracting the desired information from the web page individually, without going into a loop.
When extracting the data, all the tables are searched and iterated over them to extract the rows and columns of the first found table (to take only the information of today which will always be the first because it is being updated) and stored in a list.
It takes the current time and compares it to the time in each row of the table and builds a JSON object with the sea level to send to ThingsBoard.

**RaspiTemp:**
This code measures the CPU temperature of the Raspberry Pi and sends this data to ThingsBoard to monitor its status and be alert in case of very high temperature.      The code associated with this module is compiled together with the other components of the program and is designed to operate continuously, measuring the temperature of the Raspberry Pi periodically. Being constantly running, it remains alert to any change in the temperature of the device. Any variations are reflected in the console and simultaneously sent data to ThingsBoard for monitoring.
An infinite loop is started to take measurements of the CPU temperature, opening the file containing this information. Every second, it is read and converted to a floating value in degrees Celsius. Finally, an HTTP POST request is made to the platform with the temperature as data in JSON format.

**Logs:**
In the code we have also created two files in json format. In them, all data will be stored as well as the exact time and date at which they were collected. Thanks to these files, we will be able to analyze the data to focus on improving the proposed goals.

**Sensors:**
This code reads several sensors connected to a Raspberry Pi, including a humidity sensor, a light sensor, a temperature and humidity sensor, and an ultrasonic sensor. 
Although the module is constantly running, the specific sensors it measures only activate its operation under specific conditions. In which case, you will be constantly monitoring thanks to the while True loop.
The GPIO pins are initialized and the humidity sensor is configured; instances of the light, temperature and humidity, and ultrasound sensors are created. For measurements, the humidity value is first read and it is determined whether the submarine is dry or wet. If it is dry, it means that the device is out of the estuary recharging, inspecting or servicing, so it will not act in terms of monitoring.
If the submarine is underwater, the led light located on the GPIO 24 pin will turn on so that, if lost, it can be easily found. In addition, it will start reading the sensor values for light, temperature, humidity and ultrasound. These will be the parameters we will pass to the platform in JSON format and that will be displayed in our dashboard.