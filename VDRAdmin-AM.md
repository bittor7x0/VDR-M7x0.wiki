<h1>VDRAdmin-AM</h1>
<p>El VDRAdmin-AM es una colecci&oacute;n de scripts realizado en lenguaje Perl que nos permite gestionar y administrar remotamente el VDR mediante una interfaz web.</p>
<p><img src="https://raw.githubusercontent.com/wiki/bittor7x0/VDR-M7x0/images/VDRAdmin-AM_01.jpg" border="0" alt="VDRAdmin-AM" /></p>
<p>La comunicaci&oacute;n entre el PC y el VDR se realiza mediante el protocolo <a href="http://www.linuxtv.org/vdrwiki/index.php/SVDRP" target="_blank">SVDRP</a>.</p>
<p><strong>VDRAdmin-AM sobre Windows</strong></p>
<p>Para poder ejecutar el perl sobre entornos Windows podemos utilizar el cygwin (<a href="https://www.cygwin.com/" target="_blank">www.cygwin.com</a>), que es un grupo de herramientas (GPL) que proporcionan un comportamiento "similar" a los sistemas Unix sobre entornos Windows. <strong></strong></p>
<p><strong>1. Instalaci&oacute;n del CYGWIN</strong></p>
<p>Bajamos y ejecutamos el programa "setup-x86_64.exe" de <a href="https://www.cygwin.com/setup-x86_64.exe">https://www.cygwin.com/setup-x86_64.exe</a></p>
<p><img src="https://raw.githubusercontent.com/wiki/bittor7x0/VDR-M7x0/images/VDRAdmin-AM_02.jpg" border="0" /></p>
<p>Seleccionamos el tipo de Instalaci&oacute;n "<em>Install from internet</em>"</p>
<p><img src="https://raw.githubusercontent.com/wiki/bittor7x0/VDR-M7x0/images/VDRAdmin-AM_03.jpg" border="0" /></p>
<p>Especificamos la carpeta donde se instalar&aacute; el programa.</p>
<p><img src="https://raw.githubusercontent.com/wiki/bittor7x0/VDR-M7x0/images/VDRAdmin-AM_04.jpg" border="0" /></p>
<p>Y la carpeta donde se guardar&aacute;n los "Package" del cygwin.</p>
<p><img src="https://raw.githubusercontent.com/wiki/bittor7x0/VDR-M7x0/images/VDRAdmin-AM_05.jpg" border="0" /></p>
<p>Elegimos el m&eacute;todo que se utilizar&aacute; para conectarse a Internet.</p>
<p><img src="https://raw.githubusercontent.com/wiki/bittor7x0/VDR-M7x0/images/VDRAdmin-AM_06.jpg" border="0" /></p>
<p>Ubicaci&oacute;n de donde se bajar&aacute; el software.</p>
<p><img src="https://raw.githubusercontent.com/wiki/bittor7x0/VDR-M7x0/images/VDRAdmin-AM_07.jpg" border="0" /></p>
<p>Seleccionamos los "Package" a instalar (por defecto + 3 adicionales).</p>
<p><img src="https://raw.githubusercontent.com/wiki/bittor7x0/VDR-M7x0/images/VDRAdmin-AM_08.jpg" border="0" /></p>
<p>"Package" que se deben instalar, s&oacute;lo es necesario selecionar el "Bin" de cada uno.</p>
<ul>
<li>Devel: make</li>
<li>Perl:Perl</li>
<li>Net: openssh </li>
</ul>
<p><img src="https://raw.githubusercontent.com/wiki/bittor7x0/VDR-M7x0/images/VDRAdmin-AM_09.jpg" border="0" /></p>
<p>Pulsamos siguiente y autom&aacute;ticamente empezar&aacute; a bajar los "package" que est&aacute;n seleccionados por defecto m&aacute;s los tres adicionales que hemos seleccionado.</p>
<p><img src="https://raw.githubusercontent.com/wiki/bittor7x0/VDR-M7x0/images/VDRAdmin-AM_10.jpg" border="0" /></p>
<p>Una vez terminado de bajar los" packages", nos preguntar&aacute; si deseamos crear iconos en el escritorio y/o el Men&uacute; de inicio.</p>
<p><strong>2. M&oacute;dulo Locate::Messages</strong></p>
<p>Adicionalmente para poder ejecutar el VDRAdmin, es necesario disponer de un modulo especial en Perl, el "<em>libintl-perl-1.16</em>. Este no se encuentra disponible en el cygwin y hay que instalarlo aparte.</p>
<p>Bajamos el fichero : <a href="http://search.cpan.org/CPAN/authors/id/G/GU/GUIDO/libintl-perl-1.16.tar.gz">http://search.cpan.org/CPAN/authors/id/G/GU/GUIDO/libintl-perl-1.16.tar.gz</a></p>
<p>Copiamos el fichero dentro de la carpeta de instalaci&oacute;n del cgywin, m&aacute;s concretamente en "D:/Gigaset/Cygwin/lib/perl5/5.10". En este punto debemos iniciar una sesi&oacute;n bash en el cygwin, como administrador local del equipo y ejecutamos los sig&uuml;ientes commandos.</p>

```
cd d:/Gigaset/Cygwin/lib/perl5/5.10
tar xzvf libintl-perl-1.16.tar.gz
cd libintl-perl-1.16
perl Makefile.PL
make
make install
```


<p><strong>3. Instalaci&oacute;n del VDRAdmin-AM</strong></p>
<p>Bajamos la &uacute;ltima versi&oacute;n estable &gt;&gt; <a href="http://andreas.vdr-developer.org/vdradmin-am/download.html">LINK</a> &lt;&lt;. Copiamos el fichero vdradmin-am-X.X.X.tar (donde X.X.X es el n&uacute;mero de versi&oacute;n) a la carpeta "home" del usuario actual (cd /home/usuario) y ejecutamos los siguientes commandos.</p>

```
tar xjvf vdradmin-am-3.6.2.tar.bz2
cd vdradmin-am-3.6.2
./make.sh install
```

<p><img src="https://raw.githubusercontent.com/wiki/bittor7x0/VDR-M7x0/images/VDRAdmin-AM_11.jpg" border="0" /></p>
<p>Si todo ha ido bien nos preguntar&aacute; si queremos habilitar dos complementos opcionales "Authen/Digest", los podemos omitir (enter).</p>
<p>Si ya se ha instalado alguna vez el programa, nos dar&aacute; el siguiente error, "<em>/usr/share/vdradmin exists. Please remove it before calling install.sh! Aborting...</em>" En este caso es tan sencillo como eliminar el directorio <em>/usr/share/vdradmin</em> y volver a ejecutar el comando "<em>make.sh install</em>".</p>
<p style="padding-left: 30px;"><strong>3.1 Configuraci&oacute;n VDRAdmin-AM</strong></p>
<ul>
<li>"<em>What's your VDR hostname (e.g video.intra.net)?</em>" Nombre o direcci&oacute;n Ip del gigaset.</li>
<li>"<em>On which port does VDR listen to SVDRP queries? [2001]:</em>" Puerto del SVRDP, por defecto es el 2001 (enter)</li>
<li>"<em>On which address should VDRAdmin-AM listen (0.0.0.0 for any)</em>" Direcciones IP de red que est&aacute;n permitidas para accede al servidor web, si no sabemos por defecto todas (enter)</li>
<li>"<em>On which port should VDRAdmin-AM listen? [8001]:</em>" Puerto que trabaja el servidor web (por defecto el 8001)</li>
<li>"<em>Username? [linvdr]:</em>" Nombre de usuario (linvdr) por defecto.</li>
<li>"<em>Password? [linvdr]:</em>" password (linvdr) por defecto.</li>
<li>"<em>Where are your recordings stored?</em>" Ruta donde est&aacute;n las grabaciones del VDR...(Samba/NFS) * Ejemplo <em>/media/disk-volume-0</em> o <em>/media/</em>"etiqueta del disco duro"</li>
<li>"<em>Where are your VDR's configuration files located? [/etc/vdr]:</em>" Ruta a los ficheros de configuraci&oacute;n del VDR, en nuestro caso (Gigaset) est&aacute;n ubicados en /etc/vdr.</li>
</ul>
<p style="padding-left: 30px;">Nota: Si deseamos volver cambiar en alg&uacute;n momento alguno de los par&aacute;metros de configuraci&oacute;n, podemos volver a ejecutar las mismas preguntas con el commnado <em>vdradmind.pl -config</em>.</p>
<p style="padding-left: 30px;"><strong>3.2 Ficheros svdrphost.conf y streamdevhost.conf</strong></p>
<p style="padding-left: 30px;">Adicionalmente el VDR dispone de cierta "seguridad " y no permite realizar Streamming (LIVE TV) o trabajar con el protocolo SVDRP si no se permite explicitamente nuestras IP's de origen. Deberemos editar los ficheros <em>/etc/vdr/svdrphost.conf</em> y <em>/etc/vdr/plugins/streamdevhosts.conf</em> para permitir las ips y/o redes que queramos&nbsp;que se conecten contra nuestro VDR.</p>
<p style="padding-left: 30px;">* Ejemplo /etc/vdr/svdrphosts.conf<br>127.0.0.1<br>192.168.1.0/24</p>
<p><strong>4.0&nbsp; Ejecutar el programa</strong></p>
<p>Iniciamos una sesi&oacute;n bash en el cygwin, como administrador local del equipo y ejecutamos el siguiente comando.<strong><br></strong><em>vdradmind</em></p>
<p>Abrimos nuestro navegador web y escribimos <em>http://localhost:8001</em>. Autom&aacute;ticamente nos mostrar&aacute; una ventana preguntandonos por el nombre de usuario y contrase&ntilde;a de acceso. Si no lo hemos cambiado, ser&aacute; <em>linvdr</em>&nbsp;en ambos casos.</p>
<p>Para parar la ejecuci&oacute;n del programa el cualquier momento. <em>vdradmind --kill</em></p>
<p style="padding-left: 30px;"><strong>4.1 Instalar el VDRAdmin-AM como servicio de Windows (opcional)</strong></p>
<p style="padding-left: 30px;">Opcionalmente, podemos&nbsp;disponer&nbsp;autom&aacute;ticamente el VDRAdmi-AM activo al encender nuestro PC si lo&nbsp;instalamos como servicio de windows.</p>
<p style="padding-left: 30px;"><em>chmod 777 /tmp/usr/share/vdradmin/template/default<br>chmod 666 /tmp/usr/share/vdradmin/template/default/*</em></p>
<p style="padding-left: 30px;"><em>cygrunsrv --install VDRAdmin-AM --path /usr/bin/vdradmind --args --nofork</em><em><br>cygrunsrv --start VDRAdmin-AM&nbsp;</em></p>
<p>&nbsp;<img src="https://raw.githubusercontent.com/wiki/bittor7x0/VDR-M7x0/images/VDRAdmin-AM_12.jpg" border="0" /></p>
<p style="padding-left: 30px;"><strong>4.2 Desinstalar servicio de Windows VDRAdmin-AM</strong><br><em>cygrunsrv --remove VDRAdmin-AM </em></p>
<p><strong>5. Instalaci&oacute;n en Linux</strong></p>
<p>Tanto en Debian como en Ubuntu, VDRAdmin-AM es parte de la distribuci&oacute;n oficial. Para instalarlo simplemente tendremos que seleccionar el paquete vdradmin-am en nuestra herramienta de instalaci&oacute;n de paquetes preferida. En consola ser&iacute;a as&iacute;:</p>

```
apt-get install vdradmin-am
```

<p><strong>6. Personalizaci&oacute;n de la interfaz</strong></p>
<p>Idioma Espa&ntilde;ol &gt;&gt; "Configuration" &gt;&gt; "General Settings" <em>es_ES.utf-8</em></p>
<p>Desde la propia interfaz web podemos configurar varios ajustes. Uno de ellos son los buscadores web de programas de los que podemos definir dos. Por defecto, el primero viene configurado a <a href="https://www.imdb.com/" title="IMDB">IMDB</a> para poder consultar informaci&oacute;n las pel&iacute;culas. Para el resto de programas podemos configurar un buscador adicional con uno de los servicios de programaci&oacute;n de televisi&oacute;n. Tenemos que sustituir el t&eacute;rmino de b&uacute;squeda por %TITLE%, por ejemplo:</p>

```
http://www.laguiatv.com/buscador/programas/?termino=%TITLE%
http://www.sincroguia.tv/?do=Buscador&amp;accion=verbusquedaword&amp;palabraabuscar=%TITLE%
```

<p>Cuando tengamos configurado este segundo buscador nos aparecer&aacute; un nuevo bot&oacute;n en los programas de la EPG para utilizarlo.</p>
<p>Por otro lado, si no ves correctamente los caracteres acentuados en la EPG, prueba a poner la opci&oacute;n de idioma a es_ES@euro. Para mejorar la traducci&oacute;n de la versi&oacute;n 3.6.x te recomendamos descargar esta <a href="https://raw.githubusercontent.com/wiki/bittor7x0/VDR-M7x0/files/vdradmin.mo.zip" target="_blank">nueva traducci&oacute;n</a> y seguir las instrucciones de la p&aacute;gina del archivo.</p>
