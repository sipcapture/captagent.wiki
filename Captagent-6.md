## About
CAPTAGENT 6 has been completely redesigned from the ground up and ships with new internal architecture expanding its performance range and core capabilities to handle more network protocols, the ability to relay and aggregate traffic for remote agents, parse and handle RTCP-XR and RTP statistics, RPC centralized control and much more.

* Multiple incoming sockets (PCAP, RAW, PF_RING, RX-RING, FILE)
* Multiple outgoing types (HEP, JSON, CSV)
* HTTP JSON API for statistics, config changes etc
* RTCP-XR collector module
* RTCP output module (output in raw or json format)
* Capture scenario configuration (pseudo scripting via flex, bison)
* Call transaction tracking
* TCP/UDP reassembling and defragmentation.
* applying and change capture filter on demand
* LUA scripting (JITLua) (experimental)
* V7 Javascripting sandbox (experimental)
* SIPFIX Support (experimental)

### Configuration

```
<!-- CORE MODULES -->
<configuration name="core_hep.conf" description="HEP Socket">
   <settings>
     <param name="version" value="3"/>
     <param name="capture-host" value="capture.server.org"/>
     <param name="capture-port" value="9060"/>
     <param name="capture-proto" value="udp"/>
     <param name="capture-id" value="2001"/>
     <param name="capture-password" value="myHep"/>
     <param name="payload-compression" value="false" />
   </settings>
</configuration>


<!-- PROTOCOLS -->
<configuration name="proto_uni.conf" description="UNI Proto Basic capture">
  <settings>
     <param name="port" value="5060"/>
     <!-- <param name="portrange" value="5060-5090"/> -->

     <!-- use -D flag for pcap import use "any" for all interfaces in your system -->
     <param name="dev" value="eth0"/>
     <param name="promisc" value="true"/>
     <!-- comment it if you want to see all IPProto (tcp/udp) -->
     <param name="ip-proto" value="udp"/>
     <param name="proto-type" value="sip"/>
     <!-- <param name="filter" value="not src port 5099"/> -->
  </settings>
</configuration>
```