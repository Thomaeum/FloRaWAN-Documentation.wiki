# FloRaWAN Node

Welcome to the FloRaWAN Node part!

The Node is responsible to reliably collect data. This is crucial as the data is the basis for all applications of the project.

Generally, there are several aspects concerning the FloRaWAN Nodes.

## sensors

According to the project architecture, we currently intend to measure the following properties:
- [capacative soil moisture](https://github.com/Thomaeum/FloRaWAN-Documentation/wiki/sensor:-capacative-soil-moisutre)
- [photo resistor ](https://github.com/Thomaeum/FloRaWAN-Documentation/wiki/sensor:-photo-resistor)
- [dht22: temperature and humidity](https://github.com/Thomaeum/FloRaWAN-Documentation/wiki/sensor:-dht22)
- [bmp280](https://github.com/Thomaeum/FloRaWAN-Documentation/wiki/sensor:-bmp280)

Please refer to the individual pages for more details on the chosen sensor, its characteristics, and its use.
Schematics can be found [here](https://github.com/Thomaeum/FloRaWAN-Documentation/wiki/Schematics---Pin-Mapping)

## MCU and software

The MCU sits at the core of the Node. It is getting data from sensors, which is to be transmitted according to LoRaWAN specifications via the available radio hardware.

For information on this, please refer to [this page](https://github.com/Thomaeum/FloRaWAN-Documentation/wiki/MCU-and-software).

## power supply

Naturally, the Nodes must have a decent power supply. On the one hand, the system should be low-cost. But on the other hand, it should last long so that no frequent battery replacements are necessary.

For information on this, please refer to [tgus page](https://github.com/Thomaeum/FloRaWAN-Documentation/wiki/power-supply).