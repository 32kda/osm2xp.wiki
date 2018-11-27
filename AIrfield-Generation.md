Version 3.5.0 have a brand new feature - airfield generation based on OSM data

## How it works?

Decorative stuff like building facades, objects, roads, forests, railways etc. are stored in so-called DSF files. 
Besides that X-Plane of course needs "essential" stuff, which directly interacts with planes, gliders or helicopters in sim. Such a stuff, like runways, helipads, taxiways and aprons are specified in special files, called apt.dat, usually - one file per airport. apt.dat is a text file consisting of commands - each command defining some stuff like runway or helipad.

Before 3.5, OSM2XP was capable to generate only "decorative" stuff in DSF files. Now it can generate airfield stuff also, if you'll choose this option.

Currently, generation supports
* Runways
* Helipads
* Taxiways/apron areas
* Taxiway marking - only yellow centerline for now

## How to start

Launch OSM2XP, swith to newly introduced "Airfields" tab and enable airfiled generation using corresponding checkbox

## How generation happens
Generated airfields wouldn't be autoinstalled together with generated scenery (besides the case when you have only one airfield covered in given PBF and corresponding checkbox to use it as "main" airfield is checked). In other cases - there would be a folder /airports under generated scenario main folder, which would contain all generated scenarios preffixed with 'osm2xp_', like
`osm2xp_UNBG
osm2xp_UNBI
osm2xp_UNBO`

You'll need to move/copy these folders to {X-Plane}/Custom Scenery folder for generated airfields you want to see

### Airfields and their runways

Airfield can be secified either as a point or as an area on OSM, and it's runways or helipads wouldn't have any logical connection with it. 
OSM2XP tries to bind runways, helipads and taxiways to one of airfields specified - in case of airfield specified as a poly, just a runway/helipad centerpoint should be within airfield poly to match. For point-based airfield anything in radius of 2000 m is taken, and for heliport - anything in radius 500m.

### Airfield name and ICAO code

X-Pane need an ICAO code specified for Airfiled to display it in airfield list, and for some airfields it's not specified. Also, sometimes it's confused with airfield name or runway ref. In cause ICAO is not set, OSM2XP will check Airfield name and runway refs to look like ICAO code and use them, if they look like ICAO. In case it's unable to get an ICAO, it's try to use generated one starting from 'xx', e.g. 'xx01', 'xx02', 'xx03' etc.

