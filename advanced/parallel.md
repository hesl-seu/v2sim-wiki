## Running Partitioned and Parallel Simulations

This page explains how to use V2Sim’s operation tools for parallel case execution and partitioned traffic simulation.

It covers three common tasks:

1. running multiple cases with `v2sim-para`;
2. splitting UXsim and SUMO road networks with `v2sim-split`;
3. editing SUMO partition files to choose microscopic or mesoscopic mode for each partition.

This page focuses on user operation. It does not explain the internal simulation mechanism in detail.

---

## 1. Two Different Meanings of “Parallel”

In V2Sim, there are two different ideas that are easy to confuse.

The first is **running multiple cases at the same time**. This is what `v2sim-para` is mainly used for. It can start several independent V2Sim simulations in parallel. Each case has its own input folder, output folder, parameters, and progress.

The second is **partitioned traffic simulation inside one case**. In this mode, the road network of one case is divided into several partitions. The traffic backend then handles these partitions separately.

These two features can be used independently.

For example:

```text
Use v2sim-para:
    Run Case A, Case B, and Case C at the same time.

Use v2sim-split:
    Split one large road network into several partitions.

Use both:
    Run several already-partitioned cases at the same time. This can oversubscribe CPU resources and should be benchmarked carefully.
```

---

## 2. Python Version Requirement

Partitioned UXsim simulation can benefit from true parallel execution only when Python supports running CPU-bound threads in parallel.

Recommended environment:

```text
Python 3.14 free-threaded build
```

If the normal CPython build with the GIL enabled is used, UXsim partitioning may fall back to single-world execution or may not bring meaningful speedup.

For SUMO partitioning, this Python requirement is less important for acceleration. SUMO partitioning in V2Sim is mainly used for model organization and multi-scale simulation. It should not be expected to accelerate the simulation.

---

## 3. Running Multiple Cases with v2sim-para

`v2sim-para` is used to run multiple V2Sim cases at the same time.

It is useful when you want to:

* run several case folders together;
* compare different parameter settings;
* run a small parameter sweep;
* change station slots, simulation time, or traffic step for multiple runs;
* monitor the progress of all runs in one window.

#### Opening v2sim-para

You can open the parallel runner in one of two ways.

From command line:

```bash
v2sim-para
```

Or from the V2Sim GUI welcome window:

```text
Open V2Sim GUI
    -> choose the parallel / parameter simulation tool
```

The window shows a table. Each row represents one simulation task.

![alt text](../imgs/10.png)


Typical columns include:

```text
case       case name
par        simulation parameters
alt        temporary parameter changes
output     output folder
path       case folder path
prog       progress
```

#### Loading Cases in v2sim-para

To add a case:

```text
Click Load Case
    -> choose a V2Sim case folder
```

The case will be added to the table.

You may repeat this step to load multiple cases.

For example:

```text
case_sumo_01
case_sumo_02
case_ux_01
case_ux_02
```

Each loaded row can have its own output folder and parameter settings.

To remove a case:

```text
Select the case row
    -> click Remove Case
```

#### Editing Simulation Parameters in v2sim-para

When loading a case group, V2Sim provides an area for additional parameters.

These parameters are similar to command-line options used by the single-case simulator.

Common examples include:

```text
b             simulation start time
e             simulation end time
break-at      stop the simulation early
l             traffic step length
seed          random seed
gen-veh       regenerate vehicle trips
gen-fcs       regenerate fast charging stations
gen-scs       regenerate slow charging stations
no-plg        disable plugins
plot-script   run a plotting script after simulation
```

For example, to run a case for seven days:

```text
e = 604800
break-at = 604800
```

To change the random seed:

```text
seed = 12345
```

To change the traffic step:

```text
l = 10
```

These parameters are passed to the same simulation backend as a normal single-case run.

#### Using Alternative Commands in v2sim-para

`v2sim-para` also supports several temporary changes called alternative commands.

These changes are applied after the case is loaded, without permanently editing the case files.

Common alternative commands include:

```text
start_time
end_time
traffic_step
scs_slots
fcs_slots
gs_slots
```

For example, if you want to test different numbers of fast charging station slots, you can select:

```text
Mode Item: fcs_slots
Start Value: 5
End Value: 25
Step Value: 5
```

This will create several simulation tasks, such as:

```text
fcs_slots = 5
fcs_slots = 10
fcs_slots = 15
fcs_slots = 20
```

Each task will be shown as a separate row in the table.

This is useful for simple parameter sweeps.

---

#### Running the Tasks

After all cases are loaded and parameters are set:

```text
Click Run
```

V2Sim will start a separate worker process for each row.

The progress column will show messages such as:

```text
0.00%
23.50%
86.20%
Done
```

When all tasks are finished, the table will show the completion status and elapsed time.

Each task writes results to its own output folder.

---

## 4. Splitting a Road Network with v2sim-split

`v2sim-split` is used to create a partitioned case.

Basic command:

```bash
v2sim-split -i <input_case_folder> -o <output_case_folder> -p <partition_count>
```

For example:

```bash
v2sim-split -i cases/sumo_city -o cases/sumo_city_part4 -p 4
```

This means:

```text
input case:      cases/sumo_city
output case:     cases/sumo_city_part4
partition count: 4
```

The output folder must not already exist. If the output folder exists, remove it or choose another name.


#### Splitting a UXsim Case

For a UXsim case, `v2sim-split` partitions the V2Sim road network and writes the partition ID into the road network file.

Example:

```bash
v2sim-split -i cases/ux_city -o cases/ux_city_part4 -p 4
```

After splitting, the output case contains a road network where each edge has a `world_id`.

When V2Sim loads the partitioned UXsim network, it can create multiple UXsim worlds. Each world handles one partition.

For acceleration, use a Python environment that supports true parallel execution, such as a Python 3.14 free-threaded build.

#### Splitting a SUMO Case

For a SUMO case, `v2sim-split` partitions the SUMO network by edge.

Example:

```bash
v2sim-split -i cases/sumo_city -o cases/sumo_city_part4 -p 4
```

The tool creates a partition folder inside the output case. In the current implementation, the legacy folder name is usually:

```text
partitions/
```

Inside this folder, you may see files such as:

```text
0.edges.txt
1.edges.txt
2.edges.txt
3.edges.txt

0.net.xml
1.net.xml
2.net.xml
3.net.xml
```

The edge text files list which edges belong to each partition. The `.net.xml` files are subnetworks generated for each partition.

The output case also contains a partition metadata file, usually:

```text
partitions.json
```

Some newer builds may use:

```text
partition/partition.json
```

V2Sim accepts both naming styles.

#### SUMO Partition Metadata File

A SUMO partition file describes which edges belong to which partition and whether each partition uses microscopic or mesoscopic simulation.

A simple example:

```json
{
    "nodes": {
        "0": ["n1", "n2", "n3"],
        "1": ["n4", "n5", "n6"]
    },
    "edges": {
        "0": ["e1", "e2", "e3"],
        "1": ["e4", "e5", "e6"]
    },
    "meso": {
        "0": false,
        "1": true
    }
}
```

The most important fields are:

```text
edges
    The edge list of each partition.

meso
    Whether each partition uses SUMO mesoscopic mode.
```

The `nodes` field is useful for reference, but the partitioning is mainly edge-based.

---

## 5. Setting SUMO Partitions to Microscopic or Mesoscopic Mode

The `meso` field controls the traffic scale of each SUMO partition.

Use:

```json
false
```

for microscopic simulation.

Use:

```json
true
```

for mesoscopic simulation.

Example:

```json
"meso": {
    "0": false,
    "1": false,
    "2": true,
    "3": true
}
```

This means:

```text
Partition 0: microscopic
Partition 1: microscopic
Partition 2: mesoscopic
Partition 3: mesoscopic
```

This creates a multi-scale SUMO simulation.

#### Setting All SUMO Partitions to Microscopic Mode

To make all SUMO partitions microscopic:

```json
"meso": {
    "0": false,
    "1": false,
    "2": false,
    "3": false
}
```

This is useful when detailed vehicle behavior is needed everywhere.

---

#### Setting All SUMO Partitions to Mesoscopic Mode

To make all SUMO partitions mesoscopic:

```json
"meso": {
    "0": true,
    "1": true,
    "2": true,
    "3": true
}
```

This is useful when the whole network can be simulated at a more aggregate level.

---

#### Setting SUMO Multi-Scale Simulation

For multi-scale simulation, set important areas to microscopic mode and background areas to mesoscopic mode.

Example:

```json
"meso": {
    "0": false,
    "1": true,
    "2": true,
    "3": false
}
```

This means:

```text
Partition 0: microscopic
Partition 1: mesoscopic
Partition 2: mesoscopic
Partition 3: microscopic
```

A typical use case is:

```text
downtown area:       microscopic
charging hub area:   microscopic
suburban area:       mesoscopic
highway corridor:    mesoscopic
```

This allows V2Sim to use detailed traffic simulation only where it is needed.

---

#### How to Know Which Partition Contains Which Roads

After running `v2sim-split`, check these files:

```text
partitions/0.edges.txt
partitions/1.edges.txt
partitions/2.edges.txt
...
```

Each file contains the edge IDs in that partition.

For example:

```text
partitions/0.edges.txt
```

may contain:

```text
edge_001
edge_002
edge_003
```

Then partition `0` corresponds to those edges.

To change the mode of this region, edit:

```json
"meso": {
    "0": false
}
```

or:

```json
"meso": {
    "0": true
}
```

---

## 6. Running a Partitioned Case

After the case has been split, run it like a normal V2Sim case.

For a single run:

```bash
v2sim -d cases/sumo_city_part4
```

or use the main GUI to open the case folder and run it.

For multiple runs:

```bash
v2sim-para
```

Then:

```text
Load Case
    -> select the partitioned case folder
    -> set parameters if needed
    -> click Run
```

V2Sim automatically detects the partition metadata file when the case is loaded.

If the case contains a valid SUMO partition file, SUMO partition mode is used.

If the UXsim road network contains partition IDs, UXsim partition mode may be used depending on the Python runtime and configuration.

---

## 7. Common Workflow

#### SUMO Multi-Scale Case

A typical SUMO multi-scale workflow is:

```text
1. Prepare a normal SUMO V2Sim case.
2. Run v2sim-split to create a partitioned case.
3. Open partitions/*.edges.txt to understand each partition.
4. Edit partitions.json.
5. Set important partitions to "meso": false.
6. Set background partitions to "meso": true.
7. Run the partitioned case.
8. Check the output logs and results.
```

Example command:

```bash
v2sim-split -i cases/sumo_city -o cases/sumo_city_multiscale -p 4
```

Example `meso` setting:

```json
"meso": {
    "0": false,
    "1": true,
    "2": true,
    "3": false
}
```

#### Common Workflow: UXsim Parallel Case

A typical UXsim partition workflow is:

```text
1. Prepare a normal UXsim V2Sim case.
2. Run v2sim-split to create a partitioned case.
3. Use a Python 3.14 free-threaded build if acceleration is needed.
4. Run the partitioned case like a normal case.
5. Compare runtime and result consistency.
```

Example command:

```bash
v2sim-split -i cases/ux_city -o cases/ux_city_part4 -p 4
```

Then run:

```bash
v2sim -d cases/ux_city_part4
```

or use:

```bash
v2sim-para
```

to run several partitioned UXsim cases together.

---

## 8. Notes About Performance

UXsim partitioning can accelerate simulation when the environment supports true parallel execution.

SUMO partitioning should not be used with the expectation of acceleration. It is mainly used for:

```text
multi-region modeling
multi-scale microscopic / mesoscopic simulation
separating important and background areas
```

In short:

```text
Use UXsim partitioning for possible speedup.
Use SUMO partitioning for flexible traffic model resolution.
```

---

## 9. Troubleshooting

#### The output folder already exists

`v2sim-split` does not overwrite the output folder.

Use a new output path, or remove the old folder first.

Example:

```bash
rm -r cases/sumo_city_part4
v2sim-split -i cases/sumo_city -o cases/sumo_city_part4 -p 4
```

#### SUMO partition mode is not detected

Check whether the partition metadata file exists.

Accepted forms include:

```text
partition/partition.json
partitions/partitions.json
partitions.json
```

Also check whether the partition folder contains the required subnetwork files:

```text
0.net.xml
1.net.xml
2.net.xml
...
```

#### A partition mode is wrong

Open the partition JSON file and check the `meso` field.

Remember:

```text
false = microscopic
true  = mesoscopic
```

#### UXsim partitioning does not accelerate

Check the Python build.

If the GIL is enabled, UXsim partitioning may not run CPU-bound traffic worlds truly in parallel.

Use a free-threaded Python build for acceleration.

---

## 10. Summary

Use `v2sim-para` when you want to run many cases or many parameter settings at the same time.

Use `v2sim-split` when you want to divide one road network into several partitions.

For SUMO, edit the partition JSON file to decide whether each partition uses microscopic or mesoscopic simulation.

For UXsim, partitioning can improve speed when the Python runtime supports true parallel execution.

For SUMO, partitioning is mainly for multi-scale modeling, not acceleration.


> The Python 3.14 free-threaded build is the recommended environment, not an asserted hard minimum. Confirm that the GIL is disabled and dependencies support the interpreter: `python -c "import sys; print(getattr(sys, '_is_gil_enabled', lambda: True)())"` (`False` means the GIL is disabled).
