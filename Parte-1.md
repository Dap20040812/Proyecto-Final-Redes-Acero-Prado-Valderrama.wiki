# Síntesis de la metodología seguida para el montaje, configuración y verificación del funcionamiento de la topología en Cisco Packet Tracer

Primero realizamos la construcción de la topología física de la red de área local de “campus” para esto iniciamos ubicando los nodos terminales es decir los PC’s, luego de esto ubicamos los switches de manera piramidal y por último ubicamos el server y un router. Para la conexión se utilizó más que todo UTP (copper straight- Through y copper cross-over), cabe destacar que entre los switches se realizó una conexión redundante. 
Por consiguiente, se realizó el proceso de Subneteo para 254 clientes por VLAN utilizando de base la IP otorgada en la guía 190.33.0.0/16. Continuando con los switches se configuraron las diferentes VLAN’s teniendo en cuenta la tabla de la guía, así mismo se configuro las conexiones entre los switches con el protocolo trunking y se configuro el PVRST. 
Con el fin de realizar una asignación de IP dinámica por medio del protocolo de DHCP configuramos este servicio en el servidor donde fue necesario asignar un rango por cada VLAN. 

Para finalizar por ahora, configuramos el router creando subinterfaces para cada VLAN aplicándole a cada una su Gateway correspondiente según el Subneteo realizado, esto con el fin de permitir la comunicación entre VLAN’s y la implementación del protocolo de DHCP correctamente.
En segundo orden, configuramos la red de “Servidores”, comenzamos realizando el Subneteo para 30 clientes utilizando la IP base 209.175.103.0/24 y realizamos las conexiones utilizando el tipo de cable UTP. Iniciamos configurando el router brindándole una IP a la interfaz f0/0. Así mismo, se le fue asignada una IP, Mascara de subred y Gateway a ambos servidores. Para configurar el servidor web fue necesario activar el servicio HTTP donde generamos un diseño visual a nuestra página web personalizada utilizando HTML, luego para configurar el servidor DNS fue necesario activar el servicio DNS donde le otorgamos un address majugo.net haciendo referencia a los nombres de los integrantes.

Es de gran importancia añadir la IP del servidor DNS tanto en el servidor de DHCP del “Campus” como en el servidor web.  
En tercer orden, se configuro la red de “Casa inteligente” donde fue necesario añadir una conexión tipo cable para conectar el cloud tanto con el router como con el modem, para conectar el cloud con el modem se empleó un cable coaxial, para conectar el modem y el PC de escritorio con el HomeGateway se utilizó un cable UTP manejando las interfaces de internet y ethernet y para conectar el resto de dispositivos se realizó de manera Wireless utilizando un SSID “HomeGateway” en todos los dispositivos.

Para realizar una asignación dinámica con protocolo DHCP, una conexión con la página personalizada y un manejo de los objetos IoT fue necesario enfocarse principalmente en la configuración del Gateway. Primero, al igual que la interfaz f0/1 del router, se le asigno una IP del tipo 11.10.5.0/30 al interfaz de internet y se le añadió un Gateway junto con la IP del DNS server. Luego se configuro la interfaz LAN asignándole una IP de tipo 192.168.23.0/24 y para todos los equipos se les habilito en la sección IoT server la opción de Home Gateway.
Para finalizar, se realizó un Subneteo para la red WAN con base a la IP 11.10.5.0/24 y se les agrego una interfaz HWIC-2T (puerto serial).

![image](https://user-images.githubusercontent.com/78450717/169737944-0da955b9-2b5a-4f89-a3cc-2f049acdcda4.png)

## Comunicación entre diferentes VLAN’s

![image](https://user-images.githubusercontent.com/78450717/169737989-5a388a51-ad8e-4ec8-a03d-6f7388e58798.png)

Para el router cero se modificó su interfaz de se0/2/0, fa0/1 donde se le dio una IP tipo 11.10.5.0/30 y su interfaz de fa0/0 donde se le dio una IP de tipo 209.175.103.0/27. Para el router uno se modificó su interfaz se0/2/0 utilizando una IP de tipo 11.10.5.0/30 y su interfaz de fa0/0 con una IP de tipo 190.33.0.0/24. A parte de las configuraciones básicas también se le realizo una configuración RIP versión 2 a ambos routers.
La metodología utilizada durante el desarrollo del proyecto fue ir revisando cada uno de los requerimientos solicitados, ya que con ese fuimos inspeccionando nuestra lista de comprobación para identificar lo que nos faltaba para la correcta implementación. 
Por otro lado, al ir avanzando por cada uno de estos requisitos íbamos verificando cada paso al enviar paquetes a cada uno de los PC’s con el fin de revisar si llegaban o no y así mimo lo realizamos con diferentes VLANs esto para evidenciar si la configuración de los routers, Rip, truncamiento, servidor estuvieran bien y permitiera dicha comunicación entre distintas VLANs. 

Así mismo, íbamos inspeccionando en cada router las tablas de routing, Rip, truncamiento junto con las tablas de los VLANs mediante el comando de show VLAN protocols con el fin de saber si se había asignado y guardado en donde lo deseábamos.
Para comprobar el funcionamiento de los servidores utilizamos la pestaña de web browser para ingresar a la página personalizada majugo.net tanto en los equipos de la red “Campus” como en los equipos de la red “Mi casa inteligente”.
