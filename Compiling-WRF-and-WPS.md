Note (Jul 2017): tutorial under development & unfinished!

# Compiling WRF and WPS

## Dependencies
`gfortran`, `NetCFD`, ...

## Obtaining the code

The latests versions of WRF and WPS can be obtained from the [UCAR](http://www2.mmm.ucar.edu/wrf/users/download/get_sources.html) website. OLGA is just a "wrapper" around WRF and WPS, so (in theory..) every version should work.

From the command line, the code can be unpacked using e.g. `tar -zxvf WRF3.9.TAR.gz`. This unpacks all versions into a directory called `WRFV3` or `WPS`; in order to have multiple versions side-by-side (e.g. when testing a new WRF version), it is useful to rename them to e.g. `WRFV3.9` / `WPSV3.9`.

## Compiling WRF
WRF depends on NetCDF for writing its output, and the configure script will ask the locations of the NetCDF `include` and `lib` directories. To find them, type `locate netcdf.inc` (which will return something like `/usr/include/netcdf.inc`) and `locate libnetcdff.a` (returns something like `/usr/lib/x86_64-linux-gnu/libnetcdff.a`). 

Type `./configure` to start the configuration, press enter at `would you like me to try to fix? [y]`, and type the previously found include (in our case; `/usr/include`) and lib (in our case; `/usr/lib/x86_64-linux-gnu`) paths. Next,  
we get a large list of options for different compilers (PGI/INTEL/...) and different options (`serial/smpar/dmpar/dm+sm`). If you want to run WRF on a single processor only, use `serial`, else go for `dmpar` to be able to run WRF in parallel on multiple cores (faster!). Most likely you will be using the `GNU (gfortran/gcc)` option, enter the corresponding number for `serial` or `dmpar`, and for the final question (_Compile for nesting?_), select 1.

That finished the configuration, and next WRF can be compiled using `./compile em_real >& compile.log`. Once finished (this might take 5-10 minutes), check if the `compile.log` file ends with something like _Executables successfully built_. If this is not the case, search the `compile.log` file for errors, most likely you will find options to fix them in the list below. 

### Known problems....
1. For errors like `expected identifier or ’(’ before ’int’`, modify the `configure.wrf` file, adding `-DMPI2_SUPPORT` to the `DM_CC` line and compile the code again with `./compile em_real`.




