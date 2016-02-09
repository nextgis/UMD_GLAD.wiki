### UMD GLAD classifier
-------------------
Landsat time-sequential metric visualization and classification

The Landsat time-sequential metric visualization and classification module was
developed by the Global Land Analysis & Discovery (GLAD) team at the University
of Maryland, College Park, USA and the NextGIS, Moscow, Russia. This
module is designed to work with tiled Landsat composite data produced by the
GLAD team.

UMD GLAD classifier use Landsat-based multitemporal metrics as source data for change detections 
and bagged decision trees as classifier. User can add his own training datasets and perform image classification.
Also plugin maight be used for metrics visualisation and image mosaicing.


_NOTE: Current version works with the previous Landsat-based metrics dataset_
_(in newest Landsat metrics data used different tiles grid system and projection)_

More information about Landsat-based metrics [Hansen M.C., Potapov P. V. et al. 2013](http://glad.geog.umd.edu/publications/high-resolution-global-maps-21-st-century-forest-cover-change)

Example data [RussianFarEast](https://yadi.sk/d/nEblRq_8nwRYT)

-------------------
### Installing
In current version plugin installed via special NextGIS-QGIS installer (ver.fef6e2b-21.08.2013)

_NOTE: Plugin needs compiled GDAL (c:\NextGIS_QGIS\GDAL), MinGW (c:\NextGIS_QGIS\MinGW) and special UMD tools (c:\NextGIS_QGIS\UMD), include classification.pl and tree.exe files._

After installation plugin can be activated via Manage and install plugins.

![](https://github.com/IgorGlushkov/UMD_GLAD/blob/master/images/modul.png?raw=true)
-------------------
### Getting started, settings management
* Create project folder (for example C:\UMD)

_NOTE: If you want to perform several classification (for example separate forest/nonforest and loss/noloss) add additional folders_
_for example C:\UMD\forest and C:\UMD\loss_

Press button “Create new project” on UMD toolbar.

* Manage settings

Type project name and select project folder and data folder (folder with tiles).

_NOTE: You can increase “parallel process for tiles” for hight speed classification, but no more then computer core count._

Change **ulxgrid** to 73095

Change **ulygrid** to 5439495

_!!!NOTE: New GLAD datasets use tiling system based on decimal degrees projection and this parameters are not needed_

Don’t change other parameters.

Press **OK**.


![](https://github.com/IgorGlushkov/UMD_GLAD/blob/master/Screenshots/Settings.jpg?raw=true)

NOTE: Plugin create file settings.ini (in project folder)

-------------------
### Metric visualization
Press “Create mosaic” button on UMD panel.

In “Create mosaic” dialog select metric for making mosaic (for ex. you can make 2 mosaic first_* and last_* an use it for change detection mapping). 

RGB mosaic will be created based on channels that you chose.

_NOTE: in current version only few metrics list used for mosaicing._
 
_Full set of metrics include more then several hundred raster layers for each tile._ 

_For classification usually full set of metrics is used._

Press **OK**.

![](https://github.com/IgorGlushkov/UMD_GLAD/blob/master/Screenshots/Mosaic.jpg?raw=true)
-------------------
### Classification

* Editing target/background.shp

Add polygons to target.shp/background.shp using standard QGIS tools. Target should include features that you want to classify (for ex. forests, forest loss, water etc.) Background is all other features, for ex. if you want to separate forest/nonforest or forest loss/undisturbed area. Landsat based metrics are multitemporal data and can be applied for change analysis. 

_NOTE: After changing project settings target.shp/background.shp hare automatically replaced, and changes will not saved so be carefull!_

* Start classification 

Press “Run classification” button on UMD panel

![](https://github.com/IgorGlushkov/UMD_GLAD/blob/master/Screenshots/Class.jpg?raw=true)

_NOTE:If you want, use previous result as image mask: select previous project folder 
_as mask file and Target or Background class and press OK._ 

_If you want classify image without mask don’t select anything and press OK._

After script wrote:

“--------------Process Complete-----------” 

close classification window.


* Check the result

Add out.vrt to the project and select image colors and transparency

Value 1 = background, 2 = target

![](https://github.com/IgorGlushkov/UMD_GLAD/blob/master/Screenshots/test.gif?raw=true)