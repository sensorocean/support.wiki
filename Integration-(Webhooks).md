The SensorOcean platform uses webhooks or user-defined HTTP callbacks to integrate with third-party applications and platforms.

In automation scenarios (workflow), at any step, you can call a webhook or REST API endpoint of any third-party application or platform by calling the [use_call_webhook](https://github.com/sensorocean/support/wiki/Workflow:-Methods#method-use_call_webhook) method.

On the other hand, if you need to call a SensorOcean's method from another application, triggered by some event outside our platform, you can use the webhooks that can be configured in the Workflow tab of the network's settings.

You can configure webhooks for the following methods:

Set a Sensor to a certain value. The Sensor must be an actuator type.

```json
{
  "nodeid": <int>,
  "sensorid": <int>,
  "v_type": <int>,
  "payload": <int>|<float>|<str>,
  "force": 0|1
}
```

Activate or deactivate a network to start/stop processing data from its sensors.

```json
{
  "network_on": <boolean>
}
```

Set a new GPS position of a network.

```json
{
  "longitude": <float>,
  "latitude": <float>
}
```

To call the webhook, send a POST request to the webhook URL. We will use the default parameters that you saved in the webhook's configuration form, or you can send custom ones in the body of the request (see the examples before).

Do not forget to add an authentication Token of the project's owner to the Headers of the request. The token works as a combined username and password to access the SensorOcean's API. It can be configured in the Security section of the Account page of the project's owner.

```json
"headers": { "Authorization": "Token <Token>" }
```
