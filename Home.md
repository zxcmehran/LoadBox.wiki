## What is LoadBox?
Welcome to LoadBox Wiki.

LoadBox is a set of scripts crafted to help people set up a secure automated downloader system with unique features. 

The aim is to create a *reliable*, *controllable*, *always-available* and *secure* solution for setting up an automated downloader station without being worried of storage limitations.

Its mainly designed to run on [Raspberry Pi](http://www.raspberrypi.org/), but it can be used on other similar unix-based systems and even virtual boxes. The solution is not limited to a specific architecture and can run on all variants of x86, ARM, etc. It can run on Mac and Windows (using [cygwin](https://www.cygwin.com/
)) systems with some considerations.

## Features
* Supports Direct HTTP(S)/FTP/SFTP URLs, BitTorrents and Metalinks.

* Supports Download Resume even in case of power loss, unless the server blocks it.

* Provides a secure web interface with **HTTPS** and **User Authentication** which can be publicly hosted over the Internet.

* It can use Flash Disks and External Hard Disks as download destination. It will automatically pause downloads if user plugs it out and resume the task whenever user plugs it back on.

* It can automatically move completely downloaded files to Network Storages to free up disk space. It will maintain network connection to move the files correctly.

* It can directly use Network Storages as download destination in a reliable way by maintaining the connection to the storage to ensure that the downloading progress is going on right.

* Supports download tasks start/stop scheduling.

* Supports download speed limitation scheduling.

* Supports Push Notifications on download completion / fail.

* Supports generating and automatically renewing **Let's Encrypt** free HTTPS certificates.

## Dependencies
LoadBox is implemented using Bash and Python2.7 scripts. That would be not a problem as almost all distros have them.

It also uses [SecurePyServer](https://github.com/zxcmehran/SecurePyServer) and  [webui-aria2](https://github.com/ziahamza/webui-aria2). These two items will be included while cloning.

The only dependency that should be taken care of is `aria2`. You can install it's binary via package managers or compile it from source.

##License
[MIT (Expat)](https://www.tldrlegal.com/l/mit) License
