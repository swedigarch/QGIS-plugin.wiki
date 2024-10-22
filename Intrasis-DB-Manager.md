The function allows to connect to an instance of a Postgres/PostGIS server with Intrasis data that you have access to from (or on) your system. If you have connections set up since before to a PostGIS server in the QGIS DB Manager you can select these directly from the button _Select connection_ [1]. Otherwise, you can enter host address and credentials from the _Connect_ button [2].

The credentials are the same as when you create a database from 'Intrasis database administrator' ie. the user **postgres** and its password and the name of the databaseserver. The default port number is 5432 and it is true in most intrasis installations.

![image](https://github.com/swedigarch/QGIS-plugin/assets/110458080/93264a8c-0e5c-41c8-bdef-81b4131782a6)



When you are connected, available databases are shown in the upper window. You can filter on database name in the top section [3], _Select all databases_ [4] or interactively select databases in the window [5]. After selection, click _Add_ [6] to move the selection to the lower window for export. You can also _Remove_ databases from there [7]. Browse to the _Export catalog_ on your system to set the output location [8].

The default is to export as GPKG. If you also want to _Export CSV_, then check the box [9]. If you have previously exported GPKG to can check the box [10] to overwrite these without prompting. Click _Run Export_ [11] when you are ready.

![SG wiki 1](https://github.com/swedigarch/QGIS-plugin/assets/10420322/25830272-d353-4629-9b5c-07b223d7b2d2)

### The GPKG export format
The GPKG export is suitable for analysis in QGIS. The content will vary depending on what information was recorded at the excavation, but typically is displayed in QGIS as:
The tables: a_ttribute_relations, attributes, features, object_relations_ and _objects_.
The GIS layers: _Multipoint, Point, Polyline, Polygon_ and _project_information_.

The point _project_information_ has metadata about the Intrasis project (when available) in a point that is generated as part of the export function, as a median of all geometries.

All other geometry layers are geometry views of objects in the table features that have geometries. These have a predefined default symbology corresponding to the symbology used in the Intrasis project.

The GPKG has predefined relations between objects and attributes, using the GDALRelationship function. This means that relationships are discovered and defined automatically when the GPKG is added in QGIS. For working with basic analysis of the specific format of the exported Intrasis GPKG, a good start are the tools in the plugin, [Intrasis Class Subclass Browser](https://github.com/swedigarch/QGIS-plugin/wiki/Intrasis-Class-Subclass-Browser) and [Intrasis relationship Browser](https://github.com/swedigarch/QGIS-plugin/wiki/Intrasis-relationship-browser).

### The CSV export format
Export as CSV provides the same data, but in a format suitable to long-term archiving. It is possible to recreate the database, including the relations, and use in GIS, but it is a few more steps to achieve this. The geometries are in the features table in Well-Known Text format. These would generally need to be split into the different geometry types before adding in a GIS. The CSV export is a zip file with the following tables: _attribute_relations, attributes, features, object_relations, objects_ and _project_information_. In addition to this, there is a text file with information about how the different tables relate to each other. The file also has the SQL code to recreate the databases in any database manages, which then could be populated with the data from the CSV files.

Note that much of the archaeological information about finds and features is separated into different files, so to use these in a meaningful way it is necessary to first establish the relations.

![SG wiki 2 JPG](https://github.com/swedigarch/QGIS-plugin/assets/10420322/6cf3e65a-d032-420d-8df9-c5838e457de6)