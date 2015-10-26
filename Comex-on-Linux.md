### Binaries
* **Mageia Linux**: using one of Mageia package manager tools<br/>
```# urpmi <package name> (comex-base or comex or comex-gtk or comex-qt)```<br/>
```# mcc (Mageia Control Center > Software Manager > Install Remove Software)```<br/>

* **OpenMandriva Linux**: work in progress<br/>

* **Fedora Linux**: get rpm packages from [ppa on opensuse build service](http://download.opensuse.org/repositories/home:/hmandevteam:/fedora/)<br/>

* **Ubuntu / Debian Linux**: get deb packages from [armando-basile ppa](https://launchpad.net/~armando-basile) on launchpad.org<br/>

---

### Build on Linux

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
$ bash ./build-lnx-comex.sh [Debug|Release] (to build command line ui)
$ bash ./build-lnx-comex-gtk.sh [Debug|Release] (to build GTK gui)
$ bash ./build-lnx-comex-qt.sh [Debug|Release] (to build Qt gui)
```

### Output folders
* for comex: comex-project/comex/bin/*[Debug|Release]*/
* for comex-gtk: comex-project/comex-gtk/bin/*[Debug|Release]*/
* for comex-qt: comex-project/comex-qt/bin/*[Debug|Release]*/


### Run commands
* for comex
```
$ cd comex-project/comex/bin/[Debug|Release]/
$ mono --debug comex.exe [--log-console]
```
* for comex-gtk 
```
$ cd comex-project/comex-gtk/bin/[Debug|Release]/
$ mono --debug comex-gtk.exe [--log-console]
```
* for comex-qt
```
$ cd comex-project/comex-qt/bin/[Debug|Release]/
$ mono --debug comex-qt.exe [--log-console]
```