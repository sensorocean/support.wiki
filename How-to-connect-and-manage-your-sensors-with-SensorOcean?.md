It is a very simple process! Just follow the steps bellow.

### 1. Register at [cloud.sensorocean.com](https://cloud.sensorocean.com)

The platform is in the stage of final tuning. Therefore, at the moment, we grant access to the platform by request only. Please, send us a message at support@sensorocean.com with a few words about the project. We will get back to you with a **redeem code** that you can use in the registration process.

### 2. Create a network

Create a network on the Networks page, and copy the **YOUR_GATEWAY_ID**. The gateway ID is a UUID string, a unique identifier of your network that looks like this: _en8af0l9-1y7f-443d-a7aa-7c7cfbb37b33_.

### 3. Connect your gateway

Use your SensorOcean **credentials** to connect the gateway to the SensorOcean MQTT broker:

```
host:  mqtt.sensorocean.com
port:  1883 for open connection or 8883 for encrypted connection
```

Use the following MQTT topics to publish readings from your sensors, and subscribe your gateway to inputs for actuators from the SensorOcean controller:

```
publish:   YOUR_GATEWAY_ID-out
subscribe: YOUR_GATEWAY_ID-in
```

You can find some examples of the sketches for ESP8266 gateway [here](https://github.com/sensorocean/support/tree/master/examples/gateway).

### 4. Discover your network

The SensorOcean automatically collects information about the gateway, its nodes and sensors. Go to the cloud.sensorocean.com application, and check if all elements of the network are discovered. If not, please, check if all settings are correct: the SensorOcean **host**, **port**, **credentials**, and **YOUR_GATEWAY_ID**. Then try again.

**That's it! You are connected!** 😄

### 5. Operate data from your sensors and devices

Use the [cloud.sensorocean.com](https://cloud.sensorocean.com) web application to operate your sensors and devices, manage networks, automate workflow and logic, implement business scenarios, and connect your sensors to third-party platforms with webhooks.
