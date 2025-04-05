Create a `scripts` directory and populate it with the following files.  The most recent versions are at `git@github.com:rountree/scripts.git`.

**env.sh**
```
# Allows test scripts to be able to find libmodules.so.1
export LD_LIBRARY_PATH=/opt/cray/pe/cce/18.0.1/cce/x86_64/lib/:${LD_LIBRARY_PATH}

# Only used for path construction (bottom of this file)
export SPINDLE_TOP=/p/vast1/rountree/tuolumne

# Prevents flux from using the system spindle.
export SPINDLE_FLUXOPT=disable

export SPINDLE_DEBUG=2

if [ -z ${SPINDLE_VERSION} ]; then
    export EXTRA_CFLAGS=
    export EXTRA_CXXFLAGS=
    export EXTRA_CPPFLAGS=
    export EXTRA_LDFLAGS=
    export SPINDLE_SUFFIX=
elif [ "blr-testbed" = ${SPINDLE_VERSION} ]; then
    export EXTRA_CFLAGS="-Werror -DBLR_LOG -I/p/vast1/rountree/tuolumne/repos/blr_log"
    export EXTRA_CXXFLAGS="-Werror -DBLR_LOG -I/p/vast1/rountree/tuolumne/repos/blr_log"
    export EXTRA_CPPFLAGS="-Werror -DBLR_LOG -I/p/vast1/rountree/tuolumne/repos/blr_log"
    export EXTRA_LDFLAGS=
    export SPINDLE_SUFFIX="-blr-testbed"
elif [ "blr_log" = ${SPINDLE_VERSION} ]; then
    export EXTRA_CFLAGS="-Werror -DBLR_LOG -I/p/vast1/rountree/tuolumne/repos/blr_log"
    export EXTRA_CXXFLAGS="-Werror -DBLR_LOG -I/p/vast1/rountree/tuolumne/repos/blr_log"
    export EXTRA_CPPFLAGS="-Werror -DBLR_LOG -I/p/vast1/rountree/tuolumne/repos/blr_log"
    export EXTRA_LDFLAGS=
    export SPINDLE_SUFFIX="-blr_log"
elif [ "blr-log" = ${SPINDLE_VERSION} ]; then
    echo blr-log specified.  Did you mean blr_log?
    exit
else
    echo "Unknown spindle version"
    export SPINDLE_SUFFIX=/dev/null
    exit
fi
```

**nuke.sh**
```
#!/bin/bash

. ./env.sh

echo "Executing rm -rf ${SPINDLE_BUILD}/*"
rm -rf ${SPINDLE_BUILD}/*
echo "Executing rm -rf ${SPINDLE_INSTALL}/*"
rm -rf ${SPINDLE_INSTALL}/*
```

**configure.sh**
```
#!/bin/bash

# Remember to run bootstrap.sh before running this

. ./env.sh

mkdir -p ${SPINDLE_BUILD}
mkdir -p ${SPINDLE_INSTALL}

cd ${SPINDLE_SRC}

cd ${SPINDLE_BUILD}
CFLAGS="-g -O2 -Wall ${EXTRA_CFLAGS}"\
    CXXFLAGS="-g -O2 -Wall ${EXTRA_CXXFLAGS}"\
    CPPFLAGS="-g -O2 -Wall ${EXTRA_CPPFLAGS}"\
    LDFLAGS="${EXTRA_LDFLAGS}"      \   
    CC=`which gcc`                  \   
    CXX=`which g++`                 \   
    MPICC=`which mpicc`             \   
    MPICXX=`which mpicxx`           \   
    ${SPINDLE_SRC}/configure        \   
    --prefix=$SPINDLE_INSTALL       \   
    --enable-sec-munge              \   
    --with-python-prefix=/usr/lib64:/usr/global/tools:/lib64:/collab/usr/global/tools:/usr/tce \
    --with-rm=flux                  \   
    --enable-flux-plugin
```

**build.sh**
```
#!/bin/bash

. ./env.sh
export DEBUG=1
export VERBOSE=1
export V=1
export LD_LIBRARY_PATH=${LIBINSTRUMENTDIR}:${LD_LIBRARY_PATH}

cd ${SPINDLE_BUILD}
make -j 2>&1 | tee ./blr.out
```

**install.sh**
```
#!/bin/bash

. ./env.sh

export DEBUG=1
export VERBOSE=1
export V=1

cd ${SPINDLE_BUILD}
make install -j
```

**alloc.sh**
```
#flux alloc --queue=pbatch --time-limit=60 --nodes=1 --exclusive
flux alloc --queue=pdebug --time-limit=30 --nodes=3 --exclusive
#flux alloc --queue=pbatch --time-limit=20 --nodes=10 --exclusive
#flux alloc --queue=mi300a --time-limit=5 --nodes=1 --exclusive
#flux alloc --queue=pci --time-limit=5 --nodes=1 --exclusive
```

