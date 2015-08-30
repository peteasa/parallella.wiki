<sup>[[Home|Home]] / [[Tutorial Index|Tutorial-index]] / Getting started</sup>

<sup>[[https://github.com/peteasa/parallella/wiki/images/nuvola/1leftarrow.png]][[Creating the SD Card|Create-SD-card]] [[https://github.com/peteasa/parallella/wiki/images/nuvola/1rightarrow.png]][[Building the FPGA|Building-7020_hdmi]]</sup>

Copy the hello world folders to the target

```bash
$ cd parallella/examples/epiphany
$ rcp -r ./hello_world root@parallella-hdmi.local:/home/root
$ rcp setup-epiphany-sdk-on-target.sh root@parallella-hdmi.local:/home/root

```

ssh to the parallella and compile the hello world program

```bash
$ ssh root@parallella-hdmi.local
$ source setup-epiphany-sdk-on-target.sh
$ cd hello_world
$ make

```

Run the hello world program on the parallella

```bash
$ /usr/epiphany/bin/hello_world
```

<sup>[[https://github.com/peteasa/parallella/wiki/images/nuvola/1leftarrow.png]][[Creating the SD Card|Create-SD-card]] [[https://github.com/peteasa/parallella/wiki/images/nuvola/1rightarrow.png]][[Building the FPGA|Building-7020_hdmi]]</sup>

