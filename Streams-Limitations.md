Streams is a Cryptographic Messaging Framework that runs on top of the IOTA Protocol. As such, it offers some amazing features to broadcast information over a distributed network that will take custody of the integrity of the data sent. However, there are some limitations when it comes to how it can perform while being used in real-world applications. Let us review some of the most important things we will need to consider when modeling our IoT solutions using this amazing IOTA feature.

## Data persistency and snapshots

Streams uses zero value transactions to carry the data we sent with it. This data is distributed amongst the network Full Nodes, and at times, these nodes will prune their databases performing snapshots to keep their ledger copy at a reasonable size. This means that, over time, the data we send using Streams will be deleted from some Full Nodes with snapshots enabled. This is, indeed, a big problem. Fortunately, this problem can be solved by running a **Permanode**, a Full Node Software that will keep storing the ledger without snapshotting. The IOTA Foundation has created [Chronicle](https://github.com/iotaledger/chronicle.rs) to facilitate this.

## Required Proof of Work

IOTA is feeless because the users are in charge of the role that traditionally DLTs delegate to miners. This is indeed one of the most revolutionizing aspects of IOTA, and what makes it the perfect distributed technology for the IoT world, in which a huge amount of data with little value needs to be transacted over the network.

Having to perform a little PoW every time we send a message to Streams, limits the granularity of what we sense, as the time taken to solve this little cryptographic puzzle will not allow us to sense data in real-time and have it published with Streams.

## Streams channels do not allow filtering

When you point your Streams Decoder to a channel id you get access to all the messages published on it. If the channel contains 500 messages, you will get them all together. While this may make sense from a subscriber perspective, it does impose some limitations on IoT applications that need to fetch only the last message from a channel to check the current status of an object and make a decision based on that.

## Streams is not stateful

At the time of writing, Streams is not stateful, this means that you cannot reconnect to a channel using the same seed and continue sending data under the same channel id. You can switch channels, as we learned on the [Streams Endpoints](https://github.com/iot2tangle/Keepy/wiki/Streams-Endpoints) page, but you do not have a means to track where the messages you sent to different channels are.

[**Now that we know about some of the limitations, we will be able to better understand why Keepy was created.**](https://github.com/iot2tangle/Keepy/wiki/Understanding-Keepy)



