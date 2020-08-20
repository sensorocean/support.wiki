Whenever the platform's Controller receives data from a sensor or device 
it comes as a [JSON object](https://github.com/sensorocean/support/wiki/Workflow:-Format-of-sensor's-data) that can be used for automation of various scenarios and behavior of the sensor's network.

You can specify such a scenario on the Workflow tab of network's settings. 

It is simple. A workflow is a sequence of steps (processes) that starts from the initial point (input) and ends on the final one (end). Each process must continue to other processes based on conditions. 

The [JSON object](https://github.com/sensorocean/support/wiki/Workflow:-Format-of-sensor's-data) is available for reference at each step of the workflow. 

At each process you can call a [method with JSON parameters](https://github.com/sensorocean/support/wiki/Workflow:-Methods) 
to perform certain actions or run a script (JavaScript) to make calculations and update the JSON object for next steps.