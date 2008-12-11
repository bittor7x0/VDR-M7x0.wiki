<p>Para los skins Enigma y Soppalusikka. Puedes obtener logotipos de ejemplo de <a href="/spaces/VDR-M7x0/documents/tag/logos">aqu&iacute;</a>.</p>
<p><br /><strong><span style="color: #ff0000;">Obtener un logotipo&nbsp;</span></strong></p>
<p>El primer paso consiste en conseguir el logotipo de la cadena TV/radio en un formato de imagen est&aacute;ndar como puede ser JPG, GIF o BMP. Es importante que la imagen que consigamos, sea de cierta calidad y tama&ntilde;o para poder adaptarla f&aacute;cilmente a los requisitos de cada skin.</p>
<p>Podemos encontrar los logotipos en:</p>
<ul>
<li><a href="http://www.lyngsat-logo.com/tvcountry/es.html" target="_blank">Lyngsat-logo</a> Logotipos de TV y Radio a nivel mundial. La calidad es muy buena, pero no se encuentran la mayor&iacute;a de canales de &aacute;mbito local.</li>
<li><a href="http://images.google.es/" target="_blank">images.google.es</a> Santo google (b&uacute;squeda de im&aacute;genes) </li>
<li>Pagina web oficial del canal: Buscar una zona de la web en la que se pueda capturar/guardar el logotipo. Si no sabemos la URL de la cadena la podemos encontrar en la web <a href="http://www.tdt1.com/">http://www.tdt1.com/</a></li>
</ul>
<p><br /><strong><span style="color: #ff0000;">Adaptaci&oacute;n&nbsp;al formato XPM mediante GIMP</span></strong><br />Gimp es un software (freeware) de tratamiento de im&aacute;genes, que nos permite trabajar con el formato XPM, que es el est&aacute;ndar utilizado por el VDR para mostrar im&aacute;genes en pantalla.&nbsp;</p>
<p>Disponemos tanto de versiones sobre Linux como de versiones para Windows. <br /><br />Download &nbsp;&gt;&gt; <a href="http://gimp-win.sourceforge.net/stable.html" target="_blank">Versi&oacute;n Windows</a>.&nbsp;<br />Download &nbsp;&gt;&gt; <a href="http://www.gimp.org/unix" target="_blank">Versiones Linux</a>. &nbsp;<br /><br /><strong>Tama&ntilde;o</strong></p>
<p>Men&uacute; &gt;&gt; Imagen &gt;&gt; Escalado de Imagen</p>
<p>Soppalusikka: Anchura: 64 - Altura: 48 <br />Enigma: Anchura: 80 - Altura: 80 <br /><br />Al escalar una imagen&nbsp;&nbsp;por defecto el GIMP, &nbsp;mantiene la relaci&oacute;n del aspecto de esta (ancho por alto).&nbsp;&nbsp; Si queremos saltarnos esta protecci&oacute;n,&nbsp; debemos pulsar sobre el icono de las "cadenas"&nbsp; &nbsp;&gt;&gt; &amp; &lt;&lt; <br /><br /><strong>Aplicar transparencias (Solo para Skin Enigma)</strong> &nbsp;- Opcional <br />Seg&uacute;n la forma y los colores de cada logotipo puede que sea mejor o peor idea aplicar transparencias sobre el logotipo.</p>
<p>Men&uacute; &gt;&gt;&nbsp; Capa &gt;&gt; Transparencia &gt;&gt; Color a alfa....</p>
<p>Seleccionarnos el color que se desee quitar y&nbsp;convertirlo&nbsp;en una zona trasparente.</p>
<p><br /><strong>Colores</strong><br />Men&uacute; &gt;&gt; Imagen &gt;&gt; Modo &gt;&gt; Indexado... <br />Valores del n&uacute;mero m&aacute;ximo de colores soportados.</p>
<p>Soppalusikka: 13 <br />Enigma: 13&nbsp;<br /><br />Aunque el skin Enigma permite soportar un n&uacute;mero superior de colores (creo que hasta 250), no es aconsejable utilizar m&aacute;s de 16, dado que ralentiza la carga ficheros en pantalla.</p>
<p><br /><strong>Guardar imagen </strong></p>
<p>Men&uacute; &gt;&gt; fichero &gt; grabar como...</p>
<ul class="unIndentedList">
<li>Nombre: "Nombre del canal.xpm" </li>
</ul>
<p>Es vital que el nombre del&nbsp;&nbsp;fichero de imagen, coincida exactamente con el mismo nombre interno que tiene el VDR&nbsp;para cada canal.&nbsp;Podemos ayudarnos del &nbsp;fichero de configuraci&oacute;n de canales "<em>channels.conf</em>" &nbsp;o&nbsp; en Men&uacute; &gt;&gt; Canales.</p>
<p><br /><em>laSexta;LA SEXTA:842000000</em>&nbsp;&nbsp;&gt;&gt; laSexta.xpm &nbsp;o en men&uacute; &gt;&gt; Canales</p>
<ul>
<li>Seleccionar el formato de archivo: <em>Imagen X !PixMapxpm</em>.</li>
<li>Guardar </li>
</ul>
<p>Si al darle al bot&oacute;n de guardar el GIMP &nbsp;nos preguntara qu&eacute; "Umbral de Alfa" aplicar,&nbsp;&nbsp;le damos directamente al bot&oacute;n de aceptar.&nbsp;</p>
<p>&nbsp;</p>
<p><strong><span style="color: #ff0000;">Adaptaci&oacute;n&nbsp;al formato XPM mediante ImageMagick</span></strong></p>
<p>ImageMagick es un software Libre para crear, editar y componer im&aacute;genes. Puede leer, convertir y guardar im&aacute;genes en una gran variedad de formatos, entre ellos XPM. La peculiaridad de este programa es que se ejecuta mediante comandos.</p>
<p>Est&aacute; disponible para Linux, Windows y Mac OS X, en la p&aacute;gina web <a href="http://www.imagemagick.org/script/index.php" target="_blank">http://www.imagemagick.org</a></p>
<p>Una vez tenemos descargada la imagen con el logotipo de la cadena, basta con ejecutar el comando:</p>
<p>#&nbsp; convert logotipo.xxx -resize axb -colors n -depth 8 logotipo.xpm</p>
<p>Siendo: logotipo.xxx el fichero con la imagen del logotipo de la cadena, en cualquier formato de imagen v&aacute;lido: jpg, gif, etc.; axb representa la anchura y la altura de la imagen resultante (80x80 para Enigma y 64x48 para Soppalusikka); n es el n&uacute;mero de colores de la imagen resultante, que tiene que seguir las recomendaciones comentadas anteriormente. Para obtener un buen resultado, es importante que la imagen original tenga la misma relaci&oacute;n anchuraxaltura que la imagen xpm que deseamos crear.</p>
<p>En el caso de querer incluir transparencia en la imagen, la cosa se complica. Una forma que suele funcionar es mediante el comando:</p>
<p>#&nbsp; convert logotipo.xxx -resize axb -colors n -depth 8&nbsp; -matte -fill none -draw 'matte 0,0 floodfill'&nbsp; logotipo.xpm</p>
<p>Aunque el resultado no siempre es el esperado. En caso de no obtener el resultado deseado, se puede utilizar el m&eacute;todo comentado anteriormente con el GIMP. O tambi&eacute;n se puede editar el fichero xpm resultante con cualquier editor de texto (compatible con Linux), y reemplazar el color de fondo, que estar&aacute; definido en las primeras l&iacute;neas del archivo por el s&iacute;mbolo # seguido de un n&uacute;mero hexadecimal de 6 caracteres de longitud , por el c&oacute;digo None, sin el s&iacute;mbolo #. Por ejemplo, reemplazar una l&iacute;nea tal y como "+ c #FCFAF9", por "+ c None".</p>
<p>&nbsp;</p>
<p><a href="/wiki/show/VDR-M7x0/Indice_General">Wiki - Indice General</a></p>