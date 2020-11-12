Keepy is an extremely simple application built with Nodejs and MySQL. It is purposely kept simple to illustrate how some of the Streams limitations can be solved by an external application and to demonstrate how you can develop your own scalable IoT solutions while having peace of mind that no data will be lost. We strongly believe that Streams is intended to work as the backbone for IoT distributed data, while some minor tasks to enhance the UX and development of real-world solutions need to be added as part of those solutions.

Observe the following diagram to understand Keepy's role. Pay attention to the numbers, they will guide you through the flow.

![Keepy Flow](https://iot2tangle.io/assets/screenshots/KeepyFlow.png)

[View full image](https://iot2tangle.io/assets/screenshots/KeepyFlow.png)

## In a nutshell, Keepy will help with the following

* Allow granular reads by creating bundles of data
* Provide an endpoint with data sent to Streams that allows for filtering (you could retrieve just the last message sent to a channel)
* Improve the user experience by serving datasets from MySQL
* Keep track of messages/channel ids (you can spread messages over several channels and always have a reference to where a message can be found)
* Allow data verification by asking the channel if the data stored on a local database (MySQL) is consistent with what is on the ledger 

**Now, let us review why we need Keepy**

Until this point, we have been working in the context of IoT devices sending datasets following the I2T Json Standard to the Streams Gateway and how they can access all the datasets on a channel by using the Streams Decoder.

Let us get back to our GPS example to see how this work.

## Real-world scenario without Keepy

Say we have an IoT application that gets live latitude and longitude + Weather information and sends the data to the Tangle via Streams every 5 seconds.
Additionally, our application must allow a third party to access the last dataset sent to the channel used by the data producer to run some actions on given values.

**Every 3 seconds get:**

`{"iot2tangle":[
{"sensor": "GPS","data":[{"latitude ":"52.520008"},{"longitude":"13.404954"}]}, 
{"sensor": "weather","data":[{"wind ":"32"},{"precipitation":"5"}, {"humidity":"86"}]}
],"device": "DEVICE_ID","timestamp": "1601653408"}`

**Send data to:**

`http://MY_STREAMS_GATEWAY_IP:8080/sensor_data`

**Third Party reads last dataset on channel:**

`http://YOUR_DECODER_IP:8585/decode_channel/64e592476ed7619d04526f6360f150d4bce63046511dde3f8665e5aec6b51ffc0000000000000000:78829daa`

## Application results

* Data sent every 3 seconds cannot be published to Streams (PoW per Tx will take from 3 to 5 seconds)
* The Third Party using the decoder will access the complete chain of messages on the channel and apply post-filtering to get the last one
* If at any point the data producer starts sending payloads to a different channel, there is no way to know where each message was published

In short, this Pure-Streams solution will not work. Here is where Keepy steps in.

## Advantages of Using Keepy

* Keepy will mount an endpoint listening for incoming data
* Sensors will send that data to this Keepy endpoint
* Keepy will store the data on a local MySQL database
* Keepy will publish the data to Streams at a rate that Full Nodes can handle (Bundles)
* Keepy will always store the pair dataset-channelId
* Keepy will allow querying an endpoint for the last dataset

Now let us review the same app flow with Keepy

## Real-world scenario with Keepy

**Every 3 seconds get:**

`{"iot2tangle":[
{"sensor": "GPS","data":[{"latitude ":"52.520008"},{"longitude":"13.404954"}]}, 
{"sensor": "weather","data":[{"wind ":"32"},{"precipitation":"5"}, {"humidity":"86"}]}
],"device": "DEVICE_ID","timestamp": "1601653408"}`

**Send data to:**

`http://MY_KEEPY_IP:3002/messages`

**Third Party reads last dataset on channel:**

`http://MY_KEEPY_IP:3002/messages/last`

## Application results

* Data sent every 3 seconds will be buffered by Keepy
* Once Keepy gets 10 datasets (this can be changed) it will send them all together at once as a Bundle
* Keepy will always update its database so every message on a bundle has its channel id associated
* Third Parties will be able to query the Keepy endpoint for the last (or a defined subset) message is returned fast.

## Should I use Keepy?

Keepy is just an example to show how IOTA Streams can be combined with external software to cope with some of the limitations while developing responsive IoT applications. We did not develop Keepy as the de facto solution to deal with these cases. Instead, Keepy can be thought of as an educational piece of software to illustrate how anyone can easily set up a Keepy-like system using any programming language and database engine.

If your IoT application requires this sort of functionality, feel free to change Keepy code, improve it, or just use it as a base idea to code your own tailored solution from scratch.    

[**Now that you know what Keepy is, let's install it!**](https://github.com/iot2tangle/Keepy/wiki/Installing-Keepy)

  