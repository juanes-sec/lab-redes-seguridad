# lab-redes-seguridad
Análisis comparativo de tráfico Telnet (TCP 23) vs. SSH (TCP 22) con Wireshark en entornos virtualizados (Kali Linux y Debian).

#Introducción

Conectarnos remotamente a un dispositivo o generar tráfico es algo muy común tanto en entornos domésticos como empresariales. Sin embargo, el protocolo que se elija para esa administración remota marca una gran diferencia en seguridad: en este laboratorio analizamos con Wireshark el tráfico de **Telnet (puerto 23)** frente a **SSH (puerto 22)** para observar cómo viajan los datos y las credenciales en cada caso.

#Topologia de este laboratorio
![Topología del laboratorio](assets/01.Topologia.png)
