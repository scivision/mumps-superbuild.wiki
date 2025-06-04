On Linux with oneAPI here is a configure and build log for reference:

```sh
cmake -Bbuildi
cmake -build buildi -v &> oneapi.log
```

```
-- The C compiler identification is IntelLLVM 2024.0.2
-- The Fortran compiler identification is IntelLLVM 2024.0.2
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: /share/pkg.8/intel/2024.0/install/compiler/2024.0/bin/icx - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Detecting Fortran compiler ABI info
-- Detecting Fortran compiler ABI info - done
-- Check for working Fortran compiler: /share/pkg.8/intel/2024.0/install/compiler/2024.0/bin/ifx - skipped
-- MUMPS 5.8.0.0 upstream 5.8.0 install prefix: $HOME/mumps/buildi/local
-- CMake 3.26.5  Toolchain 
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD - Failed
-- Looking for pthread_create in pthreads
-- Looking for pthread_create in pthreads - not found
-- Looking for pthread_create in pthread
-- Looking for pthread_create in pthread - found
-- Found Threads: TRUE  
-- Found MPI_C: /share/pkg.8/openmpi/4.1.5_intel-2024/install/lib/libmpi.so (found version "3.1") 
-- Found MPI_Fortran: /share/pkg.8/openmpi/4.1.5_intel-2024/install/lib/libmpi_usempif08.so (found version "3.1") 
-- Found MPI: TRUE (found version "3.1") found components: C Fortran 
-- MKL_VERSION: 2024.0.0
-- MKL_ROOT: /share/pkg.8/intel/2024.0/install/mkl/latest
-- MKL_ARCH: intel64
-- MKL_LINK: None, set to ` dynamic` by default
-- MKL_INTERFACE_FULL: intel_lp64
-- MKL_THREADING: sequential
-- MKL_MPI: None, set to ` intelmpi` by default
-- Found /share/pkg.8/intel/2024.0/install/mkl/latest/lib/libmkl_scalapack_lp64.so
-- Found /share/pkg.8/intel/2024.0/install/mkl/latest/lib/libmkl_intel_lp64.so
-- Found /share/pkg.8/intel/2024.0/install/mkl/latest/lib/libmkl_sequential.so
-- Found /share/pkg.8/intel/2024.0/install/mkl/latest/lib/libmkl_core.so
-- Found /share/pkg.8/intel/2024.0/install/mkl/latest/lib/libmkl_blacs_intelmpi_lp64.so
-- Performing Test SCALAPACK_d_FOUND
-- Performing Test SCALAPACK_d_FOUND - Success
-- Performing Test SCALAPACK_s_FOUND
-- Performing Test SCALAPACK_s_FOUND - Success
-- Found SCALAPACK: $<IF:$<BOOL:OFF>,,>;-Wl,-rpath=$<TARGET_FILE_DIR:MKL::mkl_core>;MKL::mkl_scalapack_lp64;MKL::mkl_intel_lp64;MKL::mkl_sequential;MKL::mkl_core;MKL::mkl_blacs_intelmpi_lp64;-lm;-ldl;-lpthread  found components: MKL 
-- Performing Test BLAS_HAVE_dGEMMT
-- Performing Test BLAS_HAVE_dGEMMT - Success
-- Performing Test BLAS_HAVE_sGEMMT
-- Performing Test BLAS_HAVE_sGEMMT - Success
-- MUMPS ORDERING_DEFS: pord
-- MUMPS ORDERING_LIBS: pord
-- MUMPS LAPACK_VENDOR: MKL
-- MUMPS SCALAPACK_VENDOR: MKL
-- Populating mumps
-- Configuring done (0.1s)
-- Generating done (0.0s)
-- Build files have been written to: $HOME/mumps/buildi/mumps-subbuild
[1/9] Creating directories for 'mumps-populate'
[1/9] Performing download step (download, verify and extract) for 'mumps-populate'
-- Downloading...
   dst='$HOME/mumps/buildi/mumps-subbuild/mumps-populate-prefix/src/MUMPS_5.8.0.tar.gz'
   timeout='none'
   inactivity timeout='none'
-- Using src='https://mumps-solver.org/MUMPS_5.8.0.tar.gz'
-- [download 0% complete]
-- [download 100% complete]
-- Downloading... done
-- extracting...
     src='$HOME/mumps/buildi/mumps-subbuild/mumps-populate-prefix/src/MUMPS_5.8.0.tar.gz'
     dst='$HOME/mumps/buildi/mumps-src'
-- extracting... [tar xfz]
-- extracting... [analysis]
-- extracting... [rename]
-- extracting... [clean up]
-- extracting... done
[2/9] No update step for 'mumps-populate'
[3/9] No patch step for 'mumps-populate'
[5/9] No configure step for 'mumps-populate'
[6/9] No build step for 'mumps-populate'
[7/9] No install step for 'mumps-populate'
[8/9] No test step for 'mumps-populate'
[9/9] Completed 'mumps-populate'
-- Configured MUMPS 5.8.0 source in $HOME/mumps/buildi/mumps-src
-- The following features have been enabled:

 * Parallel, parallel MUMPS (using MPI and Scalapack)
 * GEMMT, use GEMMT for symmetric matrix-matrix multiplication
 * ScalaPACK, Scalapack linear algebra library https://www.netlib.org/scalapack/
 * real32, Build with single precision
 * real64, Build with double precision

-- The following features have been disabled:

 * 64-bit-integer, use 64-bit integers in C and Fortran
 * METIS, METIS graph partitioning https://github.com/KarypisLab/METIS
 * parMETIS, parMETIS parallel graph partitioning
 * Scotch, Scotch graph partitioning https://www.labri.fr/perso/pelegrin/scotch/
 * Openmp, OpenMP API https://www.openmp.org/
 * complex32, Build with complex precision
 * complex64, Build with complex16 precision
 * shared, Build shared libraries

-- Configuring done (12.2s)
-- Generating done (0.1s)
-- Build files have been written to: $HOME/mumps/buildi
```

[oneapi.log](https://github.com/user-attachments/files/20595447/oneapi.log)

