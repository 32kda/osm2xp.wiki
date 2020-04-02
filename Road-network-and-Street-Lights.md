## Road network 

Starting from 4.5.0, the road network is configurable.

Road type is selected using OSM tags - road having tags `higway=motorway` or `highway=trunk` is considered a highway. `lanes` tag value is taken into account when selecting matching X-Plane road and `landuse`, if analyzed, tells OSM2XP whether a given road is a city or a countryside one. Where to get those numbers for different road types? An article covering some of them can be found [here](https://forums.x-plane.org/index.php?/files/file/19074-roads-tutorial/)

On the same page, you can set type constants used for railway and power lines.

![roads_tab](https://user-images.githubusercontent.com/820526/78233571-29cd6d80-7500-11ea-92a8-9b5b3f17625d.png)

## Street lights using Object Strings (from 4.6.0)

4.6.0 has Street Lights generation support, but not in the way it was planned to be in the old OSM2XP 2 or how it's done in World2XPlane. Currently, OSM2XP uses X-Plane _Object Strings_ feature to generate street lights. The program defines, whether a given road needs to have lights near it (road needs to be a highway - if the corresponding flag is selected or have a `lit` tag - except `no` value of course,  or have 3 lanes and more). After that OSM2XP generates one or two Object strings with lights in parallel with the road.

 Street Lights tab is brought back and now it's pretty simple. It contains a field for the light object string path, a flag whether to generate lights for highway roads or not, street lights interval (50m by default) and default lane width 
to calculate lights offset from the road centerline.

![lights_tab](https://user-images.githubusercontent.com/820526/78236773-ac582c00-7504-11ea-91a7-5a024dec07ef.png)

### Street lights using Object String or using Network?

Some road types from the default `roads.net` already have "built-in" street lights (see the document linked above) if you want to use them instead of generating separate ones using object strings - please disable separate Street Lights generation at all or generating them for highway roads - if you use "built-in" lights or highway roads only.




