<p><b>Introducción</b>
  <br />
El <a href="http://es.wikipedia.org/wiki/Video_Disk_Recorder" target="_blank">VDR</a> es Software Libre y se distribuye bajo la licencia GPL, por lo que tenemos disponible el código fuente y podemos modificarlo y distribuirlo siempre que publiquemos también las modificaciones que hemos realizado.
<br />
Tiene una base muy sólida y asentada en Internet debido a que se usa en PC's con Linux y existen multitud de parches sobre el código fuente que mejoran y añaden ciertas funcionalidades y en los que está basado (gracias a sus respectivos autores) esta versión denominada VDR-NG Edición Mejorada o VDR-NG-EM.
<br />
<br />
<b>Mejoras implementadas en la versión <u>VDR-NG-EM 0.3 BETA</u></b><br>
<em>Las funcionalidades que hacen referencia directamente al VDR, también están implementadas en la versión RootFS.</em>
<center>
  <strong><br><br>
  <span style="color: red;">Comunes entre los firmwares Lite y Pro    </span>    </strong>
</center>
</p>
<p><u>Generales</u><br>
<span style="color: red;">*</span> Traducidas algunas frases que faltaban y pequeñas mejoras en la traducción del VDR.<br>
<span style="color: red;">*</span> Interfaz web completamente traducida.<br>
<span style="color: red;">*</span> Modo de TV: F-BAS y S-Vídeo <br />
<span style="color: red;">*</span> Cambio de formato 4:3 y 16:9 automático, detectando el formato en el que emite cada canal. <br>
<span style="color: red;">*</span> Selección de menús rápida: Se puede acceder a cualquier opción del menú usando números. <br />
Si el primer dígito está repetido, se espera hasta dos segundos para pulsar el siguiente número. <br />
No importa que la opción no se vea en pantalla, si sabemos el número al que corresponde podemos acceder a ella pulsando su número. <br>
<span style="color: red;">*</span> Cambiar posición de los comandos en el menú principal, por ejemplo "Detener grabación" (<span style="color: midnightblue;">Configuración -> Menús en pantalla -> Posición comandos menú principal</span>). <br />
<span style="color: red;">*</span> Se puede filtrar por canales de TV y radio o todos (<span style="color: midnightblue;">Configuración -> Varios -> Filtrar canales</span>). <br />
<span style="color: red;">*</span> Desde el menú canales podemos filtrar el tipo de canales a mostrar con <br />
Botón 1: Mostrar todos los canales de TV y radio <br />
Botón 2: Mostrar sólo los canales de TV <br />
Botón 3: Mostrar sólo los canales de radio <br />
Botón 0: Ordenar canales <br>
<span style="color: red;">*</span> Posibilidad de activar y desactivar particiones swap.<br>
<span style="color: red;">*</span> Apagado de discos por inactividad con spindown y scsi-spin.<br>
<span style="color: red;">*</span> El escaneo forzado de disco cada x tiempo se hace al desmontar el disco en lugar de al montarlo para evitar que lo haga al encenderse en una programación.<br>
<span style="color: red;">*</span> El firmware (red, directorios, etc.) y los plugins cargados pueden configurarse desde el mando con el plugin setup.<br>
<span style="color: red;">*</span> El plugin de teletexto ahora cachea en segundo plano los índices de página mientras se está viendo un canal para tener un acceso más rápido.<br>
<span style="color: red;">*</span> Se pueden pasar opciones al VDR como desactivar su registro y cambiar el puerto del SVDRP (<a href="http://www.linuxtv.org/vdrwiki/index.php/VDR_options" target="_blank">posibles parámetros</a>).<br>
<span style="color: red;">*</span> Desactivado del kernel el soporte para el puerto serie porque sólo es usado en casos muy extremos o por desarrolladores.<br>
<span style="color: red;">*</span> Solucionado problema que impide ver un aparato conectado al scart-in del M7x0 en la tele cuando el M7x0 está apagado.<br>
<span style="color: red;">*</span> Se pueden cambiar los tiempos de repetición del LIRC (<em>no cambiar si no sabes para qué sirve</em>).<br>
<span style="color: red;">*</span> Se puede continuar si falla un plugin (<span style="color: midnightblue;">Configuración -> Varios -> Detener si un Plugin falla al cargar</span>). <br>
<br />
  <u>Reemplazar menús originales con plugins (<span style="color: midnightblue;">configurable en las opciones del plugin</span>)</u>
  <br />
  <span style="color: red;">*</span> Implementado el parche MainMenuHooks 1.0 que permite, a todos los plugins que lo soporten, reemplazar los menús originales de Guía de programación, Canales, Programaciones y Grabaciones por un plugin. <br />
  <br />
  <u>Aspecto gráfico</u>  <br />
  <span style="color: red;">*</span> Cambiados los caracteres estándar del tema clásico en la reproducción por símbolos. <br />
  <span style="color: red;">*</span> Añadidos los iconos WarEagle: en el menú Canales se muestran iconos de TV y Radio, en el menú Programaciones las programaciones activas se muestran con un despertador, las que actualmente se están grabando con REC, las nuevas con NUE y diversos iconos más. <br />
  <span style="color: midnightblue;">Configurable en Configuración -> Menús en pantalla -> Iconos WarEagle</span>
  <br />
  <br />
  <u>Grabaciones</u>
  <br />
  <span style="color: red;">*</span> Ordenar grabaciones: Pulsando el número '0' en el menú de grabaciones cambia el tipo de orden mostrado. <br />
  <span style="color: red;">*</span> Podemos configurar el orden de las grabaciones en <br />
  <span style="color: midnightblue;">Configuración -> Opciones de grabación: <br />
Ordenar grabaciones por
<br />
Ordenar dirs antes que grabaciones</span>
  <br />
  <span style="color: red;">*</span> Renombrar grabaciones: Pulsando el número '8' en el menú de grabaciones o usando el nuevo comando SVDRP añadido "RENR" se pueden editar el nombre, directorio, prioridad y el tiempo de vida de la grabación. <br />
  En esta pantalla también se muestra el tamaño total de la grabación y el bitrate estimado. <br />
  <span style="color: red;">*</span> Mostrar datos detallados de las grabaciones (<span style="color: midnightblue;">Configuración -> Opciones de grabación -> Mostrar fecha/hora/duración de la grabación</span>) <br />

  <br />
  <u>Edición de grabaciones</u>
  <br>
  <span style="color: red;">*</span> Para obtener un mayor rendimiento al editar grabaciones, se establece un ancho de banda máximo para este proceso de 10 MB/s y un 75 % relativo al máximo posible.<br>
  <span style="color: red;">*</span> Se puede configurar que la edición de grabaciones se haga con enlaces duros (hard links) para reusar archivos de la grabación original sin tener que copiarlos y así acelerar el proceso (sólo tiene sentido si tenemos configurado que las grabaciones se partan en trozos pequeños).<br>
  <span style="color: red;">*</span> Auto borrado de la grabación original si la grabación editada ha finalizado correctamente.<span style="color: red;"><br>
  *</span> Modificado el proceso de edición para que la hora de inicio de la grabación editada coincida con la hora de la edición, en vez de usar la misma hora de inicio que la grabación original. <br />
  Si una grabación empieza a las 19:55 y editando eliminamos los primeros 5 minutos, la hora de inicio de la grabación editada será las 20:00. <br />
 
<br />
Esto permite editar fácilmente una grabación en varios trozos (por ejemplo videoclips musicales), porque cada trozo tendrá una hora de inicio distinta y no sobreescribirá la última parte.<br>
<br />
<u>Programaciones</u>
<br />
<span style="color: red;">*</span> Implementación de comandos de programación a través del archivo timercmds.conf (La sintaxis es idéntica a los archivos reccmds.conf y commands.conf). Se activa desde el menú de programaciones pulsando el número "0". <br />
<span style="color: red;">*</span> El menú Programación de grabaciones muestra información para saber si es posible grabar una programación. <br />
La primera columna en la lista de programaciones muestra : <br />
( + ) la grabación se hará sin problemas (suficiente espacio) <br />
(+/-) la grabación debe hacerse <br />
( - ) la grabación probablemente fallará (no hay espacio) <br />

<br />
Los cálculos también tienen en cuenta las programaciones repetidas. <br />

<br />
<u>EPG</u><br />
<span style="color: red;">*</span> Mostrar barras de progreso en el menú "Ahora" de la EPG (<span style="color: midnightblue;">Configuración -> Guía de programación -> Mostrar barra de progreso</span>). <br />
<span style="color: red;">*</span> Cuando vemos la Guía de un canal sin usar el EPGSearch, podemos cambiar al canal anterior (botón 1) y siguiente (botón 3 ). <br />
<span style="color: red;">*</span> Eliminar las entradas duplicadas de la EPG, muy útil para cargar datos desde programas externos como xmltv2vdr y epg2vdr en canales que ya tienen su propia información de la EPG. <br />
Podemos establecer el periodo en minutos para buscar las entradas duplicadas, pudiendo seleccionar si eliminamos la entrada externa o ajustar con los valores que tiene el VDR de la propia EPG o mezclar los datos internos con los externos. <br />
<span style="color: midnightblue;">Configurable en Configuración -> Guía de programación: <br />
Periodo buscar EPG duplicada(min)
<br />
Entrada EPG duplicada externa
<br />
Mezclar EPG interna y externa
<br />
Desactivar evento VPS en ejecución</span>
<br />
<span style="color: red;">*</span> Distintos modos de almacenar la EPG para cada canal (EPG completa, Ahora y Después, EPG externa, Sin EPG y No guardar).<br>
<span style="color: red;">*</span> Al salir de una pausa de TV en directo, se pregunta si queremos borrar esa grabación o queremos mantenerla.<br>
<span style="color: red;">*</span> El comando CLRE (limpiar la EPG) del SVDRP permite borrar la EPG de un canal concreto si se lo pasamos como parámetro (número o nombre o id) y si no se le pasa ningún parámetro limpia toda la EPG como antes.<br />

<br />
<u>Saltos de tiempo</u>
<br />
<span style="color: red;">*</span> Por defecto, en cualquier VDR podemos hacer los siguientes saltos de tiempo: <br />
Botón rojo: Saltar a un tiempo especificado. <br />
Botón amarillo: Avanzar un minuto. <br />
Botón verde: Rebobinar un minuto. <br />
 
<br />
Ahora podemos establecer el número de segundos a saltar con los botones amarillo y verde, incluso saltar otro número de segundos distinto si mantenemos pulsados estos botones. <br />
Por ejemplo: saltar 1 minuto al pulsarlo una vez y de 3 en 3 minutos si lo mantenemos pulsado. <br />
 
<br />
También se ha añadido un modo "lento" para ver una grabación i-frame a i-frame con los botones 1 (rebobinar) y 3 (avanzar), pero si los mantenemos pulsados haremos saltos progresivos en el tiempo. <br />
Por ejemplo: 1 i-frame / 15 i-frames / 30 i-frames / 60 i-frames / 120 i-frames / 240 i-frames / ... <br />

<br />
Ambos métodos son de los más rápidos actualmente para saltarse los anuncios y son configurables en <br />
<span style="color: midnightblue;">Configuración -> Opciones de reproducción: <br />
Segundos a saltar
<br />
Segundos a saltar(repetición)
<br />
Frames a saltar (repetición)</span>
<br />

<br />
<u>Bloqueo parental de contenido</u>
<br />
<span style="color: red;">*</span> Añadido un completo sistema de seguridad para niños, que permite controlar el acceso a grabaciones, canales, programas de TV, opciones del menú, plugins y scripts shells, pudiendo establecer horarios no permitidos. <br />
Dispone de un PIN numérico de hasta 5 dígitos (por defecto es 1984) que puede cambiarse desde la configuración del plugin. <br />
El bloqueo puede activarse en cualquier momento accediendo a la opción del menú "Bloqueo para niños" o también automáticamente después de un tiempo ajustable. <br />

<br />
Una grabación protegida es la que tiene el archivo 'protection.fsk', esta protección puede añadirse desde el menú Grabaciones -> Órdenes -> FSK Añadir protección, del mismo modo puede eliminarse usando FSK Borrar protección. <br />

<br />
Para la protección de scripts shells se incluye la utilidad fskcheck, que representa un interface shell para el plugin PIN. <br />
De esta manera podemos consultar desde un script si está activado el bloqueo para niños. <br />
También se pueden mostrar los mensajes OSD de fskcheck. <br />
<br />
<span style="color: midnightblue;">Configurable en Menú -> Bloqueo para niños <br />
Otras opciones hay que configurarlas desde la configuración del plugin PIN</span>. <br />

<br />
<u>Apagado</u>
<br />
<span style="color: red;">*</span> El código fuente para el apagado manual y automático y los inicios automáticos para grabaciones programadas es muy complejo y propenso a errores en el VDR 1.4.x, y en algunas situaciones se comporta de forma extraña, por lo que se ha modificado todo este código y se usa el código re-implementado de la versión VDR 1.5.x Developer.</p>

<p> </p>
<p><span style="color: red;"><strong><center>Comunes entre las versiones Lite y Pro</center></strong></span></p>
<span style="color: red;">*</span> Servidor SSH DropBear 0.50.<br>
<span style="color: red;">*</span> El shell por defecto es bash en lugar de ash.<br>
<span style="color: red;">*</span> No registrar por defecto en el syslog la información de depuración generada por el VDR.<br>
<br>
<br>
<p><span style="color: red;"><strong><center>Sólo en la versión Lite</center></strong></span></p>
<span style="color: red;">*</span> Desactivado en el kernel el soporte para NFS, CIFS y red (sólo se permite <a href="http://es.wikipedia.org/wiki/Loopback" target="_blank">loopback</a>).<br>
<span style="color: red;">*</span> Por defecto se ha desactivado el registro del VDR y del sistema (syslog).<br>
<span style="color: red;">*</span> No incluye entre otras cosas el menú de inicio (bootmenu), interfaz web, servidor FTP, telnet y se usa un busybox más pequeño.<br>
<br />
</p>