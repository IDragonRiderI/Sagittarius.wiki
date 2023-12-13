If you want to modify Sagittarius and include your own code, you might want to consider these tips before getting started.
Depending on your use-case you may also want to consider using [wiki.vg](https://wiki.vg/index.php?title=Protocol&oldid=7368).

# Adding custom packets
There are two types of packets: Serverbound (which means from client to server) and clientbound (server -> client).
Packets should be placed in the appropriate package inside of the network module. Appropriate packages may be:
- de.spacepotato.sagittarius.network.protocol.handshake
- de.spacepotato.sagittarius.network.protocol.status
- de.spacepotato.sagittarius.network.protocol.login
- de.spacepotato.sagittarius.network.protocol.play
Create a new class there. All packet names usually start with Client (for serverbound packets) or Server (for clientbound packets) and end with the word "Packet". The newly created class must also extend Packet and override the createNewPacket() method (which returns a new instance of the newly created class) as well as the getId() method.

## Clientbound packets
Clientbound packets are the simplest packets. You only need to override the write method and then you can use the packet right away.

## Serverbound packets
Before you can properly implement the packet, you will need to make some preparations first.
Head over to the PacketRegistry class (inside de.spacepotato.sagittarius.network.protocol.mappings). You will need to register your new packet inside the static initializer.
Then you will need to head over to the ChildNetworkHandler class (inside de.spacepotato.sagittarius.network.handler). Create a new handler method for your packet.
After completing these steps, you can open your newly created packet and override the read and handle methods. Inside of the handle method you should call the appropriate method in the child handler.
You should notice that the limbo module will report an error. This is because there is an implementation of the ChildNetworkHandler over there. You will need to provide some actual code for handling your packet there.