Whenever the platform's controller receives data from a sensor or device 
it comes as a [JSON object](https://github.com/sensorocean/support/wiki/Workflow:-Format-of-sensor's-data) that can be used for automation of various scenarios and behavior of the sensor's network.

You can specify such a scenario on the _Workflow_ tab of the network's settings. 

It is simple. A workflow is a sequence of steps (processes) that starts from the initial point (input) and ends on the final one (end). Each process must continue to other processes based on conditions. 

The [JSON object](https://github.com/sensorocean/support/wiki/Workflow:-Format-of-sensor's-data) is available for reference at each step of the workflow. 

At each process, you can call a [method with JSON parameters](https://github.com/sensorocean/support/wiki/Workflow:-Methods) 
to perform certain actions or run a script (JavaScript) to make calculations and update the JSON object for the next steps.

When the workflow is set, please ensure it is valid, i.e. all processes are in green color, save it, and check for a confirmation from the controller in the log on the _Controller_ tab of the network's settings interface. 

The log on the _Controller_ tab reflects the state of the network as well as the results of the automation ([the workflow methods](https://github.com/sensorocean/support/wiki/Workflow:-Methods)).
