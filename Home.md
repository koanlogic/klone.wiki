## Platforms
<table>
 <tr>
  <th align="left"><a href="https://github.com/koanlogic/klone/wiki/KLone-and-OpenWRT">KLone and OpenWRT</a></th>
  <th align="left"><a href="https://github.com/koanlogic/klone/wiki/KLone-on-Linux">KLone on Linux</a></th>
  <th align="left"><a href="https://github.com/koanlogic/klone/wiki/KLone-on-FreeBSD-6.2">KLone on FreeBSD 6.2</a></th>
 </tr>
 <tr>
  <td align="left">How to integrate you KLone web application into the OpenWrt build environment.</td>
  <td align="left">How to build a KLone app on Linux (should work on any distro)</td>
  <td align="left">How to build a KLone app on (a rather old) FreeBSD</td>
 <tr>
  <th align="left"><a href="https://github.com/koanlogic/klone/wiki/KLone-on-NetBSD-4.0">KLone on NetBSD 4.0</a></th>
  <th align="left"><a href="https://github.com/koanlogic/klone/wiki/KLone-on-Windows-(MinGW)">KLone on Windows (MinGW)</a></th>
  <th align="left"><a href="https://github.com/koanlogic/klone/wiki/KLone-on-Windows-(Cygwin)">KLone on Windows (Cygwin)</a></th>
 </tr>
 <tr>
  <td align="left">How to build a KLone app on NetBSD</td>
  <td align="left">How to build a KLone app on Windows using the MinGW environment</td>
  <td align="left">How to build a KLone app on Windows using Cygwin</td>
 </tr>
 <tr>
  <th align="left"><a href="https://github.com/koanlogic/klone/wiki/KLone-on-QNX-(Linux-host)">KLone on QNX (Linux host)</a></th>
  <th align="left"><a href="https://github.com/koanlogic/klone/wiki/KLone-on-QNX-(Windows-host)">KLone on QNX (Windows host)</a></th>
  <th align="left"><a href="https://github.com/koanlogic/klone/wiki/KLone-and-ELDK">KLone and ELDK</a></th>
 </tr>
 <tr>
  <td align="left">How to cross-build KLone for QNX/td>
  <td align="left">How to build KLone on Windows with QNX dev tools</td>
  <td align="left">How to cross build KLone using the Embedded Linux Development Kit</td>
 </tr>
 <tr>
  <th align="left"><a href="https://github.com/koanlogic/klone/wiki/KLone-on-TQM860-board">KLone on TQM860 board</a></th>
  <th align="left"><a href="https://github.com/koanlogic/klone/wiki/KLone-on-uClinux">KLone on uClinux</a></th>
 </tr>
 <tr>
  <td align="left">How to run KLone on TQM860 board</td>
  <td align="left">How to cross build KLone for Linux on Microcontroller and MMU-less devices</td>
 </tr>
</table>

## HowTos

### [HTTP/S tour](https://github.com/koanlogic/klone/wiki/KLone2-HTTP-S-Features) 
How to integrate a PKI based on X.509 certificates into KLone (see also https example klapp)

### [User-provided hooks](https://github.com/koanlogic/klone/wiki/User-provided-hooks) 
How to provide callback functions that get called on particular events (server startup, new requests, etc.)

### [Using KLone as a normal server](https://github.com/koanlogic/klone/wiki/Using-KLone-as-a-normal-server)
How to setup KLone to serve static files and PHP scripts

### [File uploads](https://github.com/koanlogic/klone/wiki/File-uploads)
Simple demo to show how to handle file uploads

### [Debugging](https://github.com/koanlogic/klone/wiki/Debugging)
Useful tips for debugging KLone applications

### [Login with KLone](https://github.com/koanlogic/klone/wiki/Login-with-KLone)
How to add a login to Klone applications (see also simple-auth example klapp)

### [Basic access authentication](https://github.com/koanlogic/klone/wiki/Basic-access-authentication)
How to use the basic access authentication defined in HTTP protocol (download : [basic_authentication.zip](http://www.koanlogic.com/download/klone/basic_authentication.zip) )

## Misc

### [KLone IRL](https://github.com/koanlogic/klone/wiki/KLone-IRL)
Real life examples of software based on KLone

### [Wishlist](https://github.com/koanlogic/klone/wiki/KLone-Wishlist)
Features you’d like to see in future releases of KLone


## Examples

The following is a list of ready-to-be-build examples you can use to bootstrap your project (taking special care because they are only intendended as proof of concept) or to browse through real code to learn by example.

To test each example unpack the klone-app archive in a empty directory and run make.

### Minimal ( [download](http://www.koanlogic.com/download/klone/klapp-minimal-1.2.0.tar.gz) ) 
Minimal KLone-app project

### Minimal with support lib ( [download](http://www.koanlogic.com/download/klone/klapp-minimal-lib-1.2.0.tar.gz) ) 
Minimal KLone-app project with a support library that exports functions called by .kl1 pages

### KLapp with intermixed C and C++ code ( [download](http://www.koanlogic.com/download/klone/klapp-minimal-libcxx-1.1.1.tar.gz) ) 
Basic KLone-app with .kl1 (C) and .klx (C++) dynamic pages linked to sample C and C++ libraries.

### Simple Authentication ( [download](http://www.koanlogic.com/download/klone/klapp-auth-simple-1.3.0.tar.gz) ) 
Very simple site with authentication based on session variables and embedded htpasswd-like file

### Crypto ( [download](http://www.koanlogic.com/download/klone/klapp-crypto-1.0.1.tar.gz) )  NEW ! 
Demo webapp to stress test KLone crypto functions (HTTPS, encrypted+embedded file system, and Secure Cookie Sessions) using CyaSSL or OpenSSL toolkits.

### Bridge to RFC 3161 ( [download](http://www.koanlogic.com/download/klone/klapp-tsp-proxy-1.1.1.tar.gz) ) 
Minimal TimeStamping client (needs OpenSSL >= 0.9.7)

### HTML + Assembly ( [download](http://www.koanlogic.com/download/klone/hello-bender-1.1.1.tar.gz) ) 
Mix HTML with x86 inline assembly: a web interface to the original Bender firmware ! :)

### FOX demo ( [download](http://www.koanlogic.com/download/klone/fox-demo-2.1.0.tar.gz) ) 
PIN-toggle AJAX demo for the FoxBoard

### FOX vhdl ( [download](http://www.koanlogic.com/download/klone/fox-vhdl-2.1.0.tar.gz) ) 
Web based tool to program the FPGA of the FOX-VHDL and access its internal registers from the web

### PXA-regs GUI ( [download](http://www.koanlogic.com/download/klone/pxa-regs-2.1.0.tar.gz) ) 
Web-based implementation of the popular pxaregs tool that lets you read and write to PXA255/270 registers

### Simple MVC with Adobe Flex ( [download](http://www.koanlogic.com/download/klone/flexy-0.1.tar.gz) ) 
KLone provides the Model, while Flex brings the View and Controller components.

### Msgchan - Server Push Mode ( [download](http://www.koanlogic.com/download/klone/klapp-msgchan-1.2.2.tar.gz) ) 
This sample applications shows how KLone can be extended to push data from server to client.

### Ajax Shopping Cart Example ( [download](http://www.koanlogic.com/download/klone/klapp-ajax-shopping.tar.gz) )  NEW ! 
A shopping cart example which combines usage of Javascript, CSS and AJAX request (note: might need manual refresh).

By Mickael Auger.

### Regex-based URL dispatcher using the Kilt module (KLone 2.2.0 or above) ( [download](http://www.koanlogic.com/download/klone/klapp-kilt-1.0.0.tar.gz) ) 
Enabling the Kilt module KLone replies to HTTP requests based on regular expression dispatching table.

### Sample LAMP system: Acmezon Book Rating System ( [download](http://www.koanlogic.com/download/klone/klapp-lamp-1.0.1.tar.gz) ) 
Give your web application a performance boost:
Linux + Apache + MySQL + PHP ⇒
Linux + KLone + PostgreSQL + KL1
Mac: should work as is
Debian/Ubuntu: postgres depends on libreadline-dev, libz-dev

 **Note for Cygwin users**: to avoid a namespace clash when compiling add the following line to the file ./_your-klapp-name_/Makefile : `CFLAGS += -D__addr_t_defined`