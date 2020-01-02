# README

## (Official) Build guide

These steps are taken from the official build guide in the `readme.txt` from the latest release.

### Install the needed packages

On a debian-based system (upstream uses Ubuntu 14.04.2 i386) install the following packages:
```
# apt install automake libncurses5-dev libstdc++6-4.4-dev g++ bison flex zlib1g-dev
# dpkg-reconfigure dash # select 'no'
# apt install doxygen build-essential
```

### Setup the build environment

Extract the buildroot and compile lzma:
```
$ tar xvf toolchain_$VERSION.tar.xz # Replace with your specific version
$ cd toolschain # Yes, with the typo
$ tar -C /opt xvf build.tar.bz2 # Yes, we need this systemwide, the paths are hardcoded in the gcc binaries.
$ cd lzma-XXX # Replace XXX
$ chmod +x configure
$ ./configure --prefix=../local-lzma # Or whereever you want to install it to.
$ make && make install
```

Afterwards you should have the following layout:
```
$ ls toolschain
local-lzma/  build.tar.bz2  lzma-XXX/
$ ls /opt
buildroot-gccXXX/
```
### Get the source

In a separate directory, clone or extract the source code to a folder called `$srcdir`:
```
$ git clone -b $VERSION https://github.com/LeonardKoenig/DIR882A1-GPL.git # 'DIR882A1-GPL' will be $srcdir
```
or
```
$ wget https://github.com/LeonardKoenig/DIR882A1-GPL/archive/$VERSION.tar.gz
$ tar xvf $VERSION
```

You now should have the following layout in `$srcdir`:
```
$ ls $srcdir
config         lib              PatchList  uClibc++         vendors
decompress.sh  linux-3.10.14.x  romfs      uClibc-0.9.33.2
History        Makefile         tools      user
```

###  Setup environment variables

With `$toolchain` referring to the *absolute* path to the 'toolschain' directory from step 2, we need to add our local lzma to the search path:
```
$ export PATH=$toolchain/local-lzma/bin/:$PATH
```

### Build the image

Setup the KConfig, build intermediate dependency files and build image:
```
$ make DIR-882 # Exit and Save config
$ make dep
$ make # parallel make is not supported, unfortunately.
```
The result will be `./DIR882_uImage.img`

### Flash image

Since the image is not signed with the D-Link key, it can only be flashed in recovery mode.