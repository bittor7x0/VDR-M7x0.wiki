<p><span style="color: rgb(255, 0, 0);"><b>Introducci&oacute;n</b></span><br />
Despu&eacute;s de unos cuantos meses de desarrollo se ha dado por finalizada la versi&oacute;n <u>VDR-NG-EM (Edici&oacute;n Mejorada) 0.3 BETA</u>, que es una continuaci&oacute;n del VDR-EM 0.2 pero basada en el nuevo VDR-NG.<br />
<br />
Esta nueva etapa del proyecto ha sido llevada a cabo en <a href="http://www.assembla.com/spaces/show/VDR-M7x0">assembla</a>, el cual nos ha permitido gestionar todo el c&oacute;digo fuente y parches que hemos usado a trav&eacute;s de su SVN, adem&aacute;s de disponer de varias utilidades para la gesti&oacute;n de proyectos como tickets para a&ntilde;adir nuevas tareas o funcionalidades a realizar, una wiki, alertas RSS con las novedades a&ntilde;adidas, l&iacute;nea de tiempo para ver todos los cambios que se han realizado detalladamente y algunas utilidades m&aacute;s.<br />
<br />
Cualquier usuario que quiera colaborar con el proyecto puede darse de alta y a&ntilde;adirse al grupo para a&ntilde;adir contenidos en la wiki, nuevos tickets, hacer cambios en el SVN, subir material relacionado con el VDR a la zona de downloads, etc.<br />
<br />
En &eacute;sta versi&oacute;n se han incluido algunas mejoras y actualizaciones a&ntilde;adidas al SVN del open7x0.org despu&eacute;s de su primera release, como por ejemplo el BusyBox 1.9.1, optimizaciones en el kernel que aceleran las transferencias de archivos por red, diversas optimizaciones en el c&oacute;digo del VDR, muchos plugins han sido actualizados a su &uacute;ltima versi&oacute;n y se han a&ntilde;adido algunos nuevos.<br />
<br />
<span style="color: rgb(255, 0, 0);"> <b>Distintas versiones</b></span><br />
* Firmware Pro: Firmware basado en el VDR-NG alem&aacute;n, al que se le han a&ntilde;adido algunas funcionalidades como un servidor SSH, shell bash, busybox con muchos m&aacute;s comandos, apagado de discos por inactividad, activaci&oacute;n y desactivaci&oacute;n de particiones swap, plugin setup adaptado al VDR-NG y un VDR con muchas m&aacute;s funcionalidades.<br />
<br />
* Firmware Lite: Es la versi&oacute;n del firmware optimizada y dise&ntilde;ada especialmente para usuarios que no usan la red y quieren un sistema lo m&aacute;s ligero posible.<br />
La red solamente est&aacute; levantada para permitir <a href="http://es.wikipedia.org/wiki/Loopback">loopback</a>, ya que algunos plugins como el EPGSearch lo necesitan al usar <a href="http://es.wikipedia.org/wiki/Loopback">SVDRP</a>, pero literalmente es imposible conectarse a &eacute;l por red, al estar desactivado este soporte en el kernel y en los scripts del firmware.<br />
<br />
Adem&aacute;s se han quitado algunas funcionalidades como el men&uacute; de inicio (bootmenu), interfaz web, servidor FTP, telnet, se usa un busybox m&aacute;s reducido y a pesar de la cantidad de plugins que incluye por defecto, es el firmware M7x0 con el sistema de archivos (RootFS) y kernel m&aacute;s peque&ntilde;os que existe, lo que entre otras cosas permite encenderse hasta 3 segundos m&aacute;s r&aacute;pido y apagarse 1 segundo antes que la versi&oacute;n Pro (pruebas realizadas con las instalaciones por defecto).<br />
<br />
* RootFS: Se mantiene la versi&oacute;n cl&aacute;sica del VDR en un binario suelto para que los usuarios del firmware Lemmi o del anterior firmware VDR puedan ejecutarlo externamente.<br />
<br />
<span style="color: rgb(255, 0, 0);"> <b>Nuevas funcionalidades</b></span><br />
Aqu&iacute; s&oacute;lo se muestran las novedades, pero se puede <a href="http://www.assembla.com/wiki/show/VDR-M7x0/Mejoras_del_VDR-NG-EM">ver el listado completo aqu&iacute;</a>.<br />
<br />
<b>Comunes entre las versiones Lite y Pro:</b><br />
<br />
<u> <i>Generales</i></u><br />
* Peque&ntilde;as mejoras en la traducci&oacute;n del VDR.<br />
* Interfaz web completamente traducida.<br />
* Posibilidad de activar y desactivar particiones swap.<br />
* Apagado de discos por inactividad con spindown y scsi-spin.<br />
* El escaneo forzado de disco cada x tiempo se hace al desmontar el disco en lugar de al montarlo para evitar que lo haga al encenderse en una programaci&oacute;n.<br />
* El firmware (red, directorios, etc.) y los plugins cargados pueden configurarse desde el mando con el plugin setup.<br />
* El plugin de teletexto ahora cachea en segundo plano los &iacute;ndices de p&aacute;gina mientras se est&aacute; viendo un canal para tener un acceso m&aacute;s r&aacute;pido.<br />
* Se pueden pasar opciones al VDR como desactivar su registro y cambiar el puerto del SVDRP (<a href="http://www.linuxtv.org/vdrwiki/index.php/VDR_options">posibles par&aacute;metros</a>).<br />
* Desactivado del kernel el soporte para el puerto serie porque s&oacute;lo es usado en casos muy extremos o por desarrolladores.<br />
* Solucionado problema que impide ver un aparato conectado al scart-in del M7x0 en la tele cuando el M7x0 est&aacute; apagado.<br />
* Se pueden cambiar los tiempos de repetici&oacute;n del LIRC (<u>no cambiar si no sabes para qu&eacute; sirve</u>).<br />
<br />
<u> <i>EPG</i></u><br />
* Distintos modos de almacenar la EPG para cada canal (EPG completa, Ahora y Despu&eacute;s, EPG externa, Sin EPG y No guardar).<br />
* Al salir de una pausa de TV en directo, se pregunta si queremos borrar esa grabaci&oacute;n o queremos mantenerla.<br />
* El comando CLRE (limpiar la EPG) del SVDRP permite borrar la EPG de un canal concreto si se lo pasamos como par&aacute;metro (n&uacute;mero o nombre o id) y si no se le pasa ning&uacute;n par&aacute;metro limpia toda la EPG como antes.<br />
<br />
<u> <i>Edici&oacute;n</i></u><br />
* Para obtener un mayor rendimiento al editar grabaciones, se establece un ancho de banda m&aacute;ximo para este proceso de 10 MB/s y un 75 % relativo al m&aacute;ximo posible.<br />
* Se puede configurar que la edici&oacute;n de grabaciones se haga con enlaces duros (hard links) para reusar archivos de la grabaci&oacute;n original sin tener que copiarlos y as&iacute; acelerar el proceso (s&oacute;lo tiene sentido si tenemos configurado que las grabaciones se partan en trozos peque&ntilde;os).<br />
* Auto borrado de la grabaci&oacute;n original si la grabaci&oacute;n editada ha finalizado correctamente.<br />
<br />
<b> <i>S&oacute;lo en la versi&oacute;n Pro:</i></b><br />
* Servidor SSH DropBear 0.50.<br />
* El shell por defecto es bash en lugar de ash.<br />
* No registrar por defecto en el syslog la informaci&oacute;n de depuraci&oacute;n generada por el VDR.<br />
<br />
<b> <i>S&oacute;lo en la versi&oacute;n Lite:</i></b><br />
* Desactivado en el kernel el soporte para NFS, CIFS y red (s&oacute;lo se permite <a href="http://es.wikipedia.org/wiki/Loopback">loopback</a>).<br />
* Por defecto se ha desactivado el registro del VDR y del sistema (syslog).<br />
* No incluye entre otras cosas el men&uacute; de inicio (bootmenu), interfaz web, servidor FTP, telnet y se usa un busybox m&aacute;s peque&ntilde;o.<br />
<br />
<a href="http://www.assembla.com/wiki/show/VDR-M7x0/Instalaci&oacute;n_del_VDR-NG-EM"><span style="color: rgb(255, 0, 0);"> <b>Instalaci&oacute;n</b></span></a><br />
<br />
<span style="color: rgb(255, 0, 0);"> <b>Formatos del firmware</b></span><br />
Existen dos formatos disponibles:<br />
* WSW: Es el formato que se usa comunmente en los firmwares M7x0 y se instala desde los 4 apagados.<br />
* OFI: Es un ejecutable que lleva su propio flasheador (instalador) y se puede instalar ejecut&aacute;ndolo por telnet siempre que el wavebox o el VDR est&eacute;n detenidos.<br />
<br />
<span style="color: rgb(255, 0, 0);"><b>Colaboradores</b></span><br />
* Desarrolladores<br />
zjuanma y bittor<br />
<br />
* Traductores de diversos plugins<br />
jrabade y bittor<br />
<br />
* Traductores del plugin EPGSearch<br />
agusmir, dragondefuego, GenaroL, lopezm, nachofr y bittor<br />
<br />
* Traductores del plugin de ayuda<br />
krako y tackle<br />
<br />
* Traductor del plugin rssreader<br />
zjuanma<br />
<br />
* Traductor del interfaz web y parches del VDR<br />
bittor<br />
<br />
* Otros usuarios que han colaborado en esta versi&oacute;n<br />
krako, jagt28, Larrimbe, MaDMaN y YOTIRO</p>