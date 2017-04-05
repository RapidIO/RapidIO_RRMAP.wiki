# RapidIO Remote Memory Access Platform (RRMAP)  Overview

The RapidIO Remote Memory Access Platform uses the Linux kernel RapidIO
character mode driver interfaces to provide performance
optimized, portable high performance communication capabilities for
a heterogenous computing environment.  The interfaces provided are all
found in the rapidio_sw/include directory.  They are:
* RapidIO master port (MPORT) management, DMA, and channelized messaging
  character mode driver interfaces
* Fabric management to support system enumeration based on a
  configuration file, and to manage software applications using the fabric

Three utilities are also provided:
* Goodput : performance measurement of the RapidIO fabric
* File Transfer: performs file transfer over a RapidIO network using
  messaging to coordinate DMA transfers between multiple clients and
  servers.
* RRMAPCLI: A command line interpreter that supports
  * remote connection to fabric management
  * display of current fabric management status

Public interfaces are found in rapidio_sw/include:
* libfmdd.h : Interfaces for the fabric management daemon.  Use these to
              confirm what nodes are available in the system, and what
              facilities (Remote Memory Access, RMA Sockets) are available
              on each node.
Precompiled libraries associated with the interfaces are found in:
- /opts/rapidio/rapidio_sw/include/libs_a
Applications may use
these interfaces to incorporate the RRMAP capabilities listed above.

All public interfaces are documented using doxygen.  Doxygen documentation
is generated as part of the software installation procedure.  To access the
doxygen documentation, open the file /opt/rapidio/rapidio_sw/html/index.html
with your browser.

# Installation

The following Linux packages must be installed before installing RRMAP:
* screen
* doxygen
* sysfsutils
* gcc-c++, version 4.7 or later.
* python

Installation is a three step process:
* Unpack the RapidIO software on the node which will be the master node
  * This should create a rapidio_sw or RapidIO_RRMAP directory
* Set up passwordless ssh access privileges on all nodes:
  * From the server node (see below) to all other nodes as root
  * From all other nodes to the server node as root
* Install the software

## SSH Passwordless Access
Note that the scripts below may have already been used to install the
Linux kernel package.  If so, skip this step after checking that:
- It is possible to ssh root@node to all nodes from the install server node
- It is possible, as root, to ssh <server> without entering a password
The installation script requires SSH password-less root access to the four nodes
of the cluster.  The scripts below can be used to simplify this setup.

- admin_init_root.sh configures passwordless access for a specified user
        on the four nodes entered.
- admin_init_dir.sh creates the directories used by the driver install as well
        as the RRMAP software
- admin_user_add.sh creates the named user account with specified password
        and Linux group on the four nodes specified.
- admin_user_del.sh removes the named user account on the four nodes specified.

To prepare the system for the software install, execute the following sequence.
Note that the script parameters have been left out for brevity.

1) sudo admin_init_root_key.sh to get SSH root access to all four nodes.
2) sudo admin_user_add.sh to create as many users as required
3) admin_init_root_key.sh for each user to get SSH root access to all four nodes
4) admin_init_dir.sh to create the directories on all four nodes
5) On every node, use admin_init_root_key.sh as root to get passwordless access
   to the node.  For example, if SERVER is the ser

## Software Installation

Software may be installed using one of two scripts:
* install.sh, which supports four or fewer nodes
* install_list.sh, which supports an unlimited number of nodes

### Installation with the Install.sh Script
* Execute the rapidio_sw/install.sh script as follows:
  * install.sh \<SERVER> \<NODE1\> \<NODE2\> \<NODE3\> \<NODE4\> \<memsz\> \<sw_type\> \<group\>
    * \<SERVER\> Name of node which will act as the file serveer for the install
    * \<NODE1\> Name of master, enumerating node, connected to Switch Port 1
    * \<NODE2\> Name of slave node connected to Switch Port 2
    * \<NODE3\> Name of slave node connected to Switch Port 3
    * \<NODE4\> Name of slave node connected to Switch Port 4
    * If the value of any of \<NODE2\> \<NODE3\> \<NODE4\> is "none",
      the node is ignored.
    * \<memsz\> RapidIO system memory address size
      * Valid values are mem34, mem50, mem66
        * mem34 : all \<NODEn\> have 8 GB of addressable memory or less
        * mem50 : all \<NODEn\> have 2 TB of addressable memory or less
        * mem66 : all \<NODEn\> have 2 PB of addressable memory or less
    * \<sw_type\>
      * tor: Prodrive Top of Rack switch.  The devices must be
                connected as follows.  All locations are described from
                the perspective of facing the front of the switch.
                   Note that node labels run from 1 to 32, left to right,
                with odd numbers on top and even numbers on the bottom.
                * NODE1: Top, leftmost QSFP
                * NODE2: Bottom, leftmost QSFP
                * NODE3: Top QSFP to the right of NODE1
                * NODE4: Bottom QSFP to the right of NODE1
      * cps: StarBridge Inc RapidExpress Switch.  The devices must
                be connected as follows.  All locations are described
                from the perspective of facing the front of the switch.
                Note that node names are node1..8, left to right
                * NODE1: QSFP labelled Port 1
                * NODE2: QSFP labelled Port 2
                * NODE3: QSFP labelled Port 3
                * NODE4: QSFP labelled Port 4
      - rxs: StarBridge Inc Gen3 RapidExpress Switch.  The devices must
                be connected as follows.  All locations are described
                from the perspective of facing the front of the switch:
                Note that node names are node1..12, left to right
                - NODE1: QSFP labelled Port 1
                - NODE2: QSFP labelled Port 2
                - NODE3: QSFP labelled Port 3
                - NODE4: QSFP labelled Port 4
      - auto: No node names are required, they will be assigned node names
              automatically during initialization.
    * \<group\> Unix file ownership group which should have access to
      the RapidIO software

### Installation with the install_list.sh Script

   * Create a node data file, as described by the install_list.sh script.
   * Invoke the install_list.sh script as follows:
     install_list.sh \<SERVER\> \<nData\> \<memsz\> \<sw_type\> \<group\>
     * \<SERVER\> : Same as for install.sh above
     * \<nData\>  : Name of the node data file
     * \<memsz\>  : Same as for install.sh above
     * \<sw_type\>: Same as for install.sh above
     * \<group\>  : Same as for install.sh above

## Installed Configuration Files 

The installation script creates the following configuration files in
/etc/rapidio:

* fmd.conf - On the master node, fmd.conf contains configuration information
             for the entire system, includeing the switch and slave nodes.
             On the slave nodes, fmd.conf contains configuration information
             that allows the slave Fabric Management Daemon to contact the
             master fabric management daemon.  For
             more information, refer to \ref stack_fmd.
* nodelist.sh - List of nodes in the system.  Used by many scripts to
             determine what devices are available for demonstrations,
             including the start and stop scripts described in
             \ref execution_sec.

# Running the RRMAP Software

Scripts to start and stop RRMAP components are created by the install.sh
script in the /opt/rapidio/rapidio_sw directory on each node.

The RRMAP stack includes
  * Fabric Management
  * RRMAPCLI
  * File transfer demonstration utility
  * Goodput


The RRMAP stack can be executed in two modes: kernel-only, and RRMAP.  Kernel-only mode uses kernel enumeration of the system, and provides the DMA and Channelized Messaging libmport interfaces.  File transfer and goodput can be run in kernel-only mode.  RRMAP mode allows the Fabric Management Daemon to initialize the fabric with optimal routing tables and supports more complete system management and monitoring.

Use the check_all.sh script to determine the component status.

## Kernel Only (Kernel Mode Enumeration)
To start the "kernel only" configuration, execute the rio_start.sh script

To halt the "kernel only" configuration, use one of the following
scripts:
- stop_rio.sh - removes access to DMA and messaging
- all_down.sh - powers down all nodes

Refer to the Goodput page for information on
starting the goodput utility, and the File Transfer page for more information on starting the File Transfer utility.

## RRMAP (User Mode Enumeration)

To start the RRMAP stack, execute the following script:
all_start.sh

All_start.sh loads the necessary kernel modules and starts RRMAP fabric management.

To halt the RRMAP stack configuration, use one of the following
scripts:
- stop_all.sh - terminates Fabric Management
- all_down.sh - powers down all nodes
