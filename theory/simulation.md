## Simulation Mechanism of V2Sim

This page explains how V2Sim runs a simulation, how vehicles move between different states, how trips are processed and recorded, and how the SUMO and UXsim traffic backends differ.

This article does not discuss partitioned simulation. Partitioning is handled by another mechanism and should be described separately.

---

## 1. Overall Idea

V2Sim can be understood as a coordinator between several parts:

* vehicles;
* traffic simulator;
* charging stations;
* gas stations;
* trip logger;
* statistical modules;
* optional power-grid-related plugins.

The traffic simulator is responsible for moving vehicles on the road network. V2Sim is responsible for deciding what each vehicle should do, such as when to depart, where to go, whether it needs charging, and when it should enter or leave a station.

In each simulation step, V2Sim updates the traffic simulator, checks vehicle events, updates station states, records logs, and writes statistics.

---

## 2. Vehicle States

A vehicle in V2Sim is usually in one of several states:

| State    | Meaning                                                                           |
| -------- | --------------------------------------------------------------------------------- |
| Pending  | The vehicle has not departed yet and is waiting for its scheduled departure time. |
| Driving  | The vehicle is currently moving in the traffic simulator.                         |
| Charging | The vehicle is staying at a charging station.                                     |
| Parking  | The vehicle has arrived at its destination and is waiting for the next trip.      |
| Depleted | The vehicle cannot continue because its battery or fuel is exhausted.             |

A vehicle does not stay in one state forever. It moves between these states as the simulation runs.

A typical electric vehicle may follow this process:

```text id="mj48gv"
Pending -> Driving -> Parking -> Driving -> Charging -> Driving -> Parking
```

If the vehicle runs out of energy, the process may become:

```text id="t0rn0x"
Driving -> Depleted -> Recovery / Charging -> Driving
```

For gasoline vehicles, the charging-related steps are replaced by refueling at gas stations.

---

## 3. Trip Sequence

Each vehicle has a list of trips. A trip describes where the vehicle should go and when it should depart.

A trip usually contains:

* departure time;
* origin;
* destination;
* origin position;
* destination position;
* expected route information.

In UXsim mode, origins and destinations are mainly network nodes.

In SUMO mode, origins and destinations can be more detailed. They may refer not only to a road edge, but also to a specific position on that edge. For example, a vehicle may start from 120 meters along edge `E1` and arrive at 450 meters along edge `E9`.

This difference is important because SUMO supports more precise road positions than UXsim.

---

## 4. Starting a Trip

When the simulation time reaches the departure time of a vehicle, V2Sim starts its next trip.

Before inserting the vehicle into the traffic simulator, V2Sim checks several things:

1. What is the next destination?
2. Does the vehicle have enough energy or fuel?
3. Is charging or refueling needed before reaching the destination?
4. Should the destination be changed to a slow charging station?
5. Should the vehicle first go to a fast charging station?

After these decisions are made, the vehicle is inserted into the selected traffic backend.

In SUMO mode, V2Sim also passes the exact departure and arrival positions when possible. This ensures that the vehicle starts and stops at the correct positions on the road.

---

## 5. Fast Charging During a Trip

Fast charging is usually treated as an intermediate stop.

If an electric vehicle cannot safely complete its current trip, V2Sim may select a fast charging station. The trip is then handled in two parts:

```text id="4c0gzt"
origin -> fast charging station -> original destination
```

The vehicle first drives to the selected fast charging station. After it arrives, V2Sim removes it from the traffic simulator and puts it into the station queue or charging process.

After charging is finished, the vehicle departs from the charging station and continues to the original destination.

In SUMO mode, the charging station is represented by:

```text id="xkc7p2"
edge + position on edge
```

Therefore, the vehicle should arrive at the exact charging station position, not simply at the end of the road edge.

---

## 6. Slow Charging at the Destination

Slow charging is different from fast charging.

Fast charging is usually used during a trip. Slow charging is usually related to parking at the destination, such as parking at home, at work, or near a shopping area.

In the latest simplified logic, V2Sim handles slow charging as follows:

1. V2Sim first estimates the trip length from the current origin to the planned destination.
2. It estimates the vehicle’s state of charge after arrival.
3. If the estimated state of charge is higher than the slow-charging threshold, the vehicle goes directly to the planned destination.
4. If the estimated state of charge is lower than the threshold, V2Sim searches for slow charging stations within 200 meters of the planned destination.
5. If no suitable slow charging station is found, the vehicle still goes to the planned destination.
6. If a suitable slow charging station is found, the current trip destination is changed to that station.
7. The origin of the next trip is also changed to the same station.

This design avoids an unrealistic situation where a vehicle arrives at one position but is then treated as if it were located at another charging station position.

For example, suppose the original destination is a parking location on a road edge, but a slow charging station is 100 meters away. If the vehicle chooses to use that station, then it should actually drive to the station. The next trip should also start from that station.

---

## 7. Arrival Processing

When a vehicle arrives, V2Sim checks what kind of destination it has reached.

If the vehicle has reached a normal trip destination, it enters the parking state and waits for its next trip.

If the vehicle has reached a fast charging station, it enters the fast charging process.

If the vehicle has reached a slow charging station, it enters the slow charging process.

If it reaches a gas station, it enters the refueling process.

The traffic simulator only handles movement. Once the vehicle reaches its target, V2Sim takes over and updates the vehicle state.

---

## 8. Charging and Refueling

Charging stations and gas stations are managed by V2Sim.

A station may have a limited number of service slots. If all slots are occupied, vehicles may wait in a queue, depending on the station configuration.

For charging stations, V2Sim updates:

* number of vehicles at the station;
* charging power;
* charging cost;
* charging revenue;
* vehicle state of charge;
* whether the vehicle has finished charging.

For gas stations, V2Sim updates:

* number of vehicles at the station;
* fuel amount;
* refueling cost;
* refueling revenue;
* whether the vehicle has finished refueling.

When the service is completed, the vehicle leaves the station and starts its next movement if a trip is available.

---

## 9. Trip Logging

V2Sim records important trip and station events during the simulation.

Typical logged events include:

* vehicle departure;
* vehicle arrival;
* entering a fast charging station;
* leaving a fast charging station;
* entering a slow charging station;
* leaving a slow charging station;
* entering a gas station;
* leaving a gas station;
* vehicle depletion;
* charging failure or redirection.

These records are written to the trip event log. They are later used for statistics, result analysis, and plotting.

The logger is important because the traffic simulator itself does not know the full energy and station logic of V2Sim. SUMO or UXsim may know where a vehicle is moving, but V2Sim knows why the vehicle moves, whether it is charging, and how the trip should be interpreted.

---

## 10. SUMO Backend

SUMO provides detailed road-level simulation.

In SUMO mode, a vehicle moves on road edges and lanes. Its origin and destination may include a specific position on an edge.

For example:

```text id="t9qxdw"
origin edge: E1
origin position: 120 m

destination edge: E8
destination position: 430 m
```

This allows V2Sim to represent more realistic locations for trips and stations.

Charging stations and gas stations in SUMO mode are also placed on specific positions of road edges. A road edge may contain more than one station, so V2Sim must distinguish stations not only by edge ID, but also by station name and position.

A special issue in SUMO is route redirection. SUMO can change the remaining route of a vehicle, but changing the route only changes the edge sequence. It does not set a new arrival position on the final edge.

To handle this, V2Sim uses a stop-based mechanism when a running vehicle must be redirected to a precise station position. SUMO guides the vehicle to a stop at the station position. Once the vehicle reaches the stop, V2Sim immediately removes it from SUMO and moves it into the internal charging or refueling process.

This keeps the SUMO vehicle position and the V2Sim station position consistent.

---

## 11. UXsim Backend

UXsim provides a lighter traffic simulation model.

In UXsim mode, the network is mainly node-based. Vehicles travel from node to node, and stations are also bound to nodes.

This means UXsim does not need the same edge-position handling as SUMO. A charging station is associated with a network node rather than a precise position on a road edge.

This makes UXsim simpler and often faster for large-scale simulations where exact within-edge positions are not necessary.

However, UXsim is less detailed than SUMO in terms of vehicle placement along a road. It is better suited for abstract traffic-flow experiments, while SUMO is better suited for detailed road-level simulations.

---

## 12. Main Difference Between SUMO and UXsim

The main difference is spatial detail.

| Feature                       | SUMO                                           | UXsim                                     |
| ----------------------------- | ---------------------------------------------- | ----------------------------------------- |
| Road representation           | Edge/lane based                                | Node/link based                           |
| Vehicle position              | Can be specified on an edge                    | Mainly represented by node/link movement  |
| Station location              | Edge + position                                | Node                                      |
| Multiple stations on one road | Supported by station position and station name | Usually represented by node-level binding |
| Route control                 | Uses SUMO routes and stops                     | Uses internal UXsim movement              |
| Best use case                 | Detailed road-level simulation                 | Faster and more abstract simulation       |

Both backends use the same high-level V2Sim vehicle logic. The difference lies mainly in how the movement is executed.

---

## 13. Summary

V2Sim separates vehicle behavior from traffic movement.

V2Sim decides:

* when a vehicle departs;
* where it should go;
* whether it should charge or refuel;
* which station it should use;
* how its state changes;
* what events should be recorded.

The traffic backend decides:

* how the vehicle moves through the road network;
* when it reaches the target;
* how road congestion affects movement.

SUMO provides detailed edge-position-based movement, while UXsim provides a simpler node-based movement model. This allows V2Sim to support both detailed microscopic simulation and faster abstract traffic-flow simulation under a unified vehicle, energy, and station management framework.
