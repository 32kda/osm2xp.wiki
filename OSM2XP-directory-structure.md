# Version 4.x

In version 4.x, folder structure has changed to be more consistent and have everything for a partiular sim (only X-Plane for now) in single place.

_{osm2xp_directory}\osm2xp.exe_ - main program executable on Windows, use it to launch OSM2XP

_{osm2xp_directory}\osm2xp_ - main program executable on Linux

_{osm2xpc_directory}\osm2xpc.jar_ - main program JAR for OSMXP console version. Use command `java -jar osm2xpc.jar [parameters]` to launch console version

_{osm2xp_directory}\xplane_ - root folder for X-Plane - related xml config files and different resource folders 

_{osm2xp_directory}\xplane\facades_ - contains default facade set with descriptor file _osm2xpFacadeSetDescriptor.xml_ inside it. If you don't have prepared facade set and just want to configure one facade set for your work - you can add your facades to this folder and modify _osm2xpFacadeSetDescriptor.xml_ to register them. 

_{osm2xp_directory}\xplane\forests_ - contains forest definitions used by generator. If you want to use custom forest definitions, place them here and them register in osm2xp UI.

_{osm2xp_directory}\xplane\objects_ - contains 3D objects used by generator. All custom objects you want to use (object-based buildings, containers, towers etc.) should be placed into this folder and then registered in OSM2XP UI

_{osm2xp_directory}\xplane\specobjects_ - contains objects, for which special generation is used. For now these are chimney and cooling tower models with names in format _chimney-nnn.obj_, where _nnn_ means height in meters and will be used by OSM2XP to select model closest to chimney height specified in OSM. If you want to add/customize chimney models, just place them here and name in same manner. No need to register them.

_{osm2xp_directory}\xplane\specfacades_ - contains special facades, which will be used for generating "special" stuff like fence, walls, garages or tanks/gasometers. Tese facades will be used only if current facade set contains no facades for this special structure types specified.

_{osm2xp_directory}\xplane\resources_ - empty by default, this folder could contain any resources, which should be copied into generated scenary folder, like polygon files (.pol), README text file you want to place with your scenario or smth like that. Files from _resoures\_ will be placed into _{generated scenery folder}\_

_{osm2xp_directory}\xplane\utils_ - contains DSFTool.exe or DSFToolLinux executable used to pack scenario DSF files 


# Version 3.x

_{osm2xp_directory}\osm2xp.exe_ - main program executable, use it to launch OSM2XP

_{osm2xp_directory}\facades_ - contains default facade set with descriptor file _osm2xpFacadeSetDescriptor.xml_ inside it. If you don't have prepared facade set and just want to configure one facade set for your work - you can add your facades to this folder and modify _osm2xpFacadeSetDescriptor.xml_ to register them. 

_{osm2xp_directory}\workspace_ - contains xml config files and different resource folders used by program

_{osm2xp_directory}\workspace\resources\forests_ - contains forest definitions used by generator. If you want to use custom forest definitions, place them here and them register in osm2xp UI.

_{osm2xp_directory}\workspace\resources\objects_ - contains 3D objects used by generator. All custom objects you want to use (object-based buildings, containers, towers etc.) should be placed into this folder and then registered in OSM2XP UI

_{osm2xp_directory}\workspace\resources\specobjects_ - contains objects, for which special generation is used. For now these are chimney and cooling tower models with names in format _chimney-nnn.obj_, where _nnn_ means height in meters and will be used by OSM2XP to select model closest to chimney height specified in OSM. If you want to add/customize chimney models, just place them here and name in same manner. No need to register them.

_{osm2xp_directory}\workspace\resources\specfacades_ - contains special facades, which will be used for generating "special" stuff like fence, walls, garages or tanks/gasometers. Tese facades will be used only if current facade set contains no facades for this special structure types specified.

_{osm2xp_directory}\workspace\resources\utils_ - contains DSFTool.exe executable used to pack scenario DSF files 
