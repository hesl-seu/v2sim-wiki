# Node type format
A node type file must be `node_type.txt`, containing four types of nodes: `Home`, `Work`, `Relax`, and `Other`.

There are two valid examples:

+ Example 1: Only node type and node name.
```
Home:N1,N6,N9,N13,N14,N22,N26,N27,N31,N37
Work:N2,N4,N8,N12,N17,N20,N24,N30,N32,N36
Relax:N3,N7,N11,N16,N19,N23,N28,N33,N35
Other:N5,N10,N15,N18,N21,N25,N29,N34
```

+ Example 2: Node type, node name and node weight. A node can have different types. If a node does not specify its weight, the default value is 1.0.
```
Home:N1:1.0,N6:2.0,N9:3.2,N13:1.2,N14:4.5,N22:0.9,N26:2.4,N27:3.7,N31:4.3,N37:2.3
Work:N1:0.9,N2:3.4,N4,N8,N12,N17,N20,N24,N30,N32,N36
Relax:N1:4.3,N3:1.3,N7,N11,N16,N19,N23,N28,N33,N35
Other:N1:1.7,N5:6.0,N10,N15,N18,N21,N25,N29,N34
```