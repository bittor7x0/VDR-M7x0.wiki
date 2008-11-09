<p>&nbsp;<span style="font-size: small;">En construcci&oacute;n. </span>Est&aacute;s invitado a a&ntilde;adir nuevas secciones o completar la informaci&oacute;n.</p>
<h1>Instalaci&oacute;n desde Windows</h1>
<p><a href="/wiki/show/VDR-M7x0/Instalaci%C3%B3n_del_VDR-NG-EM#instalacion_windows">Manual de instalaci&oacute;n para Windows</a></p>
<h1>Instalaci&oacute;n desde Linux</h1>
<p><a href="/wiki/show/VDR-M7x0/Instalaci%C3%B3n_del_VDR-NG-EM#instalacion_linux">Manual de instalaci&oacute;n para Linux </a></p>
<h1>Ficheros de configuraci&oacute;n del VDR<br /></h1>
<p>A continuaci&oacute;n se muestra una lista con los ficheros de configuraci&oacute;n del VDR. Es interesante conocerlos, puesto que cuando tengamos planeado hacer una nueva instalaci&oacute;n, podemos hacer una copia de seguridad de dichos ficheros, y restaurarla despu&eacute;s de la instalaci&oacute;n. De esta forma no perderemos nuestra configuraci&oacute;n favorita del equipo, y no tendremos que navegar por los men&uacute;s del VDR para configurar nuestras opciones preferidas.</p>
<p>Incluso, en el momento de la descarga mediante el builder, cuando dice</p>
<p>"Now, you have the time to edit additional files in:<br />temp/rootfs_dir_m740_pro/etc (o temp/rootfs_dir_m740_lite/etc si has seleccionado la versi&oacute;n lite)<br />Please use a unix compatible editor, don't use notepad!"</p>
<p>Se pueden copiar todos esos ficheros de configuraci&oacute;n, y cuando arranque nuestro nuestra nueva instalaci&oacute;n, ya lo tendremos perfectamente configurado.</p>
<p>Los ficheros son:</p>
<ul>
<li>&nbsp;/etc/vdr/*.conf (todos los .conf del directorio /etc/vdr/, aqu&iacute; se incluyen ficheros como el channels.conf (canales sintonizados) y el timers.conf (todas las grabaciones programadas))</li>
<li>/etc/vdr/plugins/*&nbsp; (Aqu&iacute; se encuentran todos los ficheros de configuraci&oacute;n de los plugins)</li>
<li>/etc/rc.local.conf (configuraci&oacute;n del firmware)</li>
<li>/etc/resolv.conf (Contiene el nameserver de la red local)</li>
<li>/etc/rc.conf</li>
<li>/etc/webif.conf (Configuraci&oacute;n de idioma del servidor web) </li>
<li>/etc/fstab (Si tienes unidades mapeadas en RED)</li>
<li>... <span style="color: #ff0000;">Pendiente de terminar la lista</span></li>
</ul>
<p>En la versi&oacute;n unstable la copia de seguridad se puede hacer desde el propio VDR: ver <a href="#configuracion">Qu&eacute; hay que guardar para que al actualizar el firmware no perdamos las configuraciones, programaci&oacute;n de grabaciones, canales, etc.</a></p>
<h1>Despu&eacute;s de instalar/actualizar el firmware la pantalla se queda en negro y no responde al mando</h1>
<p>Tienes que hacer un Factory Reset. Hay varias formas de hacerlo:</p>
<ol>
<li>Desde el menu de los 4-Enchufazos: a) hacer los 4 enchufados b) Elegir opci&oacute;n "Factory Reset" c) opci&oacute;n "Reboot". </li>
<li>Entrar por telnet y crear el directorio "/rw-flash/SI" teniendo en cuenta las may&uacute;sculas del SI y despu&eacute;s reinicias</li>
<li>Como la forma 2, pero creando el directorio desde el plugin FileBrowser </li>
</ol>
<h1>Sintonizaci&oacute;n de canales <a name="Sintonizar_Canales" title="Sintonizar_Canales"></a></h1>
<p>Disponemos de dos m&eacute;todos para la sintonizaci&oacute;n de canales :</p>
<ol>
<li>B&uacute;squeda autom&aacute;tica de canales</li>
</ol>
<blockquote>Hay que tener activado/instalado el plugin "Buscar Canales" (normalmente est&aacute; instalado por defecto). Ver como <a href="/wiki/edit/VDR-M7x0/FAQ#activacion_plugins">Activar/Desactivar Plugins</a> .</blockquote>
<blockquote>
<p>Ir a Menu/Buscar Canales</p>
<blockquote><em>Actualizar Canales: Si</em><br /><em>Fuente: DVB: Elegir Tuner-1 o Tuner-2</em><br /><em>B&uacute;sq. Detallada: Normalmente no</em><br /><em>Modo B&uacute;squeda: Normalmente autom&aacute;tica</em><br /></blockquote>
<p>Pulsar bot&oacute;n rojo para iniciar</p>
</blockquote>
<p>&nbsp;&nbsp;&nbsp; 2. Seleccionar la lista de canales correspondiente a tu ciudad (Plugin lista de canales)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Menu-Lista de canales.</p>
<p>Nota: Si se han buscado los canales (B&uacute;squeda Autom&aacute;tica) y no se ven algunos de los canales correspondientes a tu zona (consultar <a href="http://www.tdt1.com" target="_blank">www.tdt1.com</a> ), muy probablemente exista un problema con la recepci&oacute;n de se&ntilde;al en el edificio.</p>
<h1>Incorporar disco externo</h1>
<p>Necesitas un disco duro compatible (USB 2.0, autoalimentado) formateado preferentemente en EXT2 o EXT3. Tambi&eacute;n admitir&iacute;a el formato FAT32.</p>
<p>Procedimiento para incorporar el disco duro:</p>
<ol>
<li>Enchufarlo al Gigaset</li>
<li>Una vez arrancado VDR, hemos de saber el nombre de la etiqueta de nuestro disco duro. Podremos saberlo viendo el nombre de la carpeta que aparezca en la ruta "/media/--nombre de tu disco duro---". Si el disco no tiene etiqueta se aparecer&aacute; como /media/disk-volume-0. Para observar esto, podemos entrar por telnet, o utilizar el plugin "filebrowser" y verlo con el mando del Giga. Nota: Linux utiliza la denominaci&oacute;n propia de los dispositivos SCSI (sda1, sdb3, etc&hellip;) para conocer los discos de tipo USB (pendrives) y a los discos duros SATA (serial ATA).</li>
<li>Ya conocemos el nombre de la etiqueta de nuestro disco: Procedemos a configurar la carpeta de grabaci&oacute;n, indicando la ruta exacta del disco duro (respetando may&uacute;sculas): Configurar firmware m7x0 -&gt; Configuraci&oacute;n de directorios... -&gt; Directorio de grabaciones</li>
</ol>
<h1>Formatear disco ext2/ext3/fat</h1>
<p>Hay varios procedimientos: 1. Con el PC conectado al Giga por telnet, 2. con el PC desde linux por comandos, 3. con el PC desde linux con un gestor de particiones gr&aacute;fico.</p>
<p>1.</p>
<p>2. Con el PC desde Linux por comandos, ejecuta como root el comando</p>
<blockquote>
<p># tune2fs -i 65536 -m 0 /dev/sda1</p>
<p>Suponiendo que el disco se encuentre en /dev/sda y sea la primera partici&oacute;n la que queremos formatear /dev/sda1.<br />Si deseas activar la opci&oacute;n journaling (ext3) hay que incluir la opci&oacute;n -f. Sin enbargo, el journaling no es muy necesario en discos duros usb porque raramente van a tener que echar mano de &eacute;l y se pierde un poco de rendimiento.</p>
</blockquote>
<p>3. Con el PC desde linux con gestor de particiones gr&aacute;fico: Podemos usar gparted (Ubuntu) y desde &eacute;ste, formatear nuestro disco duro en EXT2 o EXT3. Para ello, el mejor procedimiento ser&iacute;a: a) conectar el disco duro, b) desmontarlo (si se ha montado), c) iniciar gparted, d) BORRAR todo lo que haya; la tabla de partici&oacute;n, todo, e) CREAR una tabla nueva de particiones, f) CREAR una partici&oacute;n (o varias, seg&uacute;n preferencias) nueva, g) FORMATEAR la partici&oacute;n en EXT2 o EXT3, h) darle a APLICAR CAMBIOS. Una vez aplicados los cambios, ya tendremos el disco preparado en formato linux para usarse con el Giga.</p>
<p>Para completar la informaci&oacute;n puedes consultar este manual en el foro: <a href="http://vdr-m7x0.foroactivo.com.es/manuales-y-otros-documentos-de-ayuda-f7/consejos-para-un-rendimiento-optimo-en-discos-duros-m7x0-t181.htm" target="_blank">Consejos para un rendimiento &oacute;ptimo en discos duros M7x0</a></p>
<h1>Hacer que el disco externo se detenga pasado un tiempo sin funcionar</h1>
<p>Configurar firmware m7x0 &gt; Configuraci&oacute;n de discos USB &gt;</p>
<ul>
<li> Dispositivo a parar (por ejemplo, /dev/sda)</li>
<li>Tiempo de inactividad (Tiempo de inactividad para detener el disco duro USB)</li>
</ul>
<p>&nbsp;</p>
<h1>Realizar una grabaci&oacute;n inmediata</h1>
<p>Mientras ves el canal donde quieres realizar la grabaci&oacute;n, pulsa el bot&oacute;n rojo del mando. Pasar&aacute;s a la pantalla "Modificar programaci&oacute;n". Para terminar y que comience la grabaci&oacute;n pulsa [OK]. Por defecto asumir&aacute; lo siguiente:</p>
<ul>
<li>La duraci&oacute;n ser&aacute; la que est&eacute; establecida en la EPG para ese programa + la guarda final que se haya configurado. </li>
<li>El t&iacute;tulo de la programaci&oacute;n lo tomar&aacute; de la EPG. Si no existe EPG ser&aacute; el nombre del canal</li>
</ul>
<p>Otra opci&oacute;n, es pulsar "Men&uacute;" y el bot&oacute;n rojo. De este modo se crear&aacute; una grabaci&oacute;n inmediata del mismo tipo a la que se crear&iacute;a si pausamos la TV en directo. Esta grabaci&oacute;n ser&aacute; de 180 minutos o de otra duraci&oacute;n, seg&uacute;n se haya configurado. El nombre de esta grabaci&oacute;n lo tomar&aacute; de la EPG y estar&aacute; precedido del s&iacute;mbolo "@". Si no hay datos en la EPG, el nombre ser&aacute; el del canal, tambi&eacute;n precedido por el s&iacute;mbolo "@".</p>
<h1>Programar una grabaci&oacute;n a trav&eacute;s de la EPG</h1>
<p>Desde la EPG es muy sencillo realizar una grabaci&oacute;n. Basta con ir al programa que deseamos grabar, y pulsar el bot&oacute;n rojo del mando a distancia. De esta forma entramos en el men&uacute; de programar grabaciones, y por defecto, ya nos ha incluido todos los par&aacute;metros necesarios para grabar el programa seleccionado: fecha, hora de inicio y final, nombre de la grabaci&oacute;n, etc. Pulsamos OK, y la grabaci&oacute;n quedar&aacute; programada.</p>
<p>Si lo que deseamos es realizar de esta forma una grabaci&oacute;n peri&oacute;dica, basta con indicar los d&iacute;as de la semana que queremos que se realice la grabaci&oacute;n en el campo "D&iacute;a", tal y como se explica en "<a href="/wiki/show/VDR-M7x0/FAQ#grabacion_periodica">Programar una grabaci&oacute;n peri&oacute;dica (serie)</a> "</p>
<h1>Programar una grabaci&oacute;n manualmente</h1>
<p>Men&uacute; / 3 - Programar Grabaciones / Bot&oacute;n verde [Nuevo]</p>
<p>Desde esta misma pantalla puedes Activar, Desactivar y Borrar una grabaci&oacute;n.</p>
<h1><a name="grabacion_periodica" title="grabacion_periodica"></a>Programar una grabaci&oacute;n peri&oacute;dica (serie)</h1>
<p>Entrar en el men&uacute; de Programar Grabaciones de cualquiera de las formas que se explica en esta FAQ y en el campo D&iacute;a (pulsando la tecla del 0), con tecla izquierda/derecha elegir la opci&oacute;n deseada. Ejemplos:</p>
<ul>
<li>-----SD Para grabar a la hora indicada todos los s&aacute;bados y domingos</li>
<li>-----S- Grabar&aacute; todos los s&aacute;bados</li>
<li>LMXJVSD Grabar&aacute; todos los d&iacute;as de la semana </li>
</ul>
<p>A continuaci&oacute;n se explica con un poco m&aacute;s de detalle como realizar esta tarea de programaci&oacute;n semanal. Supongamos que hoy es martes, 23/9/2008</p>
<p>Cuando, por ejemplo,&nbsp;le das&nbsp;a grabar desde la EPG te programa una grabaci&oacute;n para el d&iacute;a 2008-09-23 Mar<br />En el campo d&iacute;a, si le pulsas a la tecla derecha (&gt;) cambia la programaci&oacute;n a ma&ntilde;ana d&iacute;a 2008-09-24 Mie, y va aumentando un d&iacute;a por cada pulsaci&oacute;n.<br />Si vuelves al d&iacute;a de hoy 2008-09-23 Mar y vas pulsando la tecla izquierda hace la siguiente secuencia:<br />&lt; -----SD<br />&lt; LMXJVSD<br />&lt; LMXJVS-<br />&lt; LMXJV--<br />&lt; ------D<br />&lt; -----S-<br />&lt; ----V--<br />&lt; ---J---<br />&lt; --X----<br />&lt; -M-----<br />&lt; L------<br />&lt; Y vuelta a empezar<br />Obviamente, en cualquier punto de la secuencia con la tecla derecha, cambia en orden inverso.<br /><br />En cualquier momento de la secuencia anterior (cuando est&aacute;s programando L, M, X, ...) las teclas num&eacute;ricas hacen la siguiente funci&oacute;n:<br />Teclas del 1 al 7: cambia el estado del d&iacute;a de la semana correspondiente (1 lunes, 2 martes, ...), es decir si est&aacute; marcado lo desmarca, y si est&aacute; desmarcado lo marca.<br />La tecla 0 vuelve a programar para la fecha de hoy: 2008-09-23 Mar.</p>
<p>Estando la programaci&oacute;n&nbsp;en la fecha de hoy, 2008-09-23 Mar, la tecla 0 programa la grabaci&oacute;n para los martes (-M-----), porque hoy es martes, o el d&iacute;a de la semana que corresponda. El resto de las teclas num&eacute;ricas, estando en una fecha concreta, 2008-09-23 Mar, no hacen nada. Hay que estar en el modo de programaci&oacute;n semanal para que realicen su funci&oacute;n.</p>
<h1>Programar utilizando la b&uacute;squeda autom&aacute;tica</h1>
<p>La forma recomendada (f&aacute;cil) es desde la EPG pulsar '4'. Nos mostrar&aacute; la pantalla de "Editar b&uacute;squeda". El campo "Editar palabra" estar&aacute; informado de la EPG. Normalmente es suficiente, pero puedes modificarlo.</p>
<p>Otra forma de acceder es: Men&uacute; / Buscar / Bot&oacute;n verde [Nuevo]</p>
<h1>Pausar un programa en directo (timeshift)</h1>
<p>Para pausar un programa en directo basta con pulsar la tecla "pause" del mando a distancia. De esta forma comenzar&aacute; una grabaci&oacute;n del programa actual que se est&aacute; viendo, al mismo tiempo comenzar&aacute; la reproducci&oacute;n de dicha grabaci&oacute;n, y har&aacute; una pausa de la grabaci&oacute;n. A partir de ese momento se pueden utilizar los controles habituales de avance, rebobinado, pausa, etc. sobre la grabaci&oacute;n realizada.</p>
<p>En cualquier momento se puede detener la grabaci&oacute;n. Para ello basta con salir de la reproducci&oacute;n mediante los botones "exit" o "stop", ir al men&uacute; principal donde aparece una opci&oacute;n al principio de todo denominada "detener grabaci&oacute;n en curso".&nbsp;</p>
<p>La grabaci&oacute;n realizada se guarda en la carpeta de grabaciones, y se identifica mediante el s&iacute;mbolo @ seguido del nombre. Como nombre le asigna el nombre del programa que aparece en la EPG.&nbsp;</p>
<p>Por defecto la grabaci&oacute;n es de 180 minutos. Dicho valor se puede cambiar en las opciones del VDR.&nbsp;</p>
<p>En realidad esto no es exactamente un timeshift, tal y como se entiende habitualmente, puesto que no est&aacute; grabando continuamente, solamente cuando se pulsa la tecla "pause", y por tanto, si no se ha realizado dicha acci&oacute;n previamente, no se puede rebobinar.</p>
<h1>Reproducir una grabaci&oacute;n</h1>
<ol>
<li>Men&uacute; / Grabaciones / [OK] sobre la que quieras ver</li>
<li>Mientras ves un canal, pulsar bot&oacute;n azul para entrar en la pantalla de grabaciones. Continuar igual que en el punto 1 </li>
</ol>
<p>Si hemos estado viendo una grabaci&oacute;n, y hemos salido con el bot&oacute;n EXIT, es posible continuar vi&eacute;ndola en el punto donde se dej&oacute; sin entrar en el men&uacute; de grabaciones. Simplemente se pulsa MENU y el BOT&Oacute;N AZUL (continuar), y proceder&aacute; a la reproducci&oacute;n de la &uacute;ltima grabaci&oacute;n vista.</p>
<h1>Editar grabaciones efectuadas</h1>
<p>La edici&oacute;n se realiza mientras est&aacute;s viendo la grabaci&oacute;n.<br />Pulsando la tecla "0" se inserta una marca de edici&oacute;n. Aparece una barra en la parte inferior, donde ir&aacute;s viendo las marcas insertadas mediante un peque&ntilde;o tri&aacute;ngulo, y ver&aacute;s marcado tambi&eacute;n las partes eliminadas y las que no se eliminan. Puedes insertar tantas marcas de edici&oacute;n como sean necesarias. El sistema de edici&oacute;n sigue el algoritmo siguiente:</p>
<ol>
<li>Elimina el trozo de grabaci&oacute;n desde el comienzo hasta la primera marca de edici&oacute;n.</li>
<li>Conserva desde la primera marca de edici&oacute;n hasta la segunda.</li>
<li>Elimina desde la segunda hasta la tercera.</li>
<li>Conserva desde la tercera hasta la cuarta.</li>
<li>&nbsp;Y as&iacute; sucesivamente.</li>
<li>&nbsp;Finalmente<ol>
<li>Si la &uacute;ltima marca es un n&uacute;mero impar, conserva desde dicha marca hasta el final de la grabaci&oacute;n.</li>
<li>Si la &uacute;ltima marca es un n&uacute;mero par, elimina desde dicha marca hasta el final.</li>
</ol></li>
</ol>
<p>Esto es m&aacute;s f&aacute;cil de hacer que de explicar. Adem&aacute;s, ir&aacute;s viendo en la parte inferior unas marcas que te indican qu&eacute; partes se conservan y cu&aacute;les se eliminan.<br />Con "4" y "6" se mueven las marcas de edici&oacute;n hacia atr&aacute;s y hacia delante.<br />con "7" y "9" se salta a la marca de edici&oacute;n anterior y posterior.<br />"2" comienza el proceso de edici&oacute;n.<br />La grabaci&oacute;n editada tendr&aacute; el mismo nombre que la original, precedida del s&iacute;mbolo %.<br />Durante el proceso de edici&oacute;n aparecer&aacute; una opci&oacute;n en el men&uacute; principal denominada "Detener proceso de edici&oacute;n", o algo parecido, cuya funci&oacute;n es obvia.<br />Cuidado al realizar una edici&oacute;n mientras se est&aacute; realizando una grabaci&oacute;n: yo lo hice una vez as&iacute;, y la grabaci&oacute;n que estaba realizando en ese momento estaba pixelada. En las &uacute;ltimas versiones de vdr-ng-em creo que le han disminuido la prioridad al proceso de edici&oacute;n, y puede que eso no pase. &nbsp;</p>
<h1>Ordenar las grabaciones en carpetas</h1>
<h1>Activar/Desactivar plugins<a name="activacion_plugins" title="activacion_plugins"></a></h1>
<p>Configurar firmware m7x0 -&gt; Gestionar plugins -&gt; alternar entre s&iacute; (activar) y no (desactivar) en la lista de plugins&nbsp;</p>
<p>Reiniciar para aplicar los cambios.</p>
<h1>Apagado r&aacute;pido y completo</h1>
<p>Configuraci&oacute;n -&gt; DVB -&gt; Apagado r&aacute;pido -&gt; s&iacute; | no&nbsp;</p>
<h1>Configurar la red</h1>
<p>Configurar firmware m7x0 -&gt; Configuraci&oacute;n de red</p>
<h1>Utilizar la web para acceder al giga</h1>
<p>Existen dos opciones. Una es el servidor web embebido en el m7x0, pensado para dar la m&aacute;xima funcionalidad en el m&iacute;nimo espacio y consumiendo los m&iacute;nimos recursos. Lo puedes activar as&iacute; en la versi&oacute;n Pro:</p>
<p>Configurar firmware m7x0 -&gt; Servicios -&gt; Iniciar interfaz web</p>
<p>Para acceder dirige un navegador a http://IP_del_m7x0</p>
<p>&nbsp;La otra opci&oacute;n, mucho m&aacute;s potente, es el VDRAdmin (o el <a href="http://andreas.vdr-developer.org/vdradmin-am/index.html" target="_blank">VDRAdmin-AM</a>) que se ejecuta en un PC y se conecta al Gigaset por red. Para saber m&aacute;s visita nuestra p&aacute;gina <a href="/wiki/show/VDR-M7x0/VDRAdmin-AM">VDRAdmin-AM</a>.</p>
<h1>Acceso por telnet</h1>
<p>Para acceder por telnet al giga, basta con ejecutar "telnet IP_giga" desde el s&iacute;mbolo del sistema en Windows, o desde una terminal en Linux, siendo IP_giga la direcci&oacute;n IP que le hemos asignado al giga en el proceso de instalaci&oacute;n. Como nombre de usuario debemos de poner "root" y como password "l1nux" (ojo, linux cambiando la "i" por un "1").</p>
<p>Una vez hemos accedido por Telnet, podemos ejecutar cualquier comando del sistema.</p>
<p>Si eres usuario de Windows, puede ser m&aacute;s c&oacute;modo utilizar un programa cliente de Telnet, como por ejemplo <a href="http://www.chiark.greenend.org.uk/~sgtatham/putty/" title="PuTTY">PuTTY</a>. En este caso hay que darle tambi&eacute;n la direcci&oacute;n IP del giga, y el mismo nombre de usuario y contrase&ntilde;a.</p>
<p><img src="/spaces/VDR-M7x0/documents/cswgZWuBqr3AZYab7jnrAJ/download/putty.jpg" border="0" alt="Ejemplo programa PuTTY" width="456" height="442" /></p>
<p>Al ejecutar el programa PuTTY hay que ir con cuidado de seleccionar "Connection type:" Telnet, puesto que por defecto aparece seleccionada la opci&oacute;n SSH.</p>
<h1>Acceso por ftp</h1>
<p>Semejante al acceso telnet. Desde consola <em>ftp ip_m7x0</em>, usuario: root, contrase&ntilde;a: l1nux. Tambi&eacute;n podemos usar un navegador web introduciendo ftp://ip_m7x0 o un programa especializado en FTP.</p>
<h1>Ver los canales de TDT desde el PC</h1>
<p>Para poder ver la TDT c&oacute;modamente desde el navegador del PC o incluso por Internet.</p>
<ol>
<li>Instalar el VLC en el PC activando el plugin (c&oacute;dec) para el navegador, IE o Mozilla seg&uacute;n corresponda. &gt;&gt; <a href="http://www.videolan.org/vlc/" target="_blank">VLC Download</a> &lt;&lt;</li>
<li>Activar el plugin streamdev-server en el Gigaset.</li>
<li>Asegurarse de no tener ning&uacute;n elemento que pudiera bloquear el stream, como puede ser Firewalls o el bloqueador ventanas emergentes del navegador.</li>
<li>Pemititir el rango de IPs de origen del stream. Editando el fichero /etc/vdr/plugins/streamdevhosts.conf. </li>
</ol>
<blockquote><dl class="codebox"><dd># streamdevhosts&nbsp; This file describes a number of host addresses that<br />#&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; are allowed to connect to the streamdev server running<br />#&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; with the Video Disk Recorder (VDR) on this system.<br /># Syntax:<br />#&nbsp; <br /># IP-Address[/Netmask] (Notacion "Cisco") </dd><dd>#<br />127.0.0.1&nbsp; &nbsp; &nbsp; &nbsp; # always accept localhost (Obligatorio)<br />#10.0.0.0/8&nbsp; &nbsp; &nbsp; # the private class A net<br />#172.16.0.0/12&nbsp;&nbsp; # all 16 private class B nets<br />#169.254.0.0/16&nbsp; # link local adresses (private)<br />#0.0.0.0/0&nbsp; &nbsp; &nbsp;&nbsp; # any host on any net (Cuidadin)<br />192.168.1.0/24&nbsp;&nbsp; # all 256 private class C nets (Mi Subnet)</dd></dl></blockquote>
<p>&nbsp;&nbsp;&nbsp; 5. Acceder a la interfaz web del gigaset mediante el navegador http://&lt;ip del gigaset&gt;</p>
<p>Nota: Actualmente el plugin no soporta hacer stream de las grabaciones que tengamos realizadas, pero s&iacute; se puede (en el caso que tengamos dos gigasets), hacer streaming entre dos VDRs.</p>
<h1>Ventajas de acceder con Linux</h1>
<h1>Actualizar el firmware</h1>
<p>La manera m&aacute;s sencilla, una vez compilado el firmware, es copiar el fichero .ofi generado al gigaset a trav&eacute;s de ftp o con una unidad USB. Seguidamente usar el plugin filebrowser para seleccionar el archivo .ofi y pulsar el comando "Instalar".</p>
<h1><a name="configuracion"></a>Qu&eacute; hay que guardar para que al actualizar el firmware no perdamos las configuraciones, programaci&oacute;n de grabaciones, canales, etc.</h1>
<p>En la versi&oacute;n unstable actual hay una orden (men&uacute; "&Oacute;rdenes &gt; Guardar configuraci&oacute;n en disco") para guardar la configuraci&oacute;n en el directorio de grabaciones. En la siguiente instalaci&oacute;n del firmware s&oacute;lo tendr&aacute;s que configurar el directorio de grabaciones (desde el propio Gigaset si no lo hiciste en la generaci&oacute;n del firmware) y usar la orden "&Oacute;rdenes &gt; Cargar configuraci&oacute;n desde disco".</p>
<p>&nbsp;El script utilizado para estas &oacute;rdenes es /etc/vdr/backup_vdr_conf y tambi&eacute;n se puede ejecutar desde telnet.</p>
<h1>D&oacute;nde buscar m&aacute;s informaci&oacute;n</h1>
<ul>
<li><a href="http://www.open7x0.org/index.html">open7x0.org</a> (en alem&aacute;n). Versi&oacute;n traducida al castellano mediante el traductor de Google en el enlace <a href="http://translate.google.es/translate?u=http%3A%2F%2Fwww.open7x0.org%2Findex.html&amp;hl=es&amp;ie=UTF8&amp;sl=de&amp;tl=es">open7x0.org traducido</a></li>
<li><a href="http://www.linuxtv.org/vdrwiki/index.php/VDR_User%27s_Manual">Manual de vdr</a> (en ingl&eacute;s): Nuestra versi&oacute;n de vdr tiene algunos cambios respecto a la versi&oacute;n para PC, pero la mayor&iacute;a de las instrucciones de este manual son v&aacute;lidad para nuestro equipo. Versi&oacute;n traducida al castellano mediante el traductor de google en el enlace <a href="http://translate.google.es/translate?u=http%3A%2F%2Fwww.linuxtv.org%2Fvdrwiki%2Findex.php%2FVDR_User%27s_Manual&amp;hl=es&amp;ie=UTF8&amp;sl=en&amp;tl=es">manual de vdr traducido</a>.</li>
<li><a href="http://www.vdrwiki.com/index.php/Manual_del_usuario_de_VDR" target="_blank" title="Manual de vdr incompleto (Espa&ntilde;ol)">Manual de vdr incompleto (Espa&ntilde;ol).</a> No est&aacute; al 100% completamente traducida al espa&ntilde;ol.</li>
</ul>
<p>La lista sigue abierta poco a poco iremos d&aacute;ndole contenido con vuestra colaboraci&oacute;n.<br /><br /><a href="/wiki/show/VDR-M7x0/Indice_General">Wiki - &Iacute;ndice General</a></p>
&nbsp;