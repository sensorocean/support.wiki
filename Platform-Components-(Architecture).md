The SensorOcean platform operates IoT and software components at three levels: a network of sensors, edge, and cloud.

<div style="background-color:rgba(255, 255, 255, 1); padding:40px;">
![SensorOcean Components](https://cloud.sensorocean.com/public/sensorocean-components.png)
</div>

### Network

A network is a set of your sensors, devices (actuators) connected to the Internet through a gateway. Our platform helps to make it a complete solution, transform your IoT components to an application with data visualization, monitoring, workflow, and more.

We are working on making the platform hardware agnostic, so it supports different types of sensors, formats, and protocols. At the moment, the SensorOcean Controller is fully integrated with the [MySensors](https://mysensors.org), open-source hardware and software solutions that work perfectly for IoT prototyping and DIY projects using affordable sensors and actuators based on components like **Arduino, ESP8266, Raspberry Pi, NRF24L01+** and RFM69. 

With MySensors you can develop a network of various sensors and devices, connected via a radio interface to a common network. We provide a few simple [examples](https://github.com/sensorocean/support/tree/master/examples) of gateway and sensor sketches. You can find much more examples of sketches, IoT components and cases on [MySensors](https://mysensors.org). 

In fact, you can add any IoT device to the SensorOcean platform, even if it does not support MySensors. Just send its data to the SensorOcean MQTT broker.

### Edge

> According to Gartner **edge computing** is “a part of a distributed computing topology in which information processing is located close to the edge – where things and people produce or consume that information.”

Basically, edge computing brings logic, data and operational decisions closer to the IoT devices, rather than relying on a server somewhere in the cloud. There are many business scenarios when that shift to the edge is important. 

The SensorOcean Controller can be placed in both the cloud and on the edge, in the same network with the sensors and devices. We provide a cloud version of the Controller, to which you can connect via the platform gateway (MQTT Gateway). This solution provides secure, high performance and robust operation of your sensors. We believe that it works fine in most cases. Nevertheless, we support edge deployment of the controller and MQTT broker for enterprise-level IoT applications.

### Cloud

The cloud components of the SensorOcean platform are based on a high-performance time-series databases, secured server core, API, messaging services, and web applications. 

We consider security and data privacy as a top priority. Therefore, you can access your data through the user web application and API only. 

The SensorOcean scalable cloud infrastructure is being constantly monitored and adjusted to support all your projects. Also, we are working on the development of AI-based solutions to provide data insights services. 
