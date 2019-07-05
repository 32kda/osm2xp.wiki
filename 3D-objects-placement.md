## Objects choosed by by polygon size (since 4.1.0)

Since 4.1.0, 3D object placement logics was improved
For now, you don't need to add each model manullly to the rules.
By default, ~50 models for houses are placed into `xplane/objects/house` folder.
Besides `house`, following types (and corresponding folder names) can be used:

`xplane/objects/residental` - for residental buildings/living blocks

`xplane/objects/industrial` - industrial buildings

`xplane/objects/social` - schools, hospitals, universities

`xplane/objects/shop` - shops, supermarkets

`xplane/objects/mall` - malls, department stores

`xplane/objects/office` - office buildings

`xplane/objects/garage` - garages

Models placed in given folders, should have `_NxM` part in file name specifyng model length and width. Example: `house_10x12.obj`. Of course, size on the map would almost never be so exact. Default tolerance for model by size selection is 10%, but you can change it on _3D Objects_ tab, under _Object by polygon selection options_
Second option there is a max perimeter, which would always be simplified to rectangular shape when selectiong model - since model can be selected by size only for rectangular polygon, and user most likely wouldn't care too much about small houses exact shapes.

Big thanks to user **Lenya69** from forum avsim.su for creating several houses models. Other houses model was taken from WorldModels library.

## Objects choosed by rules (since 2.x)

Rules configuration page looks like following:

![Object rules](https://32kda.github.io/osm2xp/screenshots/osm2xp_objects1.png)

_Objects rules - osm tags_ is a list of tag key/value pairs, for which we want to provide 3D models.
`id` on screenshot is a special value - it's not a tag, but unique osm entity (node, way, relation) id. If rule is id-based, all size conditions will be ignored. Most useful case is inserting some unique buildings (monuments, historical buildings, large malls etc.) using such rules.

## Angle tab

![Object rules](https://32kda.github.io/osm2xp/screenshots/osm2xp_objects2.png)

Here you can specify building angle.

* Random angle - use random value
* Polygon angle - calculate angle by polygon
* Fixed angle - use secified value (true bearing). This one is good for using together with id-based rules

## Advanced options

![Object rules](https://32kda.github.io/osm2xp/screenshots/osm2xp_objects3.png)

* Only simple polygons - rule can be applied only for 4-sided polygons
* Primary & secondary wall min/max size - size bounds for primary and secondary walls. If only primary is specified, it would be checked against all walls.
* Area conditions - min/max area

## Objects list with heights (since 4.1.0)

![Object rules](https://32kda.github.io/osm2xp/screenshots/osm2xp_objects4.png)

Now you can specify several models having postfix like `_100m` specifying this model height. If corresponding osm entity has _height_ or _levels_ tag - OSM2XP will try to select model with height closest to given one. If no height is provided, first model from this list will be selected


