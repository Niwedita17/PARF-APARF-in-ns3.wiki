## Installation

Install SUMO 1.8.31 before proceeding with the steps given below.  

1. Install SUMO related packages

```
$ sudo add-apt-repository ppa:sumo/stable
$ sudo apt-get update
$ sudo apt-get install sumo sumo-tools sumo-doc
```

2. Open www.openstreetmap.org and download the OSM file

3. Create a new folder on Desktop by name “map” and put it there

4. Go in that folder and run the following command
```
$ netconvert --osm-files map.osm -o map.net.xml 
```
5. Copy the following file in “map” folder

6. Run the commands:
```
$ polyconvert --net-file map.net.xml --osm-files map.osm --type-file typemap.xml -o map.poly.xml
```

7. Run this:
```
$ python /usr/share/sumo/tools/randomTrips.py -n map.net.xml -e 99 -l
```

8. Then run this:
```
$ python /usr/share/sumo/tools/randomTrips.py -n map.net.xml -r map.rou.xml -e 99 -l
```

9. Copy config.sumo.cfg to “map” folder /usr/share/sumo/tools/contributed/traas/examples/simulation

10. Rename “config.sumo.cfg” to “map.sumo.cfg”

11. Make necessary changes in map.sumo.cfg

12. Give the following command to run:
```
$ sumo-gui map.sumo.cfg
```

13. Convert to ns-3 format
```
$ sumo -c map.sumo.cfg
$ sumo -c map.sumo.cfg —-fcd-output maptrace.xml
```

14. Generate “ns movements” file
```
$ /usr/share/sumo/tools/traceExporter.py --fcd-input maptrace.xml --ns2mobility-output mobility.ns
```

15. Make necessary changes in scenario 2 of ns-3.28/src/wave/examples/vanet-routing-compare.cc

16. Run vanet-routing-compare.cc
```
$ ./waf --run "vanet-routing-compare --loadconfig=scenario2.txt"
```