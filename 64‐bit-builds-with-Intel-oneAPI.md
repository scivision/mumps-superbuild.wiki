
On Windows:

```sh
mpiifx -show

ifx      -I"C:\Program Files (x86)\Intel\oneAPI\mpi\latest\env\\..\include" -I"C:\Program Files (x86)\Intel\oneAPI\mpi\latest\env\\..\include\mpi" /link  /LIBPATH:"C:\Program Files (x86)\Intel\oneAPI\mpi\latest\env\\..\lib" /LIBPATH:"C:\Program Files (x86)\Intel\oneAPI\mpi\latest\env\\..\lib"   impi.lib
```

```sh
mpiifx -ilp64 -show

ifx      -I"C:\Program Files (x86)\Intel\oneAPI\mpi\latest\env\\..\include\mpi\ilp64"  -I"C:\Program Files (x86)\Intel\oneAPI\mpi\latest\env\\..\include" -I"C:\Program Files (x86)\Intel\oneAPI\mpi\latest\env\\..\include\mpi" /link  /LIBPATH:"C:\Program Files (x86)\Intel\oneAPI\mpi\latest\env\\..\lib" /LIBPATH:"C:\Program Files (x86)\Intel\oneAPI\mpi\latest\env\\..\lib"   libmpi_ilp64.lib impi.lib
```