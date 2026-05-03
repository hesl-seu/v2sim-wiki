# Station Format
A station description file is a xml file starting with a root element named `root`. In the root element, each element is named `fcs` (fast charing station), `scs` (slow charing station), or `gs` (gasoline station), whose attributes are listed below:

+ `name`: name of the station
+ `bind`: the edge or node at which the station located
+ `slots`: number of chargers/gasoline pump in the station
+ `bus`: the bus to which the station connected, charging station (CS) only
+ `x`, `y`: position of the station
+ `max_pc`: maximum charging power, in kW, CS only
+ `max_pd`: maximum discharging power (V2G), in kW, CS only
+ `pc_alloc`: method to allocate charging load reduction to each EV, CS only
+ `pd_alloc`: method to allocate discharging load to each EV, CS only

A station element also has two possible child elements for pricing:
+ pbuy: price for charging/refueling, complusory for all stations.
+ psell: price for discharging, optional for SCS. FCS and GS does not support this feature.

A legal example is shown below:

```xml
<root>
  <scs name="edge10_1" bind="edge10_1" slots="10" bus="B17" x="inf" y="inf" max_pc="200.00" max_pd="1000.00" pc_alloc="Average" pd_alloc="Average">
  <!--max_pc and max_pd are in kW.-->
    <pbuy>
      <item btime="0" price="1.5"/>
      <item btime="3600" price="1.4"/>
    </pbuy>
    <psell>
      <item btime="0" price="1.0"/>
      <item btime="3600" price="2.0"/>
    </psell>
  </scs>
  <!--Replace scs with fcs if you want to describe a FCS.-->
</root>
```