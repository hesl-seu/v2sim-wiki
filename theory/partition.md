## Partitioned Simulation in V2Sim

This page introduces partitioned traffic simulation in V2Sim. Partitioned simulation is designed for cases where a large road network is divided into several smaller areas. Each area is handled as a traffic simulation subnetwork.

V2Sim currently supports partitioned simulation for both SUMO and UXsim backends, but the meaning and performance effect are different.

---

## 1. Python Version Requirement

Partitioned UXsim simulation relies on Python’s free-threaded mode to achieve real parallel execution. Therefore, if you want to use partitioned UXsim simulation for acceleration, you should use a Python version that supports disabling the Global Interpreter Lock, such as:

```text
Python 3.14 free-threaded build
```

In a normal CPython build with the GIL enabled, Python threads cannot run CPU-bound Python code truly in parallel. In that case, V2Sim will fall back to a single-world execution mode or lose most of the expected speedup.

For SUMO partitioned simulation, this Python requirement is less important for acceleration, because SUMO itself is an external simulator process. As discussed below, SUMO partitioning in V2Sim is mainly used for modeling flexibility, not for speeding up the simulation.

---

## 2. What Is Partitioned Simulation?

In a normal traffic simulation, the whole road network is handled by one traffic simulator.

In partitioned simulation, the network is divided into multiple regions. Each road edge belongs to one partition. The simulation then creates one subnetwork for each partition.

A simple example is:

```text
Partition 0: downtown area
Partition 1: suburban area
Partition 2: highway corridor
```

A vehicle may travel inside one partition, or it may cross from one partition to another. V2Sim is responsible for managing the vehicle state and transferring it between partitions when necessary.

Partitioned simulation is especially useful when the road network is large or when different parts of the network should be simulated with different traffic models.

---

## 3. SUMO Partitioned Microscopic Simulation

In SUMO partitioned microscopic simulation, each partition is simulated by SUMO in microscopic mode.

Microscopic simulation means that SUMO models individual vehicles in detail. Each vehicle has its own speed, position, lane-changing behavior, car-following behavior, and interaction with nearby vehicles.

In this mode:

```text
all SUMO partitions use microscopic simulation
```

This is suitable when all regions require detailed vehicle-level behavior.

For example, it may be useful when:

* lane-level behavior matters;
* congestion details are important;
* vehicle interactions must be represented accurately;
* station locations on road edges need to be precise.

However, partitioning SUMO into multiple parts does not necessarily make the simulation faster. In V2Sim, SUMO partitioning introduces additional management overhead, such as vehicle transfer between partitions and synchronization between traffic regions. Therefore, SUMO partitioning should not be treated as an acceleration method.

---

## 4. SUMO Partitioned Mesoscopic Simulation

In SUMO partitioned mesoscopic simulation, each SUMO partition uses mesoscopic mode.

Mesoscopic simulation is less detailed than microscopic simulation. Instead of modeling every detailed interaction between vehicles, it represents traffic flow in a more aggregated way. This can be more efficient than microscopic simulation for large networks.

In this mode:

```text
all SUMO partitions use mesoscopic simulation
```

This is suitable when the user wants to reduce the traffic model complexity while still using SUMO.

Typical use cases include:

* large-scale road networks;
* long-duration simulations;
* scenarios where lane-changing details are not the main focus;
* experiments that care more about travel time and congestion level than detailed vehicle motion.

Even though mesoscopic SUMO itself may be faster than microscopic SUMO, partitioning SUMO in V2Sim should still not be understood as a parallel acceleration mechanism. The main reason to use SUMO partitioning is to support separate traffic regions and flexible model configuration.

---

## 5. SUMO Partitioned Multi-Scale Simulation

SUMO partitioned simulation can also support multi-scale traffic modeling.

In this mode, different partitions may use different SUMO simulation scales. Some regions may use microscopic simulation, while others may use mesoscopic simulation.

For example:

```text
Partition 0: downtown area, microscopic mode
Partition 1: residential area, mesoscopic mode
Partition 2: highway area, mesoscopic mode
Partition 3: charging hub area, microscopic mode
```

This is useful when the whole network does not require the same level of detail.

A common idea is:

* use microscopic simulation in important or complex areas;
* use mesoscopic simulation in less important or larger background areas.

For example, a study may require detailed vehicle behavior around charging stations, urban intersections, or dense downtown areas. At the same time, outer regions may only need approximate traffic flow. Multi-scale SUMO partitioning allows these two needs to coexist in one simulation.

This is one of the most important reasons for SUMO partitioning in V2Sim. It is not mainly for speedup, but for allowing different traffic resolutions in different parts of the network.

---

## 6. UXsim Partitioned Simulation

UXsim partitioned simulation works differently.

UXsim is implemented in Python and is lighter than SUMO. In partitioned UXsim simulation, V2Sim can create multiple UXsim worlds, with each world corresponding to one network partition.

Each partition handles traffic movement inside its own subnetwork. When a vehicle needs to move from one partition to another, V2Sim manages the transfer between worlds.

Compared with SUMO, UXsim has a simpler traffic model. It does not provide the same detailed lane-level behavior as SUMO, but it is easier to run in a partitioned and parallel manner.

UXsim partitioning is suitable when:

* the road network is large;
* exact lane-level movement is not required;
* the user wants faster simulation;
* the traffic model can be represented at a more abstract level.

---

## 7. Why UXsim Partitioning Can Accelerate Simulation

UXsim partitioning can accelerate simulation because each partition can be executed as a separate Python traffic world.

If the Python runtime supports true parallel execution, these worlds can run at the same time. This is why the Python version matters. A free-threaded Python build can allow multiple CPU cores to be used more effectively.

In this case, partitioned UXsim may reduce the total simulation time, especially when:

* the network is large;
* the number of vehicles is high;
* the partitions are reasonably balanced;
* vehicles do not cross partitions too frequently.

However, acceleration is not guaranteed. If one partition contains most of the vehicles, or if vehicles frequently cross between partitions, the synchronization and transfer overhead may reduce the benefit.

---

## 8. Why SUMO Partitioning Does Not Accelerate Simulation

SUMO partitioning in V2Sim should not be expected to accelerate the simulation.

The main reason is that SUMO is already an external simulator with its own internal execution model. Splitting a network into several SUMO partitions does not automatically make the whole simulation faster in V2Sim. Instead, V2Sim must manage more simulator instances or more partition-level interactions.

This introduces extra overhead, including:

* transferring vehicles between partitions;
* synchronizing simulation time;
* maintaining consistent vehicle states;
* communicating with SUMO through TraCI;
* handling cross-partition routes.

Therefore, SUMO partitioning is mainly useful for model organization and multi-scale simulation, not for speed.

A simple summary is:

```text
UXsim partitioning: can be used for acceleration.
SUMO partitioning: mainly used for multi-region or multi-scale modeling.
```

---

## 9. Comparison of Partitioned Simulation Modes

| Mode                         | Description                                                                  | Main Purpose                                                 | Can Accelerate?                                 |
| ---------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------ | ----------------------------------------------- |
| SUMO partitioned microscopic | All SUMO partitions use microscopic traffic simulation.                      | Detailed vehicle-level modeling in multiple regions.         | No                                              |
| SUMO partitioned mesoscopic  | All SUMO partitions use mesoscopic traffic simulation.                       | Large-scale SUMO simulation with lower traffic detail.       | Not by partitioning itself                      |
| SUMO partitioned multi-scale | Different SUMO partitions may use different microscopic or mesoscopic modes. | Use different levels of traffic detail in different regions. | No                                              |
| UXsim partitioned            | The UXsim network is divided into multiple worlds.                           | Parallel lightweight traffic simulation.                     | Yes, if Python supports true parallel execution |

---

## 10. When Should Each Mode Be Used?

Use **SUMO partitioned microscopic simulation** when detailed vehicle behavior is required in all regions.

Use **SUMO partitioned mesoscopic simulation** when the whole network can be simulated at a more aggregated traffic level.

Use **SUMO partitioned multi-scale simulation** when some areas need high detail and others can be simplified.

Use **UXsim partitioned simulation** when simulation speed is important and node/link-level traffic modeling is acceptable.

---

## 11. Practical Notes

Before using partitioned simulation, the road network must be divided into partitions. Each road edge is assigned to a partition. The partition result determines which traffic world or SUMO region is responsible for each edge.

Good partitioning should avoid excessive cross-partition traffic. If many vehicles frequently move between partitions, the transfer overhead will increase and the simulation may become less efficient.

For UXsim acceleration, balanced partitions are important. Ideally, each partition should contain a similar amount of traffic workload.

For SUMO multi-scale simulation, the partition design should follow modeling needs. Important regions should be assigned to microscopic simulation, while background regions may use mesoscopic simulation.

---

## 12. Summary

V2Sim supports partitioned simulation for both SUMO and UXsim, but the purpose is different.

SUMO partitioning is mainly used for flexible modeling. It allows microscopic simulation, mesoscopic simulation, or a mixture of both across different regions. This is useful for multi-scale traffic studies, but it should not be expected to accelerate the simulation.

UXsim partitioning can be used for acceleration. When running on a suitable Python version, especially a free-threaded Python build, different UXsim partitions can run in parallel and reduce simulation time.

In short:

```text
SUMO partitioning improves modeling flexibility.
UXsim partitioning may improve simulation speed.
```


> The Python 3.14 free-threaded build is the recommended environment, not an asserted hard minimum. Confirm that the GIL is disabled and dependencies support the interpreter: `python -c "import sys; print(getattr(sys, '_is_gil_enabled', lambda: True)())"` (`False` means the GIL is disabled).
