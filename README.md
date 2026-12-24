# csmp-agent-lib

A C implementation of a CoAP Simple Management Protocol (CSMP) agent for resource constrained IoT devices, built as a library (`csmp-agent-lib`) plus a sample agent application. The agent registers with and reports to a Cisco Field Network Director (FND) server over CoAP.

## Overview

CoAP Simple Management Protocol (CSMP) is a device lifecycle management protocol optimized for resource constrained devices deployed within large-scale, bandwidth constrained IoT networks.

Multiple target platforms are supported through an OSAL (Operating System Abstraction Layer). The repository provides Linux, FreeRTOS, Silicon Labs EFR32 Wi-SUN and Renesas Wi-SUN FAN (Field Area Network) device support. The FreeRTOS kernel is included as a git submodule and is built with the POSIX port. Details about Silicon Labs EFR32 Wi-SUN technology and products are on [silabs.com](https://www.silabs.com/wireless/wi-sun). Details about the Renesas Wi-SUN FAN integration are in the corresponding [Readme](Vendors/Renesas/Readme.md).

These instructions describe the build and run process for a C implementation of a sample CSMP Agent that incorporates the CSMP library `csmp-agent-lib`. This repository is a fork of the upstream project at https://github.com/CiscoDevNet/csmp-agent-lib.

## Building the CSMP Agent Sample and CSMP Agent Library

You need a Debian/Ubuntu-like Linux host with gcc and make. The steps below were last verified on Ubuntu 20.10 Desktop 64bit, using a Raspberry Pi 4 as both build host and target platform. The FreeRTOS platform uses a port of the POSIX OS API.

Clone this repository onto the build platform and change your working directory to the root of the source tree.

### Install build tools

Install the `build-essential` package (gcc compiler, make, and so on) as described here: https://help.ubuntu.com/community/InstallingCompilers

### Confirm build target platform

If you are going to build for a different target platform, set the correct gcc compiler for that platform by modifying the line `CC=gcc` in the relevant `Makefile`.

### Build

From the root of the directory structure:

```
chmod +x build.sh
```

#### Linux

```
./build.sh linux
```

#### FreeRTOS

The FreeRTOS kernel is a git submodule, so fetch it before building:

```
git submodule update --init --recursive
./build.sh freertos
```

If everything goes well, you should see the `CsmpAgentLib_sample` executable in the `sample` directory.

The top-level `Makefile` exposes the targets `linux`, `freertos`, `efr32_wisun` and `clean`, each of which delegates to a matching `.target` file (`linux.target`, `freertos.target`, `efr32_wisun.target`). `build.sh` wraps these targets.

#### Silicon Labs - Wi-SUN EFR32 platforms

Silicon Labs Wi-SUN EFR32 platforms support the CSMP Agent with the Simplicity SDK version 2024.6.0. The demonstration requires a Silicon Labs Wi-SUN Linux Border Router plus a Silicon Labs Wi-SUN node that connects to Cisco FND.

The EFR32 build steps are not covered here. Setup, SDK configuration and detailed instructions are in the [Vendors/Silabs/Readme.md](Vendors/Silabs/Readme.md) folder.

#### Renesas - Wi-SUN FAN platforms

General information about the integration, supported platforms, requirements, dependencies and configurations is in the [Vendors/Renesas/Readme.md](Vendors/Renesas/Readme.md) folder.

### Clean

To clean the build files prior to a subsequent build:

```
./build.sh clean
```

### Debug output

Additional debug output is enabled by modifying the Makefile to include the line `CFLAGS += -DPRINTDEBUG`.

## Running the CSMP Agent Sample

1. Run `CsmpAgentLib_sample` to start the CSMP agent with:

```
sample/CsmpAgentLib_sample -d <FND IPv6 address>
```

Or provide the full command line parameter set to configure the FND server's IPv6 address, the agent's registration interval in seconds, and the agent's EUI (extended unique identifier):

```
sample/CsmpAgentLib_sample -d 2020::2020 -min 10 -max 100 -eid 00173B1122334455
```

NOTE: a valid FND IPv6 address must be supplied.

2. Once `sample/CsmpAgentLib_sample` is started, it begins registration attempts with the FND server.

## Decoding CSMP Agent Messaging with Wireshark

The Wireshark network analyzer can be used to observe CSMP messaging exchanged between the CSMP Agent and the FND instance. This is a partial decode of the CoAP messaging and does not yet include decode of the TLV message payloads.

### Install Wireshark

Follow the instructions here: https://itsfoss.com/install-wireshark-ubuntu/ . A Wireshark 3.2.9 package for amd64 is also bundled in the repository at `tools/wireshark_3.2.9-1_amd64.deb`, and the dissector under `tools/wireshark-csmp-dissector/` has its own [README](tools/wireshark-csmp-dissector/README.md) and install scripts.

### Configure Wireshark for CSMP decoding

Wireshark `Menu` -> `Analyze` -> `Decode As...` `+` -> `Field : UDP port` -> `value : 61628` -> `Current : CoAP` -> `OK`

### Sample CSMP PCAP files

Test your Wireshark install by opening and observing the contents of the sample PCAP (packet capture) files provided in the `test/*.pcap` folder.

## TLV Support

CSMP messaging implements RESTful idioms with payloads encoded as Type/Length/Value (TLV) tuples. The Value is encoded using Google Protocol Buffers.

The Protocol Buffer definitions of the CSMP TLVs are in the `.proto` file in the `src/csmpagent/tlvs` folder. See `src/csmpagent/csmpagent.c` for the TLVs supported by the agent GET and POST methods.

Additions to the TLV set require:

1. modification of the `.proto` file TLV definitions
2. compilation of the `.proto` file into `.c` and `.h` TLV files
3. rebuild of the agent so it uses the new TLV files

Use `protoc-c` (1.3.3 or later) to compile the `*.proto` file into the `*.c` and `*.h` files used during the agent build.

### Install protoc-c

On Debian/Ubuntu:

```
sudo apt install protobuf-c-compiler
```

Go to `src/csmpagent/tlvs/` and run `make` to verify that protoc-c is operating successfully.

### Add TLVs

1. Assign a new TLV ID in `src/csmpagent/csmp.h`
2. Add the new TLV definition in `src/csmpagent/tlvs/CsmpTlvs.proto` and run `make` to generate new `CsmpTlvs.pb-c.c` and `CsmpTlvs.pb-c.h`

### Modify the sample agent

1. Add the desired GET or POST method dispatch for the new TLV within `src/csmpagent/csmpagent.c`
2. Add the required GET or POST implementations following the examples in the `src/csmpagent/` folder

## Further Information for Developers

The [docs](docs/README.md) folder contains a CSMP Developer Guide describing how to install, build and run the CSMP agent so that it registers with and reports metrics to an instance of Cisco Field Network Director. It also includes the Cisco FND TPD (Target Package Definition) Firmware Format Spec and the Cisco FND-OpenCSMP TPD Integration Guide.
