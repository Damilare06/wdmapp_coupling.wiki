Welcome to the wdmapp_coupling wiki!
To build the coupler on summit.

First, ensure you have an `adio2` install that uses `<=libfabric@1.9.0`
```
$ spack install adios2@2.6.0 ^libfabric@1.9.0
```
Using an existing wdmapp_coupling repo.

```
$ mkdir build-cpl
$ cd !$
$ spack setup coupler@gemxgc ^libfabric@1.9.0
```
Using the generated spack config, run;

```
$ module load gcc 
$ ./spconfig.py ../wdmapp_coupling-gem/
$ make -j8
```