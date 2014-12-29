### inputstream.skip(long bytes)
retrieved stream from FTPClient does not support mark(int limit) and reset natives methods from inputStream...
> The only two input stream classes in java.io that always support marking are
BufferedInputStream and ByteArrayInputStream .> 


### ByteArrayOutPutStream before processMessage
On processing byteArray with payload for flume, array byteArray increseases size of original file, with repeate bytes, and producing consequently repeat events. Solved buiding a _ByteArrayOutPutStream_ and writin inside the buffer with parameter offset and bytesread, the _ByteArrayOutPutStream_ to byteArray and this is processed.

### CHUNKSIZE = 1024 ?
higher-bandwidth networks tend to use larger packets, although eight kilobytes is an effective maximum packet size for UDP on most networks today, and TCP segments
are often no larger than a kilobyte.