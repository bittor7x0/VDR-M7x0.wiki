<p><strong>Introducci&oacute;n</strong> <br /> El <a href="http://es.wikipedia.org/wiki/Video_Disk_Recorder" target="_blank">VDR</a> es Software Libre y se distribuye bajo la licencia GPL, por lo que tenemos disponible el c&oacute;digo fuente y podemos modificarlo y distribuirlo siempre que publiquemos tambi&eacute;n las modificaciones que hemos realizado. <br /> Tiene una base muy s&oacute;lida y asentada en Internet debido a que se usa en PC's con Linux y existen multitud de parches sobre el c&oacute;digo fuente que mejoran y a&ntilde;aden ciertas funcionalidades y en los que est&aacute; basado (gracias a sus respectivos autores) esta versi&oacute;n denominada VDR-NG Edici&oacute;n Mejorada o VDR-NG-EM.</p>
<p>&nbsp;</p>
<p><strong><br />Mejoras implementadas en la versi&oacute;n <span style="text-decoration: underline;">VDR-NG-EM 0.5 revisi&oacute;n 598<br /></span></strong>Ver las mejoras y fallos corregidos de esta versi&oacute;n en su <a href="http://vdr-m7x0.foroactivo.com.es/noticias-sobre-el-vdr-o-el-m7x0-f11/nuevo-firmware-vdr-ng-em-05-revisin-598-t645.htm" target="_blank" title="anuncio en el foro">anuncio en el foro</a>.</p>
<p><strong>Mejoras implementadas en la versi&oacute;n <span style="text-decoration: underline;">VDR-NG-EM 0.4 revisi&oacute;n 461<br /></span></strong>Ver las mejoras y fallos corregidos de esta versi&oacute;n en su <a href="http://vdr-m7x0.foroactivo.com.es/anuncios-y-noticias-f11/nuevo-firmware-vdr-ng-em-04-revision-461-t398.htm" target="_blank" title="anuncio en el foro">anuncio en el foro</a>.</p>
<p><strong>Mejoras implementadas en la versi&oacute;n <span style="text-decoration: underline;">VDR-NG-EM 0.3 BETA</span></strong><br /> <em>Las funcionalidades que hacen referencia directamente al VDR, tambi&eacute;n est&aacute;n implementadas en la versi&oacute;n <a href="/wiki/show/VDR-M7x0/Versiones_del_VDR-NG-EM">RootFS</a>.</em></p>
<p><strong> <span style="color: red">Comunes entre los firmwares Lite y Pro </span> </strong></p>
<p><span style="text-decoration: underline;">Generales</span></p>
<ul>
<li><span style="color: red"></span>Traducidas algunas frases que faltaban y peque&ntilde;as mejoras en la traducci&oacute;n del VDR.</li>
<li><span style="color: red"></span>Interfaz web completamente traducida.</li>
<li><span style="color: red"></span>Modo de TV: F-BAS y S-V&iacute;deo </li>
<li>Cambio de formato 4:3 y 16:9 autom&aacute;tico, detectando el formato en el que emite cada canal. </li>
<li>Selecci&oacute;n de men&uacute;s r&aacute;pida: Se puede acceder a cualquier opci&oacute;n del men&uacute; usando n&uacute;meros.           
<ul>
<li>Si el primer d&iacute;gito est&aacute; repetido, se espera hasta dos segundos para pulsar el siguiente n&uacute;mero.</li>
<li>No importa que la opci&oacute;n no se vea en pantalla, si sabemos el n&uacute;mero al que corresponde podemos acceder a ella pulsando su n&uacute;mero. </li>
</ul>
</li>
<li>Cambiar posici&oacute;n de los comandos en el men&uacute; principal, por ejemplo "Detener grabaci&oacute;n" (<span style="color: midnightblue">Configuraci&oacute;n -&gt; Men&uacute;s en pantalla -&gt; Posici&oacute;n comandos men&uacute; principal</span>). </li>
<li>Se puede filtrar por canales de TV y radio o todos (<span style="color: midnightblue">Configuraci&oacute;n -&gt; Varios -&gt; Filtrar canales</span>). </li>
<li>Desde el men&uacute; canales podemos filtrar el tipo de canales a mostrar con            
<ul>
<li> Bot&oacute;n 1: Mostrar todos los canales de TV y radio </li>
<li> Bot&oacute;n 2: Mostrar s&oacute;lo los canales de TV </li>
<li> Bot&oacute;n 3: Mostrar s&oacute;lo los canales de radio </li>
<li> Bot&oacute;n 0: Ordenar canales </li>
</ul>
</li>
<li><span style="color: red"></span>Posibilidad de activar y desactivar particiones swap.</li>
<li>Apagado de discos por inactividad con spindown y scsi-spin.</li>
<li>El escaneo forzado de disco cada x tiempo se hace al desmontar el disco en lugar de al montarlo para evitar que lo haga al encenderse en una programaci&oacute;n.</li>
<li>El firmware (red, directorios, etc.) y los plugins cargados pueden configurarse desde el mando con el plugin setup.</li>
<li>El plugin de teletexto ahora cachea en segundo plano los &iacute;ndices de p&aacute;gina mientras se est&aacute; viendo un canal para tener un acceso m&aacute;s r&aacute;pido.</li>
<li>Se pueden pasar opciones al VDR como desactivar su registro y cambiar el puerto del SVDRP (<a href="http://www.linuxtv.org/vdrwiki/index.php/VDR_options" target="_blank">posibles par&aacute;metros</a>).</li>
<li><span style="color: red"></span>Desactivado del kernel el soporte para el puerto serie porque s&oacute;lo es usado en casos muy extremos o por desarrolladores.</li>
<li>Solucionado problema que impide ver un aparato conectado al scart-in del M7x0 en la tele cuando el M7x0 est&aacute; apagado.</li>
<li>Se pueden cambiar los tiempos de repetici&oacute;n del <a href="http://www.vdrwiki.com/index.php/LIRC">LIRC</a> (<em>no cambiar si no sabes para qu&eacute; sirve</em>).</li>
<li><span style="color: red"></span>Se puede continuar si falla un plugin (<span style="color: midnightblue">Configuraci&oacute;n -&gt; Varios -&gt; Detener si un Plugin falla al cargar</span>). </li>
</ul>
<p><br /> <span style="text-decoration: underline;">Reemplazar men&uacute;s originales con plugins (<span style="color: midnightblue">configurable en las opciones del plugin</span>)</span></p>
<ul>
<li>Implementado el parche MainMenuHooks 1.0 que permite, a todos los plugins que lo soporten, reemplazar los men&uacute;s originales de Gu&iacute;a de programaci&oacute;n, Canales, Programaciones y Grabaciones por un plugin. </li>
</ul>
<p><br /> <span style="text-decoration: underline;">Aspecto gr&aacute;fico</span></p>
<ul>
<li><span style="color: red"></span>Cambiados los caracteres est&aacute;ndar del tema cl&aacute;sico en la reproducci&oacute;n por s&iacute;mbolos. </li>
<li>A&ntilde;adidos los iconos WarEagle: en el men&uacute; Canales se muestran iconos de TV y Radio, en el men&uacute; Programaciones las programaciones activas se muestran con un despertador, las que actualmente se est&aacute;n grabando con REC, las nuevas con NUE y diversos iconos m&aacute;s. </li>
</ul>
<blockquote><span style="color: midnightblue">Configurable en Configuraci&oacute;n -&gt; Men&uacute;s en pantalla -&gt; Iconos WarEagle</span> <br /></blockquote>
<p><br /> <span style="text-decoration: underline;">Grabaciones</span></p>
<ul>
<li><span style="color: red"></span>Ordenar grabaciones: Pulsando el n&uacute;mero '0' en el men&uacute; de grabaciones cambia el tipo de orden mostrado. </li>
<li>Podemos configurar el orden de las grabaciones en           
<ul>
<li><span style="color: midnightblue">Configuraci&oacute;n -&gt; Opciones de grabaci&oacute;n:&nbsp;</span><span style="color: midnightblue"></span></li>
<li><span style="color: midnightblue">Ordenar grabaciones por</span></li>
<li><span style="color: midnightblue"></span><span style="color: midnightblue">Ordenar dirs antes que grabaciones</span> &nbsp;</li>
</ul>
</li>
</ul>
<ul>
<li><span style="color: red"></span>Renombrar grabaciones: Pulsando el n&uacute;mero '8' en el men&uacute; de grabaciones o usando el nuevo comando SVDRP a&ntilde;adido "RENR" se pueden editar el nombre, directorio, prioridad y el tiempo de vida de la grabaci&oacute;n. </li>
<li> En esta pantalla tambi&eacute;n se muestra el tama&ntilde;o total de la grabaci&oacute;n y el bitrate estimado. </li>
<li><span style="color: red"></span>Mostrar datos detallados de las grabaciones (<span style="color: midnightblue">Configuraci&oacute;n -&gt; Opciones de grabaci&oacute;n -&gt; Mostrar fecha/hora/duraci&oacute;n de la grabaci&oacute;n</span>) </li>
</ul>
<p><br /> <span style="text-decoration: underline;">Edici&oacute;n de grabaciones</span></p>
<ul>
<li> Para obtener un mayor rendimiento al editar grabaciones, se establece un ancho de banda m&aacute;ximo para este proceso de 10 MB/s y un 75 % relativo al m&aacute;ximo posible.</li>
<li><span style="color: red"></span>Se puede configurar que la edici&oacute;n de grabaciones se haga con enlaces duros (hard links) para reusar archivos de la grabaci&oacute;n original sin tener que copiarlos y as&iacute; acelerar el proceso (s&oacute;lo tiene sentido si tenemos configurado que las grabaciones se partan en trozos peque&ntilde;os).</li>
<li><span style="color: red"></span>Auto borrado de la grabaci&oacute;n original si la grabaci&oacute;n editada ha finalizado correctamente.</li>
<li>Modificado el proceso de edici&oacute;n para que la hora de inicio de la grabaci&oacute;n editada coincida con la hora de la edici&oacute;n, en vez de usar la misma hora de inicio que la grabaci&oacute;n original. </li>
</ul>
<blockquote>Si una grabaci&oacute;n empieza a las 19:55 y editando eliminamos los primeros 5 minutos, la hora de inicio de la grabaci&oacute;n editada ser&aacute; las 20:00.  <br /></blockquote>
<blockquote>Esto permite editar f&aacute;cilmente una grabaci&oacute;n en varios trozos (por ejemplo videoclips musicales), porque cada trozo tendr&aacute; una hora de inicio distinta y no sobreescribir&aacute; la &uacute;ltima parte.<br /></blockquote>
<p><br /> <span style="text-decoration: underline;">Programaciones</span></p>
<ul>
<li> Implementaci&oacute;n de comandos de programaci&oacute;n a trav&eacute;s del archivo timercmds.conf (La sintaxis es id&eacute;ntica a los archivos reccmds.conf y commands.conf). Se activa desde el men&uacute; de programaciones pulsando el n&uacute;mero "0". </li>
<li><span style="color: red"></span>El men&uacute; Programaci&oacute;n de grabaciones muestra informaci&oacute;n para saber si es posible grabar una programaci&oacute;n. </li>
</ul>
<blockquote>La primera columna en la lista de programaciones muestra: <br /> ( + ) la grabaci&oacute;n se har&aacute; sin problemas (suficiente espacio) <br /> (+/-) la grabaci&oacute;n debe hacerse <br /> ( - ) la grabaci&oacute;n probablemente fallar&aacute; (no hay espacio) <br /></blockquote>
<blockquote>Los c&aacute;lculos tambi&eacute;n tienen en cuenta las programaciones repetidas. <br /></blockquote>
<p><br /> <span style="text-decoration: underline;">EPG</span></p>
<ul>
<li>Mostrar barras de progreso en el men&uacute; "Ahora" de la EPG (<span style="color: midnightblue">Configuraci&oacute;n -&gt; Gu&iacute;a de programaci&oacute;n -&gt; Mostrar barra de progreso</span>). </li>
</ul>
<blockquote>
<p>Cuando vemos la Gu&iacute;a de un canal sin usar el EPGSearch, podemos cambiar al canal anterior (bot&oacute;n 1) y siguiente (bot&oacute;n 3 ).</p>
</blockquote>
<ul>
<li>Eliminar las entradas duplicadas de la EPG, muy &uacute;til para cargar datos desde programas externos como xmltv2vdr y epg2vdr en canales que ya tienen su propia informaci&oacute;n de la EPG. </li>
</ul>
<ul>
<li> Podemos establecer el periodo en minutos para buscar las entradas duplicadas, pudiendo seleccionar si eliminamos la entrada externa o ajustar con los valores que tiene el VDR de la propia EPG o mezclar los datos internos con los externos. </li>
</ul>
<blockquote><span style="color: midnightblue">Configurable en Configuraci&oacute;n -&gt; Gu&iacute;a de programaci&oacute;n: </span><br /><span style="color: midnightblue"> Periodo buscar EPG duplicada(min) </span><br /><span style="color: midnightblue"> Entrada EPG duplicada externa </span><br /><span style="color: midnightblue"> Mezclar EPG interna y externa </span><br /><span style="color: midnightblue"> Desactivar evento VPS en ejecuci&oacute;n</span> <br /></blockquote>
<ul>
<li> Distintos modos de almacenar la EPG para cada canal (EPG completa, Ahora y Despu&eacute;s, EPG externa, Sin EPG y No guardar).</li>
</ul>
<ul>
<li> Al salir de una pausa de TV en directo, se pregunta si queremos borrar esa grabaci&oacute;n o queremos mantenerla.</li>
</ul>
<ul>
<li> El comando CLRE (limpiar la EPG) del SVDRP permite borrar la EPG de un canal concreto si se lo pasamos como par&aacute;metro (n&uacute;mero o nombre o id) y si no se le pasa ning&uacute;n par&aacute;metro limpia toda la EPG como antes.</li>
</ul>
<p><br /> <span style="text-decoration: underline;">Saltos de tiempo</span></p>
<ul>
<li> Por defecto, en cualquier VDR podemos hacer los siguientes saltos de tiempo durante una reproducci&oacute;n: </li>
</ul>
<blockquote>
<ul>
<li> Bot&oacute;n rojo: Saltar a un tiempo especificado. </li>
<li> Bot&oacute;n amarillo: Avanzar un minuto. </li>
<li> Bot&oacute;n verde: Rebobinar un minuto. </li>
</ul>
</blockquote>
<ul>
<li> Ahora podemos establecer el n&uacute;mero de segundos a saltar con los botones amarillo y verde, incluso saltar otro n&uacute;mero de segundos distinto si mantenemos pulsados estos botones. </li>
</ul>
<blockquote>Por ejemplo: saltar 1 minuto al pulsarlo una vez y de 3 en 3 minutos si lo mantenemos pulsado.&nbsp;  <br /></blockquote>
<ul>
<li> Tambi&eacute;n se ha a&ntilde;adido un modo "lento" para ver una grabaci&oacute;n i-frame a i-frame con los botones 1 (rebobinar) y 3 (avanzar), pero si los mantenemos pulsados haremos saltos progresivos en el tiempo. </li>
</ul>
<blockquote>Por ejemplo: 1 i-frame / 15 i-frames / 30 i-frames / 60 i-frames / 120 i-frames / 240 i-frames / ... <br /></blockquote>
<ul>
<li> Ambos m&eacute;todos son de los m&aacute;s r&aacute;pidos actualmente para saltarse los anuncios y son configurables en </li>
</ul>
<blockquote><span style="color: midnightblue">Configuraci&oacute;n -&gt; Opciones de reproducci&oacute;n: </span><br /><span style="color: midnightblue"> Segundos a saltar </span><br /><span style="color: midnightblue"> Segundos a saltar(repetici&oacute;n) </span><br /><span style="color: midnightblue"> Frames a saltar (repetici&oacute;n)</span> <br /></blockquote>
<p><br /> <span style="text-decoration: underline;">Bloqueo parental de contenido</span></p>
<p>A&ntilde;adido un completo sistema de seguridad para ni&ntilde;os, que permite controlar el acceso a grabaciones, canales, programas de TV, opciones del men&uacute;, plugins y scripts shells, pudiendo establecer horarios no permitidos.</p>
<ul>
<li> Dispone de un PIN num&eacute;rico de hasta 5 d&iacute;gitos (por defecto es 1984) que puede cambiarse desde la configuraci&oacute;n del plugin.</li>
<li> El bloqueo puede activarse en cualquier momento accediendo a la opci&oacute;n del men&uacute; "Bloqueo para ni&ntilde;os" o tambi&eacute;n autom&aacute;ticamente despu&eacute;s de un tiempo ajustable. </li>
<li> Una grabaci&oacute;n protegida es la que tiene el archivo 'protection.fsk', esta protecci&oacute;n puede a&ntilde;adirse desde el men&uacute; Grabaciones -&gt; &Oacute;rdenes -&gt; FSK A&ntilde;adir protecci&oacute;n, del mismo modo puede eliminarse usando FSK Borrar protecci&oacute;n. </li>
<li> Para la protecci&oacute;n de shell scripts se incluye la utilidad fskcheck, que representa un interface shell para el plugin PIN.&nbsp; De esta manera podemos consultar desde un script si est&aacute; activado el bloqueo para ni&ntilde;os. </li>
<li> Tambi&eacute;n se pueden mostrar los mensajes OSD de fskcheck.</li>
</ul>
<p><span style="color: midnightblue">Configurable en Men&uacute; -&gt; Bloqueo para ni&ntilde;os </span><br /><span style="color: midnightblue"> Otras opciones hay que configurarlas desde la configuraci&oacute;n del plugin PIN</span>.</p>
<p><br /> <span style="text-decoration: underline;">Apagado</span></p>
<p>El c&oacute;digo fuente para el apagado manual y autom&aacute;tico y los inicios autom&aacute;ticos para grabaciones programadas es muy complejo y propenso a errores en el VDR 1.4.x, y en algunas situaciones se comporta de forma extra&ntilde;a, por lo que se ha modificado todo este c&oacute;digo y se usa el c&oacute;digo re-implementado de la versi&oacute;n VDR 1.5.x Developer.</p>
<p><span style="color: red"><strong>S&oacute;lo en la versi&oacute;n Pro</strong></span></p>
<ul>
<li>Servidor SSH DropBear 0.50.</li>
<li>El shell por defecto es bash en lugar de ash.</li>
<li><span style="color: red"></span>No registrar por defecto en el syslog la informaci&oacute;n de depuraci&oacute;n generada por el VDR.</li>
</ul>
<p><span style="color: red"><strong>S&oacute;lo en la versi&oacute;n Lite</strong></span></p>
<ul>
<li> Desactivado en el kernel el soporte para los protocolos de red : NFS y CIFS (s&oacute;lo se permite <a href="http://es.wikipedia.org/wiki/Loopback" target="_blank">loopback</a>).</li>
<li>Por defecto se ha desactivado el registro del VDR y del sistema (syslog).</li>
<li>No incluye entre otras cosas el men&uacute; de inicio (bootmenu), interfaz web, servidor FTP, telnet y se usa un busybox m&aacute;s peque&ntilde;o.</li>
</ul>
<p>&nbsp;</p>
<p><a href="/wiki/show/VDR-M7x0/Indice_General">Wiki - Indice General</a></p>