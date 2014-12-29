retrieved stream from FTPClient does not support mark(int limit) and reset natives methods from inputStream...
> The only two input stream classes in java.io that always support marking are
BufferedInputStream and ByteArrayInputStream .> 

On processing byteArray with payload for flume, array byteArray increseases size of original file, with repeate bytes, and producing consequently repeat events. Solved buiding a _ByteArrayOutPutStream_ and writin inside the buffer with parameter offset and bytesread, the _ByteArrayOutPutStream_ to byteArray and this is processed.