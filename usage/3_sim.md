# Simulation
Back to the first page `Simulation`, you can set the parameters of simulation. 

![alt text](../imgs/3.png)

### Project Information
If you are using `v2sim-gui`, please make sure there are no red alert in the left column. Otherwise, please go to the corresponding page to create the files first.

### Basic Information
+ **Start Time**: The start time of simulation.
+ **End Time**: The end time of simulation.
+ **Break at**: The actual end time of simulation. This parameter is used for resume simulation from saved states. For UXsim cases, when loading a saved states, its parameters cannot be modified.
+ **Time step**: The simulation step for V2Sim.
+ **Randomize seed**: Randomization seed for V2Sim. Theoretically, same seed will produce same results.

Other information will be introduced in [advanced techniques](/advanced/main_options).

> **IMPORTANT NOTE**: The parameters in `Basic Information `will not be saved until `Start Simulation!` is clicked! The `Save` button in `Plugins` just save the plugin information.

### Plugins
Plugins are used to implement power distribution network (PDN) and vehicle-to-grid function. Other customized functions are also implemented by plugins, whose details are introduced in [this page](/dev/plugins).

### Statistics
The statistics panel provides options of logging. Tick the data only necessary as more logging takes more time, especially the EV item. Here are some tips:
+ Generator, Bus, Line, PV/Wind, ESS are only available when PDN is enabled.
+ UTN is only available for UXsim simulator.

### Start simulation
After completing all the configurations, click `Start simulation!`. The window will shut down after the click. Please wait patiently during simulation. It may cost several hours when simulate a large real-world network. You can watch the progress and estimated time required displayed in the command prompt.