## Versiones del VDR-NG-EM

Existen 2 versiones del firmware, la única diferencia entre ambas versiones es el soporte de red, por lo que el VDR y sus plugins tienen las mismas funcionalidades.

### Firmware Pro
Firmware basado en el VDR-NG de **open7x0**.org, al que se le han añadido algunas funcionalidades como servidores SSH, DLNA y NFS, sincronizar la hora con un servidor NTP, BusyBox con muchos más comandos y un interfaz web mejorado.

### Firmware Lite
Es la versión del firmware optimizada y diseñada especialmente para usuarios que no usan la red y quieren un sistema lo más ligero posible. El interfaz de red solamente está levantado para poder permitir el <a href="http://es.wikipedia.org/wiki/Loopback" target="_blank">loopback</a>, dado que algunos plugins como el EPGSearch lo necesitan al usar <a href="http://www.linuxtv.org/vdrwiki/index.php/Svdrp" target="_blank">SVDRP</a>, pero literalmente es imposible conectarse a él por red, al estar desactivado este soporte en el kernel y en los scripts del firmware.\
\
Además se han quitado algunas funcionalidades como el interfaz web, servidor FTP, telnet, ssh, se usa un BusyBox más reducido y a pesar de la cantidad de plugins que incluye por defecto, es el firmware M7x0 con el sistema de archivos (RootFS) y Kernel más pequeños que existe, lo que entre otras cosas permite encenderse y apagarse varios segundos más rápido que la versión Pro.