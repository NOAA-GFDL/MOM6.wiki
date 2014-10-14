# Quick Start Guide has moved

Following a split of the MOM6 repository into MOM6 and MOM6-examples, you can now find the installation guide at https://github.com/CommerceGov/NOAA-GFDL-MOM6-examples/wiki.

The following information only applies to older version of MOM6. 

## In other words, [GO HERE INSTEAD](https://github.com/CommerceGov/NOAA-GFDL-MOM6-examples/wiki)

***

# Download, build and run MOM6 solo test cases

##  Getting the code

First, make sure your have git setup properly. You only have to do this once:
```
git config --global user.name "John Doe"
git config --global user.email "John.Doe@noaa.gov"`
```

This step obtains the MOM6 source code:
```
git clone --recursive git@github.com:CommerceGov/NOAA-GFDL-MOM6.git MOM6
```
You should also have access to https://github.com/CommerceGov/NOAA-GFDL-FMS, in which case:
```
git clone -b user/z1l/ulm_block git@github.com:CommerceGov/NOAA-GFDL-FMS.git shared
```

## Compiling with the Intel compiler 

Use specific versions of compilers and libraries to obtain the same solutions that are checked in for verification. We typically store the necessary commands in a file, as follows.

For gaea:
```
mkdir -p build/env
cat << EOFA > build/env/intel
module unload PrgEnv-pgi
module unload PrgEnv-pathscale
module unload PrgEnv-intel
module unload PrgEnv-gnu
module unload PrgEnv-cray
module load PrgEnv-intel/4.0.46
module switch intel intel/12.0.5.220
module load netcdf/4.2.0
EOFA
```
This way you can simply type <pre>source build/env/intel</pre> to load up the correct environment.

It is best to compile the shared code separately from the model code (proves quicker when building multiple versions of the model):
```
mkdir -p build/shared.intel.repro/
(cd build/shared.intel.repro/; rm -f path_names; \
../../bin/list_paths ../../shared; \
mv path_names path_names.orig; egrep -v "atmos_ocean_fluxes|coupler_types|coupler_util" path_names.orig > path_names; \
../../bin/mkmf -t ../../site/ncrc/intel.mk -p libfms.a -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names)
```
The above creates the file build/shared.intel.repro/Makefile which you can use to build the fms library:
```
(cd build/shared.intel.repro/; source ../../build/env/intel; make NETCDF=4 REPRO=1 libfms.a)
```
If it completes cleanly, you can now setup a compilation folder for the MOM6 code:
```
mkdir -p build/solo.intel.repro/
(cd build/solo.intel.repro/; rm -f path_names; \
../../bin/list_paths ./ ../../MOM6/{config_src/dynamic,config_src/solo_driver,src/{*,*/*}}/ ../../shared/; \
../../bin/mkmf -t ../../site/ncrc/intel.mk -p MOM6 -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names; \
ln -sf ../shared.intel.repro/*.{o,mod} .)
```
This step creates the "pathnames" file, which lists the source code that will be compiled.  One generally does NOT need to recreate the makefile or pathnames file.  But if any new module has been added, or there have been changes to the dependencies between modules (e.g., changed use statements), THEN one needs to recreate the pathnames file, using the commands listed above.  

Finally, compile the solo MOM6 model with:
```
(cd build/solo.intel.repro/; source ../../build/env/intel; make NETCDF=4 REPRO=1)
```

## Running the "benchmark" test case
Obtain an interactive shell on a gaea batch node:
```
msub -I -lsize=32,walltime=01:00:00
```
To run the benchmark test:
```
source build/env/intel
cd MOM6/examples/solo_ocean/benchmark/
mkdir -p RESTART
aprun -n 8 ../../../../build/solo.intel.repro/MOM6
```

### Variations of benchmark test

The benchmark test case is an example of a regional ocean model with two (hypothetical) ocean basins  connected via a channel.  The idealized shape of the basins (i.e., ocean mask), topography and grids are generated at run-time so there is no need for input grid files. The initial conditions are also set at runtime. 

The grid resolution is set at NIGLOBAL x NJGLOBAL = 360x180  (1/4 degree for the region in this test case). If desired, this can be changed via an input file (MOM_override) in the working directory. 
E.g. to make the model 4 times bigger one could do this in the workdir:

```
cd MOM6/examples/solo_ocean/benchmark/
cat << EOF > MOM_override 
#override NIGLOBAL = 720
#override NJGLOBAL = 360
EOF
```

The default total run time of this test is 2 days. This can be changed by adding the following lines to input.nml in the working directory:

```
cd MOM6/examples/solo_ocean/benchmark/
cat << EOF >> input.nml
 &ocean_solo_nml
        months = 0
        days = 20 /
EOF
```

## Other builds

### Building on gaea with the GNU compiler 

```
mkdir -p build/env
cat << EOFA > build/env/gnu
module unload PrgEnv-pgi
module unload PrgEnv-pathscale
module unload PrgEnv-intel
module unload PrgEnv-gnu
module unload PrgEnv-cray
module load PrgEnv-gnu
module load netcdf/4.2.0
EOFA

source build/env/gnu

mkdir -p build/shared.gnu.repro/
(cd build/shared.gnu.repro/; rm -f path_names; \
../../bin/list_paths ../../shared; \
mv path_names path_names.orig; egrep -v "atmos_ocean_fluxes|coupler_types|coupler_util" path_names.orig > path_names; \
../../bin/mkmf -t ../../site/ncrc/gnu.mk -p libfms.a -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names)

(cd build/shared.gnu.repro/; source ../../build/env/gnu; make NETCDF=4 REPRO=1 libfms.a)

mkdir -p build/solo.gnu.repro/
(cd build/solo.gnu.repro/; rm -f path_names; \
../../bin/list_paths ./ ../../MOM6/{config_src/dynamic,config_src/solo_driver,src/{*,*/*}}/ ../../shared/; \
../../bin/mkmf -t ../../site/ncrc/gnu.mk -p MOM6 -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names; \
ln -sf ../shared.gnu.repro/*.{o,mod} .)

(cd build/solo.gnu.repro/; source ../../build/env/gnu; make NETCDF=4 REPRO=1)

```

### Building and Running on gfdl workstations

```
mkdir -p build/env

cat << EOFA > build/env/intel
        module rm netcdf-3.6.1 netcdf-3.6.2 netcdf-3.6.3 netcdf-4.0.1 netcdfAll netcdf
        module rm hdf5
        module load ifort/11.1.073
        module load intel_compilers
        module use /home/sdu/publicmodules
        module load netcdf/4.1.3s
        module load mpich2/1.5b1
        setenv KMP_STACKSIZE 512m
EOFA

source build/env/intel

mkdir -p build/shared.intel.repro/
(cd build/shared.intel.repro/; rm -f path_names; \
../../bin/list_paths ../../shared; \
mv path_names path_names.orig; egrep -v "atmos_ocean_fluxes|coupler_types|coupler_util" path_names.orig > path_names; \
../../bin/mkmf -t ../../site/gfdl-ws/intel.mk -p libfms.a -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names)

(cd build/shared.intel.repro/; source ../../build/env/intel; make NETCDF=4 REPRO=1 libfms.a)

mkdir -p build/solo.intel.repro/
(cd build/solo.intel.repro/; rm -f path_names; \
../../bin/list_paths ./ ../../MOM6/{config_src/dynamic,config_src/solo_driver,src/{*,*/*}}/ ../../shared/; \
../../bin/mkmf -t ../../site/gfdl-ws/intel.mk -p MOM6 -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names; \
ln -sf ../shared.intel.repro/*.{o,mod} .)

(cd build/solo.intel.repro/; source ../../build/env/intel; make NETCDF=4 REPRO=1)

source build/env/intel
cd MOM6/examples/solo_ocean/benchmark/
mkdir -p RESTART
mpirun -np 8 ../../../../build/solo.intel.repro/MOM6
```

### Build/Run on titan with the Intel compiler 

```
mkdir -p build/env
cat << EOFA > build/env/intel
module unload PrgEnv-pgi
module unload PrgEnv-pathscale
module unload PrgEnv-intel
module unload PrgEnv-gnu
module unload PrgEnv-cray
module load PrgEnv-intel
module load netcdf
module load git/1.8.4.1
EOFA

source build/env/intel

mkdir -p build/shared.intel.repro/
(cd build/shared.intel.repro/; rm -f path_names; \
../../bin/list_paths ../../shared; \
mv path_names path_names.orig; egrep -v "atmos_ocean_fluxes|coupler_types|coupler_util" path_names.orig > path_names; \
../../bin/mkmf -t ../../site/ncrc/intel.mk -p libfms.a -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names)

(cd build/shared.intel.repro/; source ../../build/env/intel; make NETCDF=4 REPRO=1 libfms.a)

mkdir -p build/solo.intel.repro/
(cd build/solo.intel.repro/; rm -f path_names; \
../../bin/list_paths ./ ../../MOM6/{config_src/dynamic,config_src/solo_driver,src/{*,*/*}}/ ../../shared/; \
../../bin/mkmf -t ../../site/ncrc/intel.mk -p MOM6 -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names; \
ln -sf ../shared.intel.repro/*.{o,mod} .)

(cd build/solo.intel.repro/; source ../../build/env/intel; make NETCDF=4 REPRO=1)

source build/env/intel
cd MOM6/examples/solo_ocean/benchmark/
mkdir -p RESTART
mpirun -np 8 ../../../../build/solo.intel.repro/MOM6

```