<sup>[[Home|Home]] / [[Tutorial Index|Tutorial-index]] / Getting started</sup>

**WORK IN PROGRESS**

Before you start for the kernel and linux build
```bash
$ sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath socat libsdl1.2-dev xterm
```
Prepare the yocto environment and move to the build_parallella folder
```bash
$ cd parallella-yoctobuild
$ source prepareyoctobuild.sh
```
Do the Yocto build
```bash
$ bitbake hdmi-image-example
```
Then create the SD card from the files in folder ./parallella-yoctobuild/build_parallella/tmp/deploy/images/parallella-hdmi.  