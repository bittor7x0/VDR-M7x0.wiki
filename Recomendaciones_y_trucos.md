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
Tambi&eacute;n puede hacerse con el plugin FileBrowser.<br />
<br />
<b><u>Evitar el apagado autom&aacute;tico del VDR</u></b><br />
Por defecto, el VDR se apaga a los 180 minutos de inactividad del sistema, es decir, cuando no existe ning&uacute;n evento, grabaci&oacute;n programada o&nbsp; bot&oacute;n del mando pulsado durante 180 minutos seguidos. Podemos cambiar este comportamiento yendo a Men&uacute;&nbsp; -&gt; Configuraci&oacute;n -&gt; Varios -&gt; Tiempo min. de inactividad (m) y establecemos el valor a 0.<br />
<i>Hay que tener en cuenta que si hay un corte de luz y no tenemos configurado que tome la hora de un canal y ese canal sea el de inicio, el sistema no se apagar&aacute;.</i><br />
<br />
<b><u>Activar el registro (log) en la versi&oacute;n Lite del firmware</u></b><br />
En la versi&oacute;n Lite del firmware, por defecto est&aacute;n desactivados los registros del VDR y del syslog.<br />
Para activar el syslog vamos a Men&uacute; -&gt; Configurar Firmware Gigaset 7x0 -&gt; Configuraci&oacute;n general -&gt; Opciones del VDR y cambiamos &quot;-l 0&quot; por &quot;-l 2&quot;.<br />
Con ese cambio s&oacute;lo se registrar&iacute;an los mensajes del sistema y para obtener los del VDR hay que ir al Men&uacute; -&gt; Configurar Firmware Gigaset 7x0 -&gt; Servicios -&gt; Activar servicio syslog y borramos la palabra <b><i>NO</i></b><i>.</i><br />
Finalmente apagamos el M7x0 y al iniciarlo otra vez podremos usar el plugin FileBrowser para ver el archivo /var/log/messages con la informaci&oacute;n de registro del sistema y del VDR.</p>