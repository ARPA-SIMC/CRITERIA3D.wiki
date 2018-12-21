### **PRogram for AGrometeorological Analysis**

PRAGA is a geographical application for agrometeorological and climatic analysis. 

![](https://github.com/ARPA-SIMC/CRITERIA3D/blob/master/DOC/img/PRAGA_screenshot.png)



![](https://github.com/ARPA-SIMC/CRITERIA3D/blob/master/doc/img/PRAGA_screenshot.png)

Currently PRAGA imports only data from ARPAE-SIMC sources: [Arkimet](https://github.com/ARPA-SIMC/arkimet) for meteo points, ERG-5 (Emilia-Romagna Grid at 5x5km) as meteo grid.

The user interface of PRAGA uses a modified version of [MapGraphics](https://github.com/raptorswing/MapGraphics) library.

To compile it, firstly compile the project MapGraphics and then the project _Makeall_PRAGA_.

## Praga.ini
Before the first execution you have to write a configuration file named **praga.ini** and save it in the directory where **PRAGA.exe** is located. The file must contain the following information:
* `[path]` where is located your distribution (i.e. where `/DATA` directory is located), using `/` as directory separator. 
* `[location]` your starting location in geographical coordinates (default: Bologna, Italy).

Example:

`[path]`

`pragaPath="C:/github/Criteria3d/"`

`[location]`

`lat=44.5`

`lon=11.35`


## PRAGA libraries scheme
![](https://github.com/ARPA-SIMC/CRITERIA3D/blob/master/doc/img/PRAGA_scheme.png)


