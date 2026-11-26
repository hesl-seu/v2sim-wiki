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
+ **Randomize seed**: Randomization seed for V2Sim. Use the same seed for comparisons; parallel execution and version differences may still affect reproducibility.

### Integrated PDN/Charging
+ Charging mode: unordered / smartcharge / v2g / v2g_manual
    - **unordered**: EVs always charge at their maximal power until fully charged, may causing power grid to overload.
    - **smartcharge**: PDN and EVs will negotiate the power of charging. If PDN is likely to overload, EV charging power will be lowered.
    - **v2g**: EVs can discharge to PDN in **V2G online ranges**. During the ranges, the power needed by EVs are lowered immediately and EVs will not try to be fully charged. In other time, EV still tries to be charged at maximal power until fully charged.
+ PDN interval: The interval of solving PDN, in seconds.

Other information will be introduced in [advanced techniques](/advanced/main_options).

> **IMPORTANT NOTE**: The parameters in `Basic Information `will not be saved until `Start Simulation!` is clicked! The `Save` button in `Plugins` just save the plugin information.

### Plugins
PDN and V2G are integrated core features since 1.6, not plugins. Auxiliary plugins implement optional functions such as overcurrent protection. See [this page](/dev/plugins).

### Statistics
The statistics panel provides options of logging. Tick the data only necessary as more logging takes more time, especially the EV item. Here are some tips:
+ Generator, Bus, Line, PV/Wind, ESS are only available when PDN is enabled.
+ UTN is only available for UXsim simulator.

### Start simulation
After completing all the configurations, click `Start simulation!`. The window will shut down after the click. Please wait patiently during simulation. It may cost several hours when simulate a large real-world network. You can watch the progress and estimated time required displayed in the command prompt.

`v2g_manual` is the manual V2G dispatch mode. Both `v2g` and `v2g_manual` require explicit nonempty `v2g_online` ranges. See Advanced Options.
