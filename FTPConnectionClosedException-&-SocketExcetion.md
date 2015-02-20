# FTPConnectionClosedException & SocketExcetion 
If the connection to the ftp server is interrupted, regardless of cause, a new socket will be opened in process method tryin to reconnect at least 3 times. Otherwise it will main thread will be put to sleep discoverDelay + 10000 ms.
