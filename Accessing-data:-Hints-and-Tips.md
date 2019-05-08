********
### Accessing Data over SSHFS 
********

This example applies to accessing NEMO data on JASMIN from the local filesystem.

First make sure that you can mount and unmount the remote filesystem locally as described in the [SSHFS](https://github.com/jdha/PyNEMO/wiki/SSHFS) notes.

Create a local directory to store links to the remote data. Mount the remote filesystem and navigate to the data. The NEMO data are stored in annual directories `YYYY` and have the form `*d05T.nc`, `*d05U.nc` etc.

From this directory run something like the following:

```
#!/bin/bash

for y in {YEAR_START..YEAR_END}
  do 
  cd $y
  mkdir $PATH_TO_LOCAL_DATA/$y
  for fn in *d05T.nc
    do
    ln -s $PATH_TO_REMOTE_DATA/$y/$fn $PATH_TO_LOCAL_DATA/$y/$fn
  done
  cd ../
done
```

then `cd` into `$PATH_TO_LOCAL_DATA` and run the following (filenames for illustration)

```
#!/bin/bash

for y in {YEAR_START..YEAR_END}
  do 
  cd ../$y
  ym1=`expr $y - 1`
  yp1=`expr $y + 1`
  ln -s ../$ym1/ORCA025-N206_$ym1\1231d05I.nc ORCA025-N206_$ym1\1231d05I.nc
  ln -s ../$yp1/ORCA025-N206_$yp1\0105d05I.nc ORCA025-N206_$yp1\0105d05I.nc
done
```

This adds the 5 day mean files either side of the current year to allow PyNEMO to interpolate onto the start and end days of each year. 