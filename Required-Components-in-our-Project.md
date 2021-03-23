As you have seen https://github.com/arunampalli/IoT-on-AWS---Project-2/wiki/Introduction-to-IoT, now let us know what components we have used in our project. 

1.  _**Arduino board:**_

Arduino Uno is a microcontroller board based on the ATmega328P (datasheet). It has 14 digital input/output pins (of which 6 can be used as PWM outputs), 6 analog inputs, a 16 MHz ceramic resonator (CSTCE16M0V53-R0), a USB connection, a power jack, an ICSP header and a reset button. It contains everything needed to support the microcontroller; simply connect it to a computer with a USB cable or power it with a AC-to-DC adapter or battery to get started.. You can tinker with your Uno without worrying too much about doing something wrong, worst case scenario you can replace the chip for a few dollars and start over again. "Uno" means one in Italian and was chosen to mark the release of Arduino Software (IDE) 1.0. The Uno board and version 1.0 of Arduino Software (IDE) were the reference versions of Arduino, now evolved to newer releases. The Uno board is the first in a series of USB Arduino boards, and the reference model for the Arduino platform; for an extensive list of current, past or outdated boards see the Arduino index of boards.

![arduino_board](https://user-images.githubusercontent.com/38745074/112117094-336c3d00-8b78-11eb-9378-e53884859a8d.jpg)

2. _**ESP8266 Wi-Fi Module:**_

The ESP8266 Wi-Fi Module is an autonomous SOC with facilitated TCP/IP tradition stack that
can give any microcontroller access to your Wi-Fi compose. The ESP8266 is set up to do either
encouraging an application or offloading all Wi-Fi sorting out limits from another application
processor. Each ESP8266 module comes pre-modified with an AT bearing set firmware, which
implies, you can basically join this to your Arduino contraption and get about as much Wi-Filimit
as a Wi-Fi Shield offers . The ESP8266 module is an in all respects monetarily smart board
with a massive, and reliably creating system. This module has an adequately mind boggling onboard
taking care of and limit capacity that empowers it to be consolidated with the sensors and
other application unequivocal contraptions through its GPIOs with irrelevant headway ahead of
time and unimportant stacking in the midst of runtime. Its abnormal state of on-chip compromise
thinks about unimportant outside equipment, including the front-end module, is proposed to
include inconsequential PCB area. The ESP8266 supports APSD for VoIP applications and
Bluetooth coexistence interfaces, it contains a self-adjusted RF empowering it to work under
each and every working condition, what's more, requires no outside RF parts.

![ESP8266_Wi-Fi Module](https://user-images.githubusercontent.com/38745074/112115294-4251f000-8b76-11eb-9464-bf4df2133309.jpg)

3. _**MOSFET:**_

The most common type of insulated gate FET which is used in many different types of electronic
circuits is called the Metal Oxide Semiconductor Field Effect Transistor or MOSFET for short.
The IGFET or MOSFET is a voltage controlled field effect transistor that differs from a JFET15 in that it has a “Metal Oxide” Gate electrode which is electrically insulated from the main
semiconductor n-channel or p-channel by a very thin layer of insulating material usually silicon
dioxide, commonly known as glass.
This ultrathin insulated metal gate electrode can be thought of as one plate of a capacitor. The
isolation of the controlling Gate makes the input resistance of the MOSFET extremely high way
up in the Mega-ohms (MΩ) region thereby making it almost infinite. s the Gate terminal is
electrically disengaged from the fundamental flow conveying channel between the channel and
source, "NO flow streams into the door" and simply like the JFET, the MOSFET likewise acts
like a voltage controlled resistor where the flow moving through the principle channel between
the Drain and Source is corresponding to the information voltage. Additionally like the JFET,
the MOSFETs high information obstruction can without much of a stretch collect a lot of static
charge bringing about the MOSFET winding up effectively harmed except if deliberately took
care of or secured. Like the past JFET instructional exercise, MOSFETs are three terminal contraptions with a Gate,Drain and Source and both P-channel (PMOS) and N-channel (NMOS) MOSFETs are available.
The primary distinction this time is that MOSFETs are accessible in two essential structures:
 Consumption Type – the transistor requires the Gate-Source voltage, (VGS ) to
switch the gadget "OFF". The consumption mode MOSFET is equal to a "Regularly
Closed" switch.
 Improvement Type – the transistor requires a Gate-Source voltage, (VGS ) to switch
the gadget "ON". The improvement mode MOSFET is equal to a "Regularly Open"
switch.

![MOSFET](https://user-images.githubusercontent.com/38745074/112115697-b68c9380-8b76-11eb-9e58-c8cb5dc3e407.jpg)

4. _**Infrared LED Bulb:**_

An IR LED (infrared light emitting diode) is a solid state lighting (SSL) device that emits light
in the infrared range of the electromagnetic radiatiating spectrum. IR LEDs take into account
shoddy, proficient creation of infrared light, which is electromagnetic radiation in the 700 nm to
1mm territory. IR LEDs are helpful in various kinds of gadgets, including numerous sorts of
remote controls for TVs and different hardware. Utilized with infrared cameras, IR LEDs can
act like a spot light while staying imperceptible to the stripped eye. Not at all like LEDs that
venture portions of the noticeable light range, IRLEDs are not used to give lighting. They are, rather, most regularly utilized in different flag exchange frameworks, for example, in
remote controls for TVs, night-vision cameras and different gadgets. An IRLED light emissions
information signs to control the gadget. IRLEDs are additionally utilized in security
establishments, cameras and different sorts of innovations. They are valuable as a result of their
low vitality utilization and low warmth age.

![ir_led](https://user-images.githubusercontent.com/38745074/112116389-78dc3a80-8b77-11eb-9ac7-47821aff2eda.jpg)

5. _**DHT Sensor:**_

The DHT11 is an essential, ultra minimal effort advanced temperature and stickiness sensor. It
utilizes a capacitive dampness sensor and a thermistor to gauge the encompassing air, and
releases an advanced flag on the information stick (no simple information pins required). Its
genuinely easy to utilize, yet requires cautious planning to get information. The main genuine
17 drawback of this sensor is you can just get new information from it once at regular intervals, so
when utilizing our library, sensor readings can be as long as 2 seconds old.

![dht](https://user-images.githubusercontent.com/38745074/112116743-d40e2d00-8b77-11eb-88c1-bf1d0e0dc38b.jpg)

6. _**Arduino IDE:**_

The Arduino Software (IDE) allows you to write programs and upload them to your board. In the Arduino Software page you will find two options:
If you have a reliable Internet connection, you should use the online IDE (Arduino Web Editor). It will allow you to save your sketches in the cloud, having them available from any device and backed up. You will always have the most up-to-date version of the IDE without the need to install updates or community generated libraries.If you would rather work offline, you should use the latest version of the desktop IDE.

![IDE](https://user-images.githubusercontent.com/38745074/112118077-403d6080-8b79-11eb-9c93-36d72b87f804.png)
