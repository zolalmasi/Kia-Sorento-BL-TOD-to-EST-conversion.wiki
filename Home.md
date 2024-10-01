Welcome to the Kia-Sorento-BL-TOD-to-EST-conversion wiki!

[Adapter wiring](https://github.com/zolalmasi/Kia-Sorento-BL-TOD-to-EST-conversion/wiki/Adapter-wiring)

[Header description](https://github.com/zolalmasi/Kia-Sorento-BL-TOD-to-EST-conversion/wiki/Remarks-for-the-adapter-wiring)

For the conversion needs an [adapter cable](https://github.com/zolalmasi/Kia-Sorento-BL-TOD-to-EST-conversion/blob/main/adapter2.jpg) with two connector. Female 26 pin two-row connector for the EST TCCM side. Male 18 + 12 pin connectors to connect to the car original harness. The first can be bought on aliexpress with crimpable pins or with wires. Wire color codes are maybe different from documentation. The [adapter cable](https://github.com/zolalmasi/Kia-Sorento-BL-TOD-to-EST-conversion/blob/main/adapter2.jpg) can be extracted from a TOD TCCM.

Need a 3 position 2H/4H/4L switch.

And of course need an EST transfer case.

***
There are two versiosn of the Sorento BL model, the old 140hp model and the face-lifted 170hp. The adapter wiring has some differences, and the TCCM is different too.
***
* 140hp version has a bulb diagnostic output with binary codes
* it has no k line diagnostic and no can-bus
* it needs a clutch or AT/N wire to switch low gear
***
* 170hp version has k line diagnostic
* it has can-bus which communicates with motor ECU and automatic trasmission control unit (TCM)
* the TCM send the neutral position on can-bus 
***
According to my experience the shift motor wires are swapped on 170hp vs 140hp (motor H-L, L-H wired reverse polarity, check the moving of the shaft if any problem under shifting)
***
On the cars with TOD there is no air pump motor for the first differential, so it needs to "emulate". Wire this pin (M41 pin16) through a  47 ohm 5w resistor to gnd.
***
On the cars with TOD there is a 2 position switch, so it needs to swap to 3 position switch, and needs to connect the 2H pin of the switch to the TCCM (M41 pin 10)
***
The TOD transfer case has two hall speed sensor for the forward and rear shaft. The EST has only one VR speed sensor. It needs to change the [connector](https://github.com/zolalmasi/Kia-Sorento-BL-TOD-to-EST-conversion/blob/main/transfer%20case%20connector3.jpg) from EST case to the [TOD connector](https://github.com/zolalmasi/Kia-Sorento-BL-TOD-to-EST-conversion/blob/main/transfer%20case%20connector2.jpg) to proper wiring and needs to swap the pins. Fortunatelly pins are the same and easily extractable from the connector.
***
If on 170 has BRAKE warning light stays on on the instrument panel, then maybe need reconfigure ABS modul with diagnostic tool. There is a free diagnostic program "CASCADE" which works with Vag-K+CAN commander usb adapters with ftdi chip. The [OBD2 diagnostic connector](https://raw.githubusercontent.com/zolalmasi/Kia-Sorento-BL-TOD-to-EST-conversion/refs/heads/main/datalinkcanobd.svg) has a K-line pin for ABS/ESP. Connect it to the adapter K-line input.