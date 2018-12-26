# What is TCP - https://searchnetworking.techtarget.com/definition/TCP
## Transmission Control Protocol
* standard that defines how to establish and maintain a network conversation via which application programs can exchange data
* works with IP - the internet protocol which defines how computers send packets of data to each other
* TCP and IP are the basic rules defining the internet
* TCP = connection-oriented protocol -> a connection is established and maintained until the application programs at each end have finished
  * determines how to break data into packets that networks deliver
  * determines how to send packs and accept packets
  * manages flow control
  * handles retransmission of dropped or garbles packets
  * acknowledgement that packets have arrived
* if packets need to retransmit or reorder, it can introduce latency in a TCP stream
  * UDP - user data protocol reduces latency adn jitter (variation in latency) by ignoring missing data and reording

# TCP Explained - https://www.lifewire.com/tcp-transmission-control-protocol-3426736
* TCP = a set of rules and procedures that govern how the transmission of data is carried out over networks
* the IP deals with addressing and forwarding of data packets from source to destination
* TCP deals with the reliability of the transmission
## what TCP does
* control transfer of data so that it is reliable
* reliable data transmission is:
1) all packets reach destination
2) no delay that would affect data quality
3) all packets re reassembled in order

## how TCP works
* number the packets
* deadline to reach destination
* if, after timeout, no acknowledgment is received, the source sends another copy. out of order packets are also not acknowledged

## TCP addressing
* uses numbers provided by the device it is working with to identify where it is receiving and sending packets - these numbers are called ports
