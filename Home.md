# About puzzlegenerator
**This project is under development in context of a school subject. For the time being it belongs to FHNW (www.fhnw.ch).** The main requirement is to generate a puzzle for 'open fields' in a certain county. A field can be described as a small region with an often very old name. Swiss German examples could be the following:
* Unterdorf
* Oberholz
* Chile

The product works with esri shapefiles (https://www.esri.com/library/whitepapers/pdfs/shapefile.pdf) and geotif files. Two shapefiles and one geotif file have to be provided:
* shapefile1: describes the county shape = it represents the outer boundaries of the puzzle.
* shapefile2: describes the open fields = it contains all puzzle pieces (all shapes from shapefile2 that are in the boundaries of one of the shapes in shapefile1 will be cut into puzzle pieces)
* georif file: describes the card material = the shapes will be cut on the geotif file (using the geo reference of both files) so that the completed puzzle represents a county as map.

Special thanks to geotools at http://geotools.org/ for providing a rich API for accessing and modifying shapefiles.