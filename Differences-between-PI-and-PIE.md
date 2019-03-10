| Attr             	| PIE                                                   	| PI                                                                          	|
|------------------	|-------------------------------------------------------	|-----------------------------------------------------------------------------	|
| Drop Probability 	| p = alpha*(curr_q - ref_q) + beta(curr_q - old_q) + p 	| p =  alpha(curr_q - ref_q) + beta(old_q - ref_q) + p                        	|
| T_update         	| paper - 30ms, RFC - 16ms                              	| paper - experiments section says sampling freq = 160 Hz which means 6.25 ms 	|
| alpha, beta      	| table of values depending on p                        	| they are functions of sampling freq, but formula not given                  	|
| DQ_Threshold     	| paper - 10KB, RFC - 16 KB                             	| No such parameter                                                           	|
| ref_q_delay      	| paper - 20ms, RFC - 15ms                              	| Experiments section says 200 packets                                        	|