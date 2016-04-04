# CaptAgent 6: Installation

This section provides guidance to download the latest code from our repository and compile it on your system.

#### Requirements
Debian: *libexpat libpcap-dev libjson0-dev libtool flex bison automake*

CentOS: *expat-devel json-c-devel libpcap-devel flex-devel bison automake*


#### Clone & Compile
```
  cd /usr/src
  git clone https://github.com/sipcapture/captagent.git captagent
  cd captagent
  ./build.sh
  ./configure
  make && make install
```

Congratulations! You just installed your first basic instance of CaptAgent 6!
  
#### Next: [Configure CaptAgent 6](https://github.com/sipcapture/captagent/wiki/Configuration)