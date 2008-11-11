<p>El !BoxAmp es un reproductor de ficheros MP3 para el Gigaset M7x0AV desarrollado por los Alemanes y dotado de caracter&iacute;sticas similares al reproductor !WinAmp para Windows.</p>
<p>BoxAmp - Caratulas de canciones</p>
<p><img src="/spaces/VDR-M7x0/documents/ckgwvgR2Gr3ALwab7jnrAJ/download/BoxAmp1.jpg" border="0" alt="BoxAmp - Caratulas de canciones " /></p>
<p>BoxAmp - Radios por Internet</p>
<p><img src="/spaces/VDR-M7x0/documents/cuN3qAR2Gr3ALwab7jnrAJ/download/BoxAmp2.jpg" border="0" alt="BoxAmp - Radios por Internet " /></p>
<p><strong>1. Caracter&iacute;sticas :</strong></p>
<ul>
<li>Reproducci&oacute;n de ficheros en formato MP3</li>
</ul>
<p style="padding-left: 30px;">- Formato CBR (Constant Bit Recording) <br />- Formato VBR (Variable Bit Recording)</p>
<ul>
<li>Escuchar radios por Internet (Shoutcast en formato MP3). </li>
<li>Muestra los <a href="http://es.wikipedia.org/wiki/ID">tags</a> m&aacute;s importantes que est&aacute;n incluidos en los ficheros MP3 (Bit Rate, Artista, A&ntilde;o, Genero, etc...). </li>
<li>Muestra la caratula de la canci&oacute;n </li>
<li>Reproducci&oacute;n de ficheros m3U playlist </li>
<li>Diferentes modos de reproducci&oacute;n:</li>
</ul>
<p style="padding-left: 30px;">- Reproducci&oacute;n Aleatoria <br />- Repite una canci&oacute;n o una playlist continuamente. <br />- Reproducci&oacute;n normal</p>
<ul>
<li>Se integra con el !BootMenu de los firmwares : Lemmi / FW-VDR / FW-VDR-NG </li>
</ul>
<p><strong>2.Instalaci&oacute;n:</strong></p>
<p>Debemos bajar e instalar la versi&oacute;n del !BoxAmp que sea compatible con el tipo de Firmware que tengamos instalado en nuestro equipo.</p>
<ul>
<li><a href="http://familie-wagner.name/m7x0/boxamp_0.4.zip" target="_blank">BoxAmp 0.4 para firmware VDR-NG unstable (gcc 4.x)</a></li>
<li><a href="http://familie-wagner.name/m7x0/boxamp_0.3.zip">BoxAmp 0.3 para firmware VDR-NG stable</a></li>
<li><a href="http://familie-wagner.name/m7x0/boxamp_0.2.1.zip">BoxAmp 0.2.1 para firmware Lemmi (WaveBug)</a></li>
</ul>
<p>Descomprimimos el fichero y lo copiamos en cualquier ubicaci&oacute;n que queramos y sea accesible desde nuestro Gigaset (USB/LAN). Adicionalmente debemos asegurarnos de que el fichero binario "<em>boxamp"</em>, tenga permisos de ejecuci&oacute;n.</p>
<p><strong>3. Configuraci&oacute;n para los firmwares LEMMI / FW-VDR / FW-VDR-NG</strong></p>
<p style="padding-left: 30px;">3.1 FW-VDR-NG</p>
<p style="padding-left: 30px;">Fichero "/etc/rc.local.conf" y ponemos el par&aacute;metro "bootmenu_start=" a "YES"</p>
<p style="padding-left: 30px;">Editamos el fichero <em>/etc/bootmenu/bootmenu.conf </em>y eliminamos el caracter "#" de la l&iacute;nea.<br /><em>ENTRY;2;50;140;FFFFFFFF;FFFFFF00;00000000;: Boxamp;/bin/ash /etc/bootmenu/bm.local.boxamp</em></p>
<p style="padding-left: 30px;">Fichero /etc/bootmenu/bm.local.boxamp.conf</p>
<p style="padding-left: 30px;">runboxamp="/var/media/pc2/boxamp/runboxamp" <br />boxamp_path="/var/media/pc2/boxamp"<br />boxamp_bin="boxamp"<br />boxamp_mp3dir="/var/media/mp3"<br />boxamp_opts="-f ${boxamp_path} "<br />boxamp_startup_time=300 # startup 5 minutes earlier for safety</p>
<p style="padding-left: 30px;">3.2 FW-VDR</p>
<p style="padding-left: 30px;">Fichero /opt/local/etc/fw-config.txt<br />CONFIG_BOXAMP_PATH = /media/usb1/boxamp <br />CONFIG_BOXAMP_AUDIO_PATH = /media/usb1/mp3 <br />CONFIG_BOXAMP_OPTIONS = -a -</p>
<p style="padding-left: 30px;">3.3 LEMMI</p>
<p style="padding-left: 30px;">Fichero /var/etc/lemmi-settings.txt<br />LEMMI_BOOTMENU_ENABLED=Yes <br />LEMMI_BOXAMP_PATH = /usb1/boxamp <br />LEMMI_BOXAMP_MP3_PATH = /usb1/mp3 <br />LEMMI_BOXAMP_OPTIONS = -a -q</p>
<p><strong>4.Opciones de arranque adicionales </strong><br />- a Auto arranque <br />- d Activa la depuraci&oacute;n, para el seguimiento de errores. <br />- e Establece la codificaci&oacute;n del fichero basado en la ISO-8859-1 <br />- h Muestra la Ayuda. <br />- f&nbsp; Ruta a los ficheros boxamp.ttf &amp; click.pcm<br />- o El tiempo en minutos que se muestran las caratulas de las canciones (por defecto es 15). <br />- p Ruta del los ficheros MP3 / M3U <br />- q Desactiva el sonido (click) al pulsar una tecla. <br />- s Activa el modo aleatorio <br />- v Modo de video (tv-fbas|tv-svideo) : (vdr-fbas|vcr-svideo) : (4-3|16-9)</p>
<p><strong>5.DNS </strong><br />Para poder escuchar la radio por internet que apunten a URL's con nombres, debemos de disponer de la resoluci&oacute;n de nombres activada correctamente en nustro equipo.Fichero <em>resolv.conf</em> y ponemos "<em>nameserver 80.58.0.33</em>" por ejemplo.</p>
<p><strong>6.Ejecuci&oacute;n del programa </strong><br />Arrancamos el firmware y una vez accedamos al Bootmenu seleccionamos la opci&oacute;n del Boxamp. Llegado a este punto, si no nos funciona, podemos revisar el fichero de log del propio boxamp (boxamp.log) que est&aacute; en la misma ubicaci&oacute;n donde hemos copiado el fichero binario.</p>
<p style="text-align: left;"><strong>7.Teclas:</strong> <br />POWER - Sale del programa <br />0&nbsp; - Combina la salida entre las dos conexiones SCART<br />Arriba/Abajo - Canci&oacute;n siguiente / anterior&nbsp; <br />7 - Salta a la primera canci&oacute;n&nbsp; (Modo playlist) <br />1 - Salta a la &uacute;ltima canci&oacute;n (Modo playlist) <br />9 - Anterior elemento (Modo playlist) <br />3 - Siguiente p&aacute;gina&nbsp; (Modo playlist) <br />Izquierda/derecha - Sube/ baja el volumen en el modo (Playmode). <br />MUTE - Activa /desactiva el sonido <br />OK - En modo "Playlist" cambia la lista. En modo&nbsp;"Playmode" funciona como las teclas&nbsp;de Play/pause <br />EXIT - Cambia al modo "Playlist "<br />PLAY - Reproduce o pausa la canci&oacute;n actual. <br />STOP / &lt;&lt; / &gt;&gt; -&nbsp; Botones de Parar / retroceder / avanzar <br />Azul - Cambia entre los diferentes modos de repetici&oacute;n "Repite canci&oacute;n / repite playlist / Sin repetir (Normal)" <br />Amarillo - Modo Aleatorio (Random OFF) <br />Info - Muestra informaci&oacute;n sobre el fichero actual (ID3 Tags), dos pulsaciones retorna al modo playlist <br />PIP - Muestra la caratula de la canci&oacute;n (info salir) dos pulsaciones retorna al modo playlist&nbsp;</p>
<p><strong>8.Ficheros .M3U</strong><br />Es un formato de archivo que almacena listas de reproducci&oacute;n.&nbsp;&nbsp;Es una forma de agrupar los archivos que se quieran reproducir, de manera que no haya que ir busc&aacute;ndolos uno a uno cada vez que se quiera reproducirlos todos a la vez</p>
<p>Los ficheros pueden contener tanto ubicaciones concretas "<em>\\pc1\mi_musica\mp3"</em> o a URL's directamente "<em>http://scfire-dll0l2.stream.aol.com:80/stream/1040". </em>Dentro del fichero tambi&eacute;n podemos incluir comentarios con el car&aacute;cter "#". <br />M&aacute;s informaci&oacute;n: <a href="http://en.wikipedia.org/wiki/M3U" target="_blank">WIKI M3U</a></p>
<p><strong>9.Shoutcast - en formato MP3<br /></strong>Informaci&oacute;n: <a href="http://es.wikipedia.org/wiki/SHOUTcast" target="_blank">WIKI Shoucast</a> y <a href="http://yp.shoutcast.com/">Shoutcast directory</a> (listado de m&aacute;s de 9.000 servidores de radio por internet).</p>
<p><strong>10. Pr&oacute;ximas versiones <br /></strong>Muy probablemente no salgan a la luz futuras revisiones del &iexcl;Boxamp dado que los alemanes tienen centrados los esfuerzos en&nbsp; portar el plugin MP3 al VDR (Gigaset).</p>
<p>&nbsp;</p>
<p><a href="/wiki/show/VDR-M7x0/Indice_General">Wiki - Indice General</a></p>
<p>&nbsp;</p>