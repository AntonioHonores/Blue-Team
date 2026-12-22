![captura](adjunto/Pasted%20image%2020261221201856.png)


<h3>Despliegue del servidor Wazuh  mediante maquina virtual.</h3>
Se realizo el despliegue de Wazuh mediante una imagen virtualizada (OVA),se utilizara como método de aprendizaje, utilizando Oracle VirtualBox como plataforma de virtualización.

La instancia implementada corresponde a Wazuh versión 4.9.2. Una vez iniciado el entorno virtual, se verifico la disponibilidad de la consola de acceso del servidor así permitiendo el comienzo de las tareas de administración y configuración de la plataforma.

<b><h4>Objetivo</h4></b>
Disponer de una infraestructura centralizada de monitoreo de seguridad sobre el cual posteriormente  se integraran los agentes de los equipos endpoint.


![captura](adjunto/Pasted%20image%2020261117214446.png)
 
 Identificación  de IP privada del servidor.
 Comando <b>ip a</b> se identifica la dirección IP: 192.168.18.213![captura](adjunto/Pasted%20image%2020261214192904.png)

En la captura  se muestra la pantalla de acceso de wazuh.
Información identificada relevante.
Interfaz de wazuh disponible.
Acceso mediante HTTPS.
Direccion Ip privada del servidor : 192.168.18.213.
Pantalla de autentificador del dashboard.
Certificado HTPPS marcado como no confiable por el navegador.

![captura](adjunto/Pasted%20image%2020261118195716.png)

Verificación de acceso al Wazuh Dashboard.
Una vez iniciado el servidor virtual, se realizo una prueba de acceso a la interfaz web de administración de Wazuh  en el navegador 

**Observación:** el navegador muestra una advertencia de seguridad asociada al certificado HTTPS del entorno de laboratorio. Para un despliegue productivo se recomienda configurar un certificado digital válido y confiable.
![captura](adjunto/Pasted%20image%2020261118195827.png)  

<h1>Implementacion  de agentes Wazuh en equipos Linux</h1>
Equipo Linux: Lubuntu
Se verificó la disponibilidad de la página de autenticación del Dashboard, confirmando que la interfaz web de administración se encontraba accesible desde el equipo cliente.

![captura](adjunto/Pasted%20image%2020261214212457.png)

Instalación de herramienta curl.
`curl` permite transferir datos desde o hacia un servidor usando protocolos como HTTP, HTTPS o FTP directamente desde la terminal, sin necesidad de un navegador web.
![captura](adjunto/Pasted%20image%2020261214215854.png|700)

Instale la clave GPG.
```bash
curl -s https://wazuh.com | gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import && chmod 644 /usr/share/keyrings/wazuh.gpg
```
Este comando sirve para descargar ,guardar y habilitar la clave publica oficial de Wazuh.

![captura](adjunto/Pasted%20image%2020261214220710.png)

Añadir repositorio:
```bash
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | tee -a /etc/apt/sources.list.d/wazuh.list
```

![captura](adjunto/Pasted%20image%2020261214220837.png)

Actualizar la información del paquete.
```
apt-get update
```
![captura](adjunto/Pasted%20image%2020261214220921.png)

A través de la terminal se instala la versión especifica del agente Wazuh  y lo configura automáticamente para que envíe sus registros al servidor en la IP: 192.168.18.213
```
WAZUH_MANAGER="192.168.18.213" apt-get install wazuh-agent=4.9.2-1
```
![captura](adjunto/Pasted%20image%2020261214221308.png)

Habilite e inicie el servidor del agente Wazuh.
```bash
systemctl daemon-reload      # Recarga los archivos de servicios de Linux
systemctl enable wazuh-agent # Activa el inicio automático al encender el equipo
systemctl start wazuh-agent  # Inicia el servicio del agente inmediatamente
```


![captura](adjunto/Pasted%20image%2020261214221408.png)

Desactivar las actualizaciones de Wazuh
La compatibilidad entre el agente de Wazuh y el administrador de Wazuh está garantizada cuando la versión del administrador de Wazuh es posterior o igual a la del agente de Wazuh. Por lo tanto, recomendamos deshabilitar el repositorio de Wazuh para evitar actualizaciones accidentales. Para ello, utilice el siguiente comando.
```
sed -i "s/^deb/#deb/" /etc/apt/sources.list.d/wazuh.list
apt-get update
```

![captura](adjunto/Pasted%20image%2020261214221658.png)

 En las siguientes capturas se ve que Wazuh esta capturando la información de el endpoint  que acabamos de instalar.
![captura](adjunto/Pasted%20image%2020261214221831.png)

![captura](adjunto/Pasted%20image%2020261214221951.png)

<h2>Implementacion en equipos Windows</h2>
![captura](adjunto/Pasted%20image%2020261222012930.png)

![captura](adjunto/Pasted%20image%2020261222013134.png)

<h4>Instalar Wazuh por medio de líneas de comando.</h4>
Usando PowerShell como administrador.
A traves del mismo enlace que nos da wazuh podemos instalar wazuh-agents.
```
 Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.9.2-1.msi -OutFile $env:tmp\wazuh-agent; msiexec.exe /i $env:tmp\wazuh-agent /q WAZUH_MANAGER='192.168.18.213' WAZUH_AGENT_NAME='w11agent'
```


![captura](adjunto/Pasted%20image%2020261214224118.png)

 Iniciamos con:
 ```
 NET START WazuhSvc
 ```
![captura](adjunto/Pasted%20image%2020261214224243.png)

Como podemos ver ya tenemos 2 equipos enlazados a nuestro wazuh manager funcionando al 100 porciento.
![captura](adjunto/Pasted%20image%2020261214224453.png)