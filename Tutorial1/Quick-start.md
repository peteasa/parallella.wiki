<sup>[[Home|Home]] / [[Tutorial Index|Tutorial-index]] / Getting started</sup>

### List of basic commands needed to produce your first Linux build ###

Clone https://github.com/peteasa/parallella.git repository:

[bash]git clone https://github.com/peteasa/parallella.git[/bash]

then in the parallella directory run:

[bash]cd parallella
./initgitsubmodules.sh[/bash]

Alternatively if you are updating to the latest version:

[bash]source updatesubmodules.sh[/bash]

Before you start for the kernel and linux build ensure you have the necessary linux build tools

[bash]sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath socat libsdl1.2-dev xterm[/bash]

Start the Yocto build

[bash]cd parallella-yoctobuild
source prepareyoctobuild.sh[/bash]

This will change the path to the parallella-yoctobuild/build_parallella folder where you can build the yocto release

[bash]bitbake hdmi-image-example[/bash]

DONT FORGET: do not press CTRL-C `more than once` to stop a bitbake build because you can corrupt the cache and cause many hours of failing builds for unexplained reasons.

### Files to change to add a new FPGA ###

`parallella/parallella-yoctobuild/meta-example/recipes-bsp/bitstream/parallella-hdmi-bitstream.bbappend`
Add your git repository that contains your updated FPGA bitstream for example

[code]### You could setup a local bare repository with the fpga for example
SRC_URI = "git://~/parallella/myexamples.git"
SRCREV = "--enter your desired sha1 here!--"
[/code]

`parallella/parallella-yoctobuild/meta-example/recipes-bsp/device-tree/device-tree.bbappend`
Ensure that your device-tree changes are included in the referenced files, or create new files stored in `parallella/parallella-yoctobuild/meta-example/conf/machine/boards/parallella`

[code]MACHINE_DEVICETREE = " \
		parallella/parallella-example.dtsi \
		parallella/parallella-hdmi-example.dtsi \
		parallella/parallella-hdmi-example.dts \
		parallella/parallella-hdmi-mmc-boot-example.dts \
		"
[/code]

### List of commands to build hello world application on the parallella target ###

Copy the hello world folders to the target

[bash]cd parallella/examples/epiphany
rcp -r ./hello_world root@parallella-hdmi.local:/home/root
rcp setup-epiphany-sdk-on-target.sh root@parallella-hdmi.local:/home/root
[/bash]

ssh to the parallella and compile the hello world program

[bash]ssh root@parallella-hdmi.local
source setup-epiphany-sdk-on-target.sh
cd hello_world
make
[/bash]

Run the hello world program on the parallella

[bash]/usr/epiphany/bin/hello_world[/bash]

### List of commands to build hello world application on the build machine ###

Build the Yocto SDK on the build machine

[bash]cd parallella-yoctobuild/build_parallella
bitbake -c populate_sdk hdmi-image-example[/bash]

Install the SDK on the build machine (install using the default settings) and create the folder for the SDK on the system and change the owner to yourid (ie if your linux name is jess then your home folder will be /home/jess and you should use chown jess:jess /opt/poky below:

[bash]sudo mkdir /opt/poky
sudo chown yourid:yourid /opt/poky
tmp/deploy/sdk/poky-glibc-x86_64-hdmi-image-debug-armv7ahf-vfp-neon-toolchain-1.8.sh[/bash]

Install the SDK paths into environment

[bash]source /opt/poky/1.8/environment-setup-armv7ahf-vfp-neon-poky-linux-gnueabi[/bash]

Setup the Epiphany specific environment

[bash]cd examples/epiphany
source setup-epiphany-sdk-in-poky-sdk.sh
[/bash]

Build the Hello world application

[bash]cd hello-world
make
[/bash]

Copy to the target

[bash]rcp ./host/hello_world root@parallella-hdmi.local:/home/root
rcp ./epiphany/e_hello_world.srec root@parallella-hdmi.local:/usr/epiphany/bin/
[/bash]

Run on the target

[bash]ssh root@parallella-hdmi.local
source setup-epiphany-sdk-on-target.sh
./hello_world
[/bash]
