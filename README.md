# lab-redes-seguridad
Análisis comparativo de tráfico Telnet (TCP 23) vs. SSH (TCP 22) con Wireshark en entornos virtualizados (Kali Linux y Debian).

#Introducción

Conectarnos remotamente a un dispositivo o generar tráfico es algo muy común tanto en entornos domésticos como empresariales. Sin embargo, el protocolo que se elija para esa administración remota marca una gran diferencia en seguridad: en este laboratorio analizamos con Wireshark el tráfico de **Telnet (puerto 23)** frente a **SSH (puerto 22)** para observar cómo viajan los datos y las credenciales en cada caso.

#Topologia de este laboratorio

![Topología del laboratorio](assets/01.Topologia.png)

**Cliente / Analista:** VM Kali Linux (ejecución de pruebas y captura de tráfico con Wireshark en la interfaz monitoreada).
- **Servidor / Objetivo:** VM Debian (`192.168.1.9`) con servicios de administración remota en red puenteada (*Adaptador Puente / Bridged*).
### Telnet (TCP 23)
Desde la máquina Kali Linux abrimos **Wireshark** y aplicamos el siguiente filtro de visualización en la barra superior para observar el tráfico relacionado con Telnet:
tcp.port == 23
![Telnet filtro][assets/02.Telnet_filtro.png).
