## Build on Linux

cloning from git repo:
```
$ git clone https://github.com/armando-basile/comex-project.git
```

### Dependencies
* log4net (also devel package)
* mono (also devel package)

for **GTK** gui (comex-gtk) also
* gtk-sharp2 (also devel package)
* glade-sharp2

for **Qt** gui (comex-qt) also
* qyoto (with devel package)


### Build commands
```
$ cd comex-project/build-linux
$ bash ./build-lnx-comex.sh [Debug|Release] (to build command line user interface)
$ bash ./build-lnx-comex-gtk.sh [Debug|Release] (to build GTK gui)
$ bash ./build-lnx-comex-qt.sh [Debug|Release] (to build Qt gui)
```

### Output folders
* for comex: comex-project/comex/bin/*[Debug|Release]*/
* for comex-gtk: comex-project/comex-gtk/bin/*[Debug|Release]*/
* for comex-qt: comex-project/comex-qt/bin/*[Debug|Release]*/


