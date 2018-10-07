Welcome to dhtech's fboss wiki!

# How to build

```
# Setup dependencies
docker rm fboss_build; docker run --name fboss_build -v `pwd`:/tmp/code opennetworklinux/builder9:1.2 /bin/sh -c "g++ --version ; cd /tmp/code && bash getdeps.sh"
docker commit fboss_build fboss/tmp

# Build FBOSS
docker rm fboss_build_phase2; docker run --name fboss_build_phase2 -v `pwd`:/tmp/code fboss/tmp /bin/sh -c "cd /tmp/code && mkdir -p build && cd build && cmake .. && make -j`grep -c processor /proc/cpuinfo`"
docker commit fboss_build_phase2 fboss/tmp2

# Run tests
docker rm fboss_build_phase3; docker run --name fboss_build_phase3 -v `pwd`:/tmp/code fboss/tmp /bin/sh -c "cd /tmp/code/build && make test"
```
