For reference, here is the GCC 15.1.0 build log from macOS, created by:

```sh
cmake -Bbuildg
cmake --build buildg -v &> gcc15.sh
```

```
-- The C compiler identification is GNU 15.1.0
-- The Fortran compiler identification is GNU 15.1.0
-- Checking whether C compiler has -isysroot
-- Checking whether C compiler has -isysroot - yes
-- Checking whether C compiler supports OSX deployment target flag
-- Checking whether C compiler supports OSX deployment target flag - yes
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: /opt/homebrew/opt/gcc/bin/gcc-15 - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Checking whether Fortran compiler has -isysroot
-- Checking whether Fortran compiler has -isysroot - yes
-- Checking whether Fortran compiler supports OSX deployment target flag
-- Checking whether Fortran compiler supports OSX deployment target flag - yes
-- Detecting Fortran compiler ABI info
-- Detecting Fortran compiler ABI info - done
-- Check for working Fortran compiler: /opt/homebrew/opt/gcc/bin/gfortran-15 - skipped
-- MUMPS 5.8.0.0 upstream 5.8.0 install prefix: $HOME/mumps/buildg/local
-- CMake 4.0.2  Toolchain 
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD - Success
-- Found Threads: TRUE
-- Found MPI_C: /opt/homebrew/Cellar/open-mpi/5.0.7/lib/libmpi.dylib (found version "3.1")
-- Found MPI_Fortran: /opt/homebrew/Cellar/open-mpi/5.0.7/lib/libmpi_usempif08.dylib (found version "3.1")
-- Found MPI: TRUE (found version "3.1") found components: C Fortran
-- Performing Test LAPACK_s_FOUND
-- Performing Test LAPACK_s_FOUND - Success
-- Performing Test LAPACK_d_FOUND
-- Performing Test LAPACK_d_FOUND - Success
-- Found LAPACK: /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX.sdk/usr/lib/liblapack.tbd;/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX.sdk/usr/lib/libblas.tbd  found components: Netlib
-- Performing Test SCALAPACK_d_FOUND
-- Performing Test SCALAPACK_d_FOUND - Success
-- Performing Test SCALAPACK_s_FOUND
-- Performing Test SCALAPACK_s_FOUND - Success
-- Found SCALAPACK: /opt/homebrew/lib/libscalapack.dylib
-- Performing Test BLAS_HAVE_dGEMMT
-- Performing Test BLAS_HAVE_dGEMMT - Failed
-- Performing Test BLAS_HAVE_sGEMMT
-- Performing Test BLAS_HAVE_sGEMMT - Failed
-- MUMPS ORDERING_DEFS: pord
-- MUMPS ORDERING_LIBS: pord
-- MUMPS LAPACK_VENDOR: 
-- MUMPS SCALAPACK_VENDOR: 
-- [download 0% complete]
...
-- [download 100% complete]
-- Configured MUMPS 5.8.0 source in $HOME/mumps/buildg/mumps-src
-- The following features have been enabled:

 * Parallel, parallel MUMPS (using MPI and Scalapack)
 * ScalaPACK, Scalapack linear algebra library https://www.netlib.org/scalapack/
 * real32, Build with single precision
 * real64, Build with double precision

-- The following features have been disabled:

 * 64-bit-integer, use 64-bit integers in C and Fortran
 * GEMMT, use GEMMT for symmetric matrix-matrix multiplication
 * METIS, METIS graph partitioning https://github.com/KarypisLab/METIS
 * parMETIS, parMETIS parallel graph partitioning
 * Scotch, Scotch graph partitioning https://www.labri.fr/perso/pelegrin/scotch/
 * Openmp, OpenMP API https://www.openmp.org/
 * complex32, Build with complex precision
 * complex64, Build with complex16 precision
 * shared, Build shared libraries

-- Configuring done (7.4s)


-- Generating done (0.0s)
-- Build files have been written to: $HOME/mumps/buildg
```

[gcc15.log](https://github.com/user-attachments/files/20595331/gcc15.log)