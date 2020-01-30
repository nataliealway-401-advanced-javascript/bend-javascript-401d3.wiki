# Message Queues
A Queue server runs independently, and is in charge of routing events and messages between the clients.
* Any connected client can “publish” a message into the server.
* Any connected client can “subscribe” to receive messages by type.

## What is a message?
* A message is a package of information, categorized by queue and event
* queue - Which general bucket does this message belong
i.e. “Database Events”, “Filesystem Events”, “Network Events”, etc
* event - What event has happened
i.e. “delete, add, update, connection lost, error”, etc.
* payload - data associated with the event
i.e. “record id, record information, error text”, etc.

# Rooms and name spaces
Name-spaces are like endpoints or routes. We can think of them like channels in Slack. They help us separate concerns within applications by introducing a separation between communication channels. 
## What are rooms?
Rooms are like sublets of namespaces. Within each namespace, you can also define arbitrary channels that sockets can join and leave.

* Joining and leaving <br>
 Join, as the name implies lets us subscribe to a channel, leave does the opposite.

* socket.io-redis and socket.io-emitter <br>
These help us send messages from anywhere outside the channel.

