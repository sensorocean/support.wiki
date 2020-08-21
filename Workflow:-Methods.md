At each process of the workflow, you can specify: 
- a **method** and its parameters (JSON) to run at this step of the workflow or 
- a **script** (JavaScript) to implement business logic.

### Method: use_set_sensor	

Set new value (_payload, v_type_) of the sensor (_sensorid, nodeid_). Set the _force_ parameter to 1 if you need to set the new value even if the sensor's current value already equals the _payload_. 

```
{ 
  "nodeid": 0, 
  "sensorid": 0, 
  "v_type": "", 
  "payload": "", 
  "force": 0 
}
```

### Method: use_send_email	

Send Email Message (_subject, message_) to an email address (_to_). The _context_ parameter is optional, could be one of the following:

- **one**: add the JSON object of the sensor's data to the message
- **all**: add the JSON object of all sensors of the network to the message
- **none**: add nothing

The _interval_ parameter is optional, sets interval in seconds between emails from the same network, i.e. any email message of the network's workflow shall be sent not more often than the _interval_ seconds. 
**To avoid spamming the minimal and default interval is 600 (10 minutes).**

```
{ 
  "to": "", 
  "subject": "", 
  "message": "", 
  "context": "none|one|all", 
  "interval": 600 
}
```

### Method: use_set_network_position	

Each network has GPS coordinates (_longitude, latitude_), so we assume all sensors of the network have the same position. You can define a new GPS position of the network with this method.

> If you have a GPS sensor in the network you can receive its coordinates, parse them with a script, and then call this method to set a new GPS position of the network.
 
```
{ 
  "longitude": 0.0, 
  "latitude": 0.0 
}
```
