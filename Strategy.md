
```
~$: rainbow list colour|level|manufacturer|state|type [ <name> ]
```
List the data used in FKs, optionally matching `<name>`
- colour: the colour category [red, yellow, blue, ...]
- manufacturer<sup>1</sup>: in case you use more than one brand
- type<sup>1</sup>: [foundation, layer, wash, dry, ...]
- level: how much colour is left [full, half, almost empty, gone]
- state: is this colour usable or should it be replaced [fresh, acceptable, unusable]

1 - can be added later

```
~$: rainbow find [ <paint> ] --colour|-c <colour> --type|-t <type>
```
Find a certain type of colour, e.g. "all red washes with 'Blood' in its name" (`rainbow find 'Blood' -c red -t wash`)

```
~$: rainbow new [ paint ] <name> --colour|-c <colour> --type|-t <type> --manufacturer|-m <manufacturer>
~$: rainbow new manufacturer|type <name>
```
Create a new base data set.

```
~$: rainbow add <paint|id> [ --state|-s <state|id|'fresh'> ] [ --level|-l <level|id|'full'> ]
~$: rainbow edit <paint|id> --state|-s <state|id> --level|-l <level|id>
~$: rainbow remove <paint|id>
```
Manage individual paint-pots.