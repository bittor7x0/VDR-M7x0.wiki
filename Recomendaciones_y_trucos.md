<p><b><u>Instalación del firmware en un M750 T EPG</u></b> <br />
Para poder seguir instalando posteriormente versiones para este equipo es necesario editar el archivo <br />
temp/rootfs_dir_m740_<versión>/etc/rc.conf<br />
y eliminar el texto <i>check-flash</i>.<br />
Un ejemplo de cómo está por defecto:<br />
pic_tool_flags="-s time pictosys reset-boot <i>check-flash</i> led middle off"<br />
y cómo tiene que quedar:<br />
pic_tool_flags="-s time pictosys reset-boot led middle off"<br />
<br />
<b><u>Instalación de plugins externos</u></b><br />
Copiar los archivos a /etc/plugins-lib<br />
También puede hacerse con el plugin FileBrowser.<br />
<br />
<b><u>Evitar el apagado automático del VDR</u></b><br />
Por defecto, el VDR se apaga a los 180 minutos de inactividad del sistema, es decir, cuando no existe ningún evento, grabación programada o  botón del mando pulsado durante 180 minutos seguidos. Podemos cambiar este comportamiento yendo a Menú  -> Configuración -> Varios -> Tiempo min. de inactividad (m) y establecemos el valor a 0.<br />
<i>Hay que tener en cuenta que si hay un corte de luz y no tenemos configurado que tome la hora de un canal y ese canal sea el de inicio, el sistema no se apagará.</i><br />
<br />
<b><u>Activar el registro (log) en la versión Lite del firmware</u></b><br />
En la versión Lite del firmware, por defecto están desactivados los registros del VDR y del syslog.<br />
Para activar el syslog vamos a Menú -> Configurar Firmware Gigaset 7x0 -> Configuración general -> Opciones del VDR y cambiamos "-l 0" por "-l 2".<br />
Con ese cambio sólo se registrarían los mensajes del sistema y para obtener los del VDR hay que ir al Menú -> Configurar Firmware Gigaset 7x0 -> Servicios -> Activar servicio syslog y borramos la palabra <b><i>NO</i></b><i>.</i><br />
Finalmente apagamos el M7x0 y al iniciarlo otra vez podremos usar el plugin FileBrowser para ver el archivo /var/log/messages con la información de registro del sistema y del VDR.</p>