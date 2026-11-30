# Cap · Hack The Box

**Linux · Fácil** | [Índice de máquinas](../../../README.md)

Cap es un laboratorio sobre control de acceso en aplicaciones web, análisis de tráfico y permisos en Linux.

## Reconocimiento

El escaneo con Nmap identificó tres servicios disponibles: FTP, SSH y HTTP.

![Resultado de Nmap con los servicios FTP, SSH y HTTP](./assets/nmap.png)

## Control de acceso web

El panel permitía acceder a capturas de red sin comprobar si pertenecían al usuario. Este fallo de autorización se conoce como IDOR. El servidor debe comprobar el permiso sobre cada captura, tanto al consultarla como al descargarla.

## Análisis de tráfico

En Wireshark se revisó el tráfico de la captura. El laboratorio ilustra el riesgo de transmitir credenciales mediante protocolos sin cifrado y de reutilizarlas entre servicios.

![Captura de Wireshark con la lista de paquetes TCP y HTTP](./assets/0.pcap.png)

## Permisos en Linux

Una capacidad excesiva concedida a un intérprete ampliaba los privilegios disponibles para un usuario local. La revisión de capacidades de los ejecutables ayuda a detectar estos permisos y a retirar los que el servicio no necesita.
