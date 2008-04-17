<b><u>Instalación del firmware en un M750 T EPG</u></b>
<br>
Para poder seguir instalando posteriormente versiones para este equipo es necesario editar el archivo
<br>/etc/rc.conf<br>
y eliminar el texto <i>check-flash</i>.<br>
Un ejemplo de cómo está por defecto:<br>
pic_tool_flags="-s time pictosys reset-boot <i>check-flash</i> led middle off"<br>
y cómo tiene que quedar:<br>
pic_tool_flags="-s time pictosys reset-boot led middle off"<br>
<br>
<b><u>Instalación de plugins externos</u></b><br>
Copiar los archivos a /etc/plugins-lib<br>
Puede hacerse con el plugin FileBrowse.<br>
<br>
<b><u>Activación del syslog en la versión Lite del firmware</u></b><br>