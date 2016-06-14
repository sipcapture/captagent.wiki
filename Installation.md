# CaptAgent 6: Installation

This section provides guidance to download the latest code from our repository and compile it on your system.

#### Requirements
Debian:
```
apt-get install libexpat-dev libpcap-dev libjson0-dev libtool automake flex bison
```

CentOS:
```
yum -y install json-c-devel expat-devel libpcap-devel flex-devel automake libtool bison
```


#### Clone & Compile
```
  cd /usr/src
  git clone https://github.com/sipcapture/captagent.git captagent
  cd captagent
  ./build.sh
  ./configure
  make && make install
```

--------------

#### SSL Support

To compile and enable SSL features, please install the additional requirements and reconfigure:
* Debian
    apt-get -y install openssl libssl-dev
* CentOS
    yum -y install openssl-devel

```
./configure --enable-ssl 
  make && make install
```

--------------


Congratulations! You just installed your first basic instance of CaptAgent 6!
  
#### Next: [Configure CaptAgent 6](https://github.com/sipcapture/captagent/wiki/Configuration)