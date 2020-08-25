At each process of the workflow, you can specify: 
- a **method** and its parameters (JSON) to run at this step of the workflow or 
  - [use_set_sensor](#method-use_set_sensor)
  - [use_send_email](#method-use_send_email)
  - [use_set_network_position](#method-use_set_network_position)
  - [use_call_webhook](#method-use_call_webhook)
- a [**script**](#use_script) (JavaScript) to implement business logic.

### Method: use_set_sensor	

Set new value (_payload, v_type_) of the sensor (_sensorid, nodeid_). The sensor must be an actuator type. Set the _force_ parameter to 1 if you need to set the new value even if the sensor's current value already equals the _payload_. 

```json
{ 
  "nodeid": 0, 
  "sensorid": 0, 
  "v_type": "", 
  "payload": "", 
  "force": 0 
}
```
You can [use variables](#using-variables) for the _nodeid, sensorid, payload_ parameters.

### Method: use_send_email	

Send Email Message (_subject, message_) to an email address (_to_). The _context_ parameter is optional, could be one of the following:

- **one**: add the JSON object of the sensor's data to the message
- **all**: add the JSON object of all sensors of the network to the message
- **none**: add nothing

The _interval_ parameter is optional, sets interval in seconds between emails from the same network, i.e. any email message of the network's workflow shall be sent not more often than the _interval_ seconds. 
**To avoid spamming the minimal and default interval is 600 (10 minutes).**

```json
{ 
  "to": "", 
  "subject": "", 
  "message": "", 
  "context": "none|one|all", 
  "interval": 600 
}
```
You can [use variables](#using-variables) for the _subject, message_ parameters.

### Method: use_set_network_position	

Each network has GPS coordinates (_longitude, latitude_), so we assume all sensors of the network have the same position. You can define a new GPS position of the network with this method.

> If you have a GPS sensor in the network you can receive its coordinates, parse them with a script, and then call this method to set a new GPS position of the network.
 
```json
{ 
  "longitude": 0.0, 
  "latitude": 0.0 
}
```
You can [use variables](#using-variables) for the parameters.

### Method: use_call_webhook	

Call a webhook (REST API) of a third-party application/platform. The _url_ and the _method_ (GET, POST, PUT, PATCH, DELETE) parameters are mandatory, all other parameters are optional:

- _headers_: JSON object of the webhook's headers (tokens, credentials, etc)
- _data_: JSON object of the webhook's data (data to transfer)
- _response_key_: name of the key with **response object**, shall be added as a child element to the context key of the [JSON object](https://github.com/sensorocean/support/wiki/Workflow:-Sensor's-data-format), so you can use it in the next steps of the workflow. If not set the default name _"use_call_webhook_response"_ shall be used. The **response object** contains two keys: 
  - status_code: the status code of the response (i.e. 200, 404, 500, etc) 
  - response: the response from the webhook/API itself.

```json
{ 
  "url": "", 
  "method": "GET|POST|PUT|PATCH|DELETE", 
  "headers": {}, 
  "data": {}, 
  "response_key": "" 
}
```
You can [use variables](#using-variables) for the _url, headers, data_ parameters.

### use_script	

The Controller has a scripting engine (JavaScript). Call this method to run a script. 

You can have several functions in the script but there must be one function with the name "_main_". 

The _obj_ parameter of the _main_ function is the [JSON object](https://github.com/sensorocean/support/wiki/Workflow:-Sensor's-data-format) with the data from the sensor and its context. The _main_ function must return a JSON object (_result_) that shall be added to the context key of the [JSON object](https://github.com/sensorocean/support/wiki/Workflow:-Sensor's-data-format) to be used in the next steps of the workflow.
 
> Due to performance reasons, the scripts have limitations in time and memory usage, so keep them simple.

```javascript
function main(obj) { 
  var result = {}; 
  // Your code here 
  
  // Update the context with a result, 
  // new key/value pairs to be used in the next steps of the workflow,
  // shall be added as child elements to the context key.
  result["my_new_key_1_to_the_context"] = "";   
  result["my_new_key_2_to_the_context"] = {};   

  return result; 
}
```

### Using variables

Using curly brackets {} you can refer to the [JSON object](https://github.com/sensorocean/support/wiki/Workflow:-Sensor's-data-format) attributes in the JSON parameters of the methods, like in the following examples:

```json
{
  "nodeid": 1,
  "sensorid": "{sensorid}",
  "v_type": "V_TEXT",
  "payload": "{context.truck_location}"
}
```

```json
{ 
  "to": "test@example.com", 
  "subject": "Hello {context.subject_text}", 
  "message": "The temperature is {payload} °C", 
  "context": "one"
}
```

```json
{
  "url": "https://nominatim.openstreetmap.org/reverse?format=jsonv2&lon={context.lon}&lat={context.lat}&zoom=18&addressdetails=18",
  "method": "GET",
  "headers": {},
  "data": {},
  "response_key": "osm"
}
```
