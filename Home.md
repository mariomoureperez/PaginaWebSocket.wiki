Proyecto terminado, falta pulir diseño

enviamos mensajes Json al servidor y leemos los mensajes Json del servidor
si un mensaje es privado solo lo podrá ver el destinatario correspondiente.

tanto en el método de recibir el mensaje como en el de enviar convertimos los mensajes a JSON un avez echo esto con la librería ya por defecto JSON en el método de recibir el mensaje haremos un if preguntando si el mensaje es privado y si es así preguntamos con otro if si el mensaje es para mi y si no lo es no lo muestro por pantalla y si es al revés lo mostraré con lo cual los mensajes privados solo se leerán por el destinatario correspondiente.

En el menú lateral tendremos la opción obligatoria de introducir un nick y de hacer la conexión, si intentamos hacer la conexión sin introducir primero el nick no nos dejará y nos saldrá una advertencia para que lo hagamos, una vez introducido el nick podremos conectarse dándole a conexión y ya podremos hablar con todos los que estén conectados al servidor.




