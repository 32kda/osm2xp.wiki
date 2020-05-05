0. Edit/ elaborate area of interest on OSM site - they have a pretty good online editor, very convenient for editing lines and polygons
1. Download the OSM data file of an interesting area. At this moment (06.2019) [bbbike.org](https://extract.bbbike.org/ "bbbike.org") is a good choice to do this, follow instructions on their site
2. Launch OSM2XP, choose X-Plane 10 mode using toolbar "Modes" action. On "Scenery" tab in "Scene file" field choose your OSM PBF file using "Browse" button or just paste a path to it. Edit "Scene name" field to change resulting scenery folder name if you want 
![step 2](https://32kda.github.io/osm2xp/screenshots/osm2xp_1.png)
3. If necessary, go to "Buildings" tab and in "Facade sets" section configure used facade sets by selecting either facade set folder or facade set descriptor file. One facade set is provided by default with OSM2XP as an example, but it was composed by me from Alex Krug's work, some other open stuff from the Internet, and some my facades created using Blender, and, of course, it would not suit for any area on Earth). If you want to edit facade set and/or preview its facades, use toolbar action Tools > Facade Set Editor or just select facade set on "Buildings" tab and double-click it or choose "edit" action to the right of facade sets list
You can read more about Facade Set Editor [here](https://github.com/32kda/osm2xp/wiki/Facade-Set-editor)
![step 3](https://32kda.github.io/osm2xp/screenshots/osm2xp_2.png)
4. If necessary, go to Advanced Options tab and under Generated Items section choose item kinds which will be generated
![step 4](https://32kda.github.io/osm2xp/screenshots/osm2xp_3.png)
5. Click "Build" on the toolbar (hammer icon). Generation process will start
![step 5](https://32kda.github.io/osm2xp/screenshots/osm2xp_4.png)
6. After generation finishes, you can go to the folder, in which the original PBF file was located. You would see generated scenery folder there

### Installation of the generated scenery

If your input name is e.g. `my_city.pbf`, you'll get a folder named `my_city` containing generated scenery near your original pbf file. You'll need to copy that folder into the `Custom Scenery` subfolder of your X-Plane installation folder. In the *scenery_packs.ini* file it should be placed "above" all base meshes, but "below" all custom airport scenarios. Read more [here](https://www.x-plane.com/kb/changing-custom-scenery-load-order-in-x-plane-10/ "here")

#### Airfields installation

If you've chosen to generate Airfields (read more [here](https://github.com/32kda/osm2xp/wiki/Airfield-Generation)):

* If input PBF contains only one airfield, nothing more needs to be done - `apt.dat` for this airfield will be placed inside `my_city` scenery folder
* If input PBF contains two or more airfields - a folder named `my_city_airfields` will be created near your input `my_city.pbf`, containing several subfolders named like `osm2xp_[Airfield_ICAO]` or `osm2xp_[Airfield_name]`. You'll need to select folders for the airfields you want to install and copy them under the `Custom Scenery` subfolder of your X-Plane installation folder.

Generated scenery should be copied into "Custom Scenery" folder of X-Plane installation. 

Of course, the generator can't extract and use more data, than the OSM map contains, and e.g. choose color of a house.   
Roads, railways, powerlines, fence are just lines on a map, and generation can't guarantee that they wouldn't overlap, will contain gates where needed, etc.
After all - it's a generation, please don't expect too much from it.

### Further reading
[OSM2XP Directory structure](https://github.com/32kda/osm2xp/wiki/OSM2XP-directory-structure) - take a look if you want to know, where OSM2XP stores default facades, 3D object models, forest definitions etc.

[Using Facade Set Editor](https://github.com/32kda/osm2xp/wiki/Facade-Set-editor)

[Generating airfields](https://github.com/32kda/osm2xp/wiki/Airfield-Generation)
