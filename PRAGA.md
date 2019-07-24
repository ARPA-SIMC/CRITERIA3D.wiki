### **PRogram for AGrometeorological Analysis**
PRAGA is a geographical application for agrometeorological and climatic analysis.  
Currently PRAGA imports only data from ARPAE-SIMC sources: [Arkimet](https://github.com/ARPA-SIMC/arkimet) for meteo points, ERG-5 (Emilia-Romagna Grid at 5x5km) as meteo grid.  
However you can create a new meteo points database (SQLite format) following the scheme in: `/DATA/templete/template_meteo.db`

![](https://github.com/ARPA-SIMC/CRITERIA3D/blob/master/DOC/img/PRAGA_screenshot.png)

## Compile Praga.exe
* QT libraries (5.7 or following) are needed.
* PRAGA uses a modified version of [MapGraphics](https://github.com/raptorswing/MapGraphics) library. To compile it, firstly compile the project `mapGraphics/MapGraphics.pro` and then the project `bin/Makeall_PRAGA`.  

## default.ini
Before the first execution you have to write a configuration file named **default.ini** and save it in the directory where **PRAGA.exe** is located. The file must contain the following information:

* `[path]` where your distribution is located (i.e. where /DATA directory is located), using `/` as directory separator. It can be also a path relative to your PRAGA executable, starting with `"./"` (for example, `"./../../"`).

* `[location]` your starting location in geographical coordinates (`lat lon`), the UTM zone of the starting location (`utm_zone`), the time zone (`time_zone`) and a boolean to define if your meteo data are in UTC or in local time (`is_utc`).

**Example** (starting location: Bologna, Italy, utm zone 32, time zone 1, utc data):  
  
`[path]`  
`path="C:/CRITERIA3D/"`  
  
`[location]`  
`lat=44.5`  
`lon=11.35`  
`utm_zone=32`  
`time_zone = 1`  
`is_utc=true`   


## PRAGA libraries scheme
![](https://github.com/ARPA-SIMC/CRITERIA3D/blob/master/DOC/img/PRAGA_scheme.png)



