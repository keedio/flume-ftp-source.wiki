### inputstream.skip(long bytes)
retrieved stream from FTPClient does not support mark(int limit) and reset natives methods from inputStream...
> The only two input stream classes in java.io that always support marking are
BufferedInputStream and ByteArrayInputStream .> 


### ByteArrayOutPutStream before processMessage
On processing byteArray with payload for flume, array byteArray increseases size of original file, with repeate bytes, and producing consequently repeat events. Solved buiding a _ByteArrayOutPutStream_ and writin inside the buffer with parameter offset and bytesread, the _ByteArrayOutPutStream_ to byteArray and this is processed.

### CHUNKSIZE = 1024 ?
higher-bandwidth networks tend to use larger packets, although eight kilobytes is an effective maximum packet size for UDP on most networks today, and TCP segments
are often no larger than a kilobyte.

### SaveMap(sizeFileList): recovering state of events 
para comprobar esta funcionalidad se ha generado un fichero sobre el que se anexan números incrementalmente, de modo que cada línea contiene un número, la anterior línea contiene el antecesor numérico y la siguiente contiene el predecesor, es decir:

linea#1 contiene el 1
línea#2 contiene el 2
línea#3 contiene el 3
.....................
línea#n contiene el n

Con la opción sink=file_roll se debe generar un archivo con todo el contenido del fichero, con la diferencia de que se debe mantener la integridad del contenido en su orden de procesado.

`[root@lalazaro-centos-1 flume-ftp]# tail -n 10 1419927533567-1 `
`598641`
`598642`
`598643`
`598644`
`598645`
`598646`
`598647`
`598648`
`598649`

`[root@lalazaro-centos-1 flume-ftp]# rm 1419927533567-1 `
`rm: ¿borrar el fichero regular «1419927533567-1»? (s/n) s`
`[root@lalazaro-centos-1 flume-ftp]# head -n 10 1419929241461-1 `
`598650`
`598651`
`598652`
`598653`
`598654`
`598655`
`598656`
`598657`
`598658`
`598659`
`[root@lalazaro-centos-1 flume-ftp]# `
![image1](https://drive.google.com/a/keedio.com/folderview?id=0B7TUCfvWgupTUGo0eDRMVXV3bHc&usp=sharing)