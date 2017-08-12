Tested on fresh ubuntu 16.04 installation (as root)

Install Prerequisites

```sh
apt-get update
apt-get install cmake git-core build-essential libglu1-mesa-dev 
apt-get install libxmu-dev libxi-dev libxxf86vm-dev libxcb-util0-dev
apt-get install autoconf libtool unzip
```

Grab moai community and checkout the pull-180 branch

```sh
git clone https://github.com/moai/moai-community.git --recursive
cd moai-community
git checkout pull-180
git submodule update
```







Grab the NDK

```sh

wget https://dl.google.com/android/repository/android-ndk-r12b-linux-x86_64.zip
unzip android-ndk-r12b-linux-x86_64.zip

```

