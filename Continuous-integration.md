### Linux

Travis is configured to build `master` and `develop` branches and pull requests to them. Builds are running on several Linux distros and compilers using Docker. Docker images are prepared using Docker Hub [automated builds](https://docs.docker.com/docker-hub/builds/).

Links:
 * [Roc on Docker Hub](https://hub.docker.com/u/rocproject/)
 * [Roc on Travis](https://travis-ci.org/roc-project)
 * [Our dockerfiles on GitHub](https://github.com/roc-project/docker-ci)
 * [Our travis configuration](https://github.com/roc-project/roc/blob/master/.travis.yml)
 * [Our travis scripts](https://github.com/roc-project/roc/tree/master/scripts/travis)

You can also run CI builds locally, e.g.:

```
$ docker run -ti --rm -u "${UID}" -v "${PWD}:${PWD}" -w "${PWD}" \
    rocproject/ci-fedora \
      scons --with-3rdparty=openfec,cpputest variant=debug test
```

Docker images contain uptodate distros with preinstalled dependencies. They are triggered for rebuilt automatically when `Dockerfile` on GitHub changes or mainline docker image is updated. E.g., `ci-fedora` is updated when official `fedora` docker image is updated.

Configured builds:

Image                        | Based on        | Platforms   | Compilers
---------------------------- | --------------- | ----------- | ---------
`rocproject/ci-ubuntu:17.04` | `ubuntu:17.04`  | x86_64      | gcc-6, clang-3.8, clang-3.9
`rocproject/ci-ubuntu:16.04` | `ubuntu:16.04`  | x86_64      | gcc-4.8, gcc-4.9, gcc-5.x, clang-3.6, clang-3.7
`rocproject/ci-ubuntu:14.04` | `ubuntu:14.04`  | x86_64      | gcc-4.4, gcc-4.6, clang-3.4
`rocproject/ci-fedora`       | `fedora:latest` | x86_64      | distro default
`rocproject/ci-debian`       | `debian:stable` | x86_64      | distro default
`rocproject/ci-centos`       | `centos:latest` | x86_64      | distro default
`rocproject/ci-empty`        | `ubuntu:16.04`  | x86_64      | distro default
`rocproject/cross-raspberry` | `debian:stable` | armv6       | gcc-4.7
`rocproject/cross-linaro`    | `debian:stable` | armv7       | gcc-4.9
