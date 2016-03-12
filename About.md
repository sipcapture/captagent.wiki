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

