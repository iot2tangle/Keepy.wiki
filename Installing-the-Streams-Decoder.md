On the previous page, we installed a Streams Gateway and sent some test data to its endpoints. That information is now part of the Tangle and, therefore, is immutable since every node in the network has a copy and any changes made to the information will be detected by the other network nodes.

Now it is time to recall the previously sent data from the Tangle. To achieve this, we will use the Streams Decoder and a channel id that will let our application know where to look for the datasets.

## Installing the Streams Decoder

**We are assuming that all required dependencies and Rust are already installed since we did that while installing the Gateway**

Get the Decoder files 

`git clone https://github.com/iot2tangle/streams-decoder`  
`cd streams-decoder`  
  
Edit the config.json file to configure the decoder-
  
```
nano config.json`  
```

We assume you are running the decoder on the same machine that runs the Gateway. If this is not the case, you will have to change the ***endpoint*** to match the machine IP. Additionally, we provide a Full Node so we can query the data that we are trying to retrieve from a channel. 

```
{
    "endpoint": "127.0.0.1:8585",
    "node": "https://nodes.thetangle.org:443"
}
```

 
Set the *node* to a high-throughput node to make the request-response process faster. For any professional or high-throughput projects, consider setting up a dedicated Hornet node to improve your application performance.

  
## Running the Streams Decoder 

Start your Decoder compilation and execution.
  
`cargo run --release`  

To decode a streams channel call the */decode_channel/<channel_id>* endpoint setting the *channel_id*. For example:    

`  
curl --location --request GET 'localhost:8585/decode_channel/64e592476ed7619d04526f6360f150d4bce63046511dde3f8665e5aec6b51ffc0000000000000000:78829daa792010edd2c7dbfb'
`

[**Now that we learned how to send and receive data using Streams let us briefly review some of the limitations**](https://github.com/iot2tangle/Keepy/wiki/Streams-Limitations)
