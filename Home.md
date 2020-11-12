In order to understand how Keepy works you first need to have an idea about [what the I2T Json Standard is](https://github.com/iot2tangle/Keepy/wiki/The-I2T-Json-standard) and how the [Streams Gateway](https://github.com/iot2tangle/Keepy/wiki/Streams-Endpoints) operates.
 
The Streams Gateway acts as an entry point to the Tangle data layer, by allowing to send information to a Streams channel in an easy fashion. 
IOTA Streams is coded in Rust a very young and promising language. However, many developers have no experience with Rust and may not want to dive into it in order to be able to use this IOTA feature to persist data over the Tangle in an immutable way.

IOT2TANGLE's main goal is to provide solutions that allow the usage of this key IOTA Data Layer, without having to learn Rust. To this end, we have created an easy to run **Streams Gateway** that will receive information sent via POST with a given format (we will see more about this next) and publish it to Streams. 

So we provide a simple way to send your data to Streams. But, what about receiving that data? IOTA Streams is all about authors and subscribers, so to allow easy access to the information sent is crucial. For this, we created our **Streams Decoder**, a Rust application that will require you to specify the channel id that points to the data you want and return the messages sent there.

Since Keepy is a middleware operating between your IoT devices and the Streams Gateway, we will go through the fundamentals to provide the reader with a comprehensive understanding of why Keepy is needed and how it works.

[**Let's start by learning what the I2T Json Standard is**](https://github.com/iot2tangle/Keepy/wiki/The-I2T-Json-standard)