<p><b><u>Instalaci&oacute;n del firmware en un M750 T EPG</u></b> <br />
Para poder seguir instalando posteriormente versiones para este equipo es necesario editar el archivo <br />
/etc/rc.conf<br />
y eliminar el texto <i>check-flash</i>.<br />
Un ejemplo de c&oacute;mo est&aacute; por defecto:<br />
pic_tool_flags=&quot;-s time pictosys reset-boot <i>check-flash</i> led middle off&quot;<br />
y c&oacute;mo tiene que quedar:<br />
pic_tool_flags=&quot;-s time pictosys reset-boot led middle off&quot;<br />
<br />
<b><u>Instalaci&oacute;n de plugins externos</u></b><br />
Copiar los archivos a /etc/plugins-lib<br />
Puede hacerse con el plugin FileBrowse.</p>
<p><b><u>Evitar el apagado autom&aacute;tico del VDR</u></b><br />
Por defecto el VDR se apaga a los 120 minutos inactividad sitema, es decir cuando no existe ning&uacute;n evento, grabaci&oacute;n programada o&nbsp; bot&oacute;n del mando pulsado durante 120 minutos seguidos. Para poder evitar esta situaci&oacute;n vamos a Menu&nbsp; -&gt; Configuraci&oacute;n -&gt; Varios -&gt; Tiempo min. de inactividad (m) y establecemos el valor a 0.</p>
<p><br />
<b><u>Activaci&oacute;n del syslog en la versi&oacute;n Lite del firmware</u></b></p>
<p>&nbsp;</p>