## Backups automáticos con scp
Nuestro firmware VDR puede ser usado como "Agente Backup" y hacer una copia de seguridad, de forma autom&aacute;tica, de los datos de un determinado directorio de un servidor remoto, al disco duro conectado en nuestro giga.\
\
Que un equipo de TDT se pueda usar para estos menesteres, particularmente me parece un tema, como m&iacute;nimo, curioso y m&aacute;s cuando todo se consigue con conexiones seguras del tipo ssh y scp que se pueden usar con "absoluta" seguridad, incluso a trav&eacute;s de internet.

### Creaci&oacute;n de los ficheros de claves p&uacute;blica y privada
El primer paso para lograr una tarea automatizada y poder hacer la copia de seguridad en nuestro disco, es conseguir que la comunicaci&oacute;n con el servidor remoto no pida contrase&ntilde;a, de esta manera, con un simple script, se puede lanzar todo de forma autom&aacute;tica para dejarlo ejecut&aacute;ndose y despreocuparse del tema.\
\
Para conseguir que no nos pida la contrase&ntilde;a hay que generar un par de ficheros de claves, uno con las privadas que se quedar&aacute;n en nuestro giga y otro con las p&uacute;blicas que las copiaremos en los servidores a los que queramos conectar. Ambos ficheros sirven para autentificar la conexi&oacute;n entre nuestro giga y los servidores (a modo de contrase&ntilde;a autom&aacute;tica).\
\
El procedimiento para dejar preparado tanto el servidor como nuesto giga es el siguiente:\
\
<strong><span style="font-size: medium;">1.-</span></strong> Tenemos que generar el fichero de clave privada (que incluir&aacute; tambi&eacute;n la clave p&uacute;blica). La instrucci&oacute;n a ejecutar, mediante telnet desde nuestro giga es:

```
dropbearkey -s 4096 -f /root/.ssh/id_rsa_4096
```

El fichero que generamos se llama **id_rsa_4096** y se habr&aacute; creado en el directorio **/root/.ssh/**\
Este fichero tarda unos 5 minutos en generarse. Si queremos que la generaci&oacute;n sea m&aacute;s r&aacute;pida, podemos eliminar la parte "**-s 4096**" de la &oacute;rden, aunque el nivel de seguridad ser&aacute; m&aacute;s bajo (por defecto 1024 bits -creo-) y probablemente sea suficiente.\
\
<strong><span style="font-size: medium;">2.- </span></strong>Generar el fichero con la clave p&uacute;blica que se copiar&aacute; en el directorio .ssh del usuario al que se conecte del servidor remoto:

```
dropbearkey -y -f /root/.ssh/id_rsa_4096 | grep "^ssh-rsa " >> /root/.ssh/authorized_keys_4096
```

Este fichero se habr&aacute; creado en el mismo directorio que el anterior.\
\
<strong><span style="font-size: medium;">3.-</span></strong> Cambiamos los permisos del fichero.

```
chmod 600 /root/.ssh/authorized_keys_4096
```

<strong><span style="font-size: medium;">4.-</span></strong> Copiamos la clave p&uacute;blica al servidor remoto, al .ssh del usuario.

```
scp -P puertod_ssh_servidor_remoto /root/.ssh/authorized_keys_4096 usuario_servidor_remoto@ip_servidor_remoto:.ssh/authorized_keys
```

Lo &uacute;nico que hacemos con esta &oacute;rden es copiar en el directorio .ssh del usuario del servidor remoto, el fichero que permitir&aacute; identificar a nuestro giga cuando se conecte.\
\
**puertod_ssh_servidor_remoto** --&gt; Es el puerto de escucha del servidor remoto. Habr&aacute; que ponerlo si es diferente al que tiene por defecto, que es el 22.\
**usuario_servidor_remoto** --&gt; El nombre de usuario que utilizamos para conectarnos al servidor remoto.\
**ip_servidor_remoto** --&gt; La direcci&oacute;n ip del servidor remoto.\
<br><strong><span style="font-size: medium;">5.-</span></strong> Hacemos una conexi&oacute;n prueba, indicando el fichero de clave privada en la instrucci&oacute;n de conexi&oacute;n para que el servidor remoto no pida contrase&ntilde;a.<br>La primera conexi&oacute;n nos pedir&aacute; si queremos confiar en el servidor al que se conecta y habr&aacute; que aceptar (autom&aacute;ticamente nos aparecer&aacute; en **/root/.ssh/** un fichero llamado **known_hosts**), aunque es probable que esta solicitud ya nos haya aparecido al ejecutar la instrucci&oacute;n del punto 4. La orden es:

```
ssh -p puertod_ssh_servidor_remoto usuario_servidor_remoto@ip_servidor_remoto -i /root/.ssh/id_rsa_4096
```

A partir de este momento ya podemos crear un peque&ntilde;o script ejecutable desde el giga, bien por telnet, con el explorador de archivos o mediante una tarea del programador de tareas.

### Script de automatizaci&oacute;n
El script puede llamarse "**copia_seguridad.sh**" y tener esta forma:

```
#!/bin/ash
export HOME=/root
date > /media/vdr1/copia_seguridad_servidor/ultima_copia.log
scp -P puertod_ssh_servidor_remoto -i /root/.ssh/id_rsa_4096 usuario_servidor_remoto@ip_servidor_remoto:/directorio_del_servidor_remoto/* /media/vdr1/copia_seguridad_servidor/
date >> /media/vdr1/copia_seguridad_servidor/ultima_copia.log
exit 0
```

El script hace que el giga se conecte al servidor remoto y descarge sobre nuestra carpeta de grabaciones en el directorio "**copia_seguridad_servidor**" todo el contenido del directorio "**directorio_del_servidor_remoto**" del servidor al que nos conectamos. Y todo ello sin pedir contrase&ntilde;a ni ninguna otra validaci&oacute;n.\
\
El fichero **/media/vdr1/copia_seguridad_servidor/ultima_copia.log** nos indicar&aacute; el inicio y el final de la copia, por lo que sabremos el tiempo que tarda en realizarse la misma.\
\
Para ejecutar el script &uacute;nicamente tendremos que conectar por telnet, situarnos en el directorio donde hayamos guardado el mismo y ejecutar:

```
ash copia_seguridad.sh &
```

El s&iacute;mbolo "**&amp;**" del final de la orden de ejecuci&oacute;n es para que se ejecute en segundo plano, por lo que podremos cerrar nuestra ventana de telnet y apagar nuestro ordenador estando seguros de que se est&aacute; realizando la copia.\
\
Tambi&eacute;n se puede ejecutar el script desde el filebrowser o desde el programador de tareas, por lo que es muy sencillo programar una tarea que se ejecute todos los d&iacute;as por la noche y tener as&iacute; actualizados diariamente todos los datos que queramos.\
\
Lo ideal es que en el servidor remoto tengamos comprimidos los datos que queramos descargar con el script, as&iacute; la transmisi&oacute;n ser&aacute; mucho m&aacute;s r&aacute;pida.\
\
Por cierto, tambi&eacute;n podemos hacer una copia en sentido inverso, es decir desde nuestro giga o disco duro conectado al mismo hasta el servidor remoto, la instrucci&oacute;n de copia es similar pero modificando el orden del origen y destino de datos:

```
scp -P puertod_ssh_servidor_remoto -i /root/.ssh/id_rsa_4096 /media/vdr1/directorio_a_copiar/* usuario_servidor_remoto@ip_servidor_remoto:/directorio_del_servidor_remoto/
```