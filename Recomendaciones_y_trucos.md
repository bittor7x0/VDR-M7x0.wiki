<p><strong><span style="text-decoration: underline;">Instalaci&oacute;n de plugins externos</span></strong><a name="instalar_plugins_externos" title="instalar_plugins_externos"></a></p>
<p>Todos los plugins que no se encuentran por defecto en los firmwares,&nbsp; est&aacute;n contenidos en el fichero VDR-RootFS_y_Plugins_para_el_FW_VDR-NG-EM.zip</p>
<ul>
<li>Bajar el fichero de plugins de <a href="/spaces/VDR-M7x0/documents/tag/VDR-NG-EM" target="_blank" title="Files - VDR-NG-EM">Files - VDR-NG-EM</a></li>
<li>Descomprimir y copiar los ficheros binarios (.bin) a /etc/plugins-lib. </li>
<li>Activar los plugins que queramos &nbsp;desde el Menu Setup. De esta manera indicamos al VDR que active el plugin en el siguiente arranque.</li>
</ul>
<p class="MsoNormal">Notas :</p>
<ul>
<li>Existen algunos plugins para los cuales es necesario disponer de ficheros adicionales para su correcto funcionamiento. En este caso es aconsejable consultar el directorio README para m&aacute;s informaci&oacute;n.</li>
<li>Se aconseja no tener todos los plugins activos a la vez, dado que ralentiza el rendimiento del Gigaset.</li>
<li>Tambi&eacute;n se pueden copiar utilizando el plugin FileBrowser.</li>
</ul>
<p><br /><strong><span style="text-decoration: underline;">Evitar el apagado autom&aacute;tico del VDR</span></strong><a name="apagado_automatico" title="apagado_automatico"></a><br />Por defecto, el VDR se apaga a los 180 minutos de inactividad del sistema, es decir, cuando no existe ning&uacute;n evento, grabaci&oacute;n programada o&nbsp; bot&oacute;n del mando pulsado durante 180 minutos seguidos. Podemos cambiar este comportamiento yendo a Men&uacute;&nbsp; -&gt; Configuraci&oacute;n -&gt; Varios -&gt; Tiempo min. de inactividad (m) y establecemos el valor a 0.<br /><em>Hay que tener en cuenta que si hay un corte de luz y no tenemos configurado que tome la hora de un canal y ese canal sea el de inicio, el sistema no se apagar&aacute;.</em><br /><br /><strong><span style="text-decoration: underline;">Activar el registro (log) en la versi&oacute;n Lite del firmware</span></strong><a name="lite_log" title="lite_log"></a><br />En la versi&oacute;n Lite del firmware, por defecto est&aacute;n desactivados los registros del VDR y del syslog.<br />Para activar el syslog vamos a Men&uacute; -&gt; Configurar Firmware Gigaset 7x0 -&gt; Configuraci&oacute;n general -&gt; Opciones del VDR y cambiamos "-l 0" por "-l 2".<br />Con ese cambio s&oacute;lo se registrar&iacute;an los mensajes del sistema y para obtener los del VDR hay que ir al Men&uacute; -&gt; Configurar Firmware Gigaset 7x0 -&gt; Servicios -&gt; Activar servicio syslog y borramos la palabra <strong><em>NO</em></strong><em>.</em><br />Finalmente apagamos el M7x0 y al iniciarlo otra vez podremos usar el plugin FileBrowser para ver el archivo /var/log/messages con la informaci&oacute;n de registro del sistema y del VDR.</p>
<p><span style="text-decoration: underline;"><strong>Funciones de los botones del mando a distancia para la entrada de texto</strong></span><a name="TeclasDeEdicion" title="TeclasDeEdicion"></a><br />Arriba - S&iacute;mbolo siguiente<br />Abajo - S&iacute;mbolo anterior<br />Izquierda - Retroceder<br />Derecha - Avanzar<br />Ok - Aceptar<br />MENU - Salir del men&uacute;<br />EXIT - Descartar<br />Rojo - ABC/abc<br />Verde - Insertar/Sobrescribir<br />Amarillo - Borrar<br />Teclas del 0..9 - Caracteres num&eacute;ricos y alfab&eacute;ticos<br /><br /><strong><span style="text-decoration: underline;">Configurar la hora para Canarias</span></strong><a name="zona_horaria" title="zona_horaria"></a><br />Es necesario editar el archivo /etc/TZ y dejarlo as&iacute;:<br />WET0WEST,M3.5.0,M10.5.0/03:00:00</p>
<p><span style="text-decoration: underline;"><strong>Como saber que versi&oacute;n de firmware est&aacute; instalada</strong></span><br />1. Entrar por telnet al Gigaset.<br />2. Ejecutar el commando <em>cat /var/log/messages | grep "VDR version" </em><br /><br /><span style="text-decoration: underline;"><strong>Enviar mensajes al televisor</strong></span><br />1. <em>telnet </em>&lt;IP Gigaset&gt; <em>2001</em><br />2. <em>MESG</em> "Texto a mostrar"&nbsp;</p>
<p><span style="text-decoration: underline;"><strong>Instalar el firmware sin desenchufar el equipo</strong></span><a name="Instalar ofi"></a><br />Se puede instalar el firmware en formato ofi, &eacute;ste es un binario que lleva su propio flasher.<br />El archivo open7x0.org-m740.ofi (o el nombre que quieras darle .ofi) deber&aacute; estar en el disco.</p>
<p><span style="text-decoration: underline;"><em>Si ya hay instalado un firmware VDR :</em></span></p>
<p>Desde Telnet:<span style="text-decoration: underline;"><em>&nbsp;</em></span></p>
<p style="padding-left: 30px;">~ # mkdir /rw-flash/SI<br />~ # cp /var/media/USB-HDD-1/open7x0.org-m740.ofi /var/tmp/open7x0.org-m740.ofi<br />~ # chmod 555 /var/tmp/open7x0.org-m740.ofi<br />~ # killall vdr<br />~ # umount /etc<br />~ # /var/tmp/open7x0.org-m740.ofi</p>
<p>Desde el plugin FileBrowser:</p>
<p style="padding-left: 30px;">Buscar el firmware, pulsar <em>Other</em> y elegir <em>Instalar firmware</em></p>
<p><span style="text-decoration: underline;"><em>Si no hay instalado un firmware VDR se realiza desde telnet asi:</em></span></p>
<p>Para firmwares <span style="text-decoration: underline;">Locko</span> matar el proceso wavebox:</p>
<p style="padding-left: 30px;">~ # stop-wbx.sh</p>
<p>Para firmwares <span style="text-decoration: underline;">Lemmi</span> matar el proceso wavebox:</p>
<p style="padding-left: 30px;">~ # kill-wavebox</p>
<p>Una vez matado el wavebox:</p>
<p style="padding-left: 30px;">~ # mkdir /data/SI<br />~ # umount /data<br />~ # cp /var/media/USB-HDD-1/open7x0.org-m740.ofi /var/tmp/open7x0.org-m740.ofi<br />~ # chmod 555 /var/tmp/open7x0.org-m740.ofi<br />~ # /var/tmp/open7x0.org-m740.ofi</p>
<p><br /><strong><span style="text-decoration: underline;">Consejos para un rendimiento &oacute;ptimo en discos duros M7x0<a name="optimizacion de discos"></a></span></strong></p>
<p><em>Introducci&oacute;n</em></p>
<p style="padding-left: 30px;">Uno de los pilares fundamentales del M7x0 es que el disco duro funcione eficientemente, esto que puede parecer obvio no lo es para muchos usuarios o aunque lo sea no saben c&oacute;mo conseguirlo.</p>
<p style="padding-left: 30px;">Siempre se ha dicho que lo mejor es tener una &uacute;nica partici&oacute;n formateada con "mke2fs -j -N 20000 -m 0 /dev/sda1" y hasta ahora puede que funcionara m&aacute;s o menos bien, pero han subido los bitrates de algunas emisiones, queremos hacer m&uacute;ltiples grabaciones y/o reproducir otra a la vez, tenemos errores de disco que s&oacute;lo podemos arreglar en un PC, etc., por lo que el disco duro tiene que ofrecer un mayor rendimiento y hay que diferenciar entre formatear un disco para el PC en el que necesitamos fiabilidad que para un M7x0 en el que anteponemos la rapidez.</p>
<p style="padding-left: 30px;">El objetivo es dar unos cuantos consejos que permitan tener un disco duro (o varios) con el mayor rendimiento posible y que pueda autorepararse en caso de tener errores. Aunque pueden servir para cualquier firmware, est&aacute; enfocado en el VDR porque es el &uacute;nico que permite tener varias carpetas de grabaci&oacute;n (pueden ser particiones o discos duros distintos) y realiza comprobaciones de disco de manera gr&aacute;fica corrigiendo los posibles errores que pudiera haber.</p>
<p style="padding-left: 30px;">Para seguirlo se requieren unos m&iacute;nimos conocimientos sobre particiones y Linux.</p>
<p><em>Consejos</em></p>
<p style="padding-left: 30px;">Los puntos a tener en cuenta son:</p>
<ol>
<li>
<p>Particiones: El disco duro no puede tener particiones mayores de 200 GB. Esto se debe a que si hay errores en el disco y necesitan repararse, el firmware VDR iniciar&aacute; una comprobaci&oacute;n de disco pero si esa partici&oacute;n es superior a 200 GB el Giga se queda sin memoria suficiente dando un error y sale sin reparar nada, por lo que ese disco s&oacute;lo se puede reparar desde un PC, de esta manera el M7x0 ser&aacute; autosuficiente para reparar cualquier error de disco. Si el disco duro es inferior a 200 GB se puede hacer una &uacute;nica partici&oacute;n, pero si supera los 200 GB es necesario hacer tantas particiones de 200 GB (m&aacute;ximo) como sea necesario, si por ejemplo es de 250 GB se pueden hacer 2 de 125 GB. Las particiones se pueden hacer con cualquier programa, por ejemplo con el fdisk de Linux.</p>
</li>
<li>
<p>Formateo: Las particiones tienen que estar formateadas en ext2, cualquier otro sistema de archivos queda descartado, el rendimiento del FAT32 es p&eacute;simo y el ext3 es m&aacute;s lento que ext2 debido a que tiene que administrar el journaling y en discos duros USB es muy raro hacer uso de &eacute;l.<br />Existen optimizaciones para acelerar el ext3 que se basan en hacer menos fiable el tipo de journaling, pero para hacer eso es mejor no usarlo tal y como hace el ext2.<br />Adem&aacute;s es necesario formatearlo con unos par&aacute;metros en concreto y cualquier cambio en los mismos puede hacer que baje el rendimiento.<br />Este es el paso m&aacute;s importante y hay que entender que no s&oacute;lo es necesario tener el disco duro en ext2, sino que tiene que formatearse correctamente pensando en el M7x0 y que otras formas de hacerlo no ser&aacute;n tan &oacute;ptimas.</p>
<p>Los par&aacute;metros para formatearlo correctamente son:<br /><em>mke2fs -b 4096 -i 65536 -I 128 -m 1 /dev/sda1</em><br />De esta forma los bloques e inodos no se tienen que calcular y ser&aacute;n los establecidos (-b 4096 -i 65536).<br />Tambi&eacute;n reservamos el 1% del espacio del disco (-m 1) para evitar la fragmentaci&oacute;n del mismo.<br />Es importante el par&aacute;metro -I 128, si el tama&ntilde;o de i-nodo es mayor el kernel 2.4 del giga no lo soporta.<br />Ejecutamos el mismo comando en el resto de particiones (si las tuvi&eacute;ramos).</p>
</li>
<li>
<p>Comprobaciones: Tiene que hacerse una comprobaci&oacute;n de disco al menos 1 vez al mes, as&iacute; nos aseguramos que el disco duro est&aacute; en perfectas condiciones para seguir trabajando.<br />Tambi&eacute;n forzamos a que no tenga en cuenta el n&uacute;mero de montados para comprobar el disco.<br />De paso le ponemos un nombre a las particiones (recomiendo llamarlas vdr1, vdr2, vdr3, ..., por facilidad a la hora de configurarlas despu&eacute;s):<br />Para hacer esto, ejecutamos:<br /><em>tune2fs -i 1m -c 0 -L vdr1 /dev/sda1</em></p>
</li>
<li>
<p>Optimizaciones: En contra de lo que todos podemos pensar, un disco duro reci&eacute;n particionado y formateado en ext2 no est&aacute; en su estado m&aacute;s &oacute;ptimo.<br />Para comprobarlo, ejecutamos en todas las particiones:<br /><em>e2fsck -fD /dev/sda1</em><br />y veremos como se modifican las tablas de particiones.<br />Este comando ser&aacute; necesario ejecutarlo de vez en cuando seg&uacute;n el uso que hagamos de los discos, lo llenos que est&eacute;n, etc.</p>
</li>
</ol>
<p>Ahora ya tenemos un disco duro que dar&aacute; lo m&aacute;ximo de s&iacute; en un M7x0.</p>
<p>Finalmente, tendr&iacute;amos que configurar las nuevas particiones en el directorio de grabaci&oacute;n.<br />Podemos ir a <span style="text-decoration: underline;">Men&uacute;</span> -&gt; <span style="text-decoration: underline;">Configuraci&oacute;n de directorios</span> -&gt; <span style="text-decoration: underline;">Directorio de grabaciones</span> y escribir por ejemplo "<em>/media/vdr1 /media/vdr2 /media/vdr3 /media/vdr4</em>" (rutas separadas por <em>espacios</em> y si en la ruta original hubiera alg&uacute;n espacio se admiten enlaces simb&oacute;licos) o editar el archivo <em>/etc/rc.local.conf</em> y establecer el par&aacute;metro <em>vdr_videodirs="/media/vdr1 /media/vdr2 /media/vdr3 /media/vdr4"</em></p>
<p>La soluci&oacute;n definitiva para obtener el m&aacute;ximo rendimiento posible ser&iacute;a a&ntilde;adir otro disco duro o tantos como se desee.</p>
<p>Esta lista est&aacute; abierta a nuevos consejos que quer&aacute;is a&ntilde;adir y para cualquier tipo de duda, s&oacute;lo ten&eacute;is que preguntarla en el <a href="http://vdr-m7x0.foroactivo.com.es/manuales-y-otros-documentos-de-ayuda-f7/consejos-para-un-rendimiento-optimo-en-discos-duros-m7x0-t181.htm?sid=f013418ec9eda9173ae7242688c440f3">Foro</a>.</p>
<p>&nbsp;</p>
<p><span style="text-decoration: underline;"><strong>Personalizar el men&uacute;</strong></span><a name="personalizar_menu" title="personalizar_menu"></a></p>
<p>El men&uacute; del VDR se puede personalizar mediante el archivo: /etc/vdr/plugins/MainMenu.conf<br />Ese archivo se crea autom&aacute;ticamente si no existe en el arranque del firmware.<br />Si se activa alg&uacute;n plugin posteriormente, hay que recrear el men&uacute; para que aparezcan dentro de su submen&uacute; correspondiente. Esto se puede hacer desde el men&uacute; de &oacute;rdenes (dentro del men&uacute; Configuraci&oacute;n).</p>
<p>El men&uacute; predeterminado que crea el VDR es el siguiente:</p>
<pre>0::Schedule<br />0::Timers<br />0::Recordings<br />0:1:Plugins<br />0:2:Configuraci&oacute;n<br />2::Channels<br />2::Setup<br />2::setup<br />2::Commands<br /><br /><em>Despu&eacute;s se a&ntilde;aden los plugins como 1::&lt;plugin&gt;, quedando en el submen&uacute; Plugins.</em></pre>
<p>Cada l&iacute;nea es una entrada del men&uacute; y tiene tres par&aacute;metros, separados por el car&aacute;cter "dos puntos":</p>
<ul>
<li>El primer n&uacute;mero es el identificador del men&uacute; en el que aparecer&aacute; la entrada. 0 se corresponde con el men&uacute; principal, el que se muestra nada m&aacute;s pulsar el bot&oacute;n Men&uacute; del mando.</li>
<li>El segundo n&uacute;mero identifica el contenido de la entrada. Puede ser otro identificador interno de men&uacute;, lo que har&aacute; que se muestre un "submen&uacute;" al seleccionar esa entrada. Si el valor es 0 o no se incluye, se tratar&aacute; de una acci&oacute;n directa (no se muestra ning&uacute;n nuevo submen&uacute;). Puede ser una acci&oacute;n interna del VDR (como la lista de canales) o un plugin.</li>
<li>El tercer par&aacute;metro es el nombre. En el caso de un submen&uacute;, es el nombre que aparecer&aacute; en pantalla. Si es una acci&oacute;n directa, ser&aacute; el identificador de la acci&oacute;n interna del VDR o el nombre del plugin. Generalmente, las acciones internas empiezan por may&uacute;scula y los plugins se escriben con min&uacute;sculas.</li>
</ul>
<p>El orden de los elementos en el archivo determina el orden en pantalla.<br />NOTA: "setup", en min&uacute;sculas, es el plugin setup, que aparece en el men&uacute; como "Configuraci&oacute;n del firmware".</p>
<p>Lista de acciones internas:</p>
<ul>
<li><strong>Schedule</strong>: Gu&iacute;a de programaci&oacute;n</li>
<li><strong>Timers</strong>: Grabaciones pendientes o programadas</li>
<li><strong>Recordings</strong>: Grabaciones realizadas</li>
<li><strong>Channels</strong>: Lista de canales</li>
<li><strong>Setup</strong>: Men&uacute; de configuraci&oacute;n del VDR</li>
<li><strong>Commands</strong>: &Oacute;rdenes, comandos preestablecidos</li>
</ul>
<p>&nbsp;</p>
<p><span style="text-decoration: underline;"><strong>Configuraci&oacute;n de EPGsearch para env&iacute;o de correos en caso de conflicto</strong></span></p>
<p>Para configurar el env&iacute;o de correos electr&oacute;nicos en el caso de que haya conflictos de programaci&oacute;n (tambi&eacute;n se puede habilitar para hacerlo en las programaciones creadas) tendremos que seguir los siguientes pasos:</p>
<p><strong>1.-</strong> En la configuraci&oacute;n del plugin (desde la propia televisi&oacute;n) tenemos que habilitar las notificiaciones por conflicto y si nos interesa por b&uacute;squeda, indicando la direcci&oacute;n de correo a la cual queremos enviar estos correos y el m&eacute;todo de envio es <strong>sendmail</strong></p>
<p><strong>2.-</strong> Configurar el fichero /etc/ssmtp/revaliases (por telnet) de la siguiente manera:</p>
<p><em>root:correo@dominio.com:smtp.dominio.com</em></p>
<p>Donde correo@dominio.com es el correo desde el que vamos a enviar y smtp.dominio.com es nuestro servidor smtp (el que nos asigne el proveedor)</p>
<p><strong>3.-</strong> Configurar el fichero /etc/ssmpt/ssmtp.conf (por telnet) de la siguiente manera:</p>
<p>root=postmaster</p>
<p>mailhub=smtp.dominio.com:25 (si no funciona con 25, usar el 587)</p>
<p>AuthUser=usuario del buz&oacute;n<br />AuthPass=password del buz&oacute;n</p>
<p>hostname=m740av.dominio.com (yo lo he puesto as&iacute; para evitar problemas en los nombres de envio)</p>
<p><strong>Si tenemos problemas de envio porque nuestro proveedor pide, a parte del usuario y contrase&ntilde;a, nuestra direcci&oacute;n de correo para autenticar, modificar en el mismo fichero ssmtp.conf</strong></p>
<p>La linea FromLineOverride=YES dejarla a #FromLineOverride=YES (poner una # delante), y luego crear una linea como esta:</p>
<p>root=correo@dominio.com</p>
<p>Con estas 2 modificaciones obligamos a decirle que enviamos desde esa misma cuenta.</p>
<p><strong><br /></strong></p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p><a href="/wiki/show/VDR-M7x0/Indice_General">Wiki - Indice General</a>&nbsp;</p>