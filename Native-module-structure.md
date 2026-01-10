## How data is retrieved from the SDK

The native module uses the utility code provided by iRacing to handle the dirty work of getting the data, but it is worth knowing how it works to get a better understanding of why things are the way they are. The SDK works like so, in the words of the SDK itself:

```
   Live data is output from the sim into a shared memory mapped file.  Any
   application can open this memory mapped file and read the telemetry data
   out.  The format of this data was laid out in such a way that it should be
   possible to access from any language that can open a windows memory mapped
   file, without needing an external api.

   There are two different types of data that the telemetry outputs,
   sessionInfo and variables: 
   
   Session info is for data that only needs to be updated every once in a
   while.  This data is output as a YAML formatted string.

   Variables, on the other hand, are output at a rate of 60 times a second.
   The varHeader struct defines each variable that the sim will output, while
   the varData struct gives details about the current line buffer that the vars
   are being written into.  Each variable is packed into a binary array with 
   an offset and length stored in the varHeader.  The number of variables 
   available can change depending on the car or session loaded.  But once the
   sim is running the variable list is locked down and will not change during a
   session.

   The sim writes a new line of variables every 16 ms, and then signals any
   listeners in order to wake them up to read the data.  Because the sim has no
   way of knowing when a listener is done reading the data, we triple buffer
   it in order to give all the clients enough time to read the data out.  This
   gives you a minimum of 16 ms to read the data out and process it.  So it is
   best to copy the data out before processing it.  You can use the function
   irsdk_waitForDataReady() to both wait for new data and copy the data to a
   local buffer.
```

`irsdk-node` uses the iRacing provided C++ utils to read this memory mapped file and copy the data to local memory. It then uses node-api to expose an interface to Node.js to access this copy of the data owned by the irsdk-node native module. This allows for extremely fast data access with minimal overhead; the data simply gets mirrored and then node.js is given a way to request the data that it needs.  