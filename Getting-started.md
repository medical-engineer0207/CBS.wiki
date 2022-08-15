<h1 align="center"> Electric circuit </h1>
<p align="center">
   <img width="700" height="700" src="https://github.com/medical-engineer0207/CBS/blob/main/Images/cbs_ec.png">
</p>
<h2 align="center"> About circuit </h2>
<p align="center">
This is how all the components inside the electrical junction box are connected. Above you can see the classic electric circuit  for this project.
  <img width="1000" height="800" src="https://github.com/medical-engineer0207/CBS/blob/main/Images/cbs_circuit.png">
</p>
<p align="center">
I used a 3.3-5V board, 3.3V for the ESP8266-01 module and 5V for the sensors. Two small boards were installed using double-sided tape inside the electrical box. One for the power board, the other for other connections. I installed the power board opposite the rubber liner of electric box for easy connection of the power cable.We need to use a knife to make a small hole for the power cable. The size of the opening should not be large, but tight. You also need to repeat this procedure for the DS18B20 sensor cable.Now we can prepare the top cover of the electrical box to install the DHT22 sensor on it. I used a drill to make holes one for the screws and one for the wires.Before mounting the DHT22 to the electrical box cover, I soldered three wires (Data, +5V and GND).Do not forget about heat shrink. Now insert the soldered wires with heat shrink into the hole in the cover, fixing the DHT22 sensor with a screw, then fill this area (the hole with the sensor cable inside) with a hot glue gun. From this point, we go to the programming of the ESP8266-01 module.
</p>
<h2 align="center"> Programming ESP8266-01 module </h2>
<p align="center">
We can use Arduino Uno to program ESP8266-01. (for me it was a good decision not to buy a programming module for the ESP8266-01)
  <img width="800" height="800" src="https://github.com/medical-engineer0207/CBS/blob/main/Images/programming_connection.png">
</p>
<p align="center">
Connect ESP8266-01 and Arduino Uno as shown in the picture above. Connect the Arduino board to the PC using a USB cable.Open the Arduino IDE (in my case I used PlatformIO with Visual Studio Code), go to Tools, select your ESP8266-01 board and the correct port that the Arduino board is connected to. More info on programming ESP8266-01 with Arduino Uno <a href="https://create.arduino.cc/projecthub/harshmangukiya/how-to-program-esp8266-with-arduino-uno-efb05f" target="_top">here</a>.If you use PlatformIO just download code from this repo, if not this is  <a href="https://github.com/medical-engineer0207/CBS/tree/main/CodeArduinoIDE/CLIMATE_SENS_BOX" target="_top"> code </a>for ArduinoIDE. Upload your code to the ESP8266-01 board, if it's ok, press the S1 button on the schematic to reset. You can then disconnect the USB cable from the Arduino Uno, disconnect the ESP module and connect it to our sensors and power board inside the electrical box.
</p>
<h2 align="center"> Final device assembly </h2>
<div class="row">
<div class="column">
<img width="550" height="400" src="https://github.com/medical-engineer0207/CBS/blob/main/Images/cbs_open_n.jpg">
</div>
<div class="column">
<img width="550" height="400" src="https://github.com/medical-engineer0207/CBS/blob/main/Images/cbs_open.jpg">
</div>
</div>
<p align="center">
  <img width="1100" height="800" src="https://github.com/medical-engineer0207/CBS/blob/main/Images/cbs_open_n1.jpg">
</p>
<p align="center">
Check all connections (use standard Arduino mother-mother and father-father wires), use pull-up resistors (I used 2 x 5k) 2 x 4.7k, solder the wires to the DS18B20 sensor to make them longer. By default, the  button of power board inside our device is on. You can add a on/off button for power cable from the AC/DC adapter.
At the end of this stage, screw the cover to the electrical box. Your device is ready, now we need to establish the connection between the ESP8266-01 and the Arduino IoT platform.
</p>

