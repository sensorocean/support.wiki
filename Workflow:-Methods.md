At each process of the workflow, you can specify: 
- a **method** and its parameters (JSON) to run at this step of the workflow or 
- a **script** (JavaScript) to implement business logic.

### use_set_sensor	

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

### use_send_email	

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