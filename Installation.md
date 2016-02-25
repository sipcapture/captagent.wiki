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
  
#### Basic Configuration

The configuration files are by default stored in ```/usr/local/etc/captagent``` on the target system.

##### Main Configuration
To begin, edit and validate the configuration and the module paths in ```/usr/local/etc/captagent/captagent.xml``` to match your actual paths:

```
<configuration name="core.conf" description="CORE Settings" serial="2014024212">
            <settings>
                <param name="debug" value="3"/>
                <param name="version" value="2"/>
                <param name="serial" value="2014056501"/>
                <param name="uuid" value="00781a4a-5b69-11e4-9522-bb79a8fcf0f3"/>
                <param name="daemon" value="false"/>
                <param name="syslog" value="false"/>
                <param name="pid_file" value="/var/run/captagent.pid"/>
                <param name="module_path" value="/usr/local/lib/captagent/modules"/>
                <param name="config_path" value="/usr/local/etc/captagent"/>
                <param name="capture_plans_path" value="/usr/local/etc/captagent/captureplans"/>
                <param name="backup" value="/usr/local/etc/captagent/backup"/>
                <param name="chroot" value="/var/lib/captagent"/>
            </settings>
        </configuration>

```


