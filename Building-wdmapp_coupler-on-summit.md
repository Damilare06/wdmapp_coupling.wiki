To build the coupler on summit, ensure you have a working `spack` setup in your scratch space.

First, ensure you have an `adio2` install that uses `<=libfabric@1.9.0`. If not;

```
$ spack install adios2@2.6.0 ^libfabric@1.9.0
```
Using an existing wdmapp_coupling repo.

```
$ mkdir build-cpl
$ cd !$
$ spack setup coupler@gemxgc ^libfabric@1.9.0
```
Check the generated `spconfig.py` file to be sure it is linked against an `adios2` that is built with `<=libfabric@1.9.0`. If not, manually change all instances of `adios2` within the file to point to the `adios2` installed in the first step

```
$ module load gcc 
$ ./spconfig.py ../wdmapp_coupling-gem/
$ make -j8
```