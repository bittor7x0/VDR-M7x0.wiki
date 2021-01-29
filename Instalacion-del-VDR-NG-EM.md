<p>Para poder instalar el firmware vdr-ng-em hay que seguir dos pasos principales:</p>
<p><a href="/wiki/show/VDR-M7x0/Instalaci%C3%B3n_del_VDR-NG-EM#generar">1. Generar el firmware.</a></p>
<p><a href="/wiki/show/VDR-M7x0/Instalaci%C3%B3n_del_VDR-NG-EM#instalar">2. Instalar el firmware en el equipo.</a></p>
<h1><span style="color: #800000;"><a name="generar"></a>1. Generar el firmware.</span></h1>
<p>&nbsp;</p>
<p>El firmware puede generarse de dos formas distintas seg&uacute;n el sistema operativo que usemos.</p>
<ul>
<li><span style="font-size: small;"><a href="/wiki/show/VDR-M7x0/Instalaci%C3%B3n_del_VDR-NG-EM#instalacion_windows">Windows</a></span> </li>
<li><a href="/wiki/edit/VDR-M7x0/Instalaci%C3%B3n_del_VDR-NG-EM#instalacion_linux"></a><span style="font-size: small;"><a href="/wiki/show/VDR-M7x0/Instalaci%C3%B3n_del_VDR-NG-EM#instalacion_linux">Linux </a></span></li>
</ul>
<p><a name="instalacion_windows" title="instalacion_windows"></a><span style="color: #ff0000;"><strong>Windows:</strong></span></p>
<p>Antes de nada, dar las gracias a gambler del foro <a href="http://www.open7x0.org/arena">open7x0.org</a> que nos ha dado permiso para re-distribuir los binarios de su builder en esta versi&oacute;n bajo la <a href="http://en.wikipedia.org/wiki/ISC_license">licencia ISC</a>.</p>
<p><br />Para generar el firmware en Windows, puedes hacerlo de dos maneras:</p>
<ul>
<li>Puedes probar el nuevo <strong><a href="/spaces/VDR-M7x0/documents/dYmeLESP4r3y8yab7jnrAJ/download/vdr-install-wizard.tar.gz">Asistente de descarga y configuraci&oacute;n b&aacute;sica para Windows</a>:&nbsp;</strong> Descarga el archivo <a href="/spaces/VDR-M7x0/documents/dYmeLESP4r3y8yab7jnrAJ/download/vdr-install-wizard.tar.gz">vdr-install-wizard.tar.gz</a>, descompr&iacute;melo, por ejemplo con <a href="http://www.winzip.com/es/downwz.htm">winzip</a> o <a href="http://www.winrar.es/">winrar</a>, y ejecuta el fichero "descarga.bat". El asistente te ir&aacute; guiando en el proceso de descarga y configuraci&oacute;n. Los valores por defecto que aparecen en las preguntas que realiza suelen ser los adecuados para la mayor&iacute;a de los casos. Al final del proceso tendr&aacute;s un archivo <strong>.wsw</strong> o <strong>.ofi</strong> en el mismo directorio en el que est&aacute; el install.bat. Para instalar el firmware generado, sigue las instrucciones que aparecen m&aacute;s abajo, seg&uacute;n el formato que hayas escogido:<br /> 
<ul>
<li><a href="/wiki/show/VDR-M7x0/Instalaci%C3%B3n_del_VDR-NG-EM#4enchufados">Instalaci&oacute;n del firmware tipo .wsw (men&uacute; de los 4 enchufados)</a>.</li>
<li><a href="/wiki/show/VDR-M7x0/Instalaci%C3%B3n_del_VDR-NG-EM#ofi">Instalaci&oacute;n del firmware tipo .ofi</a></li>
</ul>
NOTA para los usuarios m&aacute;s avanzados: si quieres ver una ventana ms-dos, con informaci&oacute;n de como se va desarrollando el proceso de descarga, ejecuta el archivo "descarga-avanzada.cmd" en lugar de "descarga.bat". </li>
</ul>
<p>&nbsp;</p>
<ul>
<li><strong>M&eacute;todo tradicional de descarga</strong>, que consiste en los pasos que se enumeran a continuaci&oacute;n:</li>
</ul>
<p>1. Descargar los ficheros:<br />* El instalador para windows <a href="/spaces/files/duJCj4MTur3kiaabIlDkbG">FW_VDR-NG-EM_Builder.zip</a><br />* Los logos del skin enigma para las cadenas espa&ntilde;olas, <a href="/spaces/files/duJCj4MTur3kiaabIlDkbG">Logos_Skin_Enigma_(v0.x).rar</a><br /><br />2. Descomprimir FW_VDR-NG-EM_Builder.zip en una carpeta<br /><br />3. Ejecutar el archivo .bat m7x0-vdr-EM-fwbuilder-0.0.5.bat<br /><br />4. Responder a las preguntas que realiza:</p>
<p>Choose firmware type.<br />Firmware type (1=ofi 2=wsw):2 (en este caso yo he puesto 2, para instalar desde el men&uacute; de los cuatro enchufazos)<br />Choose version type.<br />Version type (1=pro 2=lite):<br />Download orig firmware.<br />...... Con ello comienza la descarga del firmware, y vienen m&aacute;s preguntas:<br />Basic configuration.<br />En el caso de haber seleccionado la versi&oacute;n pro, hace varias preguntas relacionadas con la configuraci&oacute;n de red:<br />Use DHCP (Y / N): responder seg&uacute;n sea el caso<br />... m&aacute;s preguntas seg&uacute;n el caso<br />Set video dir<br />/var/media/: disk-volume-0 (en mi caso, el nombre que le asigna al disco duro es disk-volume-0, no s&eacute; si es as&iacute; en general o no). No obstante, una vez est&aacute; instalado se puede revisar este par&aacute;metro)<br /><br />5. Despu&eacute;s aparece el mensaje<br />Now, you have the time to edit additional files in:<br />temp/rootfs_dir_m740_pro/etc (o temp/rootfs_dir_m740_lite/etc si has seleccionado la versi&oacute;n lite)<br />Please use a unix compatible editor, don't use notepad!<br /><br />Este es el momento en el que pod&eacute;is utilizar para modificar algunas cosas de la configuraci&oacute;n. No obstante, el firm es tan completo, que no es necesario realizar ninguna acci&oacute;n en este punto. De hecho, contiene un <a href="/wiki/show/VDR-M7x0/Plugins_para_el_VDR-NG-EM">plugin de setup</a> que permite configurar todos los par&aacute;metros del firmware VDR a traves de men&uacute;s en pantalla.<br />Sin embargo, yo tengo debilidad en disponer de los logos de las cadenas en el skin enigmaNG. Para ello, basta con descomprimir el contenido del archivo Logos_Skin_Enigma en la carpeta /etc/vdr/plugins/skinenigmang/. Se crear&aacute; una carpeta denominada hqlogos/ con los logos de las cadenas nacionales.<br /><br />6. En el caso de que dispongas de una versi&oacute;n anterior de vdr, en este momento puedes copiar los ficheros channels.conf y timers.conf que se encuentran en tu gigaset en la carpeta /etc/vdr/ (para ello necesitas tener conectado el giga a la red, y disponer de un cliente ftp para windows, como por ejemplo <a href="http://filezilla-project.org/">FileZilla</a>) a la carpeta temp/rootfs_dir_m740_pro/etc/vdr. Con ello, mantendr&aacute;s la configuraci&oacute;n de canales que ten&iacute;as, y las grabaciones programadas.<br />No obstante, el VDR-NG-EM dispone de una selecci&oacute;n de canales ya "pre-sintonizados" para varias zonas geogr&aacute;ficas.<br /><br /><a name="Instalacion_m750T" title="Instalacion_m750T"></a>7. <span style="text-decoration: underline;">Instalaci&oacute;n del firmware en un M750 T EPG</span><br />Para poder seguir instalando posteriormente versiones para este equipo es necesario editar el archivo<br />temp/rootfs_dir_m740_pro/etc/rc.conf (o temp/rootfs_dir_m740_lite/etc/rc.conf para la versi&oacute;n lite)<br />y eliminar el texto check-flash.<br />Un ejemplo de c&oacute;mo est&aacute; por defecto:<br />pic_tool_flags="-s time pictosys reset-boot check-flash led middle off"<br />y c&oacute;mo tiene que quedar:<br />pic_tool_flags="-s time pictosys reset-boot led middle off"<br /><br />8. Ahora tienes que volver al instalador, pulsar una tecla, y te crear&aacute; el fichero vdr-fw-m740.wsw, listo para instalar mediante el men&uacute; de los 4 enchufazos. Cuando lo instales, en primer lugar, realiza un Factory Reset, y despu&eacute;s instala el fw.<br /><br />9. Si has instalados los logos de las cadenas del Skin EnigmaNG, para activarlos tienes que ir a Men&uacute; -&gt; Configuraci&oacute;n -&gt; Plugins -&gt; Skinenigma -&gt; Logos y s&iacute;mbolos -&gt; y estableces el valor "Si" en Mostrar S&iacute;mbolos y Mostrar logos de los canales.</p>
<p><a name="instalacion_linux" title="instalacion_linux"></a><span style="color: #ff0000;"><strong>Linux:</strong></span>&nbsp; Para generar el firmware es necesario compilarlo.</p>
<p>1. Instalar paquetes necesarios para la compilaci&oacute;n, en Ubuntu y derivados ejecutar en un terminal este comando:</p>
<blockquote>
<pre><span style="font-family: courier new,courier; font-size: x-small;"># sudo apt-get install&nbsp; build-essential subversion make automake bison binutils genext2fs&nbsp; gcc-3.4 texinfo libmpfr-dev patch zlib1g-dev libncurses5-dev</span><br /></pre>
</blockquote>
<p>&nbsp;2. El compilador gcc a usar ser&aacute; el de la versi&oacute;n 3.4:</p>
<blockquote>
<pre><span style="font-family: courier new,courier; font-size: x-small;"># export CC=/usr/bin/gcc-3.4</span></pre>
</blockquote>
<p>3. Cambiar el enlace simb&oacute;lico a /bin/sh</p>
<blockquote>
<pre><span style="font-family: courier new,courier; font-size: x-small;"># sudo ln -fs /bin/bash /bin/sh</span></pre>
</blockquote>
<p>4. Descargar del svn los ficheros necesarios</p>
<blockquote>
<ul>
<li><span style="font-size: x-small;">Para la versi&oacute;n stable:</span></li>
</ul>
</blockquote>
<blockquote>
<pre><span style="font-family: courier new,courier; font-size: x-small;"># svn checkout -q http://svn.assembla.com/svn/VDR-M7x0/stable ./VDR-NG-EM</span></pre>
</blockquote>
<blockquote>
<ul>
<li><span style="font-size: x-small;">Para la versi&oacute;n unstable:</span></li>
</ul>
</blockquote>
<blockquote>
<pre><span style="font-family: courier new,courier; font-size: x-small;"># svn checkout -q http://svn.assembla.com/svn/VDR-M7x0/unstable ./VDR-NG-EM</span></pre>
</blockquote>
<p>&nbsp;5. Elegir que versi&oacute;n queremos compilar, la <em>Lite</em> o la <em>Pro</em>.La versi&oacute;n por defecto es la <em>Pro</em></p>
<blockquote>
<p>Para compilar la versi&oacute;n <em>Lite</em> editar el fichero <em>./VDR-NG-EM/make-fw</em> y establecer el par&aacute;metro vdr_version a lite:</p>
</blockquote>
<blockquote>
<pre> <span style="font-family: courier new,courier; font-size: x-small;">vdr_version="lite"</span></pre>
</blockquote>
<p>6. Prepara entorno de compilaci&oacute;n:</p>
<blockquote>
<pre><span style="font-family: courier new,courier; font-size: x-small;"># cd ./VDR-NG-EM</span></pre>
<pre><span style="font-family: courier new,courier; font-size: x-small;"># ./make-fw</span></pre>
</blockquote>
<p>7. Establecer opciones de la version (OPCIONAL).</p>
<p>&nbsp;&nbsp; Este paso es opcional, antes de ejecutar el make de compilaci&oacute;n podemos cambiar las opciones de la versi&oacute;n en el fichero:</p>
<blockquote>
<ul>
<li><span style="font-size: x-small;">Para la versi&oacute;n <em>Pro</em>:</span></li>
</ul>
<blockquote><em><span style="font-size: x-small;">VDR-NG-EM/Addons/Files/pro/.config</span></em></blockquote>
</blockquote>
<blockquote>
<ul>
<li><span style="font-size: x-small;">Para la versi&oacute;n <em>Lite</em>:</span></li>
</ul>
<blockquote><em><span style="font-size: x-small;">VDR-NG-EM/Addons/Files/lite/.config</span></em> &nbsp;</blockquote>
</blockquote>
<p>8. Instalaci&oacute;n del firmware en un M750T&nbsp; EPG</p>
<blockquote>
<p>Este punto es similar a el caso de <a href="/wiki/show/VDR-M7x0/Instalaci%C3%B3n_del_VDR-NG-EM#Instalacion_m750T">Windows </a></p>
</blockquote>
<p><span style="font-size: x-small;">9.&nbsp; Compilar el firmware</span></p>
<blockquote>
<pre><span style="font-family: courier new,courier; font-size: x-small;"># cd VDR-NG-FW </span></pre>
</blockquote>
<blockquote>
<pre><span style="font-family: courier new,courier; font-size: x-small;"># make</span></pre>
</blockquote>
<p><span style="font-size: x-small;">10. Tendremos el firmware generado en alguno de los siguientes ficheros seg&uacute;n el formato.</span></p>
<blockquote>
<p><strong><em><span style="font-size: x-small;">VDR-NG-EM/</span></em>VDR-NG-FW/open7x0.org-m740.ofi&nbsp;&nbsp; </strong></p>
</blockquote>
<blockquote>
<p><strong>VDR-NG-EM/VDR-NG-FW/open7x0.org-m740.wsw </strong></p>
</blockquote>
<p>&nbsp;</p>
<h1><span style="color: #800000;"><a name="instalar"></a>2. Instalar el firmware en el equipo.</span></h1>
<p><!-- 	 	 --></p>
<h1><a name="4enchufados"></a>Instalaci&oacute;n del firmware tipo .wsw (men&uacute; de los 4 enchufados)</h1>
<p>1. Para instalar el firm desde el men&uacute; de los 4 enchufados, necesitas primero haber descargado y generado el fichero <strong>.wsw</strong>. Para ello sigue las instrucciones de <a href="/wiki/show/VDR-M7x0/Instalaci%C3%B3n_del_VDR-NG-EM#instalacion_windows">descarga para Windows</a> o <a href="/wiki/show/VDR-M7x0/Instalaci%C3%B3n_del_VDR-NG-EM#instalacion_linux">descarga para Linux</a> comentados con anterioridad.</p>
<p>2. Copias el archivo <strong>.wsw</strong> en una memoria stick-usb y lo conectas al Giga.</p>
<p>3. Desconectas el giga de la red el&eacute;ctrica.</p>
<p>4. Conectas el giga a la red el&eacute;ctrica y cuando el LED central se enciende del todo (1 segundo aproximadamente) lo desconectas y as&iacute; hasta un total de 4 veces. Con ello accedes al denominado men&uacute; de los 4 enchufados.</p>
<p>5. Seleccionas la opci&oacute;n "Unpdate from usb disk" y eliges "open7x0.org-fecha", donde en "fecha" te aparece la fecha de cuando has creado el fichero <strong>.wsw</strong>.</p>
<p>6. Aparece el mensaje en pantalla "Please wait while updating the system...". Este proceso dura unos minutos.</p>
<p>7. Cuando termina, aparece una pantalla en negro. tienes que volver al men&uacute; de los 4 enchufados, seleccionar primero "factory reset" y cuando termine "reboot".</p>
<p>8. Despu&eacute;s de unos 30 segundos, vuelve a aparecer otra pantalla en negro, pero no hay que preocuparse, el firm ya est&aacute; instalado. Pulsa MENU en tu mando a distancia para comenzar la configuraci&oacute;n del sistema. Puedes encontrar m&aacute;s informaci&oacute;n de este proceso en <a href="/wiki/show/VDR-M7x0/#ahoraque">Acabo de instalar el firmware VDR, &iquest;y ahora que?</a></p>
<p>Este proceso est&aacute; ilustrado en el siguiente <a href="http://www.youtube.com/watch?v=PBogRBvHL0w">v&iacute;deo</a>.</p>
<h1><a name="ofi"></a>Instalaci&oacute;n del firmware tipo .ofi <br /></h1>
<p>Con el firmware en formato .ofi podremos instalar el VDR viniendo desde cualquier firm anterior.</p>
<p>En primer lugar copia el archivo .ofi en una localizaci&oacute;n accesible del giga, por ejemplo en el disco duro del giga.</p>
<p>Ahora tienes dos posibilidades (dependiendo de si tenemos ya VDR u otro fim)</p>
<p>1. Mediante el plugin filebrowser navegas por el sistema de archivos del giga, hasta localizar el fichero <strong>.ofi</strong>. Pulsas en "Instalar al apagar", y cuando apagues el equipo, se instalar&aacute; el firm, y se ejecutar&aacute; un factory reset.</p>
<p>2. (Viniendo de otro firm), entramos por telnet al giga y ejecutamos lo siguiente:</p>
<p>mkdir /data/SI (esto hace que no haga falta hacer un FR despues de instalar el firm)</p>
<p>umount -l /data</p>
<p>cp /var/media/USB-HDD-1/open7x0.org-m740.ofi /var/tmp/open7x0.org-m740.ofi (con esto copiamos el firm al directorio temporal del giga)</p>
<p>chmod 555 /var/tmp/open7x0.org-m740.ofi</p>
<p>Si venimos de firms LOCKO ejecutar stop-wbx.sh para matar el wavebox, y si venimos de firms Lemmi kill-wavebox</p>
<p>Y luego ejecutamos el fichero <strong>.ofi </strong>directamente desde telnet con: /var/tmp/open7x0.org-m740.ofi</p>
<p><span class="corners-top"><span></span></span></p>
<p><!-- 		@page { margin: 2cm } 		P { margin-bottom: 0.21cm } --></p>
<p><a href="/wiki/show/VDR-M7x0/Indice_General">Wiki - Indice General</a></p>