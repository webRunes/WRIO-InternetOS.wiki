The IoT Testbed consists of the following elements:
- WRIO-InternetOS as a rendering engine (https://github.com/webRunes/WRIO-InternetOS)
- Gateways Server for Testbed to manage and perform tasks on Sensors (https://github.com/webRunes/Testbed-GatewayServer)
- Gateway of Sensor to communicate with Gateways Server in Cloud (https://github.com/webRunes/Testbed-GatewayServer)
- Sensor like Zolertia App (https://github.com/webRunes/Testbed-Sensors)

To Make WRIO-InternetOS working with back-end services there are several steps needs to follow 

- Deploy https://github.com/webRunes/Testbed-GatewayServer on site
- To Deploy Gateway and Sensor release start jFed Experiment using Package (https://github.com/webRunes/jFed-Experimenter-Toolkit) on Zolertia based sensor

That`s it.