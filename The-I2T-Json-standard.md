# The I2T Data standard

You can send whatever you want to our Streams Gateway, as long as you format your data according to our I2T standard. Since we provide a codebase to integrate many IoT devices (Raspberry/ESP32/XDK110 and others) running sensors with IOTA Streams, we think it is a good idea to have a unique standandard to be able to find object values using the same parsing logic. 

### En example

`{"iot2tangle":[{"sensor": "Environmental","data":[{"Pressure":"102033"},{"Temp":"26160"},{"Humidity":"33"}]},{"sensor":"Accel","data":[{"x":"9"},{"y":"12"},{"z":"1009"}]},{"sensor":"Gyroscope","data":[{"x":"122"},{"y":"1708"},{"z":"5246"}]},{"sensor":"Inertial","data":[{"x":"183"},{"y":"122"},{"z":"-915"}]},{"sensor":"Light","data":[{"milliLux":"192960"}]},{"sensor":"Magnetometer","data":[{"x":"-59"},{"y":"3"},{"z":"7"}]},{"sensor":"Acoustic","data":[{"mp":"0.004649"}]} ],"device": "carpi","timestamp": "1601653408"}`