# Soil Module

A soil module is a module to test the temperature and moisture of the soil field remotely.
The soil module consists of the following main components.

1.	Ttgo Lora 32
2.	DHT11 module
3.	Capacitive soil Moisture sensor
4.	Panasonic Lithium cell


## 1.Ttgo Lora 32 

![](https://github.com/webRunes/WRIO-InternetOS/blob/master/hub/img/ttgo-esp32.png)   ![](https://github.com/webRunes/WRIO-InternetOS/blob/master/hub/img/ttgo-esp32-front.png)     

Specifications:
Ttgo Lora 32 is a SX1276 chip based on ESP32 WIFI increased OLED, namely LoRa remote modem, 868-915MHz frequency, high sensitivity is over-148dBm, + 20dBm output power, high reliability, long transmission distance.
the onboard 32MB Flash wi-fi antenna, 0.96 inch blue oled display, lithium battery charging circuit, CP2102 interface and USB serial chip, the perfect support for Arduino development environment, can be used for program checking and product development is very easy and fast.
Operating voltage: 3.3V to 7V
Operating temperature range: -40 ° C to + 90 ° C
 
![](https://github.com/webRunes/WRIO-InternetOS/blob/master/hub/img/ttgo-esp32-cpmponents.png)


## 2.DHT11 module

![](https://github.com/webRunes/WRIO-InternetOS/blob/master/hub/img/dht11.png)

Specifications:
•	Operating Voltage: 3.5V to 5.5V
•	Operating current: 0.3mA (measuring) 60uA (standby)
•	Output: Serial data
•	Temperature Range: 0°C to 50°C
•	Humidity Range: 20% to 90%
•	Resolution: Temperature and Humidity both are 16-bit
•	Accuracy: ±1°C and ±1%
## 3.Capactive soil moisture sensor

 ![](https://github.com/webRunes/WRIO-InternetOS/blob/master/hub/img/Soil.png)

•	GND = Ground, must be common with the MCU
•	VCC = 3.3V – 5.5VDC.  May be powered from a digital output pin on a MCU
•	AOUT = Analog output usually connected to an analog input on a MCU

The Capacitive Soil Moisture Sensor Module determines the amount of soil moisture by measuring changes in capacitance to determine the water content of soil.
Specifications
•	Analog output of moisture content
•	More corrosion resistant than resistive type of sensor
This soil moisture sensor module uses capacitance rather than resistance to determine the water content of soil.  The main down-side to the common fork type resistance sensor is that the probes inserted into the soil must be conductive bare metal and the small electrical current that flows between them results in corrosion of the probes through electrolysis over time.
Use the capacitive soil module as show in the figure below.

 ![](https://github.com/webRunes/WRIO-InternetOS/blob/master/hub/img/Soil-depth.png)


## 4.Panasonic Lithium cell

 ![](https://github.com/webRunes/WRIO-InternetOS/blob/master/hub/img/cells.png)

Battery Specifications:
•	Capacity (Ah): 3.4 Ah ( 3400mAh)
•	Charging Voltage (V): 4.2 V
•	Energy (Wh): 12.2 Wh
•	Energy Density (Wh/L): 730 Wh/L
•	Nominal Voltage (V): 3.6V-3.7V
•	Weight (g): 46 g
•	Diameter (mm): 18.06 mm (+/- 0.03 mm)
•	Height (mm): 65 mm (+/- 0.03 mm)
•	Top (positive side): Flat top
•	Model: NCR18650B
•	Made in Japan
•	Made by Panasonic 

## Circuit Connection

 
![](https://github.com/webRunes/WRIO-InternetOS/blob/master/hub/img/Connections.png)


 
## PCB Design


  


![](https://github.com/webRunes/WRIO-InternetOS/blob/master/hub/img/Desgin-black.png)    ![](https://github.com/webRunes/WRIO-InternetOS/blob/master/hub/img/Desgin.png)









 
## Operation of Soil module

The soil module measures the temperature and humidity of the soil field through DHT11 module and moisture through capacitive soil sensor.
The DHT11 and the Capacitive soil sensor are powered up at 3.3 volts since our Ttgo device IO pins are 3.3volts tolerant.
Firmware of Tgo lora32 module is written in Arduino IDE and DHTesp library is use to get values of temperature, heat index and dew point.
Arduino ide map() function is used to depict the values from sensor in percentages.
Capacitive soil sensor module must be calibrated first according to the under consideration soil texture in which we want use it. Maximum depth mark must be observed in order to ensure the Safety of the capacitive soil module.
Power input to the soil module is controller through a jumper setting.
In order to power on the device the jumper must be at the position 2 and 3 ,and to power off the device the jumper should be at the position 1 and 2.
Don’t power on the device from two sources at the same time e,g from Lithium cells and from USB at the same time, otherwise it  can damage the internal circuitry of the TTgo device.
When updating firmware first switch off the device (disconnect the lithium cell source) and then connect usb cable in order to detect it from the pc.
Ttgo oled (blue graphics lcd) can be turned off when sending values to gate way since it will enhance the battery life.
Ttgo can be put in sleep mode when not taking any values from two sensors since it will increase the battery time.
Two Lithium cells (18650) are placed on the back of the soil module. Cells are placed 18650 battery holders purchased from amazon.

We have tested these soil sensor modules within range of 50 meters, they are working fine, and with these Lithium cells our soil module last longer then 3 days.


Caution:
Always observe the polarity of the Lithium cells when placing them in theirs 18650 battery holders otherwise it will damage the soil module.
