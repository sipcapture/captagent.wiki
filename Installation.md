# CaptAgent 6: Installation

This section provides guidance to download the latest code from our repository and compile it on your system.

#### Requirements
Debian: *libexpat, libpcap, libjson0-dev, libtool, automake*

CentOS: *expat-devel, json-c-devel, libpcap-devel, flex-devel, automake*


#### Clone & Compile
```
  cd /usr/src
  git clone -b captagent6 https://github.com/sipcapture/captagent.git captagent
  cd captagent
  ./build.sh
  ./configure
  make && make install
```

Congratulations! You just installed your first basic instance of CaptAgent 6!
  
#### Next: [Configure CaptAgent 6](https://github.com/sipcapture/captagent/wiki/Configuration)