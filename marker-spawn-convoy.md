# Spawn a Convoy

Convoys are moving groups, reaching named point destination.

Convoys groups are spawned with a text Marker (on MAP view):

Named points should be created before (see [create a name point](marker-name-point) )

Exemple:

`veaf spawn convoy, destination MYPOINT, armor 1, defense 1, transport 5, country Russia`

![](https://dcs-tools.kilik.fr/img/veaf/marker/helper/convoy/04_convoy_view.jpg)

Command helper: [veaf/marker/spawn/convoy](https://dcs-tools.kilik.fr/veaf/marker/spawn/convoy)

Note: avoid SAM convoys spawn in tankers area.

## first create a name point

Exemple with name point TEST:

`veaf name point, name TEST`

![](https://dcs-tools.kilik.fr/img/veaf/marker/helper/convoy/01_name_point.png)

## then create a convoy

`veaf spawn convoy, destination TEST, armor 1, defense 1, transport 5, country Russia`

![](https://dcs-tools.kilik.fr/img/veaf/marker/helper/convoy/02_spawn_convoy.png)

## a convoy will spawn and follow roads to destination
![](https://dcs-tools.kilik.fr/img/veaf/marker/helper/convoy/03_convoy_overview.png)