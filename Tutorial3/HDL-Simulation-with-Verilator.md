<sup>[[Home|Home]] / [[Tutorial Index|Tutorial-index]] / HDL Simulation with Verilator</sup>

### Introduction

Simulation of designs is an important part of the development cycle.  This tutorial introduces the reader to simulation with Verilator and displaying simulation results with gtkwave.  This design flow may be used with the [[oh|https://github.com/parallella/oh]] fpga design (see https://github.com/parallella/oh/blob/master/verilog/verilog_faq.md).

Assuming you have already become familar with the tutorials available in the [[Open Hardware for Chips and FPGAs|https://github.com/parallella/oh]] project at https://github.com/parallella/oh/tree/master/verilog, this tutorial provides some additional help with getting started.  I wrote this having spent some weeks trying to keep up with the latest changes in the oh project.

One major problem I found was that as the oh code developed, I needed to keep my simulation environment, separate and consistent between releases of the oh code. Creating a branch in the oh repository and merging the latest changes into that branch makes it more difficult to go back to an earlier version of the oh code and testing to see if the behaviour being observed with the latest simulation scripts was also in the older version.  So I put my simulation scripts into a separate repository outside the oh project see the [[ohLocal|https://github.com/peteasa/parallella-fpga/tree/elink-redesign/ohLocal]] folder.

A benefit of separating the design verification and the hdl implementation development is that scripts developed to display signals with gtkwave can then be shared more easily with other projects.  These scripts are stored in the [[local/bin|https://github.com/peteasa/parallella-fpga/tree/elink-redesign/local/bin]] folder.  A disadvantage of separating the two is that if the hdl design signal names change then the scripts can become out of date, sometimes without it being very obvious until the user attempts to understand the operation of the module that has been changed and finds that the simulation output is not being displayed in the newer version.

### Preparation

Install the simulator (http://www.veripool.org/wiki/verilator) and the waveform viewer (http://gtkwave.sourceforge.net/).  Assuming you are using a Ubuntu machine:

```bash
$ sudo apt-get install verilator gtkwave
```

### Design flow

Here is a very brief overview of the essential commands needed to run a simulation of the oh design.  I will go into more detail in later sections of each of these steps.  But first navigate to the parallella/parallella-fpga/ohLocal folder and have a go at running the HDL compiler and simulator:

```bash
$ cd parallella/parallella-fpga/ohLocal
$ ./axislavedo.sh ../oh/elink/dv/tests/test_hello.emf
```

If this runs without problems display the waveforms

```bash
$ gtkwave waveform.vcd -S ../local/bin/addaxielink0dvsignals.tcl &
```

Analyse the waveforms and if necessary update the design or the test vectors and re-run these steps to re-run the simulation.

### Scripts for building and running the hdl code

The oh design verification architecture has a framework (https://github.com/parallella/oh/tree/master/common/dv) that provides stimulus to a DUT (for example [[dut_axi_elink.v|https://github.com/parallella/oh/blob/master/elink/dv/dut_axi_elink.v]]).  The DUT contains the production HDL code that being tested.

I have taken a copy of this file and modified it for my own extended testing of for example the mailbox ([[dut_mands_axi_elink.v|https://github.com/peteasa/parallella-fpga/blob/elink-redesign/ohLocal/dut_mands_axi_elink.v]]).  This DUT has an axi_elink module (elink0) connected via the elink bus (rxo/txo, rxi/txi) to a second axi_elink module (elink1) that writes and reads data from memory.  The second axi_elink can be configured directly from the stimulus so that writes from the Epiphany core to the mailbox in elink0 can be simulated.  The Arm CPU read of the mailbox in elink0 may also be simulated.

I found it convenient to introduce a timeout so that I could reduce the length of the simulation, and this is implemented in my local copy of the [[dv_ctrl.v|https://github.com/parallella/oh/blob/master/common/dv/dv_ctrl.v]] and [[dv_top.v|https://github.com/parallella/oh/blob/master/common/dv/dv_top.v]] oh scripts.

I replace the oh [[build|https://github.com/parallella/oh/blob/master/elink/dv/build_axi_elink.sh]] and [[run|https://github.com/parallella/oh/blob/master/elink/dv/run_axi.sh]] scripts with a single more generic shell script that will build and run one or more of the DUT simulation files (see [[doit.sh|https://github.com/peteasa/parallella-fpga/blob/elink-redesign/ohLocal/doit.sh]]).

It is a relatively small task to keep the local versions of these files ([[dv_ctrl_local.v|https://github.com/peteasa/parallella-fpga/blob/elink-redesign/ohLocal/common/dv/dv_ctrl_local.v]], [[dv_top_local.v|https://github.com/peteasa/parallella-fpga/blob/elink-redesign/ohLocal/common/dv/dv_top_local.v]], [[libs.cmd|https://github.com/peteasa/parallella-fpga/blob/elink-redesign/ohLocal/libs.cmd]] and [[dut_mands_axi_elink.v|https://github.com/peteasa/parallella-fpga/blob/elink-redesign/ohLocal/dut_mands_axi_elink.v]]) updated.

### Scripts to display waveforms

The more important addition it to provide a set of generic tcl scripts that will assist with adding signals to the gtkwave display once the simulation run has been completed.  Gtkwave allows you to add signals from the simulation results by hand and then saving the configuration for use on a later simulation run.

[[GTKWave-AddSignal.png]]

All the operations that are done via the user interface of Gtkwave can also be performed via tcl scripts.  The scripts that I have added provides a way of loading groups of signals from various places in the design in a consistent way.  So for example the oh transaction (a 104 bit wide vector) can be displayed in portions that are significant (read / write, address, data, core id etc).

[[GTKWave-Transaction.png]]




[Feedback is always welcome](https://parallella.org/forums/viewtopic.php?f=51&t=1772&p=15815#p15815)

<sup>[[Home|Home]] / [[Tutorial Index|Tutorial-index]] / HDL Simulation with Verilator</sup>