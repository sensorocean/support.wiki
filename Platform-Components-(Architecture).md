The SensorOcean platform consists of a set of components at three levels: network of sensors, edge, and cloud.

### Network

A network is a set of sensors, actuators and devices connected to the platform through a gateway. We are working on making the platform hardware agnostic, so it supports different types of sensors, formats, and protocols. At the moment, the SensorOcean controller is fully integrated with the [MySensors](https://mysensors.org), open-source hardware and software solutions that work perfectly for IoT prototyping and DIY projects using affordable sensors and actuators based on components like **Arduino, ESP8266, Raspberry Pi, NRF24L01+** and RFM69. 

With MySensors you can develop a network of various sensors and actuators, connected via a radio interface to gateways connected to the Internet. We provide a few simple examples of sensor and gateway sketches, how to connect a gateway to the SensorOcean MQTT broker. You can find much more examples of sketches, IoT components and cases on [MySensors](https://mysensors.org). 

### Edge

Our controller can be placed in both the cloud and on the edge, in the same network with the sensors. The SensorOcean IoT platform provides a cloud version of the controller, a solution that provides secure, high performance and robust operation of your sensors. We believe that it works fine in most cases. Nevertheless, we support edge deployment of the controller and MQTT broker for enterprise-level IoT applications.

### Cloud

The cloud components of the SensorOcean platform are based on a high-performance time-series database, secured server core and API, messaging services, and the admin console application. We consider security and data privacy as a top priority. Therefore, you can access your data through the admin console and API only. The SensorOcean scalable cloud infrastructure is being constantly monitored and adjusted to support all your projects. Also, we are working on the development of AI-based solutions to provide data insights services. 
