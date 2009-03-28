<p>Dado que es un tema, que considero de importancia, para que no se pierda el contenido del trabajo de Posix entre los contenidos del foro, voy a dejar reflejado la forma de conectar los gigas con VDR en una red que se indic&oacute; en el post correspondiente.</p>
<p>Samba es una utilidad de linux, que permite la conexi&oacute;n por red de los ordenadores donde est&aacute; instalado, de forma que puedan ser accesibles tanto desde ordenadores con linux, como desde ordenadores con windows.</p>
<p><span style="font-size: small;"><strong>&iquest;Para qu&eacute;?</strong></span></p>
<p>Las utilidades de la conexi&oacute;n por red son entre otras:</p>
<p style="padding-left: 30px;">- Acceso al contenido del VDR y a los discos duros conectados al mismo de forma transparete en nuestra red local.</p>
<p style="padding-left: 30px;">- Acceso desde un VDR a otro para poder reproducir grabaciones. Al tratarlas como grabaciones locales tambi&eacute;n se podr&aacute;n borrar, renombrar (con la tecla del n&uacute;m. 8) y todas las operaciones admitidas desde el men&uacute; de grabaciones.</p>
<p><span style="font-size: small;"><strong>Instalaci&oacute;n de Samba.</strong></span></p>
<ol>
<li>Copiar <a href="/spaces/VDR-M7x0/documents/cb8Q7mdM0r3OcOeJe5aVNr/download/samba-VDR-NG-EM.tar.gz" title="Ficheros instalaci&oacute;n de Samba">samba-VDR-NG-EM.tar.gz</a> a un directorio accesible en el Gigaset.<br />Se puede usar un l&aacute;piz de memoria o conectar el disco duro a un PC, o por ftp, scp...</li>
<li>Conectar por telnet con el VDR donde se quiera instalar Samba.</li>
<li>Desde el directorio donde est&aacute; el archivo descargado, ejecutar la instrucci&oacute;n:<br />&nbsp;&nbsp;&nbsp;&nbsp; tar -xvf samba-VDR-NG-EM.tar.gz -C /etc samba</li>
<li>Despu&eacute;s ejecutar:<br />&nbsp;&nbsp;&nbsp;&nbsp; /etc/samba/install</li>
<li>Confirmar en la configuraci&oacute;n del firmware que los servicios inet est&aacute;n activados:<br />&nbsp;&nbsp;&nbsp;&nbsp; Configuraci&oacute;n/Configuraci&oacute;n Firmware/Servicios --&gt; Iniciar servicio inetd: s&iacute;</li>
<li>Reiniciar el Gigaset.</li>
</ol>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>