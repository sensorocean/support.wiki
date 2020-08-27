Whenever the platform's controller receives data from a sensor or device 
it comes as a [JSON object](https://github.com/sensorocean/support/wiki/Workflow:-Sensor's-data-format) that can be used for automation of various scenarios and behavior of the sensor's network.

You can specify such a scenario on the _Workflow_ tab of the network's settings. 

It is simple. A workflow is a sequence of steps (_processes_) that is triggered by an event of receiving data from a sensor, 
starts from the initial point (_input_), and ends on the final one (_end_). 

Each process must continue to other processes based on specified conditions. The data from the sensor and context ([JSON object](https://github.com/sensorocean/support/wiki/Workflow:-Sensor's-data-format)) is available for reference at each step of the workflow. 

At each process, you define a [method with JSON parameters](https://github.com/sensorocean/support/wiki/Workflow:-Methods) 
to perform certain actions or run a [script (JavaScript)](https://github.com/sensorocean/support/wiki/Workflow:-Methods#use_script) to make calculations and update the context of the [JSON object](https://github.com/sensorocean/support/wiki/Workflow:-Sensor's-data-format) for the next steps of the workflow.

When the workflow is set, please ensure it is valid, i.e. all processes are in green color, save it, and check for a confirmation from the controller in the log on the _Controller_ tab of the network's settings interface. 

The log on the _Controller_ tab reflects the state of the network as well as the results of the automation ([the workflow methods](https://github.com/sensorocean/support/wiki/Workflow:-Methods)).
