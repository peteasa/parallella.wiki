<sup>[[Home|Home]] / [[Tutorial Index|Tutorial-index]] / Getting started</sup>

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
