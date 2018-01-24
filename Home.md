### Introduction

This project is an attempt to create an easy to use environment for the [Parallella board](https://www.parallella.org/).  The aim is to produce a working environment for a developer to take an idea from concept to working release on the Parallella platform. The Xilinx tools are required to build the parallella fpga and a few build essentials are required for the Yocto Linux build, but after that the job of ensuring that the matching Linux, Analog Devices hdl, Open Hardware is provided by choosing the appropriate branch in this repository and checking out the matching submodules.

Two branches are significant in this repository:

1. [elink-redesign branch](https://github.com/peteasa/parallella/tree/elink-redesign) - latest working version using whatever it takes, perhaps using my build of the oh fpga
2. [parallella-elink-redesign branch](https://github.com/peteasa/parallella/tree/parallella-elink-redesign) - the only difference is in the parallella-yoctobuild submodule that adds a demonstration of how to add a new Yocto layer ([meta-example](https://github.com/peteasa/meta-example)) to modify the linux build

The [[About|parallella-overview]] page introduces the project in more depth.

Try following the [Getting Started Tutorial](Getting-started) to get going without reading further.

# Navigation
| The Project | Tutorial | HDL Project | Examples Project | Yocto Project |
|:---:|:---:|:---:|:---:|:---:|
| [[images/nuvola/folder_home.png]] | [[images/nuvola/package_edutainment.png]] | [[images/nuvola/ksim_cpu.png]] | [[images/nuvola/source_c.png]] | [[images/nuvola/source_py.png]] |
| [[Main project](https://github.com/peteasa/parallella/tree/elink-redesign)] | [[Tutorials|Tutorial-index]] | [[HDL Project]|https://github.com/peteasa/parallella-fpga/tree/elink-redesign] | [[Examples Project|https://github.com/peteasa/examples/tree/elink-redesign ]] | [[Yocto Project]|(https://github.com/peteasa/parallella-yoctobuild/wiki/Home) |
