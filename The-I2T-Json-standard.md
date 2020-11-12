You can send any data you want to our Streams Gateway, as long as you format your data according to our I2T standard. Since we provide a codebase to integrate many IoT devices (Raspberry/ESP32/XDK110 and others) running sensors with IOTA Streams, we think it is a good idea to have a unique standard to be able to find object values using the same parsing logic. 

## An example

Let us have a look at a dataset produced by the Bosch XDK110. Pay attention to the object structure.

`
{"iot2tangle":[{"sensor": "Environmental","data":[{"Pressure":"102033"},{"Temp":"26160"},{"Humidity":"33"}]},{"sensor":"Accel","data":[{"x":"9"},{"y":"12"},{"z":"1009"}]},{"sensor":"Gyroscope","data":[{"x":"122"},{"y":"1708"},{"z":"5246"}]},{"sensor":"Inertial","data":[{"x":"183"},{"y":"122"},{"z":"-915"}]},{"sensor":"Light","data":[{"milliLux":"192960"}]},{"sensor":"Magnetometer","data":[{"x":"-59"},{"y":"3"},{"z":"7"}]},{"sensor":"Acoustic","data":[{"mp":"0.004649"}]} ],"device": "carpi","timestamp": "1601653408"}`

First, note how your data is wrapped:

`{"iot2tangle":[ ... Your data goes Here ... ],"device": "DEVICE_ID","timestamp": "1601653408"}`

Next, see each sensor information and how is organized:

`{"sensor": "Environmental","data":[{"Pressure":"102033"},{"Temp":"26160"},{"Humidity":"33"}]}`

Or: 

`{"sensor":"Acoustic","data":[{"mp":"0.004649"}]}`

## I2T Standard Validation

The Streams Gateway will validate: 
* The existence of the first level **iot2tangle** key
* The existence of the **sensor** key
* The existence of the **data** key

**IMPORTANT: As long as you comply with these 3 key validations, you can modify our object to carry whatever data your application requires.**

## Adapting our Standard

Let us start with a very basic object that will only send the value of the GPS coordinates for Berlin. 
Such an object would look like this.

`{"iot2tangle":[{"sensor": "GPS","data":[{"latitude ":"52.520008"},{"longitude":"13.404954"}]}],"device": "DEVICE_ID","timestamp": "1601653408"}`

Next, we will add another set of data with weather information for this location

`{"iot2tangle":[
{"sensor": "GPS","data":[{"latitude ":"52.520008"},{"longitude":"13.404954"}]}, 
{"sensor": "weather","data":[{"wind ":"32"},{"precipitation":"5"}, {"humidity":"86"}]}
],"device": "DEVICE_ID","timestamp": "1601653408"}`

As you can see, our object is really flexible and allows for sending any kind of payload. 
All you need to do is respect the keys that are validated by the Gateway.

[**Next, we will learn about the Streams Gateway endpoints**](https://github.com/iot2tangle/Keepy/wiki/Streams-Endpoints)
