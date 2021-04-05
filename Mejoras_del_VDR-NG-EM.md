## Mejoras del VDR-NG-EM

<h2><b>Introducción</b></h2><p>  El <a href="http://es.wikipedia.org/wiki/Video_Disk_Recorder" target="_blank">VDR</a> es Software Libre y se distribuye bajo la licencia GPL, por lo que tenemos disponible el código fuente y podemos modificarlo y distribuirlo siempre que publiquemos también las modificaciones que hemos realizado. <br> Tiene una base muy sólida y asentada en Internet debido a que se usa en PC's con Linux y existen multitud de parches sobre el código fuente que mejoran y añaden ciertas funcionalidades y en los que está basado (gracias a sus respectivos autores) esta versión denominada VDR-NG Edición Mejorada o VDR-NG-EM.</p>

## Mejoras implementadas en el VDR-NG-EM
#### Estas mejoras corresponden a las versiones VDR-NG-EM 0.1 (20 Mayo 2007) y VDR-NG-EM 0.2 (7 Julio 2007), los cambios de las siguientes versiones pueden ser consultados a través del menú derecho.

<h4><span style="text-decoration: underline;">Generales</span></h4>
<ul>
<li><span style="color: red"></span>Traducidas algunas frases que faltaban en la traducción del VDR.</li>
<li><span style="color: red"></span>Modo de TV: F-BAS y S-Vídeo </li>
<li>Cambio de formato 4:3 y 16:9 automático, detectando el formato en el que emite cada canal. </li>
<li>Selección de menús rápida: Se puede acceder a cualquier opción del menú usando números.           
<ul>
<li>Si el primer dígito está repetido, se espera hasta dos segundos para pulsar el siguiente número.</li>
<li>No importa que la opción no se vea en pantalla, si sabemos el número al que corresponde podemos acceder a ella pulsando su número. </li>
</ul>
</li>
<li>Cambiar posición de los comandos en el menú principal, por ejemplo "Detener grabación" (<span style="color: midnightblue">Configuración -&gt; Menús en pantalla -&gt; Posición comandos menú principal</span>). </li>
<li>Se puede filtrar por canales de TV y radio o todos (<span style="color: midnightblue">Configuración -&gt; Varios -&gt; Filtrar canales</span>). </li>
<li>Desde el menú canales podemos filtrar el tipo de canales a mostrar con            
<ul>
<li> Botón 1: Mostrar todos los canales de TV y radio </li>
<li> Botón 2: Mostrar sólo los canales de TV </li>
<li> Botón 3: Mostrar sólo los canales de radio </li>
<li> Botón 0: Ordenar canales </li>
</ul>
</li>
<li><span style="color: red"></span>Se puede continuar si falla un plugin (<span style="color: midnightblue">Configuración -&gt; Varios -&gt; Detener si un Plugin falla al cargar</span>). </li>
</ul>
<h4><span style="text-decoration: underline;">Reemplazar menús originales con plugins (<span style="color: midnightblue">configurable en las opciones del plugin</span>)</span></h4>
<ul>
<li>Implementado el parche MainMenuHooks 1.0 que permite, a todos los plugins que lo soporten, reemplazar los menús originales de Guía de programación, Canales, Programaciones y Grabaciones por un plugin. </li>
</ul>
<h4><span style="text-decoration: underline;">Aspecto gráfico</span></h4>
<ul>
<li><span style="color: red"></span>Cambiados los caracteres estándar del tema clásico en la reproducción por símbolos. </li>
<li>Añadidos los iconos WarEagle: en el menú Canales se muestran iconos de TV y Radio, en el menú Programaciones las programaciones activas se muestran con un despertador, las que actualmente se están grabando con REC, las nuevas con NUE y diversos iconos más. </li>
</ul>
<blockquote><span style="color: midnightblue">Configurable en Configuración -&gt; Menús en pantalla -&gt; Iconos WarEagle</span> <br></blockquote>
<h4><span style="text-decoration: underline;">Grabaciones</span></h4>
<ul>
<li><span style="color: red"></span>Ordenar grabaciones: Pulsando el número '0' en el menú de grabaciones cambia el tipo de orden mostrado. </li>
<li>Podemos configurar el orden de las grabaciones en           
<ul>
<li><span style="color: midnightblue">Configuración -&gt; Opciones de grabación:&nbsp;</span><span style="color: midnightblue"></span></li>
<li><span style="color: midnightblue">Ordenar grabaciones por</span></li>
<li><span style="color: midnightblue"></span><span style="color: midnightblue">Ordenar dirs antes que grabaciones</span> &nbsp;</li>
</ul>
</li>
</ul>
<ul>
<li><span style="color: red"></span>Renombrar grabaciones: Pulsando el número '8' en el menú de grabaciones o usando el nuevo comando SVDRP añadido "RENR" se pueden editar el nombre, directorio, prioridad y el tiempo de vida de la grabación. </li>
<li> En esta pantalla también se muestra el tamaño total de la grabación y el bitrate estimado. </li>
<li><span style="color: red"></span>Mostrar datos detallados de las grabaciones (<span style="color: midnightblue">Configuración -&gt; Opciones de grabación -&gt; Mostrar fecha/hora/duración de la grabación</span>) </li>
</ul>
<h4><span style="text-decoration: underline;">Edición de grabaciones</span></h4>
<ul>
<li>Modificado el proceso de edición para que la hora de inicio de la grabación editada coincida con la hora de la edición, en vez de usar la misma hora de inicio que la grabación original. </li>
</ul>
<blockquote>Si una grabación empieza a las 19:55 y editando eliminamos los primeros 5 minutos, la hora de inicio de la grabación editada será las 20:00.  <br></blockquote>
<blockquote>Esto permite editar fácilmente una grabación en varios trozos (por ejemplo videoclips musicales), porque cada trozo tendrá una hora de inicio distinta y no sobreescribirá la última parte.<br></blockquote>
<h4><span style="text-decoration: underline;">Programaciones</span></h4>
<ul>
<li> Implementación de comandos de programación a través del archivo timercmds.conf (La sintaxis es idéntica a los archivos reccmds.conf y commands.conf). Se activa desde el menú de programaciones pulsando el número "0". </li>
<li><span style="color: red"></span>El menú Programación de grabaciones muestra información para saber si es posible grabar una programación. </li>
</ul>
<blockquote>La primera columna en la lista de programaciones muestra: <br> ( + ) la grabación se hará sin problemas (suficiente espacio) <br> (+/-) la grabación debe hacerse <br> ( - ) la grabación probablemente fallará (no hay espacio) <br></blockquote>
<blockquote>Los cálculos también tienen en cuenta las programaciones repetidas. <br></blockquote>
<h4><span style="text-decoration: underline;">EPG</span></h4>
<ul>
<li>Mostrar barras de progreso en el menú "Ahora" de la EPG (<span style="color: midnightblue">Configuración -&gt; Guía de programación -&gt; Mostrar barra de progreso</span>). </li>
</ul>
<blockquote>
<p>Cuando vemos la Guía de un canal sin usar el EPGSearch, podemos cambiar al canal anterior (botón 1) y siguiente (botón 3 ).</p>
</blockquote>
<ul>
<li>Eliminar las entradas duplicadas de la EPG, muy útil para cargar datos desde programas externos como xmltv2vdr y epg2vdr en canales que ya tienen su propia información de la EPG. </li>
</ul>
<ul>
<li> Podemos establecer el periodo en minutos para buscar las entradas duplicadas, pudiendo seleccionar si eliminamos la entrada externa o ajustar con los valores que tiene el VDR de la propia EPG o mezclar los datos internos con los externos. </li>
</ul>
<blockquote><span style="color: midnightblue">Configurable en Configuración -&gt; Guía de programación: </span><br><span style="color: midnightblue"> Periodo buscar EPG duplicada(min) </span><br><span style="color: midnightblue"> Entrada EPG duplicada externa </span><br><span style="color: midnightblue"> Mezclar EPG interna y externa </span><br><span style="color: midnightblue"> Desactivar evento VPS en ejecución</span> <br></blockquote>
<h4><span style="text-decoration: underline;">Saltos de tiempo</span></h4>
<ul>
<li> Por defecto, en cualquier VDR podemos hacer los siguientes saltos de tiempo durante una reproducción: </li>
</ul>
<blockquote>
<ul>
<li> Botón rojo: Saltar a un tiempo especificado. </li>
<li> Botón amarillo: Avanzar un minuto. </li>
<li> Botón verde: Rebobinar un minuto. </li>
</ul>
</blockquote>
<ul>
<li> Ahora podemos establecer el número de segundos a saltar con los botones amarillo y verde, incluso saltar otro número de segundos distinto si mantenemos pulsados estos botones. </li>
</ul>
<blockquote>Por ejemplo: saltar 1 minuto al pulsarlo una vez y de 3 en 3 minutos si lo mantenemos pulsado.&nbsp;  <br></blockquote>
<ul>
<li> También se ha añadido un modo "lento" para ver una grabación i-frame a i-frame con los botones 1 (rebobinar) y 3 (avanzar), pero si los mantenemos pulsados haremos saltos progresivos en el tiempo. </li>
</ul>
<blockquote>Por ejemplo: 1 i-frame / 15 i-frames / 30 i-frames / 60 i-frames / 120 i-frames / 240 i-frames / ... <br></blockquote>
<ul>
<li> Ambos métodos son de los más rápidos actualmente para saltarse los anuncios y son configurables en </li>
</ul>
<blockquote><span style="color: midnightblue">Configuración -&gt; Opciones de reproducción: </span><br><span style="color: midnightblue"> Segundos a saltar </span><br><span style="color: midnightblue"> Segundos a saltar(repetición) </span><br><span style="color: midnightblue"> Frames a saltar (repetición)</span> <br></blockquote>
<h4><span style="text-decoration: underline;">Bloqueo parental de contenido</span></h4>
<p>Añadido un completo sistema de seguridad para niños, que permite controlar el acceso a grabaciones, canales, programas de TV, opciones del menú, plugins y scripts shells, pudiendo establecer horarios no permitidos.</p>
<ul>
<li> Dispone de un PIN numérico de hasta 5 dígitos (por defecto es 1984) que puede cambiarse desde la configuración del plugin.</li>
<li> El bloqueo puede activarse en cualquier momento accediendo a la opción del menú "Bloqueo para niños" o también automáticamente después de un tiempo ajustable. </li>
<li> Una grabación protegida es la que tiene el archivo 'protection.fsk', esta protección puede añadirse desde el menú Grabaciones -&gt; Órdenes -&gt; FSK Añadir protección, del mismo modo puede eliminarse usando FSK Borrar protección. </li>
<li> Para la protección de shell scripts se incluye la utilidad fskcheck, que representa un interface shell para el plugin PIN.&nbsp; De esta manera podemos consultar desde un script si está activado el bloqueo para niños. </li>
<li> También se pueden mostrar los mensajes OSD de fskcheck.</li>
</ul>
<p><span style="color: midnightblue">Configurable en Menú -&gt; Bloqueo para niños </span><br><span style="color: midnightblue"> Otras opciones hay que configurarlas desde la configuración del plugin PIN</span>.</p>
<h4><span style="text-decoration: underline;">Apagado</span></h4>
<p>El código fuente para el apagado manual y automático y los inicios automáticos para grabaciones programadas es muy complejo y propenso a errores en el VDR 1.4.x, y en algunas situaciones se comporta de forma extraña, por lo que se ha modificado todo este código y se usa el código re-implementado de la versión VDR 1.5.x Developer.</p>