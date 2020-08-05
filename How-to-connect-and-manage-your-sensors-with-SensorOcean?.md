It is a very simple process! Just follow the steps bellow.

### 1. Register at [cloud.sensorocean.com](https://cloud.sensorocean.com) 

The platform is in the stage of final tuning. Therefore, at the moment, we grant access to the platform by request only. Please, send us a message at support@sensorocean.com with a few words about the project. We will get back to you with a **redeem code** that you can use in the registration process.

### 2. Create a network

Create a network on the Networks page, and copy its **Gateway ID**. The Gateway ID is a UUID string that is used as a unique identifier of your network. 

### 3. Connect your gateway

Use your SensorOcean **credentials** and the **Gateway ID** in the sketch of the network gateway (ESP8266 or other board that connects to the Internet) to connect the gateway to the SensorOcean MQTT broker:

```
host:  mqtt.sensorocean.com
port:  1883 for open connection or 8883 for encrypted connection
```

You can find some examples of sketches for gateway [here](https://github.com/sensorocean/support/tree/master/examples/gateway).

### 4. Discover your network

The SensorOcean automatically collects information about the gateway, its nodes and sensors. Go to the cloud.sensorocean.com application, and check if all elements of the network are discovered. If not, please, check if all settings are correct: credentials, gateway ID, SensorOcean host and port. Then try again. 


**That's it! You are connected!** 😄 


### 5. Operate data from your sensors and devices

Use the [cloud.sensorocean.com](https://cloud.sensorocean.com) web application to operate your sensors and devices, manage networks, automate workflow and logic, implement business scenarios, and connect your sensors to third-party platforms with webhooks. 

### 6. Share with your team

Share your project with other users. On the Project page you can describe the project and create your team. There are three roles in the platform: Owner, Administrator and User. Here is the roles' permission matrix:


| Feature | Owner | Admin | User |
| ------- | ----- | ----- | ---- |
| Sensors Dashboard             | + | + | + |
| Statistics Dashboard          | + |   |   |
| Managing Networks             | + | + |   |
| Configuring Sensors           | + | + |   |
| Configuring Workflow          | + | + |   |
| Configuring Webhooks          | + | + |   |
| Sensors on a Map              | + | + | + |
| Topology of Networks          | + | + |   |
| Project Wiki Page             | + | + | + |
| Project Wiki Page (edit)      | + | + |   |
| Project Team                  | + |   |   |
| User Profile                  | + | + | + |
| Billing and Security          | + |   |   |



