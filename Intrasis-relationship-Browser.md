The function Intrasis Relationship Browser needs objects to be selected either in one of the geometry layers or in the objects table, as a starting point for analysis. For the selected object, all associated attributes are shown [1] along with related object, closest parents [2] and children [3], if any. If more object are selected, use the menu [4] to select other as the current object, or use up and down keys to scroll through the list. You can also right-click an object to _Set as current object_. [5]. If you select a new object in the map or with a query outside the tool, use the refresh button [6].

For further analysis it is possible to create layers from _Closest Parents_ [7] or _Children _[8]. As there can be long chains of related children, there is the options to create _Flattened _[9] or _Hierarchical _[10] layers.

Hierarchical layers include all related object, grouped to illustrate nature of relationship. These can be long and complex, so there is an option to remove unneeded object after clicking the button _Create Layer from all children_. If an export takes a long time, it is also possible to cancel the process in QGIS.

For _Flattened layers_, objects are instead created grouped as only one layer per type and geometry, without information as to how they are related to each other. This removes any duplicates that can occur since object can be related several times.
Created layers are temporary layers, so they need to be saved if they should be used later.

![SG wiki 4](https://github.com/swedigarch/QGIS-plugin/assets/10420322/54efc9e8-9b34-41bc-834b-77a442f7fd4f)

