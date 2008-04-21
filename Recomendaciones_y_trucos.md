<p><b><u>Instalación del firmware en un M750 T EPG</u></b> <br />
Para poder seguir instalando posteriormente versiones para este equipo es necesario editar el archivo <br />
/etc/rc.conf<br />
y eliminar el texto <i>check-flash</i>.<br />
Un ejemplo de cómo está por defecto:<br />
pic_tool_flags="-s time pictosys reset-boot <i>check-flash</i> led middle off"<br />
y cómo tiene que quedar:<br />
pic_tool_flags="-s time pictosys reset-boot led middle off"<br />
<br />
<b><u>Instalación de plugins externos</u></b><br />
Copiar los archivos a /etc/plugins-lib<br />
Puede hacerse con el plugin FileBrowse.</p>
<p><b><u>Evitar el apagado automático del VDR</u></b><br />
Por defecto, el VDR se apaga a los 180 minutos de inactividad del sistema, es decir, cuando no existe ningún evento, grabación programada o  botón del mando pulsado durante 180 minutos seguidos. Podemos cambiar este comportamiento yendo a Menú  -> Configuración -> Varios -> Tiempo min. de inactividad (m) y establecemos el valor a 0.</p>
<p><br />
<b><u>Activación del syslog en la versión Lite del firmware</u></b></p>
<p> </p>