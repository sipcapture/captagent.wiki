## WARNING!
*This is a work in Progress! Issues must be raised w/ full details + PCAP to reproduce.*

## Captagent TLS
When provided with the appropriate keying material, the TCP protocol module can attempt decryption TLS  connections and display the application data traffic in real-time. 

Internally, the master-secret exchanges are captured, dissected and leveraged to passively regenerate the required decryption keys. Decryption can only be attempted for scenarios including the full client-server handshake _(chapter to be extended)_

##### SUPPORTED:
* TLS_RSA_WITH_AES_256_GCM_SHA384
  * RSA_PKCS1_PADDING

##### UNSUPPORTABLE:
* TLS_DH* (Diffie-Hellman)

-------------

### Requirements

* RSA PRIVATE KEY

#### Debian
```
apt-get install -y libgcrypt20 libgcrypt20-dev libssl-dev
```

### Compile & Install
```
./build.sh
./configure --enable-tls --enable-ssl
make && sudo make install
```

### Configure
#### protocol_tcp
Configure the full path to the required ```private-key``` to decrypt RSA/TLS traffic:
```
<?xml version="1.0"?>
<document type="captagent_module/xml">
  <module name="protocol_tcp" description="TCP Protocol" serial="2014010402">
    <profile name="proto_tcp" description="TCP PROTO" enable="true" serial="2014010402">
      <settings>
	<param name="flow-timeout" value="180"/>
	<!-- the value of private key refers to the absolute path of the private key (used for decryption) -->
	<param name="private-key-path" value="/path/to/cakey.pem"/>
      </settings>
    </profile>
  </module>
</document>
```


### Dev Demo
Development [demo setup](https://github.com/lmangani/docker-opensips-hepclient/tree/tls) leverages the default [OpenSIPS rootCA](https://github.com/OpenSIPS/opensips/tree/master/etc/tls/rootCA).
