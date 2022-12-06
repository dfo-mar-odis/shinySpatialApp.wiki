This page documents the best practices for styling code in this project.  The following should be taken as guidelines but you also require a valid reason for not following them.  

* Any RMD should be knitable using the knit button in RStudio
* It should be possible to run every chunk in an RMD without running/importing any external code
* All non base R functions should be namespaced. I.e. use dplyr::select() instead of select()
* variables for sf objects should be identified with a trailing _sf
* all data should be transformed into WGS84 (4326)
* null should be the default empty value
* All path's should be full paths created using here::here("..."). All scripts and markdown docs should work independent of the working directory.
