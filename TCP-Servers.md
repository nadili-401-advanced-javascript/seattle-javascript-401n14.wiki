## Read

-   [TCP Explained](https://www.lifewire.com/tcp-transmission-control-protocol-3426736)
-   [What is TCP](https://searchnetworking.techtarget.com/definition/TCP)

## Skim

-   [Build a TCP Server (code only)](https://techbrij.com/node-js-tcp-server-client-promisify)

## Watch

-   **Windows users only**: Please watch [this video](https://www.youtube.com/watch?v=WkSOHBrdeB8&index=21&list=PLVngfM2hsbi_DnO3_JQSgt0Wvipc5Edl5&t=0s) to install a tool called Putty that you will need to prepare for Lab 16.

## Bookmark

-   [Node docs: net module](https://nodejs.org/api/net.html)

# TCP (Transmission Control Protocol)

**TCP (Transmission Control Protocol)** is an important network protocol that is used in the transmission of data over networks. A protocol, in the context of networks, is a set of rules and procedures that govern how the transmission of data is carried out so that everyone in the whole world, independent of the location, software or hardware used, does the thing the same way. TCP works together with IP (Internet Protocol) in a well-known duo called TCP/IP.
## What TCP Does
The function of TCP is to control the transfer of data such that it is reliable. On networks like the Internet, data is transmitted in packets, which are units of data that are sent independently on the network, and are reassembled once they reach the destination to give back the original data. 


Transmission of data on a network is done in layers, each protocol on one layer doing something complementary with what the others are doing. This set of layers is called a protocol stack. TCP and IP work hand in hand in the stack, one above the other. 

* All the packets reach the destination, that is no packet is lost. You don't want letters or sentences missing when you send your email or instant messages.
* There is no such delay that would affect data quality. You want your conversation during your VoIP call or streaming audio to be consistent, failing which the spoken words would be unrecognizable. 
* All data packets are reassembled in order. You want your words in a sentence of your email to be in the order you wrote them. Else, the deer may eat the lion instead of the more natural converse


