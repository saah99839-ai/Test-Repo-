
@Application => 

in this layer have a lot of protocol like http and ftp and smtp 
and this layer specify which protocol is suitable for specific action 

some one browsing ? http protocol will work 
some on Downloading > ftp protocol will work and so on 

@Presentation =>
is a layer that transfer human lang to binary lang  and then comperes data and then encrypt data and the receiver will decrypt t 


@Session Layer => 

specify Transmission mode Like Full Duplex or half duplex  

responsible  on Authentication and Authorization

Session Management => 
when u are disconnected and open any site the session with give u the last data was opened when u was connected to internet 

@Transport => 
receive the data and convert it as a segments and every segment has port number and sequence number  to save the right order 

Flow Control 
Control the transfer rate of transmitting data over the network when u 

Determine Protocol => which protocol is gone use such as TCP OR UDP 

TCP : Connection Oriented  Transmission

he is specific protocol and send data as a segment and waiting form receiver for ack 


UDP : Connection less transmission 

he is not specific but he is too fast 

Each protocol works in suitable time 

like when we streaming and playing games : the suitable protocol is UDP 

when we also sending a message via whatsApp the suitable protocol is UDP

and this process happens automatic 

and also one more example for TCP is when we sending sensitive data the suitable protocol is => TCP


@Network Layer => 

Logic Address  , Routing 

1 - Logical Addressing => 

Is an ip address and when network layer receiving the data from transport layer it makes a packet containing IPS , IPD And add both on data segment and this called data unit as well 

2 - Routing is => choosing the best road the data transmit on it from sender and receiver 
using different Protocols like => RIP and OSPF 


@Data Link Layer => IS Depend on 
1- Physical Addressing using mac address

And this First thing that this Data Link Layer Do 

and he did that with receiving the packet from Network Layer and put the SMAC AND DMAC on the packet and he did that that to make the frame and also make the frame ENC 
and this process happens to device who send the device 

Mac Address => is a 48 digit 
and he was burn on to NIC and this card let u to connect with internet 


2 - Data Link Layer Let the Upper Layers to access the transmission Media (physical Link) like wifi and cables 


3 - Error Detection and Correction => 
3 Technique for Detection Errors 

1 - Parity Checking => count numbers of ones' and if it become even , parity bit is = 0 
	and if numbers of ones becomes 1 the parity bit become 1 
and sender and receiver should be the same 

 But in some Cases this technique is not effective , Because if we have have lost 2 q of bits the numbers of one is always become even and this will not help us to know that error 

2- Check Sum => 

We Calculate the sum of both numbers of bits and the get the 1s' and the Sum should be = zero 


3 - CRC => 
Apply the equation on the packet like FX() = 5 and receiver apply equation as well and should be the same 


4 - Use CSMA Protocol
He use CSMA to avoid from collisions through the network by scanning First that if any signals was Found he manages them and once he found the media is ideal and no traffic on it he directly start sending his message 

Frame is considering as numbers of bits 

@Physical Layer => 

1 - Change the bits to signals that transmission media can understand it 

like when we use wired media the signals is will be electric ... When we use WIFI the signals will be radio waves signals  














