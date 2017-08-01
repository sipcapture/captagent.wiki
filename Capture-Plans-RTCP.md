In order for captagent to correlate SIP SDP Sessions to RTCP packets, the following block should be uncommented in the ```sip_capture_plan.cfg```:
```
                 if(sip_has_sdp())
		 {
			#Activate it for RTCP checks
			if(!check_rtcp_ipport())
			{
				clog("ERROR", "ALREADY EXIST");
			}
		 }
```