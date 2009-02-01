<p style="text-align: justify;">Para facilitar la colaboraci&oacute;n de quienes menos saben (entre quienes se cuenta el que esto escribe) se incluyen estas notas que pretenden explicar c&oacute;mo modificar los distintos componentes del firmware de nuestro equipo y subir dichos cambios al SVN.</p>
<p style="text-align: justify;">Distingamos cuatro tipos de operaciones a realizar:</p>
<p style="text-align: justify; padding-left: 30px;">&bull; [[#Compilaci&oacute;n de un nuevo plugin para uso propio.]]</p>
<p style="text-align: justify; padding-left: 30px;">&bull;	[[#Modificaci&oacute;n de un plugin propio de la Edici&oacute;n Mejorada.]]</p>
<p style="text-align: justify; padding-left: 30px;">&bull;	[[#Modificaci&oacute;n de un plugin de open7x.org.]]</p>
<p style="text-align: justify; padding-left: 30px;">&bull;	[[#Modificaci&oacute;n de VDR en s&iacute;.]]</p>
<p style="text-align: justify;">Antes de llevar a cabo las modificaciones, en conveniente asegurarse de que puedes compilar tanto el firmware como los plugins y el vdr. De esta forma, nos aseguramos de que los problemas los pondremos nosotros. ;-)</p>
<p style="text-align: justify;">&nbsp;</p>
<h1>Compilaci&oacute;n de un nuevo plugin para uso propio.</h1>
<p>Caso t&iacute;pico, uno que publiquen los alemanes en su foro (como el weatherng en su momento) y que te de por probar.</p>
<p>Se borra el directorio</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-NG</span></p>
</blockquote>
<p>y desde</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/</span></p>
</blockquote>
<p>se ejecuta</p>
<blockquote>
<p><span style="font-family: courier new,courier;">$ ./make-plugins</span></p>
</blockquote>
<p>Se sit&uacute;a el directorio que contiene los ficheros fuente del plugin en</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-NG/PLUGINS/src/nombredelplugin/</span></p>
</blockquote>
<p>resta  s&oacute;lo ejecutar de nuevo</p>
<blockquote>
<p><span style="font-family: courier new,courier;">$ ./make-plugins</span></p>
</blockquote>
<p>y el plugin estar&aacute; compilado en</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-NG/PLUGINS/lib/</span></p>
<p><span style="font-family: courier new,courier;"><br /></span></p>
</blockquote>
<h1>Modificaci&oacute;n de un plugin propio de la Edici&oacute;n Mejorada.</h1>
<p>Son aquellos que se a&ntilde;aden en nuestra versi&oacute;n o que se modifican respecto a la versi&oacute;n que emplean los alemanes. Se distinguen f&aacute;cilmente porque sus ficheros fuente se encuentran en</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-Plugins/Source+patch/</span></p>
</blockquote>
<p>Si se elige un plugin cualquiera (por ejemplo el de ayuda) y se entra en su directorio</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-Plugins/Source+patch/aide-0.0.3/</span></p>
</blockquote>
<p>se ver&aacute; que aparecen:</p>
<p>Un directorio de igual nombre al que se le ha a&ntilde;adido la terminaci&oacute;n -orig</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-Plugins/Source+patch/aide-0.0.3/aide-0.0.3-orig/</span></p>
</blockquote>
<p>son los ficheros fuente originales del plugin, en la versi&oacute;n indicada.</p>
<p>Un fichero</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-Plugins/Source+patch/aide-0.0.3/vdr-m7x0.patch</span></p>
</blockquote>
<p>que contiene los cambios que se han hecho en los ficheros contenidos en el directorio -orig para generar los ficheros fuente que realmente se compilan.</p>
<p>Durante el proceso de compilaci&oacute;n de los plugins se crean diversos directorios entre los que est&aacute; el que contiene los ficheros fuente de todos los plugins ya parcheados. Se encuentran en la ruta</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-NG/PLUGINS/src/</span></p>
</blockquote>
<p>Sobre el directorio del plugin elegido haremos nuestras modificaciones, en nuestro caso en</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-NG/PLUGINS/src/aide/</span></p>
</blockquote>
<p>Sin embargo, para que al ejecutar make-plugins no se sobrescriban los cambios, as&iacute; como para trabajar con el c&oacute;digo parcheado de forma que el plugin funcione, debemos hacer:</p>
<p><strong>Opci&oacute;n 1:</strong></p>
<blockquote>
<p><br /><span style="font-family: courier new,courier;">$ PATH=/donde/lo/tengais/VDR-NG-EM/VDR-NG-FW/m7x0_xtc_uclibc_Linux-i686/bin:$PATH</span></p>
<p><span style="font-family: courier new,courier;">$ export PATH</span></p>
</blockquote>
<p>y desde</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-NG/</span></p>
</blockquote>
<p>se ejecuta</p>
<blockquote>
<p><span style="font-family: courier new,courier;">$ make plugins</span></p>
</blockquote>
<p>(sin "-", con un espacio).</p>
<p>De esta forma se compilan los plugins.</p>
<p><strong>Opci&oacute;n 2:</strong></p>
<p>Consiste en esencia en partir el script make-plugins en dos: uno que actualiza y parchea los plugins:</p>
<blockquote>
<p><span style="font-family: courier new,courier;">#!/bin/bash</span></p>
<p><span style="font-family: courier new,courier;">vdr=VDR-NG<br />plugins=VDR-Plugins/Source+patch<br />vdr_plugins=$vdr/PLUGINS/src<br />vdr_plugins_lib=$vdr/PLUGINS/lib<br />TC_bin=`pwd`/VDR-NG-FW/m7x0_xtc_uclibc_`uname`-`uname -m`/bin</span></p>
<p><span style="font-family: courier new,courier;">if [[ ! -d "$TC_bin" ]]<br />then<br />&nbsp;&nbsp; echo "ToolChain-bin dir not found: $TC_bin" 1&gt;&amp;2<br />&nbsp;&nbsp; exit 1<br />else<br />&nbsp;&nbsp; export PATH="$TC_bin:$PATH"<br />fi</span></p>
<p><span style="font-family: courier new,courier;"># Patching plugins<br />for dp in `ls $plugins `; do<br />&nbsp; if [ -d $plugins/$dp ] ; then<br />&nbsp;&nbsp;&nbsp; for dps in `ls $plugins/$dp/`; do<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; if [ -d $plugins/$dp/$dps ] ; then<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; dptarget=`echo $dps | cut -d'-' -f1`</span></p>
<p><span style="font-family: courier new,courier;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; # Clean patch<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; rm -rf $vdr_plugins/$dptarget/<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; mkdir $vdr_plugins/$dptarget/</span></p>
<p><span style="font-family: courier new,courier;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; # Copy plugin<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; cp -Trf $plugins/$dp/$dps $vdr_plugins/$dptarget<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; find $vdr_plugins/$dptarget/ '(' -name '.svn'  ')' -exec rm -rf {} \; 2&gt; /dev/null</span></p>
<p><span style="font-family: courier new,courier;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; # Patching plugins<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ./VDR-NG-FW/patches/patch-kernel.sh $vdr_plugins/$dptarget/ $plugins/$dp<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; fi<br />&nbsp;&nbsp;&nbsp; done<br />&nbsp; fi<br />done;<br /></span></p>
</blockquote>
<p><br />que usar&iacute;amos para preparar los plugins antes de hacer nuestras modificaciones.</p>
<p>Y un segundo que lanza la compilaci&oacute;n en s&iacute;:</p>
<blockquote>
<p><span style="font-family: courier new,courier;">#!/bin/bash</span></p>
<p><span style="font-family: courier new,courier;">vdr=VDR-NG<br />plugins=VDR-Plugins/Source+patch<br />vdr_plugins=$vdr/PLUGINS/src<br />vdr_plugins_lib=$vdr/PLUGINS/lib<br />TC_bin=`pwd`/VDR-NG-FW/m7x0_xtc_uclibc_`uname`-`uname -m`/bin</span></p>
<p><span style="font-family: courier new,courier;">if [[ ! -d "$TC_bin" ]]<br />then<br />&nbsp;&nbsp; echo "ToolChain-bin dir not found: $TC_bin" 1&gt;&amp;2<br />&nbsp;&nbsp; exit 1<br />else<br />&nbsp;&nbsp; export PATH="$TC_bin:$PATH"<br />fi</span></p>
<p><span style="font-family: courier new,courier;"># Compiling plugins<br />( cd $vdr; make plugins )</span></p>
<p><span style="font-family: courier new,courier;"># Stripping plugins<br />for libvdr in `ls $vdr_plugins_lib ` ; do <br />&nbsp;&nbsp; mips-linux-uclibc-strip $vdr_plugins_lib/$libvdr<br />done;<br /></span></p>
</blockquote>
<p><span style="font-family: courier new,courier;"><br /></span></p>
<p>que emplearemos cada vez que queramos probar un cambio.</p>
<p>De una u otra forma, ya se tienen los plugins compilados, hemos de llevar el nuestro al giga y comprobar u funcionamiento. Los plugins se encuentran compilados en</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-NG/PLUGINS/lib/</span></p>
</blockquote>
<p>Una vez que se han terminado las modificaciones, es necesario crear un parche y subirlo  al SVN. Lo que se pretende es sustituir el parche original por este nuevo, que contendr&aacute; los dos juegos de cambios: los del parche ya existente y los que hemos creado.</p>
<p>Para ello, lo m&aacute;s c&oacute;modo es ir a</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-Plugins/Source+patch/aide-0.0.3/</span></p>
</blockquote>
<p>y crear otro directorio aide-0.0.3. Es decir</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-Plugins/Source+patch/aide-0.0.3/aide-0.0.3/</span></p>
</blockquote>
<p>Copiamos los ficheros fuente que hemos modificado, desde</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-NG/PLUGINS/src/aide/</span></p>
</blockquote>
<p>al directorio reci&eacute;n creado</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-Plugins/Source+patch/aide-0.0.3/aide-0.0.3/</span></p>
</blockquote>
<p>Es conveniente comprobar si hay alg&uacute;n archivo .orig en</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-Plugins/Source+patch/aide-0.0.3/aide-0.0.3/</span></p>
</blockquote>
<p>y en ese caso borrarlo.</p>
<p>Tambi&eacute;n es recomendable, para eliminar posibles binarios, ejecutar desde</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-NG/</span></p>
<p><span style="font-family: courier new,courier;">$ make clean-plugins</span></p>
</blockquote>
<p>Una vez hecho esto, se ejecuta desde el directorio</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-Plugins/Source+patch/aide-0.0.3/</span></p>
</blockquote>
<p>el siguiente comando para generar el parche:</p>
<blockquote>
<p><span style="font-family: courier new,courier;">$ diff -Naurx .svn aide-0.0.3-orig aide-0.0.3 &gt; vdr-m7x0.patch</span></p>
</blockquote>
<p>De forma que se genera un nuevo fichero vdr-m7x0.patch con todos los cambios. Este fichero es el que hay que subir al SVN.</p>
<p>Para ello, una posibilidad es usar un cliente SVN como RapidSVN. A trav&eacute;s de l&iacute;nea de comandos ser&iacute;a</p>
<blockquote>
<p><span style="font-family: courier new,courier;">$ svn commit -m "comentario que se quiera poner" vdr-m7x0.patch</span></p>
</blockquote>
<p>Que desencadena el proceso de subida del fichero.</p>
<p>NOTA: si por lo que fuese en lugar de disponer de los ficheros fuente nuevos, dispusi&eacute;semos de un parche (por ejemplo, que alguien public&oacute; en el foro), para aplicar un parche a unos ficheros fuente dados, desde</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-Plugins/Source+patch/aide-0.0.3/aide-0.0.3/</span></p>
</blockquote>
<p>y con el parche puesto en</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-Plugins/Source+patch/aide-0.0.3/</span></p>
</blockquote>
<p>se har&iacute;a</p>
<blockquote>
<p><span style="font-family: courier new,courier;">$ patch -p1 &lt; ../parche.diff</span></p>
</blockquote>
<p>Para un .diff, se har&iacute;a lo mismo para un .patch.</p>
<p>&nbsp;</p>
<h1>Modificaci&oacute;n de un plugin de open7x.org.</h1>
<p>La diferencia con el caso anterior es que el plugin no aparece en</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-Plugins/Source+patch/</span></p>
</blockquote>
<p>ya que se ha obtenido directamente del repositorio alem&aacute;n. Sin embargo, se compila desde la ruta usual</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-NG/PLUGINS/src/</span></p>
</blockquote>
<p>Es decir, en el caso del plugin filebrowser, por ejemplo, no existe</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-Plugins/Source+patch/filebrowser-0.0.6b/</span></p>
</blockquote>
<p>pero existe</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-NG/PLUGINS/src/filebrowser/</span></p>
</blockquote>
<p>que es donde modificaremos el c&oacute;digo.</p>
<p>La compilaci&oacute;n se lleva a cabo aplicando cualquiera de los dos m&eacute;todos explicados en el punto anterior.</p>
<p>Para subir estos cambios al SVN, se crea una estructura de directorios an&aacute;loga a la que disponemos. Se crean los directorios correspondientes en</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-Plugins/Source+patch/</span></p>
</blockquote>
<p>e incluyendo el README en</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-Plugins/README/</span></p>
</blockquote>
<p>junto con los archivos de configuraci&oacute;n que puedan ser necesarios en</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-Plugins/Config-dir/plugins/</span></p>
</blockquote>
<p>NOTA: para trabajar sobre un plugin contenido en el firmware, es interesante llevar a cabo las siguientes tareas en el giga:</p>
<p>Abrir el fichero</p>
<blockquote>
<p><span style="font-family: courier new,courier;">/etc/rc.local.conf</span></p>
</blockquote>
<p>y eliminar</p>
<blockquote>
<p><span style="font-family: courier new,courier;">/usr/lib/vdr</span></p>
</blockquote>
<p>del par&aacute;metro vdr_plugins, quedando este de la forma siguiente:</p>
<blockquote>
<p><span style="font-family: courier new,courier;">vdr_plugins="/etc/plugins-lib"</span></p>
</blockquote>
<p>Resta ya s&oacute;lo copiar los plugins habilitados en</p>
<blockquote>
<p><span style="font-family: courier new,courier;">/etc/plugins-lib</span></p>
</blockquote>
<p>Esos plugins son los contenidos en el par&aacute;metro vdr_pluginopts del mismo fichero.</p>
<p>&nbsp;</p>
<h1>Modificaci&oacute;n de VDR en s&iacute;.</h1>
<p>El procedimiento es an&aacute;logo al de los plugins (opci&oacute;n 2, ejecutando <span style="font-family: courier new,courier;">make </span>en lugar de <span style="font-family: courier new,courier;">make plugins</span>). Se ejecuta el make-vdr y se hacen cambios en el c&oacute;digo del directorio VDR-NG hasta que ya tengamos lo que queremos. Se renombra el directorio a VDR-NG-mod y se vuelve a ejecutar el make-vdr para tener el c&oacute;digo original del VDR con nuestros parches y se hace un diff entre estos dos directorios.</p>
<p>El parche se coloca en</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/Addons/Files/common/patches/vdr-m7x0/</span></p>
</blockquote>
<p>antes de hacer el commit al SVN.</p>
<p>Igualmente es conveniente antes de hacer un parche con el diff, ejecutar desde</p>
<blockquote>
<p><span style="font-family: courier new,courier;">VDR-NG-EM/VDR-NG/</span></p>
<p><span style="font-family: courier new,courier;">$ make clean</span></p>
</blockquote>
<p>Para eliminar binarios.</p>
<p>NOTA: Para probar el VDR es conveniente situar nuestra versi&oacute;n modificada en alg&uacute;n directorio del disco duro y en el fichero /etc/rc.local.conf modificar el par&aacute;metro vdr_bin para que apunte a la veris&oacute;n modificada. Por ejemplo:</p>
<blockquote>
<p><span style="font-family: courier new,courier;">vdr_bin="/media/ruta/donde/lo/hemos/puesto/vdr"</span></p>
</blockquote>
<p>de manera que ya se puede comprobar su funcionamiento.</p>
<p>[[Indice_General]]</p>
<p>&nbsp;</p>
<p>&nbsp;</p>