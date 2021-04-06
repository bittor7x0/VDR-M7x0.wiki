## Instalación del VDR-NG-EM

<p>Para poder instalar el firmware VDR-NG-EM hay que seguir dos pasos principales:</p>

<ol>
	<li><a href="#1-generar-el-firmware">Generar el firmware.</a></li>
	<li><a href="#2-instalar-el-firmware-en-el-equipo">Instalar el firmware en el equipo.</a></li>
</ol>

<h1><span style="color:#800000"><a name="generar"></a>1. Generar el firmware</span></h1>

<p>
El firmware puede generarse de dos formas distintas seg&uacute;n el sistema operativo que usemos:</p>

<ul>
	<li><a href="#user-content-instalacion_windows">Windows</a></li>
	<li><a href="#user-content-instalacion_linux">Linux</a></li>
</ul>


<p><a name="instalacion_windows"></a> <span style="color:#ff0000"><strong>Generar el fimware en Windows:</strong></span><br />
Para generar el firmware en Windows baja el <strong><a href="https://github.com/bittor7x0/VDR-M7x0/releases/latest">la &uacute;ltima versi&oacute;n del asistente de descarga y configuraci&oacute;n b&aacute;sica de VDR-NG-EM para Windows</a></strong>, descompr&iacute;melo y ejecuta el fichero &quot;firmware-builder.bat&quot;.<br /><br />
El asistente te ir&aacute; guiando en el proceso de descarga y configuraci&oacute;n.<br />
Los valores por defecto que aparecen en las preguntas que realiza suelen ser los adecuados para la mayor&iacute;a de los casos.<br /><br />
Al final del proceso habr&aacute; un archivo <strong>.wsw</strong> o <strong>.ofi</strong> en el mismo directorio en el que est&aacute; el&nbsp;firmware-builder.bat.<br />
Para instalar el firmware generado, seguir las instrucciones que aparecen m&aacute;s abajo, seg&uacute;n el formato escogido:</p>

<ul>
	<li><a href="#user-content-4enchufados">Instalaci&oacute;n del firmware tipo <strong>.wsw</strong> (men&uacute; de los 4 enchufados)</a></li>
	<li><a href="#user-content-ofi">Instalaci&oacute;n del firmware tipo <strong>.ofi</strong></a></li>
</ul>

<p><br />
Con un poco m&aacute;s de detalle, los pasos a seguir son:</p>

<ol>
	<li>Descarga la la &uacute;ltima versi&oacute;n del archivo <a href="https://github.com/bittor7x0/VDR-M7x0/releases/latest">VDR-NG-EM-Firmware-Builder.rar</a>,&nbsp;descompr&iacute;melo y ejecuta el fichero &quot;firmware-builder.bat&quot;.</li>
	<li>En primer lugar aparece un mensaje de bienvenida. Pulsar [Continuar].</li>
	<li>Aparece el acuerdo de licencia. Pulsar [Acepto].</li>
	<li>Pregunta si se desea borrar archivos descargados con anterioridad. Esto es necesario si se ha descargado alguna versi&oacute;n previa en la misma carpeta, para evitar mezcla de ficheros de diferentes versiones, lo cual podr&iacute;a dar lugar a errores en la generaci&oacute;n del firmware. En general, pulsar [Borrar], puesto que en caso de que sea la primera instalaci&oacute;n no provoca ning&uacute;n problema.</li>
	<li>Seleccionar la versi&oacute;n de hardware: M740AV o M750T EPG. En caso de poseer un M750T EPG el asistente modifica autom&aacute;ticamente el fichero etc/systemtype, para poder seguir instalando posteriormente otras versiones para este equipo.</li>
	<li>Seleccionar el tipo de firmware: wsw - ofi:
	<ul>
		<li><strong>wsw</strong> para instalar desde el men&uacute; de los 4 enchufazos, recomendado para usuarios que no est&eacute;n habituados al formato ofi.</li>
		<li><strong>ofi</strong> para instalar sin desenchufar el equipo: Se puede actualizar mediante telnet desde cualquier firmware con opciones de red, o mediante el plugin filebrowser si ya existe una versi&oacute;n anterior de VDR. Es recomendable &eacute;ste m&eacute;todo, dado que no necesita el tedioso men&uacute; de los 4 enchufados, evitando as&iacute; sufrimiento a la fuente de alimentaci&oacute;n y al equipo.</li>
	</ul>
	</li>
	<li>Seleccionar la versi&oacute;n: pro o lite.
	<ul>
		<li><strong>lite</strong>: versi&oacute;n optimizada y dise&ntilde;ada para usuarios que no usan la red y quieren un sistema lo m&aacute;s ligero posible. No incluye entre otras cosas el men&uacute; de inicio (bootmenu), interfaz web, servidor FTP, telnet y se usa un busybox m&aacute;s peque&ntilde;o.</li>
		<li><strong>pro</strong>: versi&oacute;n con m&aacute;s funcionalidades, como un servidor ssh, shell bash, busybox, apagado de discos por inactividad, gesti&oacute;n de particiones swap, plugin setup, ...</li>
	</ul>
	</li>
	<li>Pantalla de confirmaci&oacute;n, donde aparece la versi&oacute;n de hardware, el tipo de firmware y la versi&oacute;n seleccionada. Si la informaci&oacute;n es correcta pulsar [Continuar]. Si se desea cambiar alg&uacute;n dato, pulsar [Atr&aacute;s].</li>
	<li>Comienzo de la descarga del firmware: Hay que tener un poco de paciencia, ya que este proceso puede durar varios minutos. Aparece una barra de progreso para informar del proceso, aunque puede estar bastante tiempo sin moverse. No hay que preocuparse, es normal que sea as&iacute;.</li>
	<li>Comienzo de la configuraci&oacute;n b&aacute;sica, donde realizar&aacute; varias preguntas relativas a la configuraci&oacute;n de red, y directorio de grabaciones. En caso de duda, las respuestas que proporciona el asistente por defecto suelen ser las m&aacute;s adecuadas en la mayor&iacute;a de los casos.<br />
	En primer lugar pregunta si se utiliza DHCP para configurar la red. Consultar las instrucciones de la configuraci&oacute;n de red local. En caso afirmativo, continuar en el paso 13. En caso negativo:</li>
	<li>Seleccionar la ip del Gigaset, dentro del rango admitido por el router.</li>
	<li>Seleccionar la m&aacute;scara de red, normalmente suele ser 255.255.255.0 o 255.255.0.0. Consultar la informaci&oacute;n de configuraci&oacute;n local de la red.</li>
	<li>Seleccionar el nombre del equipo que tendr&aacute; dentro de la red local.</li>
	<li>Seleccionar el directorio de grabaciones. En VDR el directorio de grabaciones es /media/&quot;etiqueta del disco duro&quot;, siendo &quot;etiqueta del disco duro&quot; la etiqueta asignada en el proceso de formateo del disco. En caso de no haber asignado ninguna etiqueta, vdr asigna la etiqueta &quot;disk-volume-0&quot;.</li>
	<li>En este momento, se puede modificar la configuraci&oacute;n del firmware o a&ntilde;adir plugins. Para ello, editar con un editor compatible linux (&iexcl;No utilizar el Bloc de notas!) los ficheros de configuraci&oacute;n que de deseen, o copiar los ficheros de los plugins a la carpeta correspondiente.<br />
	En general, no es necesario modificar ning&uacute;n fichero, dado que con el plugin setup, se puede modificar f&aacute;cilmente la configuraci&oacute;n b&aacute;sica del equipo.</li>
	<li>Con esto finaliza el proceso de descarga y configuraci&oacute;n de VDR. Se generar&aacute; un fichero .ofi o .wsw, seg&uacute;n el caso, listo para instalar en el equipo.</li>
</ol>

<p><a name="instalacion_linux"></a> <span style="color:#ff0000"><strong>Generar el fimware en Linux:</strong></span><br />
Para generar el firmware es necesario compilarlo.</p>

<p><b>Nota:</b> El proceso de compilaci&oacute;n (Linux) a diferencia del m&eacute;todo utilizado por Windows (que es precompilado) en Linux puede durar de 1 a varias horas, dependiendo un poco de la maquina donde se ejecute, as&iacute; que un poco de paciencia.</p>

<ol>
	<li>Instalar los paquetes necesarios para la compilaci&oacute;n seg&uacute;n la distribuci&oacute;n Linux usada.

![Arch Linux](https://img.shields.io/badge/-Arch%20Linux-333?style=for-the-badge&labelColor=1793D1&logo=arch%20linux&logoColor=white)
![Manjaro](https://img.shields.io/badge/-Manjaro-333?style=for-the-badge&labelColor=35bf5c&logo=manjaro&logoColor=white)
```
$ sudo pacman -Sy base-devel subversion unzip jre-openjdk
```
\
![Debian](https://img.shields.io/badge/-Debian-333?style=for-the-badge&labelColor=A81D33&logo=debian&logoColor=white)
![Ubuntu](https://img.shields.io/badge/-Ubuntu-333?style=for-the-badge&labelColor=dd4814&logo=ubuntu&logoColor=white)
![Linux Mint](https://img.shields.io/badge/-Linux%20Mint-333?style=for-the-badge&labelColor=87CF3E&logo=linux%20mint&logoColor=white)
```
$ sudo apt-get install -y build-essential pkg-config m4 automake libtirpc-dev libz-dev subversion default-jre
```
\
![Fedora](https://img.shields.io/badge/-Fedora-333?style=for-the-badge&labelColor=0b57a4&logo=fedora&logoColor=white)
![CentOS](https://img.shields.io/badge/-CentOS-333?style=for-the-badge&labelColor=212078&logo=centos&logoColor=white)
![Red Hat Enterprise Linux](https://img.shields.io/badge/-Red%20Hat%20Enterprise%20Linux-333?style=for-the-badge&labelColor=ee0000&logo=red%20hat&logoColor=white)
```
$ sudo dnf install -y make automake gcc gcc-c++ flex subversion bzip2 zlib-devel libtirpc-devel java-latest-openjdk
```
\
![OpenSUSE](https://img.shields.io/badge/-OpenSUSE-333?style=for-the-badge&labelColor=73ba25&logo=opensuse&logoColor=white)
![SUSE Linux Enterprise Server](https://img.shields.io/badge/-SUSE%20Linux%20Enterprise%20Server-333?style=for-the-badge&labelColor=73ba25&logo=opensuse&logoColor=white)
```
$ sudo zypper install -y make automake gcc gcc-c++ flex subversion patch wget bzip2 unzip zlib-devel libtirpc-devel java-11-openjdk
```
</li>
<li>Asegurar que se descargan del SVN los archivos con los permisos correctos:

```
~ # umask 022
```

</li>
<li>Descargar del SVN los ficheros necesarios.<br />
Podemos compilar la versi&oacute;n de desarrollo (trunk) o una versi&oacute;n estable (cambiar en el siguiente comando &quot;trunk&quot; por &quot;tags/v0.7&quot; o la versi&oacute;n que haya disponible):

```
~ # svn checkout https://github.com/bittor7x0/VDR-M7x0/trunk/toolchain vdr-ng-em
```

</li>
<li>Accedemos al directorio que se acaba de crear:

```
~ # cd vdr-ng-em
```

<li>Elegir qu&eacute; versi&oacute;n queremos compilar, la <em>Lite</em> o la <em>Pro</em>. Simplemente hay que copiar el archivo con la configuraci&oacute;n por defecto de una versi&oacute;n u otra, por ejemplo para la versi&oacute;n <em>Pro</em> ser&iacute;a:

```
~ # cp configs/default-config-pro .config
```

y para la versi&oacute;n <em>Lite</em> ser&iacute;a:

```
~ # cp configs/default-config-lite .config
```

</li>
<li>

Establecer opciones de la versi&oacute;n (OPCIONAL). Antes de ejecutar el make de compilaci&oacute;n se pueden cambiar las opciones de la versi&oacute;n en el fichero 
```.config```

</li>
<li>Para instalar el firmware en un M750T&nbsp; EPG hay que editar el archivo <em>buildin/base-pro/m740/etc/systemtype</em> o <em>buildin/base-lite/m740/etc/systemtype</em> en caso de usar una versi&oacute;n Lite y cambiar <strong>m740</strong> por <strong>m750t</strong>&nbsp;o simplemente puedes ejecutar estos comandos:</li>

```
~ # echo -n m750t> buildin/base-pro/m740/etc/systemtype
~ # echo -n m750t> buildin/base-lite/m740/etc/systemtype
```

</li>
<li>Compilar el firmware

```
~ # make
```

</li>
<li>

Si todo el proceso de compilaci&oacute;n ha ido correcto, nos aparece el mensaje de &quot;<em>ready to rumble</em>&quot;. El firmware ya estara generado en los siguientes ficheros en dos formatos ```.ofi``` y ```.wsw```.

</li>
</ol>

<h1><span style="color:#800000"><a name="instalar"></a>2. Instalar el firmware en el equipo</span></h1>

<p><strong><a name="4enchufados"></a>Instalaci&oacute;n del firmware tipo .wsw (men&uacute; de los 4 enchufados)</strong></p>

<ol>
	<li>Para instalar el firmware desde el men&uacute; de los 4 enchufados, se necesita primero haber generado el fichero <strong>.wsw</strong>. Para ello seguir las instrucciones <a href="#user-content-instalacion_windows">Generar el fimware en Windows</a> o <a href="#user-content-instalacion_linux">Generar el fimware en Linux</a> comentados con anterioridad.</li>
	<li>Copiar el archivo <strong>.wsw</strong> en una memoria stick-usb y conectarlo al Gigaset.</li>
	<li>Si ya hab&iacute;a un firmware vdr-em-0.5 o posterior con anterioridad, acceder a men&uacute; -&gt; &Oacute;rdenes -&gt; Iniciar men&uacute; de rescate. Con &eacute;sta acci&oacute;n se entra al denominado men&uacute; de los 4 enchufados. Saltar los pasos siguientes hasta el paso 6.</li>
	<li>Desconectar el Gigaset de la red el&eacute;ctrica.</li>
	<li>Conectar el Gigaset a la red el&eacute;ctrica y cuando el LED central se encienda del todo (1 segundo aproximadamente) desconectarlo y as&iacute; hasta un total de 4 veces. Con ello se accede al denominado men&uacute; de los 4 enchufados.</li>
	<li>Seleccionar la opci&oacute;n &quot;Update from usb disk&quot; y elegir &quot;open7x0.org-fecha&quot;, donde en &quot;fecha&quot; aparece la fecha de cuando se ha creado el fichero <strong>.wsw</strong>.</li>
	<li>Aparecer&aacute; el mensaje en pantalla &quot;Please wait while updating the system...&quot;. Este proceso durar&aacute; unos minutos.</li>
	<li>Despu&eacute;s de unos 30 segundos, vuelve a aparecer otra pantalla en negro, pero no hay que preocuparse, el firmware ya est&aacute; instalado. Pulsar MENU en el mando a distancia para comenzar la configuraci&oacute;n del sistema. Se puede encontrar m&aacute;s informaci&oacute;n de este proceso en <a href="https://github.com/bittor7x0/VDR-M7x0/wiki/FAQ#acabo-de-instalar-el-firmware-vdr-y-ahora-que">Acabo de instalar el firmware VDR, &iquest;y ahora que?</a></li>
</ol>

<p>Este proceso est&aacute; ilustrado en el siguiente <a href="http://www.youtube.com/watch?v=PBogRBvHL0w">v&iacute;deo</a>.</p>

<p><a name="ofi"></a><span style="color:#ff0000"><strong>Instalaci&oacute;n del firmware tipo .ofi</strong></span></p>

<p>Con el firmware en formato <strong>.ofi</strong> se puede instalar VDR desde cualquier firmware anterior. El formato <strong>.ofi</strong> es un binario que lleva su propio <em>flasher</em>, y no necesita el men&uacute; de los 4 enchufados, evitando as&iacute; sufrimiento a la fuente de alimentaci&oacute;n y al equipo.<br />
En primer lugar copiar el archivo <strong>.ofi</strong> en una localizaci&oacute;n accesible al Gigaset, por ejemplo en el disco duro del Gigaset.<br />
Ahora existen dos posibilidades (dependiendo de si estaba instalado ya VDR u otro fimware):</p>

<ol>
	<li>Si ya hay instalado un firmware VDR se puede elegir entre <em>Telnet</em> o el <em>Plugin Filebrowser</em>:

<ul>
		<li>Desde Telnet:
		<blockquote>
		<pre>
~ # cp /var/media/USB-HDD-1/open7x0.org-m740.ofi /var/tmp/open7x0.org-m740.ofi
~ # chmod 555 /var/tmp/open7x0.org-m740.ofi
~ # kill-vdr
~ # umount /etc
~ # umount /var/media/USB-HDD-1
~ # umount /var/media/USB-HDD-2 ...
~ # /var/tmp/open7x0.org-m740.ofi</pre>
		</blockquote>
		</li>
		<li>Mediante el plugin filebrowser, navegar por el sistema de archivos del Gigaset hasta localizar el fichero <strong>.ofi</strong>.<br />
		Pulsar en &quot;Instalar al apagar&quot; y cuando se apague el equipo, se instalar&aacute; el firmware.<br />
		Este proceso est&aacute; ilustrado en el siguiente <a href="http://www.youtube.com/watch?v=1iaJKg4SHT4">v&iacute;deo</a>.</li>
	</ul>
	</li>
	<li>2. Si no hay instalado un firmware VDR se realiza desde Telnet as&iacute;:<br />
	Entrar por Telnet al Gigaset y ejecutar lo siguiente, seg&uacute;n la versi&oacute;n del firmware instalada:
	<ul>
		<li>Para firmwares Locko matar el proceso wavebox:
		<blockquote>
		<pre>~ # stop-wbx.sh</pre>
		</blockquote>
		</li>
		<li>Para firmwares Lemmi matar el proceso wavebox:
		<blockquote>
		<pre>
~ # killall wavebox</pre>
		</blockquote>
		</li>
	</ul>
	Una vez matado el wavebox:

<blockquote>
	<pre>
~ # umount -l /data
~ # cp /var/media/USB-HDD-1/open7x0.org-m740.ofi /var/tmp/open7x0.org-m740.ofi
~ # chmod 555 /var/tmp/open7x0.org-m740.ofi
~ # /var/tmp/open7x0.org-m740.ofi</pre>
	</blockquote>
	</li>
</ol>