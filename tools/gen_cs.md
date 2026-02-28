# Sstation generation program
Command:

```
v2sim-gen-cs \ 
    -d <project folder> \
    [--type <scs|fcs|gs>] \
    [--name-case-sensitive]
    [--name-start-with <prefix>] \
    [--name-end-with <suffix>] \
    [--name-not-start-with <prefix>] \
    [--name-not-end-with <suffix>] \
    [--slots <number of piles>] \
    [--pbuy <purchase price> | --randomize-pbuy] \
    [--psell <selling price> | --randomize-psell] \
    [--seed <randomization seed>] \
    [--n-station <number of stations> | --station-names <station names>] \
    [--n-bus <number of buses> | --bus-names <buses used>] \
    [--silent]
```

+ d: Project folder
+ type: charging station type, default fcs, optional fcs(fast charging station), scs(slow charging station), gs(gas station)
+ slots: number of charging piles, default 10
+ seed: randomization seed. Default: current time in nanosecond.
+ Name prefix/suffix:
  - name-case-sensitive: Names of edges/nodes are case sensitive
  - name-start-with: only edges/nodes with given prefix will be considered
  - name-end-with: only edges/nodes with given suffix will be considered
  - name-not-start-with: only edges/nodes without given prefix will be considered
  - name-not-end-with: only edges/nodes without given suffix will be considered
+ Price:
  - pbuy: purchase price, default 1.5 yuan/kWh
  - randomize-pbuy: randomize purchase price
  - psell: selling price, default 1 yuan/kWh
  - randomize-psell: randomize selling price
+ Station selection:
  - By default, all available stations are used, which can be changed by the following options:
  - n-station: number of stations, specifying this option will make the selection of stations random
  - station-names: station names, specifying this option will make the selection of stations specified
  - The above two options cannot be used together
+ Bus selection:
  - By default, all buses are used, which can be changed by the following options:
  - n-bus: number of buses used, specifying this option will make the bus selection random
  - bus-names: buses used, specifying this option will make the bus selection specified
  - The above two options cannot be used together
+ silent: Slient generation