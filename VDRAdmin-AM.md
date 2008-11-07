<p>El VDRAdmin es una colecci&oacute;n de scripts realizado en lenguaje Perl que nos permite gestionar y administrar remotamente el VDR mediante una interfaz web.</p>
<p><img src="/spaces/VDR-M7x0/documents/aMKEeIRqmr3y0wab7jnrAJ/download/VDRAdmin1.jpg" border="0" alt="VDRAdmin-AM" /></p>
<p>La comunicaci&oacute;n entre el PC y el VDR se realiza mediante el protocolo SVDRP.</p>
<p><strong>VDRAdmin-AM sobre Windows</strong></p>
<p>Para poder ejecutar el perl sobre entornos Windows podemos utilizar el cygwin (<a href="http://www.cygwin.com" target="_blank">www.cygwin.com</a>), que es un grupo de herramientas (GPL) que proporcionan un comportamiento "similar" a los sistemas Unix sobre entornos Windows. <strong></strong></p>
<p style="padding-left: 30px;"><strong>1. Instalaci&oacute;n del CYGWIN</strong></p>
<ol> </ol>
<p style="padding-left: 30px;">Bajamos y ejecutamos el programa "setup.exe" de <a href="http://www.cygwin.com/setup.exe">http://www.cygwin.com/setup.exe</a></p>
<p style="padding-left: 30px;"><a href="http://www.cygwin.com/setup.exe"></a><img src="/spaces/VDR-M7x0/documents/a-z2FYRqur3ALwab7jnrAJ/download/Cygwin1.jpg" border="0" alt="Cygwin1" /></p>
<p style="padding-left: 30px;">Seleccionamos el tipo de Instalaci&oacute;n "<em>Install from internet</em>"</p>
<p style="padding-left: 30px;"><img src="/spaces/VDR-M7x0/documents/c1v3XIRqur3BpQab7jnrAJ/download/Cygwin2.jpg" border="0" alt="cygwin2" /></p>
<p style="padding-left: 30px;">Especificamos  la carpeta donde se instalara el programa.</p>
<p style="padding-left: 30px;"><img src="/spaces/VDR-M7x0/documents/dAjRVeRqyr3yPqab7jnrAJ/download/Cygwin3.jpg" border="0" alt="cygwin3" /></p>
<p style="padding-left: 30px;">Y la carpeta  donde se guardaran  los "Package" del cygwin.</p>
<p style="padding-left: 30px;"><img src="/spaces/VDR-M7x0/documents/a3i_l2RqCr3BpQab7jnrAJ/download/Cygwin4.jpg" border="0" alt="cygwin4" /></p>
<p style="padding-left: 30px;">Elegimos el m&eacute;todo que se utilizara para conectarse a Internet.</p>
<p style="padding-left: 30px;"><img src="/spaces/VDR-M7x0/documents/c5pOkMRqCr3yfzab7jnrAJ/download/Cygwin5.jpg" border="0" alt="Cygwin5" /></p>
<p style="padding-left: 30px;">Ubicaci&oacute;n de donde se bajara el software.</p>
<p style="padding-left: 30px;"><img src="/spaces/VDR-M7x0/documents/bQBDNCRqGr3ALwab7jnrAJ/download/Cygwin6.jpg" border="0" alt="Cygwin6" /></p>
<p style="padding-left: 30px;">Seleccionamos los "Package" a instalar (por defecto + 3 adicionales).</p>
<p style="padding-left: 30px;"><img src="/spaces/VDR-M7x0/documents/cnD7-sRqGr3ALwab7jnrAJ/download/Cygwin7.jpg" border="0" alt="Cygwin7" /></p>
<p style="padding-left: 30px;">"Package" que se deben instalar, solo es necesario selecionar el "Bin" de cada uno.</p>
<ul>
<li>Devel: make</li>
<li>Perl:Perl</li>
<li>Net: openssh </li>
</ul>
<p style="padding-left: 30px;"><img src="/spaces/VDR-M7x0/documents/dWADEIRqGr3yfzab7jnrAJ/download/Cygwin8.jpg" border="0" alt="Cygwin8" /></p>
<p style="padding-left: 30px;">Pulsamos siguiente y autom&aacute;ticamente empezara a bajar los "package" que est&aacute;n  seleccionados por defecto m&aacute;s los tres adicionales que hemos seleccionado.</p>
<p style="padding-left: 30px;"><img src="/spaces/VDR-M7x0/documents/d4zXfIRqKr3ALwab7jnrAJ/download/Cygwin11.jpg" border="0" alt="Cygwin11" /></p>
<p style="padding-left: 30px;">Una vez terminado de bajar los" packages", nos preguntara si deseamos crear iconos en el escritorio y/o el Men&uacute; de inicio.</p>
<p style="padding-left: 30px;"><strong>2. M&oacute;dulo Locate::Messages</strong></p>
<p style="padding-left: 30px;">Adicionalmente para poder ejecutar el VDRAdmin, es necesario disponer de un modulo especial en Perl, el "<em>libintl-perl-1.16</em>.  Este no se encuentra disponible en el cygwin y hay que instalarlo aparte.</p>
<p style="padding-left: 30px;">Download : <a href=" Download :// http//search.cpan.org/CPAN/authors/id/G/GU/GUIDO/libintl-perl-1.16.tar.gz">http://search.cpan.org/CPAN/authors/id/G/GU/GUIDO/libintl-perl-1.16.tar.gz</a></p>
<p style="padding-left: 30px;">Copiamos el fichero <em>libintl-perl-1.16.tar.gz</em> a la carpeta  .<em>.. /cygwin /lib/perl5/5.10</em>. En este punto debemos iniciar una sesi&oacute;n bash en el cygwin, como administrador local del equipo y ejecutamos los sig&uuml;ientes commandos.</p>
<p style="padding-left: 30px;"><em>tar xzvf libintl-perl-1.16.tar.gz<br />cd libintl-perl-1.16<br />perl Makefile.PL <br />make<br />make install</em></p>
<p style="padding-left: 30px;"><strong>3.Instalaci&oacute;n del VDRAdmin-AM</strong></p>
<p style="padding-left: 30px;">Download : <a href="Download :// http//andreas.vdr-developer.org/vdradmin-am/download/vdradmin-am-3.6.2.tar.bz2">http://andreas.vdr-developer.org/vdradmin-am/download/vdradmin-am-3.6.2.tar.bz.</a> Copiamos el fichero vdradmin-am-3.6.2.tar  a la carpeta "home" del usuario actual y ejecutamos los sig&uuml;ientes commandos.</p>
<p style="padding-left: 30px;"><em>tar xjvf vdradmin-am-3.6.2.tar.bz2<br />cd vdradmin-am-3.6.2<br />./make.sh install</em></p>
<p style="padding-left: 30px;"><img src="/spaces/VDR-M7x0/documents/bwLNoIRqWr3yfzab7jnrAJ/download/VDRAdmin3.jpg" border="0" alt="VDRAdmin-AM3" /></p>
<p style="padding-left: 30px;">Si todo ha ido, bien nos preguntar&aacute; si queremos habilitar  dos complementos opcionales "Authen/Digest", los podemos omitir (enter).</p>
<p style="padding-left: 30px;">Si ya se ha instalado alguna vez  nos dar&aacute; el siguiente error, "<em>/usr/share/vdradmin exists. Please remove it before calling install.sh! Aborting...</em>" En este caso es tan sencillo como eliminar el directorio  <em>/usr/share/vdradmin</em> y volver a ejecutar el comando "<em>make.sh install</em>"</p>