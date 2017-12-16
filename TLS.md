## Captagent TLS

Work in Progress!

Supports:
* TLS_RSA_WITH_AES_256_GCM_SHA384
* RSA_PKCS1_PADDING

### Installation

#### Debian
```
apt-get install -y libgcrypt20 libgcrypt-dev libssl-dev
```
```
git clone https://github.com/sipcapture/captagent && cd captagent
./build.sh
./configure --enable-tls
make && sudo make install
```

### Configuration
#### protocol_tcp
Configure the full path to the required ```private-key``` to decrypt RSA/TLS traffic:
```
<?xml version="1.0"?>
<document type="captagent_module/xml">
  <module name="protocol_tcp" description="TCP Protocol" serial="2014010402">
    <profile name="proto_tcp" description="TCP PROTO" enable="true" serial="2014010402">
      <settings>
	<param name="flow-timeout" value="180"/>
	<!-- the value of private key refers to the absolute path of the key (used for decription) -->
	<param name="private-key-path" value="/path/to/pvt.key"/>
      </settings>
    </profile>
  </module>
</document>```
