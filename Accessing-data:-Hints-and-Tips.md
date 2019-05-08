# Accessing Data over SSHFS 

```
#!/bin/bash

for y in {2002..2005}
  do 
  cd ../$y
  ym1=`expr $y - 1`
  yp1=`expr $y + 1`
  ln -s ../$ym1/ORCA025-N206_$ym1\1231d05I.nc ORCA025-N206_$ym1\1231d05I.nc
  ln -s ../$yp1/ORCA025-N206_$yp1\0105d05I.nc ORCA025-N206_$yp1\0105d05I.nc
done
```