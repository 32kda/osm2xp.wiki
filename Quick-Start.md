0. Edit/ elaborate area of interest on OSM site - they have pretty good online editor, very convenient for editing lines and polygons
1. Download OSM data file of interesting area. At this moment (06.2018) [bbbike.org](https://extract.bbbike.org/ "bbbike.org") is a good choice to do this, follow instructions on their site
2. Launch OSM2XP, choose X-Plane 10 mode using toolbar "Modes" action. On "Scenery" tab in "Scene file" field choose your OSM PBF file using "Browse" button or just paste a path to it. Edit "Scene name" field to change resulting scenery folder name if you want 
![step 2](https://32kda.github.io/osm2xp/screenshots/osm2xp_1.png)
3. If necessary, go to "Buildings" tab and in "Facade sets" section configure used facade sets by selecting either facade set folder or facade set descriptor file. One facade set is provided by default with OSM2XP as an example, but it was composed by me from Alex Krug's work, some other open stuff from the Internet and some my facades created using Blender, and, of course it would not suit for any area on Earth). If you want to edit facade set and/or preview it's facades, use toolbar action Tools > Facade Set Editor or just select facade set on "Buildings" tab and double-click it or choose "edit" action to the right of facade sets list
You can read more about Facade Set Editor [here](https://github.com/32kda/osm2xp/wiki/Facade-Set-editor)
![step 3](https://32kda.github.io/osm2xp/screenshots/osm2xp_2.png)
4. If necessary, go to Advanced Options tab and under Generated Items section choose item kinds which will be generated
![step 4](https://32kda.github.io/osm2xp/screenshots/osm2xp_3.png)
5. Click "Build" on toolbar (hammer icon). Generation process will start
![step 5](https://32kda.github.io/osm2xp/screenshots/osm2xp_4.png)
6. After generation finishes, you can go to folder, in which original PBF file was located. You would see generated scenery folder there

### Some notes on using generated scenery

Generated scenery should be copied into "Custom Scenery" folder of X-Plane installation. In *scenery_packs.ini* file it should be placed "above" all base meshes, but "below" all custom airport scenarios. Read more [here](https://www.x-plane.com/kb/changing-custom-scenery-load-order-in-x-plane-10/ "here")

Of course, generator can't extract and use more data, than OSM map contains, and e.g. choose color of a house.   
Roads, railways, powerlines, fence are just a lines on a map, and generation can't guarantee that they wouldn't overlap, will contain gates where needed, etc.
After all - it's generation, please don't expect too much from it.

### Further reading
[OSM2XP Direcory structure](https://github.com/32kda/osm2xp/wiki/OSM2XP-directory-structure) - take a look if you want to know, where OSM2XP stores default facades, 3D object models, forest definitions etc.

[Using Facade Set Editor](https://github.com/32kda/osm2xp/wiki/Facade-Set-editor)

[Generating airfields](https://github.com/32kda/osm2xp/wiki/Airfield-Generation)
