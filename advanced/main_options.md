## Advanced Simulation Options

This section introduces the main options in the V2Sim GUI. These options control how the simulation is loaded, saved, routed, and executed.

---

## Load State

### Never

Do not load any previous simulation state.

The simulation starts from the original case files. This is the most common option for a new simulation.

### From last result

Load the saved state from the latest result folder.

Use this option when you want to continue a previous simulation from its saved state.

### From case folder

Load the saved state stored inside the case folder.

Use this option when the case itself already contains a saved simulation state.

---

## Save State

### When aborted

Save the simulation state if the simulation is interrupted.

This is useful for long simulations, because you can continue later instead of restarting from the beginning.

### When simulation ended

Save the simulation state after the simulation finishes normally.

This is useful when the final state needs to be reused or inspected later.

### Copy state to the case folder when aborted or ended

Copy the saved state back to the case folder.

This makes the saved state easier to reuse with the “From case folder” option.

---

## Routing Algorithm

### astar

Select the routing algorithm used by V2Sim.

`astar` is usually a good default choice. It is faster than a full shortest-path search on large networks while still finding reasonable routes.

---

## UXsim Options

### Disable parallel simulation

Disable UXsim parallel simulation.

Use this option when debugging, when parallel execution causes problems, or when the Python environment does not support real parallel execution.

### Show progress

Show UXsim’s internal progress information.

This is useful for observing the traffic simulation process, but it may produce more console output.

### Randomize traffic

Randomize traffic behavior in UXsim.

Use this option when you want traffic movement to include random variation instead of being fully deterministic.

---

## SUMO Options

### Visualize road network

Open SUMO with road network visualization.

This is useful for checking whether vehicles, routes, and station locations are reasonable. It may slow down the simulation.

### Deduct driving electricity only once

Avoid deducting driving electricity repeatedly.

This option is useful when SUMO itself reports route movement and V2Sim also estimates driving energy. Enabling it helps prevent duplicated electricity consumption calculation.

### Raise routing error

Stop the simulation when SUMO routing fails.

If this option is disabled, V2Sim may suppress some routing errors and continue the simulation. Enable it when debugging route generation problems.

### Mesoscopic simulation

Run SUMO in mesoscopic mode.

Mesoscopic simulation is less detailed than microscopic simulation, but it can be more suitable for larger networks or long simulations. Disable this option if detailed vehicle-level behavior is required.

## Integrated PDN/Charging

### Estimator and Calculator
The PDN solving follows an "Optimal power flow + Power flow calculation" paradigm. The former is named "Estimator", while the latter is named "Calculator".

### MLRP: Maximal Load Reduction Proportion
The maximal load reduction proportion should be in 0 to 1.

### Source bus
When Calculator is OpenDSS, source buses must be assigned in this field. Different buses are split by commas.

### Reducible buses
Buses whose charging load can be reduced, working with MLRP. `%all%` stands for all buses.

### Solver
Solver used for optimal power flow. Fill in any cvxpy compatible solver name.

### Max workers
If max workers are greater than 1, parallel calculation will be enabled when there are multiple islands. However, this may cause CPU competition and lower speed if the solvers have already be parallel.


## Case configuration file

Use `preferences.v2simcfg` (JSON). The public CLI reads this name; rename older `preference.v2simcfg` files or use a version with alias support. Do not retain two conflicting configurations.

```json
{
  "start_time": 0,
  "end_time": 86400,
  "traffic_step": 10,
  "charging_mode": "unordered",
  "pdn_interval": 300,
  "pdn_estimator": "DistFlow",
  "pdn_calculator": "None",
  "pdn_solver": "ECOS"
}
```

`charging_mode` supports `unordered`, `smartcharge`, `v2g`, and `v2g_manual`. The last two require nonempty `v2g_online`, e.g. `[[28800,36000]]`, with each start less than its end.
