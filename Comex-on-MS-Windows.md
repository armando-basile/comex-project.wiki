### Binaries
* Can get zip binaries package from [Releases](https://github.com/armando-basile/comex-project/releases)<br/>

---

### Build on MS Windows

cloning from git repo: https://github.com/armando-basile/comex-project.git


### Dependencies to install
* Log4net dll (download from http://logging.apache.org/log4net/) to copy into each project output folder (comex-project/[comex-base|comex|comex-gtk]/bin/*[Debug|Release]*/)
* Microsoft .Net 4.0 or higher

for **GTK** gui (comex-gtk) also
* GTK# for .Net (download from http://download.xamarin.com/GTKforWindows/Windows/gtk-sharp-2.12.26.msi)


### Build
Make sure that MSBuild folder (C:\Windows\Microsoft.NET\Framework\4.0.30319) is in your PATH environment variable ? check it and add if missing
```
c:\..> cd comex-project/build-win
c:\..> build-win-comex-base.bat [Debug|Release] (to build base component)
c:\..> build-win-comex.bat [Debug|Release] (to build command line ui)
c:\..> build-win-comex-gtk.bat [Debug|Release] (to build GTK gui)
```

### Output folders
* for comex-base: comex-project/comex-base/bin/*[Debug|Release]*/
* for comex: comex-project/comex/bin/*[Debug|Release]*/
* for comex-gtk: comex-project/comex-gtk/bin/*[Debug|Release]*/



### Run commands
* for comex
```
c:\..> cd comex-project/comex/bin/[Debug|Release]/
c:\..> comex.exe [--log-console]
```
* for comex-gtk 
```
c:\..> cd comex-project/comex-gtk/bin/[Debug|Release]/
c:\..> comex-gtk.exe [--log-console]
```
