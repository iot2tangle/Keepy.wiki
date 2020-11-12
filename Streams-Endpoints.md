Now that we understand how the I2T Json Standard is built, we will see how we can use it on each of the endpoints that the Streams Gateway mounts.
Before we start, let's get to quickly list them

* **http://YOUR_GATEWAY_IP:8080/sensor_data** (receives a valid I2T Json via POST and sends it to the Tangle)
* **http://YOUR_GATEWAY_IP:8080/bundle_data** (receives a bundle of valid I2T Json via POST and sends it to the Tangle)
* **http://YOUR_GATEWAY_IP:8080/switch_channel** (receives a whitelisted DEVICE_ID and starts a new channel)
* **http://YOUR_GATEWAY_IP:8080/current_channel** (returns the current Channel id the data is being sent to)

## Payloads and Proof of Work

Since Streams is a Level 2 protocol that uses IOTA zero value transactions to carry the data it sends, every time you issue a payload to the Gateway a proof of work will be performed on the full node used by the Gateway. This involves some seconds of processing that will vary depending on the full node capabilities to solve the PoW, and conditions the ability to send data on short intervals. 

For instance, if you have your sensors sending payloads every second, and your Full Node takes 5 seconds to do the required PoW, the Full Node used by the Gateway will not be able to handle the requests pilling up while it tries to solve the first payload PoW. This is a limitation that can be solved by using Keepy, as we will see in the next chapters.

## Endpoints and expected payloads

Let's take a look to what data the Gateway expects on each of the mounted endpoints

### POST /sensor_data

This endpoint will take any payload compliant with the I2T Json Standard and publish it to the Tangle, returning the channel id in which data was published. Here, we are sending an object containing Temperature, Humidity, Pressure, Accelerometer, Magnetometer, Gyroscope, Acoustic, and Light reads.

You can try it by issuing this command: 

`curl --location --request POST 'YOUR_GATEWAY_IP:8080/sensor_data' --header 'Content-Type: application/json' --data-raw '
{"iot2tangle":[{"sensor": "Environmental","data":[{"Pressure":"102033"},{"Temp":"26160"},{"Humidity":"33"}]},{"sensor":"Accel","data":[{"x":"9"},{"y":"12"},{"z":"1009"}]},{"sensor":"Gyroscope","data":[{"x":"122"},{"y":"1708"},{"z":"5246"}]},{"sensor":"Inertial","data":[{"x":"183"},{"y":"122"},{"z":"-915"}]},{"sensor":"Light","data":[{"milliLux":"192960"}]},{"sensor":"Magnetometer","data":[{"x":"-59"},{"y":"3"},{"z":"7"}]},{"sensor":"Acoustic","data":[{"mp":"0.004649"}]} ],"device": "carpi","timestamp": "1601653408"}'`

### POST /bundle_data

It allows you to send more than one payload by bundling them with the **bundle** key. Let's send 3 datasets as the one sent above.

Try it with the following command:

`curl --location --request POST 'YOUR_GATEWAY_IP:8080/bundle_data' --header 'Content-Type: application/json' --data-raw '
{"bundle": [
{"iot2tangle":[{"sensor": "Environmental","data":[{"Pressure":"102033"},{"Temp":"26160"},{"Humidity":"33"}]},{"sensor":"Accel","data":[{"x":"9"},{"y":"12"},{"z":"1009"}]},{"sensor":"Gyroscope","data":[{"x":"122"},{"y":"1708"},{"z":"5246"}]},{"sensor":"Inertial","data":[{"x":"183"},{"y":"122"},{"z":"-915"}]},{"sensor":"Light","data":[{"milliLux":"192960"}]},{"sensor":"Magnetometer","data":[{"x":"-59"},{"y":"3"},{"z":"7"}]},{"sensor":"Acoustic","data":[{"mp":"0.004649"}]} ],"device": "carpi","timestamp": "1601653408"},
{"iot2tangle":[{"sensor": "Environmental","data":[{"Pressure":"102033"},{"Temp":"26160"},{"Humidity":"33"}]},{"sensor":"Accel","data":[{"x":"9"},{"y":"12"},{"z":"1009"}]},{"sensor":"Gyroscope","data":[{"x":"122"},{"y":"1708"},{"z":"5246"}]},{"sensor":"Inertial","data":[{"x":"183"},{"y":"122"},{"z":"-915"}]},{"sensor":"Light","data":[{"milliLux":"192960"}]},{"sensor":"Magnetometer","data":[{"x":"-59"},{"y":"3"},{"z":"7"}]},{"sensor":"Acoustic","data":[{"mp":"0.004649"}]} ],"device": "carpi","timestamp": "1601653408"},
{"iot2tangle":[{"sensor": "Environmental","data":[{"Pressure":"102033"},{"Temp":"26160"},{"Humidity":"33"}]},{"sensor":"Accel","data":[{"x":"9"},{"y":"12"},{"z":"1009"}]},{"sensor":"Gyroscope","data":[{"x":"122"},{"y":"1708"},{"z":"5246"}]},{"sensor":"Inertial","data":[{"x":"183"},{"y":"122"},{"z":"-915"}]},{"sensor":"Light","data":[{"milliLux":"192960"}]},{"sensor":"Magnetometer","data":[{"x":"-59"},{"y":"3"},{"z":"7"}]},{"sensor":"Acoustic","data":[{"mp":"0.004649"}]} ],"device": "carpi","timestamp": "1601653408"}'
 ]}
`

Note that this endpoint just list I2T valid Jsons using `{"bundle": [ ]}` as wrapper

### POST /switch_channel

This endpoint enables channel switching, allowing us to split messages over different channels. This is an important feature in order to avoid having a huge number of messages on a single channel: instead of having 3000 messages on a channel you can have 100 messages spread amongst 30 channels, making 
the read channel process less heavy and, therefore, faster.

To switch channels you must send a request via POST with a device id whitelisted on the Gateway config.json file.

Issue this command to test it:

`curl --location --request POST 'YOUR_GATEWAY_IP:8080/switch_channel' --header 'Content-Type: application/json' --data-raw '
{"device": "Your_Whitelisted_Device_Id"}' 
`

### POST /current_channel

To know what your active channel id is at any time may be important to your applications. This endpoint will return the channel id to which the Gateway is sending messages currently.

Test it with:

`curl --location --request POST 'YOUR_GATEWAY_IP:8080/current_channel' --header 'Content-Type: application/json' --data-raw '
{"device": "Your_Whitelisted_Device_Id"}' 
`

[**Next, we will learn how to install the Streams Gateway to test what we covered here**](https://github.com/iot2tangle/Keepy/wiki/Installing-the-HTTP-Streams-Gateway)