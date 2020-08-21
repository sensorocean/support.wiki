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