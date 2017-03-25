Table of contents
-----------------

* [Linux](#linux)

Linux
-----

**Ubuntu 14.04 and later, Debian Jessie**

    # for Roc
    $ apt-get install g++ pkg-config scons gengetopt libsox-dev

    # for 3rd-parties
    $ apt-get install libtool autoconf automake patch make cmake

    # build and test
    $ scons --with-3rdparty=uv,openfec,cpputest test

**Ubuntu 15.10 and later**

    # for Roc
    $ apt-get install g++ pkg-config scons gengetopt \
        libuv1-dev libsox-dev libcpputest-dev

    # for 3rd-parties
    $ apt-get install patch make cmake

    # build and test
    $ scons --with-3rdparty=openfec test

**Fedora 22 and later**

    # for Roc
    $ dnf install gcc-c++ pkgconfig scons gengetopt libuv-devel sox-devel

    # for 3rd-parties
    $ dnf install patch make cmake

    # build and test
    $ scons --with-3rdparty=openfec,cpputest test

**Centos 7 and later**

    # for developer packages
    $ yum install epel-release

    # for Roc
    $ yum install gcc-c++ pkgconfig scons gengetopt sox-devel

    # for 3rd-parties
    $ yum install libtool autoconf automake patch make cmake

    # build and test
    $ scons --with-3rdparty=uv,openfec,cpputest test

**Centos 5**

    # for developer packages
    $ yum install epel-release

    # for Roc
    $ yum install gcc-c++ pkgconfig scons python26

    # for 3rd-parties
    $ yum install libtool autoconf automake patch make cmake

    # build and test
    $ python26 /usr/bin/scons --with-3rdparty=uv,openfec,sox,gengetopt,cpputest test