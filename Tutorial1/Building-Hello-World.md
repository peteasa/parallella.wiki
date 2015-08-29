<sup>[[Home|Home]] / [[Tutorial Index|Tutorial-index]] / Getting started</sup>

**WORK IN PROGRESS**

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
