In order for captagent to correlate SIP SDP Sessions to RTCP packets, the following configuration block should be uncommented in the ```sip_capture_plan.cfg``` in order to produce a match for the ```is_rtcp_exist()``` function:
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