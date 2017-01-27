## Workflow Title

###General

- Introduce the workflow (What interactions are going to be shown?)

###Diagram

- Include a high level diagram (a flowchart may be a tool here) showing what components are involved in the workflow being shown and the order in which they are used
- For example, look at discovering devices. There could be a flow chart starting at the adapter, ending at the UI, showing the order in which each component along the way is used

###Technical Explanation

- For each component in the flowchart, add a technical explanation for what is happening in our code using **concrete** examples from our project
- For example, for the first stage in adding a new device, we need to show **specifically** the meta data we **actually** pulled from a real device, what we did to that information, and in what exact form that information is being forwarded to the next component in the flowchart   

###Notes
Some interactions that need to be shown using something similar to this are:
* Adding a new device
* Removing a device
* Generating a request through the UI
* Having an event generated from a device
* Restarting the hub
