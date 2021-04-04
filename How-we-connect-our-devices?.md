<h2> <b> DHT11 Image: </b> </h2>
<img src="http://csweb01.csueastbay.edu/~fa1828/Images/DHT_11.jpg" width="1000" height="500">
<p> There are two different versions of the DHT11 sensors. One type has four pins, and the other type has three pins. The DHT11 we have used is a 4-pin sensor, these pins are VCC, DATA, GND and one pin is not in use (NC - Not Connected) shown in fig above. </p>
<h2> <b> Example Interface/Circuit: </b> </h2>
<img src="http://csweb01.csueastbay.edu/~fa1828/Images/Interface.png" width="1000" height="500">
<h2> <b> Wiring the DHT11 to Node MCU: </b> </h2>
<p> The connections between DHT11 sensor and NodeMCU is done with the help of jumper wires. </p>
<h2> <b> Before wiring: </b> </h2>
<img src="http://csweb01.csueastbay.edu/~hm6898/Files/Photos/connection.jpeg" width="1000" height="500">
<h4> 1. VCC : Voltage Common Collector </h4>
<p> <b> Pin 1 </b> of the DHT11 goes into +3v of the NodeMCU. </p>
<h4> 2. Data Out to Digital Pin D33 </h4>
<p> <b> Pin 2 </b> of the DHT11 goes into Digital Pin D33 of the NodeMCU. </p>
<h4> 3. Ground - Pin 3 of the DHT11 goes into the Ground Pin (GND) of the NodeMCU.</h4>
<p> <b> Pin 3 </b> of the DHT11 goes into Ground Pin (GND) of the NodeMCU. </p>
<h2> <b> After wiring: </b> </h2>
<img src="http://csweb01.csueastbay.edu/~fa1828/Images/After_Wiring.jpg" width="1000" height="500">
<p> Once we wire the above mentioned, we can then connect the USB port of NodeMCU to Laptop. </p>
<p> Also, before we use the DHT11 with NodeMCU, we need to install the DHTLib library. It has all the functions needed to get the humidity and temperature readings from the sensor. </p>
<h2> <b> Snippets from the code: </b> </h2>
<p>  We use the DHT library in the code by writing the following line: </p>
<p> <b> #include&lt;DTH.h&gt;</b> </p>
<p>  We also need to define the type of DHT Sensor. Since we're using a DHT11 sensor, we can write like this. </p>
<p> <b> #define DHTPIN 33 </b> // Digital pin connected to the DHT sensor. 33 is the pin used. </p>
<p>  Then define the DHT parameter to Initialize DHT sensor. </p>
<p>  <b> DHT dht(DHT_PIN, DHT_TYPE); </b> </p>
<p>  Inside the void setup function, It is written to initialize the Serial Communication and the DHT Sensor. </p>
<p>  A function named 'loop' to return humidity and temperature recursively. </p>
<p>
      <center> Next topic - <a href="http://csweb01.csueastbay.edu/~hm6898/Files/How%20to%20send%20data%20to%20AWS%20IoT"> How to send data to AWS IOT?</a> </center>
</p>