PythonOCC Build Instruction
===========================

You can find compile instruction in `INSTALL.md` file of PythonOCC repository:

https://github.com/tpaviot/pythonocc-core

but there some important notes missing or there notes are not described well.

OpenCascade Build Instruction
-----------------------------

You need specific version of OpenCascade (OCE), but you have to aware that it need not to be the latest version of OCE. It is recommended to use following repository:

https://github.com/tpaviot/oce

When you download it using git:

    git clone git@github.com:tpaviot/oce.git

then you need to checkout required version (e.g. 0.16.1) of OCE:

    git checkout tags/OCE-0.16.1

Then you can do following steps:

    mkdir build
    cd build
    cmake ../
    make
    su make install

If you are ready with OpenCascade, then you can build PythonOCC.
