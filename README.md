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
![Telnet filtro](assets/02.Telnet_filtro.png)

Posteriormente nos conectamos a la máquina Debian (Objetivo) con la dirección IP 192.168.1.9
![Telnet paquetes](assets/03.Telnet_paquetes.png)

Hallazgo: Al inspeccionar el flujo TCP (Follow → TCP Stream), se evidencia que la información de acceso —incluyendo el nombre de usuario y la contraseña de prueba— viaja en texto plano dentro del tráfico capturado.

![Telnet TCP stream](assets/04.Telnet_TCP_stream.png)

SSH (TCP 22 / SSHv2)

Luego de realizar la prueba con Telnet, aplicamos el mismo procedimiento para SSH (puerto 22) colocando el siguiente filtro de visualización en la barra superior:
![SSH filtro y paquetes](assets/05.SSH_filtro_y_paquetes.png)

Seleccionamos un paquete de la sesión SSHv2, damos clic derecho y elegimos Follow → TCP Stream para revisar el flujo.

Hallazgo: Tras el intercambio inicial de versión y negociación criptográfica, la carga útil de la sesión viaja cifrada e ilegible en el flujo, evitando que un atacante con acceso a la red o mediante un ataque Man-in-the-Middle lea credenciales o comandos en texto plano.
![SSH_TCP_stream](assets/06.SSH_TCP_stream.png)

Conclusión y mitigación

SSH es el protocolo estándar para realizar conexiones remotas de forma segura frente a Telnet, ya que protege la confidencialidad de la sesión frente a captura de tráfico o ataques Man-in-the-Middle. En entornos reales se recomienda deshabilitar Telnet, emplear SSHv2 (idealmente con autenticación por llaves), restringir el acceso por firewall/red y vigilar intentos de autenticación o puertos inusuales.
