## FAQ

Tabla de contenidos
===================

* [Descarga del firm desde Windows](#descarga-del-firm-desde-windows)
* [Descarga del firm desde Linux](#descarga-del-firm-desde-linux)
* [Instalación del firmware mediante el menú de los 4 enchufados.](#instalación-del-firmware-mediante-el-menú-de-los-4-enchufados)
* [Acabo de instalar el firmware VDR, ¿y ahora que?](#acabo-de-instalar-el-firmware-vdr-y-ahora-que)
* [¿Qué botón del mando hace qué función?](#qué-botón-del-mando-hace-qué-función)
* [Ficheros de configuración del VDR](#ficheros-de-configuración-del-vdr)
* [Tengo un problema extraño que no sé cómo resolver](#tengo-un-problema-extraño-que-no-sé-cómo-resolver)
* [Sintonización de canales](#sintonización-de-canales)
* [Incorporar disco externo](#incorporar-disco-externo)
* [Crear particiones mediante el comando fdisk](#crear-particiones-mediante-el-comando-fdisk)
* [Formatear disco ext2/ext3/fat](#formatear-disco-ext2ext3fat)
* [Disco duro en red](#disco-duro-en-red)
* [Hacer que el disco externo se detenga pasado un tiempo sin funcionar](#hacer-que-el-disco-externo-se-detenga-pasado-un-tiempo-sin-funcionar)
* [Realizar una grabación inmediata](#realizar-una-grabación-inmediata)
* [Programar una grabación a través de la EPG](#programar-una-grabación-a-través-de-la-epg)
* [Programar una grabación manualmente](#programar-una-grabación-manualmente)
* [Programar una grabación periódica (serie)](#programar-una-grabación-periódica-serie)
* [Programar utilizando la búsqueda automática](#programar-utilizando-la-búsqueda-automática)
* [Pausar un programa en directo (timeshift)](#pausar-un-programa-en-directo-timeshift)
* [Reproducir una grabación](#reproducir-una-grabación)
* [Editar grabaciones efectuadas](#editar-grabaciones-efectuadas)
* [Activar/Desactivar plugins](#activardesactivar-plugins)
* [Apagado rápido y completo](#apagado-rápido-y-completo)
* [Configurar la red](#configurar-la-red)
* [Utilizar la web para acceder al giga](#utilizar-la-web-para-acceder-al-giga)
* [Acceso por telnet](#acceso-por-telnet)
* [Acceso por ftp](#acceso-por-ftp)
* [Ver los canales de TDT desde el PC](#ver-los-canales-de-tdt-desde-el-pc)
* [Actualizar el firmware](#actualizar-el-firmware)
* [Qué hay que guardar para que al actualizar el firmware no perdamos las configuraciones, programación de grabaciones, canales, etc.](#qué-hay-que-guardar-para-que-al-actualizar-el-firmware-no-perdamos-las-configuraciones-programación-de-grabaciones-canales-etc)
* [Dónde buscar más información](#dónde-buscar-más-información)

### Descarga del firm desde Windows

<p><a href="https://github.com/bittor7x0/VDR-M7x0/wiki/Instalacion-del-VDR-NG-EM#user-content-instalacion_windows">Manual de descarga para Windows</a></p>

### Descarga del firm desde Linux

<p><a href="https://github.com/bittor7x0/VDR-M7x0/wiki/Instalacion-del-VDR-NG-EM#user-content-instalacion_linux">Manual de descarga para Linux</a></p>

### Instalaci&oacute;n del firmware mediante el men&uacute; de los 4 enchufados.

<p><a href="https://github.com/bittor7x0/VDR-M7x0/wiki/Instalacion-del-VDR-NG-EM#user-content-4enchufados">Instalaci&oacute;n del firmware tipo .wsw (men&uacute; de los 4 enchufados)</a>.</p>

### Acabo de instalar el firmware VDR, &iquest;y ahora que?

<p>Situaci&oacute;n actual:</p>

<ul>
<li>
<p>He instalado el firmware VDR.</p>
</li>
<li>
<p>Parece que ya ha arrancado porque la pantalla de TV muestra un canal sintonizado, pero no existe ning&uacute;n asistente de configuraci&oacute;n.</p>
</li>
<li>
<p>La barra de LEDs del Gigaset est&aacute; apagada.</p>
</li>
</ul>

<p>Haz lo siguiente para configurar el Gigaset:</p>

<ul>
<li>
<p>Buscar canales: Men&uacute; -&gt; Configuraci&oacute;n -&gt; Buscar canales</p>
</li>
<li>Selecciona el directorio de grabaciones: Men&uacute; -&gt; Configuraci&oacute;n -&gt; Configuraci&oacute;n Firmware -&gt; Configuracion de directorios... -&gt; Directorio de grabaciones -&gt;  En el administrador de archivos selecciona el directorio con el nombre de la etiqueta de tu disco (o disk-volume-[0-1] si tu disco no tiene etiqueta</li>
<li>Selecciona el formato de TV:
<ul>
	<li>
	<p>Menu -&gt; Configuracion -&gt; Configuraci&oacute;n VDR -&gt; DVB -&gt; Modo TV</p>
	</li>
	<li>
	<p>Menu -&gt; Configuracion -&gt; Configuraci&oacute;n VDR -&gt; DVB -&gt; Formato Video</p>
	</li>
</ul>
</li>
<li>Otras configuraciones que puedes querer cambiar:&nbsp;
<ul>
	<li>Menu -&gt; Configuracion -&gt; Configuraci&oacute;n VDR -&gt; Varios -&gt; Canal inicial</li>
</ul>

<ul>
	<li>
	<p>OPCIONAL: Menu -&gt; Configuracion -&gt; Configuraci&oacute;n VDR -&gt; Skin -&gt; Paneles ST:TN</p>
	</li>
</ul>

<ul>
	<li>
	<p>OPCIONAL: Menu -&gt; Configuracion -&gt; Configuraci&oacute;n VDR -&gt; Menus en pantalla -&gt; Iconos WarEagle -&gt; si</p>
	</li>
</ul>

<ul>
	<li>
	<p>OPCIONAL: Menu -&gt; Configuracion -&gt; Configuraci&oacute;n VDR -&gt; Opciones de grabacion -&gt; Grabar Dolby Digital -&gt; si</p>
	</li>
</ul>

<ul>
	<li>
	<p>OPCIONAL: Menu -&gt; Configuracion -&gt; Configuraci&oacute;n VDR -&gt; Varios -&gt; Filtrar canales -&gt; Solo TV</p>
	</li>
	<li>
	<p>Menu -&gt; Configuraci&oacute;n -&gt; Configuraci&oacute;n Firmware -&gt; Gestionar plugins... -&gt; Reproductor Crid -&gt; si</p>
	</li>
	<li>
	<p>Menu -&gt; Configuraci&oacute;n -&gt; Configuraci&oacute;n Firmware -&gt; Gestionar plugins... -&gt; Menu extendido de grabaciones -&gt; si</p>
	</li>
	<li>
	<p>Menu -&gt; Configuraci&oacute;n -&gt; Configuraci&oacute;n Firmware -&gt; Gestionar plugins... -&gt; Explorador archivos -&gt; si</p>
	</li>
	<li>
	<p>Menu -&gt; Configuraci&oacute;n -&gt; Configuraci&oacute;n Firmware -&gt; Gestionar plugins... -&gt; Ajustar OSD -&gt; si</p>
	</li>
	<li>
	<p>Men&uacute; -&gt; Configuraci&oacute;n -&gt; Configuraci&oacute;n Firmware -&gt; Gestionar plugins... -&gt; Controlar LED M7x0 -&gt; s&iacute;</p>
	</li>
</ul>

<ul>
	<li>
	<p>Siempre que hagas cambios en la lista de plugins activos debes reiniciar el Gigaset para aplicar los cambios</p>
	</li>
</ul>

<ul>
<li>Configuraci&oacute;n de plugins que podr&iacute;as querer cambiar:
<ul>
	<li>
	<p>Menu -&gt; Configuracion -&gt; Configuraci&oacute;n VDR -&gt; Plugins -&gt; cridplayer(0.0.1) -&gt; Ruta base -&gt; /var/media/LABEL/Video</p>
	</li>
</ul>

<ul>
	<li>
	<p>Menu -&gt; Configuracion -&gt; Configuraci&oacute;n VDR -&gt; Plugins -&gt; extrecmenu(1.1) -&gt; Sustituir menu original de grabaciones -&gt; si</p>
	</li>
</ul>

<ul>
	<li>
	<p>Menu -&gt; Configuracion -&gt; Configuraci&oacute;n VDR -&gt; Plugins -&gt; extrecmenu(1.1) -&gt; Usar menu info de grabaciones VDR -&gt; si</p>
	</li>
	<li>
	<p>Menu -&gt; Configuracion -&gt; Configuraci&oacute;n VDR -&gt; Plugins -&gt; extrecmenu(1.1) -&gt; Ocultar entrada en menu principal -&gt; si</p>
	</li>
	<li>
	<p>Menu -&gt; Configuracion -&gt; Configuraci&oacute;n VDR -&gt; Plugins -&gt; epgsearch(0.9.24) -&gt; Busqueda y programaciones por busqueda -&gt; Recrear programaciones tras borrar -&gt; si</p>
	</li>
	<li>
	<p>Menu -&gt; Plugins -&gt; Ajustar OSD</p>
	</li>
</ul>
</li>
</ul>

<p>Una vez hemos ajustado el OSD para que ocupe toda la pantalla y tenemos todos los canales sintonizados, podemos deshabilitar los siguientes plugins:</p>

<ul>
	<li>
	<p>Menu -&gt; Configuraci&oacute;n -&gt; Configuraci&oacute;n Firmware -&gt; Gestionar plugins... -&gt; Lista de canales -&gt; no</p>
	</li>
	<li>
	<p>Menu -&gt; Configuraci&oacute;n -&gt; Configuraci&oacute;n Firmware -&gt; Gestionar plugins... -&gt; Buscar canales -&gt; no</p>
	</li>
	<li>
	<p>Menu -&gt; Configuraci&oacute;n -&gt; Configuraci&oacute;n Firmware -&gt; Gestionar plugins... -&gt; Ajustar OSD -&gt; no</p>
	</li>
</ul>

<ul>
	<li>
	<p>Apagar el Gigaset</p>
	</li>
	<li>
	<p>Encender el Gigaset</p>
	</li>
</ul>

<p>GUIA: Para saber la etiqueta de tu disco USB (suponemos el disco formateado en ext2/3), ejecuta desde Linux:<br />
GUIA: dumpe2fs /dev/sda1 (cambia &quot;a&quot; por &quot;b&quot;, &quot;c&quot;... dependiendo de tu hardware: fdisk -l para saber cual es tu disco USB, mira el tama&ntilde;o)<br />
<br />
AVISO: Pulsar la tecla OK para validar los cambios (cuando pulsamos exit o menu estamos cancelando los cambios que acabamos de hacer).</p>

<p>Aqu&iacute; tienes un peque&ntilde;o <a href="http://www.youtube.com/watch?v=PBogRBvHL0w">v&iacute;deo para ilustrar parte del proceso</a> (versi&oacute;n 0.3).</p>
</li>
</ul>

### &iquest;Qu&eacute; bot&oacute;n del mando hace qu&eacute; funci&oacute;n?

<p>Puedes consultar la <a href="https://raw.githubusercontent.com/wiki/bittor7x0/VDR-M7x0/files/guia_rapida_vdr_v1_2.zip">gu&iacute;a de referencia r&aacute;pida.</a></p>

### Ficheros de configuraci&oacute;n del VDR

<p>A continuaci&oacute;n se muestra una lista con los ficheros de configuraci&oacute;n del VDR. Es interesante conocerlos, puesto que cuando tengamos planeado hacer una nueva instalaci&oacute;n, podemos hacer una copia de seguridad de dichos ficheros, y restaurarla despu&eacute;s de la instalaci&oacute;n. De esta forma no perderemos nuestra configuraci&oacute;n favorita del equipo, y no tendremos que navegar por los men&uacute;s del VDR para configurar nuestras opciones preferidas.</p>

<p>Incluso, en el momento de la descarga mediante el builder, cuando dice</p>

<p>&quot;Now, you have the time to edit additional files in:<br />
temp/rootfs_dir_m740_pro/etc (o temp/rootfs_dir_m740_lite/etc si has seleccionado la versi&oacute;n lite)<br />
Please use a unix compatible editor, don&#39;t use notepad!&quot;</p>

<p>Se pueden copiar todos esos ficheros de configuraci&oacute;n, y cuando arranque nuestra nueva instalaci&oacute;n, ya lo tendremos perfectamente configurado.</p>

<p>Los ficheros son:</p>

<ul>
<li>&nbsp;/etc/vdr/*.conf (todos los .conf del directorio /etc/vdr/, aqu&iacute; se incluyen ficheros como el channels.conf (canales sintonizados) y el timers.conf (todas las grabaciones programadas))</li>
<li>/etc/vdr/plugins/*&nbsp; (Aqu&iacute; se encuentran todos los ficheros de configuraci&oacute;n de los plugins)</li>
<li>/etc/rc.local.conf (configuraci&oacute;n del firmware)</li>
<li>/etc/resolv.conf (Contiene el nameserver de la red local)</li>
<li>/etc/rc.conf</li>
<li>/etc/webif.conf (Configuraci&oacute;n de idioma del servidor web)</li>
<li>/etc/fstab (Si tienes unidades mapeadas en RED)</li>
</ul>

<p>A partir de la versi&oacute;n 0.4 la copia de seguridad se puede hacer desde el propio VDR: ver <a href="#qu%C3%A9-hay-que-guardar-para-que-al-actualizar-el-firmware-no-perdamos-las-configuraciones-programaci%C3%B3n-de-grabaciones-canales-etc">Qu&eacute; hay que guardar para que al actualizar el firmware no perdamos las configuraciones, programaci&oacute;n de grabaciones, canales, etc.</a></p>

### Tengo un problema extra&ntilde;o que no s&eacute; c&oacute;mo resolver

<p>Prueba a hacer un Factory Reset. Hay varias formas de hacerlo:</p>

<ol>
<li>Opci&oacute;n f&aacute;cil, requiere 0.4 o superior: desde el men&uacute; &Oacute;rdenes -&gt; Gestionar configuraciones -&gt; Establecer configuraci&oacute;n de f&aacute;brica.</li>
<li>Desde el men&uacute; de los 4-Enchufazos: a) hacer los 4 enchufados b) Elegir opci&oacute;n &quot;Factory Reset&quot; c) opci&oacute;n &quot;Reboot&quot;.</li>
<li>Crear el directorio &quot;/rw-flash/SI&quot; teniendo en cuenta las may&uacute;sculas del SI y despu&eacute;s reiniciar. Lo puedes hacer por telnet o con el plugin FileBrowser</li>
</ol>

### Sintonizaci&oacute;n de canales

Para la b&uacute;squeda autom&aacute;tica de canales hay que tener activado/instalado el plugin &quot;Buscar Canales&quot; (normalmente est&aacute; instalado por defecto). Ver como <a href="#activardesactivar-plugins">Activar/Desactivar Plugins</a><a href="#activar_plugins"> </a>.</blockquote>

<p>Ir a Menu/Buscar Canales</p>

<blockquote><em>Actualizar Canales: Si</em><br />
<em>Fuente: DVB: Elegir Tuner-1 o Tuner-2</em><br />
<em>B&uacute;sq. Detallada: Normalmente no</em><br />
<em>Modo B&uacute;squeda: Normalmente autom&aacute;tica</em></blockquote>

<p>Pulsar bot&oacute;n rojo para iniciar</p>

<p>Nota: Si se han buscado los canales (B&uacute;squeda Autom&aacute;tica) y no se ven algunos de los canales correspondientes a tu zona (consultar <a href="http://www.tdt1.com" target="_blank">www.tdt1.com</a> ), muy probablemente exista un problema con la recepci&oacute;n de se&ntilde;al en el edificio.</p>

### Incorporar disco externo

<p>Requerimientos : Un disco duro compatible (USB 2.0, autoalimentado) formateado preferentemente en EXT2 o EXT3. Tambi&eacute;n admitir&iacute;a el formato FAT32.</p>

<p>Procedimiento para incorporar el disco duro:</p>

<ol>
<li>Enchufarlo al Gigaset</li>
<li>Una vez arrancado VDR, hemos de saber el nombre de la etiqueta de nuestro disco duro. Podremos saberlo viendo el nombre de la carpeta que aparezca en la ruta &quot;/media/--nombre de tu disco duro---&quot;. Si el disco no tiene etiqueta se aparecer&aacute; como /media/disk-volume-0. Para observar esto, podemos entrar por telnet, o utilizar el plugin &quot;filebrowser&quot; y verlo con el mando del Giga. Nota: Linux utiliza la denominaci&oacute;n propia de los dispositivos SCSI (sda1, sdb3, etc&hellip;) para conocer los discos de tipo USB (pendrives) y a los discos duros SATA (serial ATA).</li>
<li>Ya conocemos el nombre de la etiqueta de nuestro disco: Procedemos a configurar la carpeta de grabaci&oacute;n, indicando la ruta exacta del disco duro (respetando may&uacute;sculas): Configurar firmware m7x0 -&gt; Configuraci&oacute;n de directorios... -&gt; Directorio de grabaciones.</li>
</ol>

### Crear particiones mediante el comando fdisk

<p>Se pueden crear las particiones del disco duro desde el propio giga, aunque para ello es necesario tener el giga en red, y acceso por telnet.<br />
Voy a suponer que tienes el giga en red, paso a paso tienes que hacer:<br />
Desde el PC, <a href="#acceso-por-telnet">abrimos una session telnet</a></p>

<p>Una vez dentro, con el disco duro conectado, ejecutas:<br />
# fdisk<br />
NOTA: el &quot;di&aacute;logo&quot; con el programa te aparecer&aacute; en ingl&eacute;s. Yo te lo pongo en castellano, puesto que el ordenador desde el cual estoy mirando el funcionamiento de fdisk est&aacute; todo en castellano.<br />
&gt;Orden: p<br />
Te aparecer&aacute; en pantalla informaci&oacute;n sobre las particiones actuales:<br />
<br />
Disposit. Inicio Comienzo Fin Bloques ID Sistema<br />
<br />
Lo primero es borrar todas las particiones (<span style="color:#ff0000">perder&aacute;s toda la informaci&oacute;n contenida en el disco duro</span>):<br />
&gt;Orden: d<br />
&gt;N&uacute;mero de partici&oacute;n: 1<br />
Normalmente los discos vienen con una &uacute;nica partici&oacute;n. Si hubiera m&aacute;s, repetir el proceso tantas veces como particiones tenga el disco.<br />
Ahora empezamos a crear particiones. Lo recomendable es que no excedan de 200G: puedes crear hasta 4 particiones primarias, o si necesitas m&aacute;s (disco de m&aacute;s de 800 G), tendr&aacute;s que crear 3 primarias, y el resto extendidas:<br />
&gt; Orden: n<br />
&gt; p (para partici&oacute;n primaria)<br />
&gt; e (para partici&oacute;n extendida)<br />
&gt; N&uacute;mero partici&oacute;n: 1<br />
&gt; Primer cilindro (---): &quot;Pulsar intro, y selecciona el valor por defecto&quot;<br />
&gt; &Uacute;ltimo cilindro (---): +200G<br />
(con esto se crear&aacute; una partici&oacute;n de 200G, si quieres crearla de otro tama&ntilde;o modifica el valor: por ejemplo un disco de 500G podr&iacute;a tener 2 particiones de 167G y una partici&oacute;n de 166G)<br />
Continuar con la Orden n, tantas veces como particiones quieras crear. En la &uacute;ltima partici&oacute;n, en lugar de darle el tama&ntilde;o, simplemente pulsa &quot;intro&quot; para que te ajuste el tama&ntilde;o al &uacute;ltimo cilindro del disco.</p>

<p>Para finalizar, y escribir la tabla de particiones en el disco (<span style="color:#ff0000">l</span><span style="color:#ff0000">os cambios ser&aacute;n ya irreversibles</span>):<br />
&gt; Orden: w<br />
Ahora solamente queda formatear las particiones</p>

### Formatear disco ext2/ext3/fat

Hay varios procedimientos:
1. Con el PC conectado al Giga por <a href="#acceso-por-telnet">telnet</a>
2. con el PC desde linux por comandos,
3. con el PC desde linux con un gestor de particiones gr&aacute;fico.

<p>1. y 2. Tanto desde el propio giga, como desde un PC con Linux, ejecuta como root el comando</p>

<blockquote>
<p><em># mke2fs -b 4096 -i 65536 -I 128 -m 1 /dev/sda1</em></p>

<p>Suponiendo que el disco se encuentre en /dev/sda y sea la primera partici&oacute;n la que queremos formatear /dev/sda1.<br />
Si deseas activar la opci&oacute;n journaling (ext3) hay que incluir la opci&oacute;n -f. Sin embargo, el journaling no es muy necesario en discos duros usb porque raramente van a tener que echar mano de &eacute;l y se pierde un poco de rendimiento en escritura.</p>

<p>Es importante el par&aacute;metro -I 128, si el tama&ntilde;o de i-nodo es mayor el kernel 2.4 del giga no lo soporta. Soluciona el error &quot;Error 22: Invalid argument&quot;.</p>
</blockquote>

<p>3. Con el PC desde linux con gestor de particiones gr&aacute;fico: Podemos usar gparted (Ubuntu) y desde &eacute;ste, formatear nuestro disco duro en EXT2 o EXT3. Para ello, el mejor procedimiento ser&iacute;a: a) conectar el disco duro, b) desmontarlo (si se ha montado), c) iniciar gparted, d) BORRAR todo lo que haya; la tabla de partici&oacute;n, todo, e) CREAR una tabla nueva de particiones, f) CREAR una partici&oacute;n (o varias, seg&uacute;n preferencias) nueva, g) FORMATEAR la partici&oacute;n en EXT2 o EXT3, h) darle a APLICAR CAMBIOS. Una vez aplicados los cambios, ya tendremos el disco preparado en formato linux para usarse con el Giga.</p>

<p>Nota: Es importante que el tama&ntilde;o de i-nodo no sea 256, para ello utilizar el par&aacute;metro -I 128 al formatear. Se evita el error &quot;Error 22: Invalid argument&quot;</p>

<p>Para completar la informaci&oacute;n puedes consultar este manual en el foro: <a href="http://vdr-m7x0.foroactivo.com.es/manuales-y-otros-documentos-de-ayuda-f7/consejos-para-un-rendimiento-optimo-en-discos-duros-m7x0-t181.htm" target="_blank">Consejos para un rendimiento &oacute;ptimo en discos duros M7x0</a></p>

### Disco duro en red

<p>El VDR soporta los protocolos <a href="http://es.wikipedia.org/wiki/CIFS%20">CIFS</a> y <a href="http://es.wikipedia.org/wiki/NFS">NFS</a> para montar recursos en red. Para su correcto funcionamiento solo es necesario configurar correctamente el fichero /etc/fstab.</p>

<p># Ejemplo NFS:<br />
# 192.168.1.1:/video /var/media/video nfs nolock 0 0</p>

<p># Ejemplo CIFS:<br />
# \\\\192.168.1.1\\video /var/media/video cifs user=joe,pass=loser 0 0</p>

<p><strong>Por ejemplo, para usar un disco del PC con el Giga (aqu&iacute; suponemos que los equipos est&aacute;n en una red bien configurada).</strong></p>

<p>En el PC, debemos seguir una serie de pasos para crear un recurso compartido, que generalmente ser&aacute; una carpeta creada en alg&uacute;n disco para, por ejemplo, usar como carpeta de grabaci&oacute;n desde el Giga.</p>

<p>En Windows XP, si tenemos activa la opci&oacute;n de compartir archivos y carpetas, podemos saltar al paso 2.</p>

<p><strong>1.</strong> Activar la opci&oacute;n de compartir archivos e impresoras:</p>

<p>En Inicio &gt;&gt;&gt; Configuraci&oacute;n &gt;&gt;&gt; Panel de control &gt;&gt;&gt; Asistente para configuraci&oacute;n de red<br />
&bull; Seleccionar el m&eacute;todo de conexi&oacute;n que corresponda (p.e. si el PC y el Giga est&aacute;n conectados a un router: red conectada a un punto de acceso).<br />
&bull; Descripci&oacute;n y nombre del equipo (en principio da igual ya que vamos a usar la IP).<br />
&bull; Nombre de red (en principio da igual ya que vamos a usar la IP).<br />
&bull; Activar el uso compartido de archivos e impresoras.<br />
&bull; Finalizar el asistente.</p>

<p><strong>2.</strong> Compartir una carpeta (en el ejemplo se llama vdrxp):</p>

<p>&bull; Pulsar bot&oacute;n derecho del rat&oacute;n sobre la carpeta y elegir Propiedades.<br />
&bull; Entrar en la pesta&ntilde;a Compartir.<br />
&bull; En Uso compartido y seguridad de red, marcar Compartir esta carpeta en red.<br />
&bull; Opcionalmente podemos darle un nombre al recurso distinto al de la carpeta (generalmente se deja igual)<br />
&bull; Si queremos que el Giga pueda escribir (por ejemplo para grabar), marcar Permitir que los usuarios de red cambien mis archivos.<br />
&bull; Aceptar</p>

<p><strong>3.</strong> Opcionalmente podemos crear un usuario nuevo o usar la cuenta de invitado para acceder a esta carpeta.<br />
<br />
En el Giga, los pasos para poder acceder a la carpeta del PC son los siguientes:</p>

<p><strong>1. </strong>Modificamos el archivo /etc/fstab (por ejemplo entrando con telnet y usando vi, desde un PC usar un editor compatible con Linux):</p>

<p><br />
&bull; A&ntilde;adimos la siguiente linea (en el propio archivo tenemos un ejemplo):</p>

<p>&nbsp;\\\\IP.DEL.PC.XP\\Nombre_carpeta_compartida /var/media/carpetaGiga cifs user=usuario_del_xp,pass=contrase&ntilde;a_xp,direct 0 0</p>

<p>Por ejemplo: \\\\192.168.2.2\\vdrxp /var/media/vdr0 user=administrador,pass=trola$90,direct 0 0</p>

<p><br />
ojo con el n&uacute;mero de barras y su tipo, si copiamos el ejemplo no olvidar quitar el signo # inicial que indica la linea es un comentario.</p>

<p><br />
&bull; Guardamos y cerramos.</p>

<p><strong>2.</strong> Creamos la carpeta que se usar&aacute; para montar el disco de red:</p>

<p><br />
&bull; Nos situamos en la carpeta de recursos: <em>cd /var/media</em><br />
&bull; Creamos la carpeta: <em>mkdir vdr0</em><br />
<br />
Algunos comentan que es necesario crear un fichero dentro para que el Giga no elimine esta carpeta, como no cuesta pues...<br />
<br />
&bull; Nos situamos en la carpeta: <em>cd /var/media/vdr0</em><br />
&bull; Creamos el archivo:<em> touch porsiacaso.txt</em></p>

<p><strong>3. </strong>Activamos en el firm la opci&oacute;n de montar los discos de red:</p>

<p><br />
&bull; Encendemos la tele y el Giga (obvio).<br />
&bull; En el men&uacute; accedemos a configuraci&oacute;n.<br />
&bull; Entramos en Configuraci&oacute;n del firmware.</p>

<p>&bull; En la opci&oacute;n de general ponemos: montar disco en red a SI</p>

<p><strong>4.</strong> Reiniciar el Giga.<br />
<br />
<strong>5.</strong> Si ha funcionado todo deber&iacute;amos ver en /var/media/vdr0 (en el caso del ejemplo) el contenido del disco del XP. Lo podemos comprobar en:</p>

<p>Men&uacute; &gt;&gt;&gt; Configuraci&oacute;n &gt;&gt;&gt; &Oacute;rdenes &gt;&gt;&gt; Informaci&oacute;n del sistema</p>

<p>tambi&eacute;n por telnet, con el plugin FileBrowser,...</p>

<p><br />
<strong>6. </strong>Si queremos grabar en &eacute;l, debemos cambiar la configuraci&oacute;n del Giga (se puede hacer junto a paso 3, ya que estamos all&iacute;):</p>

<p>&bull; En el men&uacute; del Giga accedemos a configuraci&oacute;n.<br />
&bull; Entramos en Configuraci&oacute;n del firmware.<br />
&bull; En la opci&oacute;n de directorios &gt;&gt;&gt; directorio de grabaci&oacute;n: seleccionamos /var/media/vdr0<br />
&bull; Reiniciar</p>

<p><br />
<strong>7.</strong> Si queremos dejar preparado el montaje del disco de red para una situaci&oacute;n excepcional, pondr&iacute;amos en el Giga:</p>

<p>
Men&uacute; &gt;&gt;&gt; Configuraci&oacute;n &gt;&gt;&gt; Configuraci&oacute;n del firmware &gt;&gt;&gt; montar discos en red: NO</p>

<p>as&iacute; lo podremos montar con un simple cambio del par&aacute;metro.</p>

### Hacer que el disco externo se detenga pasado un tiempo sin funcionar

<p>Configuraci&oacute;n &gt; Configuraci&oacute;n firmware &gt; Configuraci&oacute;n de discos USB &gt;</p>

<ul>
<li>Dispositivo a parar (por ejemplo, /dev/sda)</li>
<li>Tiempo de inactividad (Tiempo de inactividad para detener el disco duro USB)</li>
</ul>

### Realizar una grabaci&oacute;n inmediata

<p>Mientras ves el canal donde quieres realizar la grabaci&oacute;n, pulsa el bot&oacute;n rojo del mando. Pasar&aacute;s a la pantalla &quot;Modificar programaci&oacute;n&quot;. Para terminar y que comience la grabaci&oacute;n pulsa [OK]. Por defecto asumir&aacute; lo siguiente:</p>

<ul>
<li>La duraci&oacute;n ser&aacute; la que est&eacute; establecida en la EPG para ese programa + la guarda final que se haya configurado.</li>
<li>El t&iacute;tulo de la programaci&oacute;n lo tomar&aacute; de la EPG. Si no existe EPG ser&aacute; el nombre del canal</li>
</ul>

<p>Otra opci&oacute;n, es pulsar &quot;Men&uacute;&quot; y el bot&oacute;n rojo. De este modo se crear&aacute; una grabaci&oacute;n inmediata del mismo tipo a la que se crear&iacute;a si pausamos la TV en directo. Esta grabaci&oacute;n ser&aacute; de 180 minutos o de otra duraci&oacute;n, seg&uacute;n se haya configurado. El nombre de esta grabaci&oacute;n lo tomar&aacute; de la EPG y estar&aacute; precedido del s&iacute;mbolo &quot;@&quot;. Si no hay datos en la EPG, el nombre ser&aacute; el del canal, tambi&eacute;n precedido por el s&iacute;mbolo &quot;@&quot;.</p>

### Programar una grabaci&oacute;n a trav&eacute;s de la EPG

<p>Desde la EPG es muy sencillo realizar una grabaci&oacute;n. Basta con ir al programa que deseamos grabar, y pulsar el bot&oacute;n rojo del mando a distancia. De esta forma entramos en el men&uacute; de programar grabaciones, y por defecto, ya nos ha incluido todos los par&aacute;metros necesarios para grabar el programa seleccionado: fecha, hora de inicio y final, nombre de la grabaci&oacute;n, etc. Pulsamos OK, y la grabaci&oacute;n quedar&aacute; programada.</p>

<p>Si lo que deseamos es realizar de esta forma una grabaci&oacute;n peri&oacute;dica, basta con indicar los d&iacute;as de la semana que queremos que se realice la grabaci&oacute;n en el campo &quot;D&iacute;a&quot;, tal y como se explica en &quot;<a href="#programar-una-grabación-periódica-serie">Programar una grabaci&oacute;n peri&oacute;dica (serie)</a> &quot;</p>

### Programar una grabaci&oacute;n manualmente

<p>Men&uacute; -&gt; Programaciones -&gt; Bot&oacute;n verde [Nuevo]</p>

<p>Desde esta misma pantalla puedes Activar, Desactivar y Borrar una grabaci&oacute;n.</p>

### Programar una grabaci&oacute;n peri&oacute;dica (serie)

<p>Entrar en el men&uacute; de Programaciones de cualquiera de las formas que se explica en esta FAQ y en el campo D&iacute;a (pulsando la tecla del 0), con tecla izquierda/derecha elegir la opci&oacute;n deseada. Ejemplos:</p>

<ul>
<li>-----SD Para grabar a la hora indicada todos los s&aacute;bados y domingos</li>
<li>-----S- Grabar&aacute; todos los s&aacute;bados</li>
<li>LMXJVSD Grabar&aacute; todos los d&iacute;as de la semana</li>
</ul>

<p>A continuaci&oacute;n se explica con un poco m&aacute;s de detalle como realizar esta tarea de programaci&oacute;n semanal. Supongamos que hoy es martes, 23/9/2008</p>

<p>Cuando, por ejemplo,&nbsp;le das&nbsp;a grabar desde la EPG te programa una grabaci&oacute;n para el d&iacute;a 2008-09-23 Mar<br />
En el campo d&iacute;a, si le pulsas a la tecla derecha (&gt;) cambia la programaci&oacute;n a ma&ntilde;ana d&iacute;a 2008-09-24 Mie, y va aumentando un d&iacute;a por cada pulsaci&oacute;n.<br />
Si vuelves al d&iacute;a de hoy 2008-09-23 Mar y vas pulsando la tecla izquierda hace la siguiente secuencia:<br />
&lt; -----SD<br />
&lt; LMXJVSD<br />
&lt; LMXJVS-<br />
&lt; LMXJV--<br />
&lt; ------D<br />
&lt; -----S-<br />
&lt; ----V--<br />
&lt; ---J---<br />
&lt; --X----<br />
&lt; -M-----<br />
&lt; L------<br />
&lt; Y vuelta a empezar<br />
Obviamente, en cualquier punto de la secuencia con la tecla derecha, cambia en orden inverso.<br />
<br />
En cualquier momento de la secuencia anterior (cuando est&aacute;s programando L, M, X, ...) las teclas num&eacute;ricas hacen la siguiente funci&oacute;n:<br />
Teclas del 1 al 7: cambia el estado del d&iacute;a de la semana correspondiente (1 lunes, 2 martes, ...), es decir si est&aacute; marcado lo desmarca, y si est&aacute; desmarcado lo marca.<br />
La tecla 0 vuelve a programar para la fecha de hoy: 2008-09-23 Mar.</p>

<p>Estando la programaci&oacute;n&nbsp;en la fecha de hoy, 2008-09-23 Mar, la tecla 0 programa la grabaci&oacute;n para los martes (-M-----), porque hoy es martes, o el d&iacute;a de la semana que corresponda. El resto de las teclas num&eacute;ricas, estando en una fecha concreta, 2008-09-23 Mar, no hacen nada. Hay que estar en el modo de programaci&oacute;n semanal para que realicen su funci&oacute;n.</p>

### Programar utilizando la b&uacute;squeda autom&aacute;tica

<p>La forma recomendada (f&aacute;cil) es desde la EPG pulsar &#39;4&#39;. Nos mostrar&aacute; la pantalla de &quot;Editar b&uacute;squeda&quot;. El campo &quot;Editar palabra&quot; estar&aacute; informado de la EPG. Normalmente es suficiente, pero puedes modificarlo.</p>

<p>Otra forma de acceder es: Men&uacute; /Plugins / B&uacute;squedas en EPG / Bot&oacute;n verde [Nuevo]</p>

### Pausar un programa en directo (timeshift)

<p>Para pausar un programa en directo basta con pulsar la tecla &quot;pause&quot; del mando a distancia. De esta forma comenzar&aacute; una grabaci&oacute;n del programa actual que se est&aacute; viendo, al mismo tiempo comenzar&aacute; la reproducci&oacute;n de dicha grabaci&oacute;n, y har&aacute; una pausa de la grabaci&oacute;n. A partir de ese momento se pueden utilizar los controles habituales de avance, rebobinado, pausa, etc. sobre la grabaci&oacute;n realizada.</p>

<p>En cualquier momento se puede detener la grabaci&oacute;n. Para ello basta con salir de la reproducci&oacute;n mediante los botones &quot;exit&quot; o &quot;stop&quot;, ir al men&uacute; principal donde aparece una opci&oacute;n al principio de todo denominada &quot;detener grabaci&oacute;n en curso&quot;.</p>

<p>La grabaci&oacute;n realizada se guarda en la carpeta de grabaciones, y se identifica mediante el s&iacute;mbolo @ seguido del nombre. Como nombre le asigna el nombre del programa que aparece en la EPG.</p>

<p>Por defecto la grabaci&oacute;n es de 180 minutos. Dicho valor se puede cambiar en las opciones del VDR.</p>

<p>En realidad esto no es exactamente un timeshift, tal y como se entiende habitualmente, puesto que no est&aacute; grabando continuamente, solamente cuando se pulsa la tecla &quot;pause&quot;, y por tanto, si no se ha realizado dicha acci&oacute;n previamente, no se puede rebobinar.</p>

### Reproducir una grabaci&oacute;n

<ol>
<li>Men&uacute; -&gt; Grabaciones -&gt; [OK] sobre la que quieras ver</li>
<li>Mientras ves un canal, pulsar bot&oacute;n azul para entrar en la pantalla de grabaciones. Continuar igual que en el punto 1</li>
</ol>

<p>Si hemos estado viendo una grabaci&oacute;n, y hemos salido con el bot&oacute;n EXIT, es posible continuar vi&eacute;ndola en el punto donde se dej&oacute; sin entrar en el men&uacute; de grabaciones. Simplemente se pulsa MENU y el BOT&Oacute;N AZUL (continuar), y proceder&aacute; a la reproducci&oacute;n de la &uacute;ltima grabaci&oacute;n vista.</p>

### Editar grabaciones efectuadas

<p>La edici&oacute;n se realiza mientras est&aacute;s viendo la grabaci&oacute;n.<br />
Pulsando la tecla &quot;0&quot; se inserta una marca de edici&oacute;n. Aparece una barra en la parte inferior, donde ir&aacute;s viendo las marcas insertadas mediante un peque&ntilde;o tri&aacute;ngulo, y ver&aacute;s marcado tambi&eacute;n las partes eliminadas y las que no se eliminan. Puedes insertar tantas marcas de edici&oacute;n como sean necesarias. El sistema de edici&oacute;n sigue el algoritmo siguiente:</p>

<ol>
<li>Elimina el trozo de grabaci&oacute;n desde el comienzo hasta la primera marca de edici&oacute;n.</li>
<li>Conserva desde la primera marca de edici&oacute;n hasta la segunda.</li>
<li>Elimina desde la segunda hasta la tercera.</li>
<li>Conserva desde la tercera hasta la cuarta.</li>
<li>&nbsp;Y as&iacute; sucesivamente.</li>
<li>&nbsp;Finalmente
<ol>
	<li>Si la &uacute;ltima marca es un n&uacute;mero impar, conserva desde dicha marca hasta el final de la grabaci&oacute;n.</li>
	<li>Si la &uacute;ltima marca es un n&uacute;mero par, elimina desde dicha marca hasta el final.</li>
</ol>
</li>
</ol>

<p>Esto es m&aacute;s f&aacute;cil de hacer que de explicar. Adem&aacute;s, ir&aacute;s viendo en la parte inferior unas marcas que te indican qu&eacute; partes se conservan y cu&aacute;les se eliminan.<br />
Con &quot;4&quot; y &quot;6&quot; se mueven las marcas de edici&oacute;n hacia atr&aacute;s y hacia delante.<br />
con &quot;7&quot; y &quot;9&quot; se salta a la marca de edici&oacute;n anterior y posterior.<br />
&quot;2&quot; comienza el proceso de edici&oacute;n.<br />
La grabaci&oacute;n editada tendr&aacute; el mismo nombre que la original, precedida del s&iacute;mbolo %.<br />
Durante el proceso de edici&oacute;n aparecer&aacute; una opci&oacute;n en el men&uacute; principal denominada &quot;Detener proceso de edici&oacute;n&quot;, o algo parecido, cuya funci&oacute;n es obvia.<br />
Cuidado al realizar una edici&oacute;n mientras se est&aacute; realizando una grabaci&oacute;n: yo lo hice una vez as&iacute;, y la grabaci&oacute;n que estaba realizando en ese momento estaba pixelada. En las &uacute;ltimas versiones de vdr-ng-em creo que le han disminuido la prioridad al proceso de edici&oacute;n, y puede que eso no pase.</p>

### Activar/Desactivar plugins

<p>Configuraci&oacute;n -&gt; Configuraci&oacute;n firmware -&gt; Gestionar plugins -&gt; alternar entre s&iacute; (activar) y no (desactivar) en la lista de plugins</p>

<p>Reiniciar para aplicar los cambios.</p>

### Apagado r&aacute;pido y completo

<p>Configuraci&oacute;n -&gt; Configuraci&oacute;n VDR -&gt; DVB -&gt; Apagado r&aacute;pido -&gt; s&iacute; | no</p>

### Configurar la red

<p>Configuraci&oacute;n -&gt; Configuraci&oacute;n firmware -&gt; Configuraci&oacute;n de red</p>

### Utilizar la web para acceder al giga

<p>Existen dos opciones. Una es el servidor web embebido en el m7x0, pensado para dar la m&aacute;xima funcionalidad en el m&iacute;nimo espacio y consumiendo los m&iacute;nimos recursos. Lo puedes activar as&iacute; en la versi&oacute;n Pro:</p>

<p>Configuraci&oacute;n -&gt; Configuraci&oacute;n firmware-&gt; Servicios -&gt; Iniciar interfaz web</p>

<p>Para acceder dirige un navegador a http://IP_del_m7x0</p>

<p>&nbsp;La otra opci&oacute;n, mucho m&aacute;s potente, es el VDRAdmin (o el <a href="http://andreas.vdr-developer.org/vdradmin-am/index.html" target="_blank">VDRAdmin-AM</a>) que se ejecuta en un PC y se conecta al Gigaset por red.<br>
Para saber m&aacute;s visita nuestra p&aacute;gina <a href="https://github.com/bittor7x0/VDR-M7x0/wiki/VDRAdmin-AM">VDRAdmin-AM</a>.</p>

### Acceso por telnet

<p>Para acceder por telnet al giga, basta con ejecutar &quot;telnet IP_giga&quot; desde el s&iacute;mbolo del sistema en Windows, o desde una terminal en Linux, siendo IP_giga la direcci&oacute;n IP que le hemos asignado al giga en el proceso de instalaci&oacute;n. Como nombre de usuario debemos de poner &quot;root&quot; y como password &quot;l1nux&quot; (ojo, linux cambiando la &quot;i&quot; por un &quot;1&quot;).</p>

<p>Una vez hemos accedido por Telnet, podemos ejecutar cualquier comando del sistema.</p>

<p>Si eres usuario de Windows, puede ser m&aacute;s c&oacute;modo utilizar un programa cliente de Telnet, como por ejemplo <a href="http://www.chiark.greenend.org.uk/~sgtatham/putty/">PuTTY</a>. En este caso hay que darle tambi&eacute;n la direcci&oacute;n IP del giga, y el mismo nombre de usuario y contrase&ntilde;a.</p>

<p><img alt="Ejemplo programa PuTTY" src="https://raw.githubusercontent.com/wiki/bittor7x0/VDR-M7x0/images/FAQ_01.jpg" style="height:442px; width:456px" /></p>

<p>Al ejecutar el programa PuTTY hay que ir con cuidado de seleccionar &quot;Connection type:&quot; Telnet, puesto que por defecto aparece seleccionada la opci&oacute;n SSH.</p>

### Acceso por ftp

<p>Semejante al acceso telnet. Desde consola <em>ftp ip_m7x0</em>, usuario: root, contrase&ntilde;a: l1nux. Tambi&eacute;n podemos usar un navegador web introduciendo ftp://ip_m7x0 o un programa especializado en FTP.</p>

### Ver los canales de TDT desde el PC

<p>Existen varias maneras para poder ver los canales de la TDT c&oacute;modamente desde el navegador del PC o incluso por Internet. Mediante el interfaz web interno, directamente con el VLC,&nbsp; o con programas com el VDRAdmin-AM o similares.</p>

<p>En todos los casos, es necesario:</p>

<ol>
<li>Instalar el VLC en el PC activando el plugin (c&oacute;dec) para el navegador, IE o Mozilla seg&uacute;n corresponda. &gt;&gt; <a href="http://www.videolan.org/vlc/" target="_blank">VLC Download</a> &lt;&lt;</li>
<li>Activar el plugin streamdev-server en el Gigaset.</li>
<li>Asegurarse de no tener ning&uacute;n elemento que pudiera bloquear el stream, como puede ser Firewalls o el bloqueador ventanas emergentes del navegador.</li>
<li>Pemititir el rango de IPs de origen del stream. Editando el fichero /etc/vdr/plugins/streamdevhosts.conf.</li>
</ol>

<blockquote># streamdevhosts&nbsp; This file describes a number of host addresses that<br />
#&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; are allowed to connect to the streamdev server running<br />
#&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; with the Video Disk Recorder (VDR) on this system.<br />
# Syntax:<br />
#&nbsp;<br />
# IP-Address[/Netmask] (Notacion &quot;Cisco&quot;)<br />
#<br />
127.0.0.1&nbsp; &nbsp; &nbsp; &nbsp; # always accept localhost (Obligatorio)<br />
#10.0.0.0/8&nbsp; &nbsp; &nbsp; # the private class A net<br />
#172.16.0.0/12&nbsp;&nbsp; # all 16 private class B nets<br />
#169.254.0.0/16&nbsp; # link local adresses (private)<br />
#0.0.0.0/0&nbsp; &nbsp; &nbsp;&nbsp; # any host on any net (Cuidadin)<br />
192.168.1.0/24&nbsp;&nbsp; # all 256 private class C nets (Mi Subnet)</blockquote>

<p>Nota : En caso de utilizar el servidor Web interno, el VDRAdmin-AM o cualquier programa que permita el control del VDR remotamente, adicionalmente es necesario permitir las conexiones SVDRP entrantes en el fichero /etc/vdr/svdrphosts.conf, de la misma forma que se utiliza en el streamdevhosts.conf</p>

<ul>
<li>Interfaz web: Acceder a la interfaz web del gigaset mediante un navegador <em>http://&lt;ip del gigaset&gt;</em></li>
</ul>

<ul>
<li>VdrAdminAM: <a href="https://github.com/bittor7x0/VDR-M7x0/wiki/VDRAdmin-AM" target="_blank">Consultar manual</a></li>
</ul>

<ul>
<li>VLC (Directamente):</li>
</ul>

<p>Abrimos el VLC -&gt; Medio -&gt; Abrir Red y en la direcci&oacute;n http &gt;&gt; Especificamos &quot;<em>http://[IP_gigaset]:3000/[numero_canal</em>]&quot;<br />
<br />
[IP_gigaset] -&gt; poner la IP del gigaset o el nombre si se tiene DNS en la red local o se ha configurado el fichero hosts<br />
3000 -&gt; es el puerto, est&aacute; definido por defecto el 3000, pero se puede modificar desde la configuraci&oacute;n del plugin streamdev-server<br />
[numero_canal] -&gt; el canal que se quiere sintonizar seg&uacute;n el orden en que est&aacute;n grabados en el Gigaset</p>

<p>Ejemplo: <em>http://192.168.1.20:3000/1</em></p>

<p>Nota: Actualmente el plugin no soporta hacer stream de las grabaciones que tengamos realizadas, pero s&iacute; se puede (en el caso que tengamos dos gigasets), hacer streaming entre dos VDRs.</p>

### Actualizar el firmware</h1>

<p>La manera m&aacute;s sencilla, una vez compilado el firmware, es copiar el fichero .ofi generado al gigaset a trav&eacute;s de ftp o con una unidad USB. Seguidamente usar el plugin filebrowser para seleccionar el archivo .ofi y pulsar el comando &quot;Instalar tras apagar&quot; y pulsa el bot&oacute;n de encendido/apagado.</p>

### Qu&eacute; hay que guardar para que al actualizar el firmware no perdamos las configuraciones, programaci&oacute;n de grabaciones, canales, etc.

<p>A partir de la versi&oacute;n 0.4 hay una orden (men&uacute; &quot;Configuraci&oacute;n &gt; &Oacute;rdenes &gt;&nbsp; Gestionar configuraciones... &gt;Guardar configuraci&oacute;n en disco&quot;) para guardar la configuraci&oacute;n en el directorio de grabaciones. En la siguiente instalaci&oacute;n del firmware s&oacute;lo tendr&aacute;s que configurar el directorio de grabaciones (desde el propio Gigaset si no lo hiciste en la generaci&oacute;n del firmware) y usar la orden &quot;Configuraci&oacute;n &gt; &Oacute;rdenes &gt; Gestionar configuraciones... &gt; Cargar configuraci&oacute;n desde disco&quot;.</p>

<p>&nbsp;El script utilizado para estas &oacute;rdenes es /etc/vdr/backup_vdr_conf y tambi&eacute;n se puede ejecutar desde telnet.</p>

### D&oacute;nde buscar m&aacute;s informaci&oacute;n

<ul>
<li><a href="http://www.linuxtv.org/vdrwiki/index.php/VDR_User%27s_Manual">Manual de vdr</a> (en ingl&eacute;s): Nuestra versi&oacute;n de vdr tiene algunos cambios respecto a la versi&oacute;n para PC, pero la mayor&iacute;a de las instrucciones de este manual son v&aacute;lidad para nuestro equipo.</li>
</ul>