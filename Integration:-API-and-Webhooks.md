The SensorOcean platform uses **REST API calls** and **webhooks** (or user-defined HTTP callbacks) to integrate with third-party applications and platforms.

In automation scenarios (workflow), at any step, you can call a REST API endpoint of any third-party application or platform by calling the [use_call_api](https://github.com/sensorocean/support/wiki/Workflow:-Methods#method-use_call_api) method.

On the other hand, if you need to call a SensorOcean's method from another application, triggered by some event outside our platform, you can use the webhooks that can be configured in the _Workflow_ tab of the network's settings. You can configure webhooks for the following methods:

1. Set a Sensor to a certain value. The Sensor must be an actuator type.

```
{
  "nodeid": <int>,
  "sensorid": <int>,
  "v_type": <int>,
  "payload": <int>|<float>|<str>,
  "force": 0|1
}
```

2. Activate or deactivate a network to start/stop processing data from its sensors.

```
{
  "network_on": <boolean>
}
```

3. Set a new GPS position of a network.

```
{
  "longitude": <float>,
  "latitude": <float>
}
```

To call a webhook, send a **POST request** to the **webhook URL** that you can copy in the webhook's configuration form. We will use the default parameters that you saved in the form, or you can send custom ones in the _body_ of the request (see the examples of the method's parameters before).

To authorise add an authentication Token of the project's owner to the _headers_ section of the request. 
```
"headers": { "Authorization": "Token <Token>" }
```
The token works as a combined username and password to access the SensorOcean's API. It can be configured in the _Security_ section of the _Account_ page of the project's owner.
