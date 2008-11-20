<p>El firmware puede generarse de dos formas distintas seg&uacute;n el sistema operativo que usemos.</p>
<ul>
<li><span style="font-size: small;"><a href="/wiki/show/VDR-M7x0/Instalaci%C3%B3n_del_VDR-NG-EM#instalacion_windows">Windows</a></span> </li>
<li><a href="/wiki/edit/VDR-M7x0/Instalaci%C3%B3n_del_VDR-NG-EM#instalacion_linux"></a><span style="font-size: small;"><a href="/wiki/show/VDR-M7x0/Instalaci%C3%B3n_del_VDR-NG-EM#instalacion_linux">Linux </a></span> </li>
</ul>
<p><a name="instalacion_windows" title="instalacion_windows"></a><span style="color: #ff0000;"><strong>Windows: <br /></strong></span></p>
<blockquote>
<p>Antes de nada, dar las gracias a <em>gambler</em> del foro <a href="http://www.open7x0.org/arena">open7x0.org</a> que nos ha dado permiso para re-distribuir los binarios de su builder en esta versi&oacute;n bajo la <a href="http://en.wikipedia.org/wiki/ISC_license">licencia ISC</a>.</p>
</blockquote>
<p>Para generar el firmware en Windows, se puede hacer de dos maneras:</p>
<ul>
<li>Probar el nuevo <strong><a href="/spaces/VDR-M7x0/documents/dYmeLESP4r3y8yab7jnrAJ/download/vdr-install-wizard.tar.gz">Asistente de descarga y configuraci&oacute;n b&aacute;sica para Windows</a>:</strong> Descarga el archivo <a href="/spaces/VDR-M7x0/documents/dYmeLESP4r3y8yab7jnrAJ/download/vdr-install-wizard.tar.gz">vdr-install-wizard.tar.gz</a>, descompr&iacute;melo y ejecuta el fichero "install.bat". El asistente te ir&aacute; guiando en el proceso de descarga y configuraci&oacute;n. Los valores por defecto que aparecen en las preguntas que realiza suelen ser los adecuados para la mayor&iacute;a de los casos. No obstante, es necesario leer el m&eacute;todo tradicional de descarga, para entender bien el proceso.</li>
</ul>
<ul>
<li><strong>M&eacute;todo tradicional de descarga</strong>, que consiste en los pasos que se enumeran a continuaci&oacute;n:</li>
</ul>
<p>1. Descargar el fichero<br />&nbsp; Instalador para windows <a href="/spaces/VDR-M7x0/documents/bgkuhyfB4r3yjlab7jnrAJ/download/FW_VDR-NG-EM_builder.zip">FW_VDR-NG-EM_Builder.zip</a><br /> <br /> 2. Descomprimir <em>FW_VDR-NG-EM_Builder.zip</em> en una carpeta<br /> <br /> 3. Ejecutar el archivo .bat <em>m7x0-vdr-EM-fwbuilder-0.0.5.bat</em> <br /> <br /> 4. A continuaci&oacute;n el programa nos preguntara por unas opciones b&aacute;sicas para generar el firmware</p>
<blockquote>
<pre>Choose firmware type.<br />Firmware type (1=ofi 2=wsw):</pre>
</blockquote>
<ul>
<li>&gt;&gt; 2 &lt;&lt; Para poder instalar desde el men&uacute; de los cuatro enchufazos (recomendado si no &eacute;stas familiarizado con el formato ofi).</li>
<li>&gt;&gt; 1 &lt;&lt; Para actualizar desde una versi&oacute;n previa de VDR.</li>
</ul>
<blockquote>
<pre> Choose version type.<br /> Version type (1=pro 2=lite):</pre>
</blockquote>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <a href="/wiki/show/VDR-M7x0/Versiones_del_VDR-NG-EM" target="_blank" title="Consultar wiki">Consultar &gt;&gt; Versiones del VDR-NG-EM</a></p>
<blockquote>
<pre>&nbsp;&nbsp;&nbsp; Download orig firmware.</pre>
</blockquote>
<p style="padding-left: 30px;">...... Con ello comienza la descarga del firmware.&nbsp; Tarda unos minutos, ten paciencia.</p>
<blockquote>
<pre>Unpack orig firmware.<br />Download o7o-flasher.<br />Download m7x0-kernel-m740_pro.<br />Download list file.<br />Download rootfs_dir_m740_pro.<br />Unpack m7x0-rootfs.<br />Grab orig cramfs. This may take a while....<br />Unpack orig firmware.<br />Download o7o-flasher.<br />Download m7x0-kernel-m740_pro.<br />Download list file.<br />Download rootfs_dir_m740_pro.<br />Unpack m7x0-rootfs.<br />Grab orig cramfs. This may take a while....</pre>
</blockquote>
<p style="padding-left: 30px;">, y vienen m&aacute;s preguntas:</p>
<blockquote>
<pre>Basic configuration.<br />Use DHCP (Y / N):</pre>
</blockquote>
<p style="padding-left: 30px;">En el caso de haber seleccionado la versi&oacute;n pro, hace varias preguntas relacionadas con la configuraci&oacute;n de red (Ip,m&aacute;scara, etc..)&nbsp;  Responder seg&uacute;n corresponda...</p>
<blockquote>
<pre>Set video dir<br /> /var/media/: </pre>
</blockquote>
<p style="padding-left: 30px;">El nombre que le asigna al disco duro USB normalmente es <em>disk-volume-0</em>, pero puede variar. No obstante, se puede dejar en blanco (enter) y una vez tengamos el firmware instalado, lo podemos especificar.</p>
<p>5. Despu&eacute;s aparece el mensaje</p>
<pre>Basic configuration completed<br />.<br />Now, you have the time to edit additional files in:<br />temp/rootfs_dir_m740_pro/etc<br />Please use a unix compatible editor, don't use notepad!<br />.<br />Presione una tecla para continuar . . .</pre>
<p>Este es el momento podemos modificar algunas cosas de la configuraci&oacute;n antes de generar el firm. No obstante, el firm es tan completo, que no es necesario realizar ninguna acci&oacute;n en este punto. De hecho, contiene un <a href="/wiki/show/VDR-M7x0/Plugins_para_el_VDR-NG-EM">plugin de setup</a> que permite configurar todos los par&aacute;metros del firmware VDR a traves de men&uacute;s en pantalla.</p>
<p><br /> 6. En el caso de que dispongamos de una versi&oacute;n anterior de vdr, en este momento podemos copiar los ficheros <em>channels.conf</em> y <em>timers.conf</em> que se encuentran en el gigaset en la carpeta /etc/vdr/ (para ello necesitamos tener conectado el giga a la red, y disponer de un cliente ftp para windows, como por ejemplo <a href="http://filezilla-project.org/">FileZilla</a>) a la carpeta <em>temp/rootfs_dir_m740_pro/etc/vdr</em>. Con ello, mantendremos la configuraci&oacute;n de los canales que teniamos, y las grabaciones programadas.<br /> No obstante, el VDR-NG-EM dispone de una selecci&oacute;n de canales ya "pre-sintonizados" para varias zonas geogr&aacute;ficas.<br /> <br /> <a name="Instalacion_m750T" title="Instalacion_m750T"></a>7. <span style="text-decoration: underline;">Solo para la instalaci&oacute;n del firmware en un M750 T EPG</span><br /> Para poder seguir instalando posteriormente versiones para este equipo es necesario editar el archivo<br /> temp/rootfs_dir_m740_pro/etc/rc.conf (o temp/rootfs_dir_m740_lite/etc/rc.conf para la versi&oacute;n lite)<br /> y eliminar el texto check-flash.<br /> Un ejemplo de c&oacute;mo est&aacute; por defecto:</p>
<pre> pic_tool_flags="-s time pictosys reset-boot check-flash led middle off"</pre>
<p>y c&oacute;mo tiene que quedar:</p>
<pre> pic_tool_flags="-s time pictosys reset-boot led middle off"</pre>
<p><br /> 8. Ahora volvemos al instalador (pulsamos una tecla), y tendremos el firmware generado fichero vdr-fw-m740.wsw o vdr-fw-m740.ofi (seg&uacute;n hallamos elegido previamente) listo para instalarlo en nuestro equipo.</p>
<p><a name="instalacion_linux" title="instalacion_linux"></a><span style="color: #ff0000;"><strong>Linux:</strong></span>&nbsp; Para generar el firmware es necesario compilarlo.</p>
<p>1. Instalar paquetes necesarios para la compilaci&oacute;n, en Ubuntu y derivados ejecutar en un terminal este comando:</p>
<blockquote>
<pre># sudo apt-get install&nbsp; build-essential subversion make automake bison binutils genext2fs&nbsp; gcc-3.4 texinfo libmpfr-dev patch zlib1g-dev libncurses5-dev<br /></pre>
</blockquote>
<p>&nbsp;2. El compilador gcc a usar ser&aacute; el de la versi&oacute;n 3.4:</p>
<blockquote>
<pre># export CC=/usr/bin/gcc-3.4</pre>
</blockquote>
<p>3. Cambiar el enlace simb&oacute;lico a /bin/sh</p>
<blockquote>
<pre># sudo ln -fs /bin/bash /bin/sh</pre>
</blockquote>
<p>4. Descargar del svn los ficheros necesarios</p>
<ul>
</ul>
<ul>
<li><span style="font-size: x-small;">Para la versi&oacute;n stable:</span></li>
</ul>
<blockquote>
<ul>
</ul>
</blockquote>
<ul>
</ul>
<blockquote>
<pre># svn checkout -q http://svn.assembla.com/svn/VDR-M7x0/stable ./VDR-NG-EM</pre>
</blockquote>
<ul>
</ul>
<ul>
<li><span style="font-size: x-small;">Para la versi&oacute;n unstable:</span></li>
</ul>
<blockquote>
<ul>
</ul>
</blockquote>
<blockquote>
<pre># svn checkout -q http://svn.assembla.com/svn/VDR-M7x0/unstable ./VDR-NG-EM</pre>
</blockquote>
<p>&nbsp;5. Elegir que versi&oacute;n queremos compilar, la <em>Lite</em> o la <em>Pro</em>.La versi&oacute;n por defecto es la <em>Pro</em></p>
<p style="padding-left: 30px;">Para compilar la versi&oacute;n <em>Lite</em> editar el fichero <em>./VDR-NG-EM/make-fw</em> y establecer el par&aacute;metro vdr_version a lite:</p>
<blockquote>
<pre> vdr_version="lite"</pre>
</blockquote>
<p>6. Prepara entorno de compilaci&oacute;n:</p>
<blockquote>
<pre># cd ./VDR-NG-EM</pre>
<pre># ./make-fw</pre>
</blockquote>
<p>7. Establecer opciones de la version (OPCIONAL).</p>
<p>&nbsp;&nbsp; Este paso es opcional, antes de ejecutar el make de compilaci&oacute;n podemos cambiar las opciones de la versi&oacute;n en el fichero:</p>
<ul>
<li>Para la versi&oacute;n Pro: <em>VDR-NG-EM/Addons/Files/pro/.config</em></li>
</ul>
<ul>
<li>Para la versi&oacute;n Lite: <em>VDR-NG-EM/Addons/Files/lite/.config</em> &nbsp;</li>
</ul>
<p>8. Instalaci&oacute;n del firmware en un M750T&nbsp; EPG</p>
<blockquote>
<p>Este punto es similar a el caso de <a href="/wiki/show/VDR-M7x0/Instalaci%C3%B3n_del_VDR-NG-EM#Instalacion_m750T">Windows </a></p>
</blockquote>
<p><span style="font-size: x-small;">9.&nbsp; Compilar el firmware</span></p>
<blockquote>
<pre># cd VDR-NG-FW </pre>
</blockquote>
<blockquote>
<pre># make</pre>
</blockquote>
<p><span style="font-size: x-small;">10. Tendremos el firmware generado en alguno de los siguientes ficheros seg&uacute;n el formato.</span></p>
<ul>
</ul>
<ul>
<li>VDR-NG-EM/VDR-NG-FW/open7x0.org-m740.ofi</li>
<li>VDR-NG-EM/VDR-NG-FW/open7x0.org-m740.wsw</li>
</ul>
<ul>
</ul>
<p><strong><span style="color: #ff0000;">(Comun) Instalaci&oacute;n del Firmware en formato "WSW" o "OFI"<br /></span></strong></p>
<p>WSW : Una vez tengamos el fichero copiado en un USB, activamos el men&uacute; de los 4 enchufazos. Cuando se instale, en primer lugar se debe realizar un Factory Reset y despu&eacute;s instalar el firmware.</p>
<p>OFI :</p>
<p><a href="/wiki/show/VDR-M7x0/Indice_General">Wiki - Indice General</a></p>