<p>El !BoxAmp es un reproductor de ficheros MP3 para el Gigaset M7x0AV desarrollado por los Alemanes y dotado de caracter&iacute;sticas similares al reproductor !WinAmp para Windows.</p>
<p>BoxAmp - Caratulas de canciones</p>
<p><img src="/spaces/VDR-M7x0/documents/ckgwvgR2Gr3ALwab7jnrAJ/download/BoxAmp1.jpg" border="0" alt="BoxAmp - Caratulas de canciones " /></p>
<p>BoxAmp - Radios por Internet</p>
<p><img src="/spaces/VDR-M7x0/documents/cuN3qAR2Gr3ALwab7jnrAJ/download/BoxAmp2.jpg" border="0" alt="BoxAmp - Radios por Internet " /></p>
<p><strong>1. Caracter&iacute;sticas :</strong></p>
<ul>
<li>Reproducci&oacute;n de ficheros en formato MP3</li>
</ul>
<p style="padding-left: 30px;">- Formato CBR (Constant bit Recording) <br /> - Formato VDR (variable bits Recording)</p>
<ul>
<li>Escuchar  radios por Internet (Shoutcast en formato MP3) </li>
<li>Muestra los tags (http://es.wikipedia.org/wiki/ID3) m&aacute;s importantes que est&aacute;n incluidos en los ficheros MP3 (Bit Rate, Artista, A&ntilde;o, Genero, etc...) </li>
<li>Muestra la caratula de la canci&oacute;n </li>
<li>Reproducci&oacute;n de ficheros m3U playlist </li>
<li>Diferentes modos de reproducci&oacute;n:</li>
</ul>
<p style="padding-left: 30px;">- Reproducci&oacute;n Aleatoria <br /> - Repite una canci&oacute;n o una playlist continuamente. <br /> - Reproducci&oacute;n normal</p>
<ul>
<li>Se integra con el !BootMenu de los firmwares : Lemmi / FW-VDR / FW-VDR-NG </li>
</ul>
<p><strong>2.Instalaci&oacute;n:</strong></p>
<p>Debemos bajar e instalar el !BoxAmp que sea compatible con el tipo de Firmware que tengamos instalado en nuestro equipo.</p>
<ul>
<li><a href="http://familie-wagner.name/m7x0/boxamp_0.4.zip" target="_blank">BoxAmp 0.4 para firmware VDR-NG unstable (gcc 4.x)</a></li>
<li><a href="http://familie-wagner.name/m7x0/boxamp_0.3.zip">BoxAmp 0.3 para firmware VDR-NG stable</a></li>
<li><a href="http://familie-wagner.name/m7x0/boxamp_0.2.1.zip">BoxAmp 0.2.1 para firmware Lemmi (WaveBug)</a></li>
</ul>
<p>Descomprimimos el fichero y lo copiamos en cualquier ubicaci&oacute;n que sea accesible desde nuestro Gigaset (USB/LAN). Adicionalmente debemos asegurarnos que el fichero boxamp tenga permisos de ejecuci&oacute;n.</p>
<p><strong>3. Configuraci&oacute;n para los firmwares LEMMI / FW-VDR / FW-VDR-NG</strong></p>
<p style="padding-left: 30px;">3.1 FW-VDR-NG</p>
<p style="padding-left: 30px;">Fichero "/etc/rc.local.conf" y ponemos el par&aacute;metro "bootmenu_start=" a "YES"</p>
<p style="padding-left: 30px;">Editamos el fichero /etc/bootmenu/bootmenu.conf y eliminamos el caracter "#" de la l&iacute;nea.<br />ENTRY;2;50;140;FFFFFFFF;FFFFFF00;00000000;: Boxamp;/bin/ash /etc/bootmenu/bm.local.boxamp</p>
<p style="padding-left: 30px;">Fichero /etc/bootmenu/bm.local.boxamp.conf</p>
<p style="padding-left: 30px;">runboxamp="/var/media/pc2/boxamp/runboxamp" <br />boxamp_path="/var/media/pc2/boxamp"<br />boxamp_bin="boxamp"<br />boxamp_mp3dir="/var/media/mp3"<br />boxamp_opts="-f ${boxamp_path} "<br />boxamp_startup_time=300 # startup 5 minutes earlier for safety</p>
<p style="padding-left: 30px;">3.2 FW-VDR</p>
<p style="padding-left: 30px;">Fichero /opt/local/etc/fw-config.txt<br />CONFIG_BOXAMP_PATH = /media/usb1/boxamp <br />CONFIG_BOXAMP_AUDIO_PATH = /media/usb1/mp3 <br />CONFIG_BOXAMP_OPTIONS = -a -</p>
<p style="padding-left: 30px;">3.3 LEMMI</p>
<p style="padding-left: 30px;">Fichero /var/etc/lemmi-settings.txt<br />LEMMI_BOOTMENU_ENABLED=Yes <br />LEMMI_BOXAMP_PATH = /usb1/boxamp <br />LEMMI_BOXAMP_MP3_PATH = /usb1/mp3 <br />LEMMI_BOXAMP_OPTIONS = -a -q</p>
<p style="padding-left: 30px;"><strong>4.Opciones de arranque adicionales </strong><br /> - a Auto arranque <br />- d Activa la depuraci&oacute;n, para el seguimiento de errores. <br /> - e Establece la codificaci&oacute;n del fichero basado en la ISO-8859-1 <br /> - h Muestra la Ayuda. <br />- f&nbsp; Ruta a los ficheros boxamp.ttf &amp; click.pcm<br /> - o El tiempo en minutos que se muestran las caratulas de las canciones (por defecto es 15). <br /> - p Ruta del los ficheros MP3 / M3U <br /> - q Desactiva el sonido (click) al pulsar una tecla. <br /> - s Activa el modo aleatorio <br />- v Modo de video (tv-fbas|tv-svideo) : (vdr-fbas|vcr-svideo) : (4-3|16-9)</p>
<p style="padding-left: 30px;"><strong>5.DNS </strong><br />Para poder escuchar la radio por internet que apunten a URL's con nombres, debemos de disponer de la resoluci&oacute;n de nombres activada correctamente.  Editamos el fichero resolv.conf  y ponemos "nameserver 80.58.0.33"  por ejemplo.</p>
<p style="padding-left: 30px;"><strong>6.Ejecuci&oacute;n del programa </strong><br />Arrancamos el firmware y una vez accedamos al Bootmenu seleccionamos la opci&oacute;n del Boxamp. Llegado a este punto, si no nos funciona, podemos revisar el fichero de log del propio boxamp (boxamp.log) que est&aacute; en la misma ubicaci&oacute;n donde hemos copiado el fichero binario.</p>
<p style="padding-left: 30px;">......... falta un trozo .......</p>
<p style="padding-left: 30px;">&nbsp;</p>
<p style="padding-left: 30px;">&nbsp;</p>
<p style="padding-left: 30px;">&nbsp;</p>
<p style="padding-left: 30px;">&nbsp;</p>