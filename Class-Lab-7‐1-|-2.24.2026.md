* Summary:  
Within this lab, we used the "Tracert" command above to experience ourselves and learn how the command actually functions using Wireshark.  
  
* Useful Commands:  
The only command we used in this lab was "tracert (Ip Address)."  
  
* Problems encountered:  
No problems with this lab!  
  
  
* Deliverable 1  
Source ip: 192.168.1.81  
Destination ip: 132.198.255.246  
TTL: 2  
  
* Deliverable 2  
Source ip: 10.0.0.112  
Destination ip: 192.168.1.81   
  
* Deliverable 3  
I had received 3 TTL-exceeded packets from the above source ip.  
  
* Deliverable 4  
I'm not going to include the already mentioned TTL requests.  
  
Unique source ip 2: 10.0.2.2  
TTL: 253  
  
That was the only other unique source ip. I believe this is because of how long it takes for my VM to recognize my inputs and has a large enough delay between me actually switching between the programs/turning Wireshark's scan on and the command actually going through.  
  
* Deliverable 5  
The ip address of the successful ping replies/requests is: 132.198.255.246  
  
* Deliverable 6  
The TTL for the ping request is: 4  
  
* Deliverable 7  
Tracert maps out the network by sending packets out with incrementally increasing TTLs until the destination IP. Tracert records every hop that it takes, and when the TTL expires, that hop is recorded. It then sends out a new packet with a TTL of 2, finding a new hop, and repeating the process until the destination has been reached. When the destination has been reached, it sends a "Destination Unavailable" packet back to the host to stop the command.