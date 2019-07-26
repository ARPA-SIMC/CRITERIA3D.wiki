### **PRogram for AGrometeorological Analysis**
PRAGA is a geographical application for agrometeorological and climatic analyses.  
Currently PRAGA imports only data from ARPAE-SIMC sources: [Arkimet](https://github.com/ARPA-SIMC/arkimet) for meteo points, ERG-5 (Emilia-Romagna Grid at 5x5km) as meteo grid.  

However you can create a new meteo point (SQLite database) following the scheme of: `/DATA/TEMPLATE/template_meteo.db`

![](https://github.com/ARPA-SIMC/CRITERIA3D/blob/master/DOC/img/PRAGA_screenshot.png)

## How to compile
* PRAGA uses Qt libraries. Qt distribution (5.7 or newer) is needed.
* PRAGA uses a modified version of [MapGraphics](https://github.com/raptorswing/MapGraphics) library. Before compiling PRAGA you have to compile the project [MapGraphics.pro](https://github.com/ARPA-SIMC/CRITERIA3D/blob/master/mapGraphics/MapGraphics.pro)
* After that compile [bin/Makeall_PRAGA](https://github.com/ARPA-SIMC/CRITERIA3D/blob/master/bin/Makeall_PRAGA/Makeall_PRAGA.pro)  
  
## PRAGA libraries scheme
![](https://github.com/ARPA-SIMC/CRITERIA3D/blob/master/DOC/img/PRAGA_scheme.png)



