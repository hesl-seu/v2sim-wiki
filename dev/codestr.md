## Code Structure of V2Sim

This page introduces the main code structure of V2Sim. It is intended for users and developers who want to understand where different functions are implemented and how the main modules work together.

V2Sim is organized as a Python package. Its core responsibility is to coordinate traffic simulation, vehicle energy behavior, charging stations, gas stations, integrated power-grid simulation and auxiliary plugins, logging, and result analysis.

---

## 1. Overall Structure

A typical V2Sim source tree contains several major parts:

```text
v2sim/
    core.py
    wrapper.py
    sim/
    gen/
    hub/
    veh/
    plugins/
    stats/
    gui/
    plot/
    app/
    net.py
    utils.py
    locale/
```

Each part has a relatively clear responsibility:

| Module       | Main purpose                                                    |
| ------------ | --------------------------------------------------------------- |
| `core.py`    | Creates and runs a V2Sim simulation instance.                   |
| `wrapper.py` | Provides high-level command-line simulation interfaces.         |
| `sim/`       | Contains traffic simulation backends such as SUMO and UXsim.    |
| `gen/`       | Generates vehicles, trips, charging stations, and gas stations. |
| `hub/`       | Manages charging stations and gas stations.                     |
| `veh/`       | Defines vehicle models and vehicle behavior.                    |
| `plugins/`   | Provides auxiliary plugin interfaces; PDN/V2G are integrated in `sim/pdncore.py`.      |
| `stats/`     | Records and writes simulation statistics.                       |
| `gui/`       | Contains graphical user interface components.                   |
| `plot/`      | Provides result plotting and post-processing tools.             |
| `app/`       | Provides command-line and GUI entry points.                     |
| `net.py`     | Loads, converts, partitions, and manages road networks.         |
| `utils.py`   | Provides file detection, configuration, and helper functions.   |

---

## 2. Entry Points

The `app/` directory contains executable entry points.

Common tools include:

```text
app/sim_single.py
app/gui_main.py
app/gui_para.py
app/cmd_gen_trip.py
app/cmd_gen_cs.py
app/cmd_split.py
app/cmd_convert.py
app/cmd_plot.py
```

These files are usually not where the main simulation logic is implemented. Instead, they parse user input and call the corresponding internal modules.

For example:

* `sim_single.py` starts a normal single-case simulation.
* `gui_main.py` opens the main graphical interface.
* `gui_para.py` opens the parallel case runner.
* `cmd_split.py` calls the network partitioning tool.
* `cmd_gen_trip.py` generates vehicle trips.
* `cmd_gen_cs.py` generates charging stations or gas stations.
* `cmd_plot.py` plots simulation results.

In other words, files in `app/` are mostly user-facing entrances.

---

## 3. Core Simulation Layer

The central simulation control logic is implemented in:

```text
core.py
wrapper.py
```

### `core.py`

`core.py` defines the main `V2SimInstance`.

A `V2SimInstance` manages:

* project loading;
* traffic backend creation;
* plugin creation;
* statistic writer creation;
* simulation start;
* simulation step;
* simulation stop;
* state saving;
* progress reporting.

The simulation loop is also controlled here. In each step, V2Sim updates the traffic backend, runs plugins before and after the step, records statistics, and updates progress information.

### `wrapper.py`

`wrapper.py` provides a higher-level interface around `core.py`.

It handles:

* command-line arguments;
* generation commands;
* plotting commands;
* temporary parameter changes;
* single-case simulation execution.

For normal command-line simulation, the execution usually flows like this:

```text
app/sim_single.py
    -> wrapper.py
        -> core.py
            -> sim backend
            -> plugins
            -> stats
```

---

## 4. Traffic Simulation Backends

Traffic backends are implemented in:

```text
sim/
```

The two main backends are:

```text
sim/sumo.py
sim/ux.py
```

### SUMO Backend

The SUMO backend connects V2Sim with SUMO through TraCI.

It is responsible for:

* inserting vehicles into SUMO;
* setting SUMO routes;
* handling precise edge positions;
* detecting arrivals;
* processing fast charging, slow charging, and gas station stops;
* removing vehicles from SUMO when they enter V2Sim-managed station states.

In SUMO mode, vehicles and stations may be located at specific positions on road edges. This makes SUMO suitable for detailed road-level simulation.

The SUMO backend may also use helper files such as:

```text
sim/sumo_backend.py
```

This file encapsulates lower-level interaction with SUMO, such as stepping SUMO, reading vehicle states, changing routes, and handling stops.

### UXsim Backend

The UXsim backend is implemented in:

```text
sim/ux.py
```

UXsim is lighter and more abstract than SUMO. It usually works with node/link-level traffic movement rather than detailed lane-level behavior.

In UXsim mode:

* stations are bound to nodes;
* vehicle movement is less detailed;
* simulation can be faster;
* partitioned UXsim can be used for acceleration in suitable Python environments.

---

## 5. Vehicle Models

Vehicle-related classes are located in:

```text
veh/
```

This part defines different vehicle types, such as:

* electric vehicles;
* gasoline vehicles;
* vehicle states;
* trip information;
* energy consumption;
* charging or refueling behavior.

V2Sim vehicles are not just traffic objects. They also contain energy-related states, such as:

* state of charge;
* battery capacity;
* energy consumption rate;
* charging preference;
* current trip;
* current station;
* vehicle status.

The traffic backend moves the vehicle on the road, while the vehicle model determines whether it can continue, whether it needs charging, and how its energy state changes.

---

## 6. Station and Hub System

Charging stations and gas stations are implemented in:

```text
hub/
```

This module manages:

* fast charging stations;
* slow charging stations;
* gas stations;
* station queues;
* charging slots;
* charging prices;
* station power;
* station revenue and cost;
* offline periods.

The station system is separated from the traffic backend. A vehicle is removed from the traffic simulator when it enters a station, and V2Sim then updates the station and vehicle state internally.

This separation makes it easier to keep a unified charging and refueling model across both SUMO and UXsim.

---

## 7. Traffic and Station Generation

Generation tools are implemented in:

```text
gen/
```

This module can generate:

* vehicle trips;
* electric vehicles;
* gasoline vehicles;
* fast charging stations;
* slow charging stations;
* gas stations.

For SUMO cases, generated trips and stations may use edge positions. For UXsim cases, generated stations usually bind to nodes.

The generation module may use:

* road network files;
* probability tables;
* POI files;
* polygons;
* charging station CSV files;
* gas station CSV files;
* user-specified parameters.

Typical command-line tools that call this module include:

```text
v2sim-gen-trip
v2sim-gen-cs
```

---

## 8. Road Network Module

Road network handling is implemented mainly in:

```text
net.py
```

This file defines road network structures such as nodes and edges.

It is responsible for:

* loading raw V2Sim road networks;
* loading SUMO road networks;
* converting geographic coordinates;
* finding nearest nodes;
* finding nearest edges;
* finding positions on SUMO edges;
* partitioning road networks;
* exporting converted networks.

For SUMO, `net.py` can project a longitude-latitude point to the nearest road edge and calculate its longitudinal position on that edge. This is important for placing charging stations and gas stations accurately.

For partitioned simulation, `net.py` also provides road network splitting and partition ID assignment.

---

## 9. Plugin System

Plugins are implemented in:

```text
plugins/
```

The plugin system allows V2Sim to extend its behavior without modifying the core simulation loop.

A plugin may be used for:

* power distribution network simulation;
* charging control;
* pricing control;
* external data exchange;
* customized decision logic;
* additional monitoring.

Plugins are called at specific points in the simulation, such as before and after each simulation step.

The core simulation loop does not need to know every detail of a plugin. It only calls the plugin interface.

---

## 10. Statistics and Logging

Simulation statistics are implemented in:

```text
stats/
```

This module records time-series data during simulation.

Common statistics include:

* charging station load;
* slow charging station load;
* gas station state;
* vehicle counts;
* power-grid-related quantities;
* plugin-defined statistics.

Trip-level events are recorded by the trip logger. These events may include:

* vehicle departure;
* vehicle arrival;
* entering a charging station;
* leaving a charging station;
* entering a gas station;
* leaving a gas station;
* depletion;
* failure and recovery events.

The result files are later used by plotting tools and result viewers.

---

## 11. GUI Module

The graphical interface is implemented in:

```text
gui/
```

The GUI module contains many window classes, including:

* welcome window;
* main case editor;
* progress window;
* parallel runner;
* result viewer;
* plugin manager;
* conversion tool;
* station editor;
* vehicle editor.

The GUI does not replace the core simulation logic. Instead, it helps users edit configuration, generate files, start simulations, and inspect results.

A typical GUI workflow is:

```text
gui_main.py
    -> WelcomeBox
        -> MainBox
            -> load case
            -> edit parameters
            -> run simulation
```

---

## 12. Plotting Module

Result plotting is implemented in:

```text
plot/
```

The plotting tools read simulation result files and generate figures.

They may plot:

* charging station load;
* slow charging load;
* gas station statistics;
* bus voltage;
* generator output;
* line current;
* energy storage state;
* photovoltaic or wind output;
* accumulated station usage.

The plotting module is usually used after simulation, not during simulation.

---

## 13. Utility Module

Common helper functions are implemented in:

```text
utils.py
```

This file includes:

* case file detection;
* XML reading;
* configuration loading;
* recent project management;
* saved-state folder detection;
* Python version checking;
* small file utilities.

Many other modules depend on `utils.py` because it provides basic project and file handling functions.

---

## 14. Locale and Text Resources

Language-related text is stored in:

```text
locale/
```

This part provides user-facing messages, warnings, error messages, and GUI labels.

Separating text resources from simulation logic makes the code easier to maintain and translate.

---

## 15. Typical Execution Flow

A normal simulation usually follows this flow:

```text
1. User starts V2Sim from GUI or command line.
2. V2Sim detects case files.
3. V2Sim loads road network, vehicles, stations, and configuration.
4. V2Sim creates the selected traffic backend.
5. V2Sim creates plugins and statistics writers.
6. Vehicles wait in the pending state.
7. Vehicles depart according to their trip schedules.
8. The traffic backend moves driving vehicles.
9. V2Sim handles arrivals, charging, refueling, parking, and depletion.
10. Events and statistics are recorded.
11. The simulation ends and result files are written.
```

This flow is mostly the same for SUMO and UXsim. The main difference is how the traffic backend moves vehicles and represents road positions.

---

## 16. Developer Tips

For developers, the following files are good starting points:

| Goal                                | Recommended files                    |
| ----------------------------------- | ------------------------------------ |
| Understand the main simulation loop | `core.py`                            |
| Understand command-line simulation  | `wrapper.py`, `app/sim_single.py`    |
| Modify SUMO behavior                | `sim/sumo.py`, `sim/sumo_backend.py` |
| Modify UXsim behavior               | `sim/ux.py`                          |
| Modify vehicle behavior             | `veh/`                               |
| Modify charging station behavior    | `hub/`                               |
| Modify trip or station generation   | `gen/`                               |
| Modify GUI behavior                 | `gui/`                               |
| Modify statistics output            | `stats/`                             |
| Modify road network processing      | `net.py`                             |

A useful rule is:

```text
If it is about vehicle decisions, check veh/ and sim/.
If it is about traffic movement, check sim/.
If it is about station behavior, check hub/.
If it is about generated case files, check gen/.
If it is about outputs, check stats/ and plot/.
If it is about the GUI, check gui/.
```

---

## 17. Summary

V2Sim is organized around a clear separation of responsibilities.

The core module controls the simulation loop. The traffic backend moves vehicles. The vehicle module stores vehicle energy and trip states. The hub module manages charging and refueling stations. The generation module creates input files. The plugin and statistics modules extend and record the simulation. The GUI and app modules provide user-facing tools.

This structure allows V2Sim to support different traffic backends, station models, plugins, and result analysis tools under one unified simulation framework.
