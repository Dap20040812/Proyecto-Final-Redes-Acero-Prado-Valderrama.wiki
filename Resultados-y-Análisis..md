1) Existe una buena comunicación bidireccional entre los nodos terminales de la red “Campus”, esto debido a que la asignación de las IP dinámicas por medio del protocolo DHCP dadas por el servidor incluyen la IP del servidor DNS al igual que el servidor web. Mientras que el servidor web se encarga del envió de datos por medio del protocolo HTTP el servidor DNS se encarga de la nomenclatura del sistema de nombres de domino. Así como el servidor en la red “Campus” utiliza el protocolo DHCP en la red de “Mi casa inteligente” el HomeGateway se encarga de realizar este procedimiento de asignación dinámica.

![image](https://user-images.githubusercontent.com/78450717/169739089-6fd3b53d-fefb-485b-8e4b-5b7803d43f85.png)
![image](https://user-images.githubusercontent.com/78450717/169739107-8b63b5ad-adda-48c3-a451-4b0e566fde1f.png)
![image](https://user-images.githubusercontent.com/78450717/169739116-71a04eda-8fb4-4474-8f16-da6b1d5969ad.png)

2) La comunicación bidireccional por medio de las interfaces Wireless y ethernet funcionan perfectamente. El dispositivo Home Gateway funciona como un server el cual utiliza una asignación dinámica con el protocolo DHCP a través de la configuración de la interfaz LAN y con los dispositivos wireless realiza una conexión por medio del SSID (server service set identifier).

![image](https://user-images.githubusercontent.com/78450717/169739135-f38f7a8b-cefe-499c-96b9-e2bbc92abce9.png)

3) El flujo bidireccional en cada uno de los PC’s se realiza de manera correcta, esto gracias a la implementación del Socket TCP el cual permitió la configuración de la interfaz como servidor, cliente o viceversa esto garantizando que todos los datos se reciban y sean confirmados.[3] Ahora bien es importante saber que el TCP fue de gran ayuda ya permitió la transmisión y flujo de datos, gracias a este protocolo aseguramos que dichos datos lleguen en el orden en el que fueron enviados sin ningún tipo de error.[4]

![image](https://user-images.githubusercontent.com/78450717/169739148-25d45077-7c8a-49d2-a0ec-b31d37083bf6.png)
