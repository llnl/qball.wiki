```
git clone https://github.com/LLNL/qball.git
```

```
cd qball/
```


```
autoreconf -i
```

```
module load gcc
module load openmpi
module load cray-fftw
```

```
export CXXFLAGS="-O3 -ffast-math"
export CFLAGS="-O3 -ffast-math"
export FCFLAGS="-O3 -ffast-math"
export LIBS_BLAS="${MKLROOT}/lib/intel64/libmkl_scalapack_lp64.a -Wl,--start-group ${MKLROOT}/lib/intel64/libmkl_gf_lp64.a ${MKLROOT}/lib/intel64/libmkl_gnu_thread.a ${MKLROOT}/lib/intel64/libmkl_core.a ${MKLROOT}/lib/intel64/libmkl_blacs_openmpi_lp64.a -Wl,--end-group -lgomp -lpthread -lm -ldl"
```

```
./configure --prefix=$HOME --with-fftw3-prefix=$FFTW_DIR/../
```