#Welcome to the I2C-Midi Audio-Controler, driving I2C Digital Potentiometers (DIGIPOTS), I2C Bargraphs used as Vu-Meters, I2C Analog Voltmeters for controls, LCD Display for parameters and see current values, using Rotary-Encoders as commands.

Can be used for lot of Audio, Hifi, Home Theater, Music Intrumentation projects.
Mine is for a 19" x 1U electric guitar preamplifier rack, using only valves through all the audio path (7 12AX7 twin Triodes + 3 EF86 Pentodes), from my own schematic diagram, to have "the best guitar valve preamp of the world".   ;-)

This "controler unit" will be used to replace all the "old" analog potentiometers by Rotary Encoders to access to parameters, having virtualy any number of channels, storing them, restoring/recalling them, playing from Midi Pedals or any Midi external software, etc...

2016-06-26 :
As long as the local image cache at GitHub still corrupted, I recommand you to follow the links to see the complete images and animated GIF  directly yo my own WEB site, at bottom of these uncompleted local images in this Wiki page.

Digital Synoptic Diagram (logic) 
![Logic Synoptic Diagram](http://www.hamwlan.net/images/preamp-rack/Digital%20Controler%20Synoptic%20Diagram.JPG)
http://www.hamwlan.net/images/preamp-rack/Digital%20Controler%20Synoptic%20Diagram.JPG

Audio Path Synoptic Diagram (analog) :
![Audio Synoptic Diagram](http://www.hamwlan.net/images/preamp-rack/Audio%20Path%20Synoptic%20Diagram.JPG)
http://www.hamwlan.net/images/preamp-rack/Audio%20Path%20Synoptic%20Diagram.JPG

The limitations are only the Raspberry-Pi-2 I/O limitations (number of available GPIO I/O, number of I2C available buses, quantity of I2C addresses available for each component to plug on the bus, etc...).

Few Digipots checked :
![Digipots](http://www.hamwlan.net/images/preamp-rack/SOC28%20and%20SOC16%20adapters%20for%20DIGIPOTS.JPG)
http://www.hamwlan.net/images/preamp-rack/SOC28%20and%20SOC16%20adapters%20for%20DIGIPOTS.JPG

You can see moving the LED bargraph wen I turn a rotary encoder which is 0dB Centered and Logarythmic, as for a Bass/Treble adjustment :
![Bargraph](http://www.youtube.com/watch?v=5XO7_utQYqM)
http://www.youtube.com/watch?v=5XO7_utQYqM

Wires... wires...
![Prototype](http://www.hamwlan.net/images/preamp-rack/prototype%20IMG_0338-2.JPG)
http://www.hamwlan.net/images/preamp-rack/prototype%20IMG_0338.JPG

2016-01-03 : new feature : you can stack several digipots in serial to make a kind of virtual "SUPERDIGIPOT", offering more steps (more resolution for LOG) and more resistance value.
![Serial Stack Digipots](http://www.hamwlan.net/images/preamp-rack/serial%20stack%20of%20digipots.JPG)
http://www.hamwlan.net/images/preamp-rack/serial%20stack%20of%20digipots.JPG

2016-01-05 : you can have PARALLEL stacked digipots grouped/synchronised in only one SUPERDIGIPOT with only one human command from a single rotary encoder, offering a stereo volume (2 digipots) or a bigger 7.1 volume (8 digipots) as exemple, one digipot for each audio channel.
![Parallel Stack Digipots](http://www.hamwlan.net/images/preamp-rack/parallel%20stack%20of%20digipots.jpg)
http://www.hamwlan.net/images/preamp-rack/parallel%20stack%20of%20digipots.jpg

2016-01-16 : digipots and rotary encoders manage now an optional resistance value added between digipot B pin and the analog ground. All "dB" values are corrected regarding that. 

2016-01-31 : found the time to integrate the Raspberry Pi 2 and 4 new PSU regulators modules into the rack. How the mechanic is more difficult than programming !
![Raspi Embedded](http://www.hamwlan.net/images/preamp-rack/Raspi%20and%204%20PSU%20integration.JPG)
http://www.hamwlan.net/images/preamp-rack/Raspi%20and%204%20PSU%20integration.JPG
![Raspi Connectors](http://www.hamwlan.net/images/preamp-rack/Raspi%20connectors.JPG)
http://www.hamwlan.net/images/preamp-rack/Raspi%20connectors.JPG

2016-03-23 : animated GIF showing the valves compression effect 
![push-pull pentodes signal compression](http://www.hamwlan.net/images/preamp-rack/Valve%20Compression%20Animated.gif)

http://www.hamwlan.net/images/preamp-rack/Valve%20Compression.gif

2016-04-29 : just terminated the rack integration before to show it at Maker Faire Paris tomorrow Saterday April 29th and Sunday May 1st. Hoping lot of visitors and lot of hands to shake !  :-)
Taken few pictures of the box :
![Rack](http://www.hamwlan.net/images/preamp-rack/IMG_1921.JPG)
http://www.hamwlan.net/images/preamp-rack/IMG_1921.JPG
![Rack](http://www.hamwlan.net/images/preamp-rack/IMG_1926.JPG)
http://www.hamwlan.net/images/preamp-rack/IMG_1926.JPG
![Rack](http://www.hamwlan.net/images/preamp-rack/IMG_1928.JPG)
http://www.hamwlan.net/images/preamp-rack/IMG_1928.JPG
![Rack](http://www.hamwlan.net/images/preamp-rack/IMG_1929-2.JPG)
http://www.hamwlan.net/images/preamp-rack/IMG_1929.JPG
![Rack](http://www.hamwlan.net/images/preamp-rack/IMG_1942-2.JPG)
http://www.hamwlan.net/images/preamp-rack/IMG_1942.JPG
![Maker Faire Paris 2016](http://www.hamwlan.net/images/preamp-rack/Maker%20Faire%20Paris%202016.jpg)
http://www.hamwlan.net/images/preamp-rack/Maker%20Faire%20Paris%202016.jpg

2016-05-12 : Replaced the "old" Raspberry Pi 2 by the new Raspberry Pi 3. Now, my preamp is directly connected to my WLAN (WiFi) at starting, and a Bluetooth chip could permit nice things later, wireless music, wireless guitar link, or wireless remote as example. Is there another valves guitar preamp with wireless SSH included ?

My booth at "Maker Faire Paris 2017" :
![Maker Faire Paris 2017](http://www.hamwlan.net/images/preamp-rack/MakerFaireParis2017.jpg)
http://www.hamwlan.net/images/preamp-rack/Maker%20Faire%20Paris%202017.jpg

My booth at "Maker Faire Paris 2018" :
![Maker Faire Paris 2018 #1](https://scontent-cdt1-1.xx.fbcdn.net/v/t1.0-9/46908891_10156360545978451_6235689633527627776_o.jpg?_nc_cat=101&_nc_ht=scontent-cdt1-1.xx&oh=56e92eb723d68ebb19634f74aa28f30b&oe=5CDFF67A)

![Maker Faire Paris 2018 #2](https://scontent-cdt1-1.xx.fbcdn.net/v/t1.0-9/46766841_10156360545998451_2289462699731451904_o.jpg?_nc_cat=109&_nc_ht=scontent-cdt1-1.xx&oh=f5180e1f57b3019695d52a7125df86d9&oe=5CDED3DB)

Any questions, corrections, suggestions to f6hqz-m@hamwlan.net

Have fun and good music !