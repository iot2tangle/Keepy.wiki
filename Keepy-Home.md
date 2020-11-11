# Understanding Keepy

In order to understand how Keepy works you first need to have an idea about what the I2T Streams Gateway is and how it operates. 
The Streams Gateway acts as an entry point to the Tangle data layer, by allowing to send information to a Streams channel in an easy fashion. 
IOTA Streams is coded in Rust a very young and promising language. However, many developers have no experience with Rust and may not want to dive into it in order to be able to use this IOTA feature to persist data over the Tangle in an immutable way.

IOT2TANGLE's main goal is to provide solutions that allow the usage of this key IOTA Data Layer, without having to learn Rust. To this end, we have created an easy to run Streams Gateway that will receive information sent via POST with a given format (we will see more about this next) and publish it to Streams. 

So we provide a simple way to send your data to Streams. But, what about receiving that data? IOTA Streams is all about authors and subscribers, so to allow easy access to the information sent is crucial. For this, we created our Streams Decoder, a Rust application that will require you to specify the channel id that points to the data you want and return the messages sent there.

### I2T Streams tools
* Streams Gateway (data publisher, returns a channel id)
* Streams Decoder (data subscriber, requires a channel id)

## The I2T Data standard

You can send whatever you want to our Streams Gateway, as long as you format your data according to our I2T standard. Since we provide a codebase to integrate many IoT devices (Raspberry/ESP32/XDK110 and others) running sensors with IOTA Streams, we think it is a good idea to have a unique standandard to be able to find object values using the same parsing logic. 

### En example

`{"iot2tangle":[{"sensor": "Environmental","data":[{"Pressure":"102033"},{"Temp":"26160"},{"Humidity":"33"}]},{"sensor":"Accel","data":[{"x":"9"},{"y":"12"},{"z":"1009"}]},{"sensor":"Gyroscope","data":[{"x":"122"},{"y":"1708"},{"z":"5246"}]},{"sensor":"Inertial","data":[{"x":"183"},{"y":"122"},{"z":"-915"}]},{"sensor":"Light","data":[{"milliLux":"192960"}]},{"sensor":"Magnetometer","data":[{"x":"-59"},{"y":"3"},{"z":"7"}]},{"sensor":"Acoustic","data":[{"mp":"0.004649"}]} ],"device": "carpi","timestamp": "1601653408"}
`
