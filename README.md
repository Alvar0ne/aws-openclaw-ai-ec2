# OpenClaw AI Platform on AWS
Implementación de una plataforma de Inteligencia Artificial autohospedada utilizando OpenClaw sobre una EC2 de Amazon Web Services (AWS).


## Descripción

Implementación de una plataforma de Inteligencia Artificial autohospedada utilizando OpenClaw sobre una EC2 de Amazon Web Services (AWS).

El proyecto contempla el despliegue completo de la aplicación en una instancia Amazon EC2 utilizando Docker Compose, configuración de almacenamiento persistente, autenticación segura, reverse proxy con Nginx y publicación mediante HTTPS.

Además, se resolvieron problemas de memoria, permisos Linux, conectividad WebSocket y seguridad de acceso remoto.

## Arquitectura

Usuario Web
↓
HTTPS
↓
Nginx Reverse Proxy
↓
OpenClaw Gateway
↓
Docker Compose
↓
Amazon EC2 (Ubuntu Linux)
↓
AWS Cloud

## Objetivos del Proyecto

- Desplegar una plataforma de IA autohospedada en AWS.
- Implementar contenedores Docker para simplificar la administración.
- Configurar acceso remoto seguro mediante HTTPS.
- Implementar autenticación mediante Gateway Token.
- Resolver problemas de conectividad WebSocket.
- Administrar infraestructura Linux en la nube.

  
## Tecnologías Utilizadas
### Cloud
- AWS EC2
- Security Groups
- Elastic IP
### Contenedores
- Docker
- Docker Compose
### Sistema Operativo
- Ubuntu Server
### Redes y Seguridad
- Nginx
- SSL/TLS
- Reverse Proxy
- WebSockets
- SSH
### Inteligencia Artificial
- OpenClaw



## Implementación Paso a Paso

### Creación de Infraestructura AWS

 Se desplegó una instancia Amazon EC2 con Ubuntu Server para alojar la plataforma OpenClaw.

#### Actividades realizadas
- Creación de instancia EC2.
- Configuración de Security Groups.
- Conexión remota mediante SSH.
- Administración de sistema Linux.

  
### Instalación de Docker y Docker Compose

Se preparó el servidor para ejecutar contenedores.

#### Actividades realizadas
- Instalación de Docker Engine.
- Instalación de Docker Compose.
- Verificación de servicios Docker.
- Configuración de usuario Ubuntu para administración de contenedores.

  
### Despliegue Inicial de OpenClaw

Se clonó el repositorio oficial y se intentó realizar la compilación completa de la aplicación.

#### Problema encontrado

Durante el proceso de build aparecieron errores relacionados con falta de memoria: (JavaScript Heap Out Of Memory,Error ENOSPC, Fallos en instalación de dependencias PNPM)

#### Solución aplicada

- Incremento de recursos de la instancia EC2.
- Configuración de memoria Swap.
- Optimización de recursos del sistema.
  
### Uso de Imagen Precompilada

Debido al alto consumo de recursos durante la compilación, se optó por utilizar la imagen oficial precompilada publicada en GitHub Container Registry.

#### Beneficios obtenidos
- Eliminación de tiempos de compilación.
- Menor consumo de recursos.
- Despliegue más rápido y estable.
  
### Configuración de Persistencia

Se configuraron volúmenes Docker para almacenar la información de OpenClaw.

#### Actividades realizadas
- Creación de directorios persistentes.
- Configuración de Docker Volumes.
- Montaje de almacenamiento para configuraciones y sesiones.
  
### Corrección de Permisos Linux

Durante la ejecución inicial se detectaron errores de acceso a directorios internos.

#### Problema encontrado

Los contenedores no podían escribir dentro de los directorios montados.

#### Solución aplicada
- Modificación de permisos Linux.
- Cambio de ownership de carpetas.
- Validación de acceso desde contenedores.
  
### Configuración del Gateway

Se configuró el Gateway principal de OpenClaw.

Actividades realizadas
Generación de Gateway Token.
Configuración de autenticación.
Validación de estado del Gateway.
Verificación de puertos expuestos.
8. Diagnóstico de Conectividad

Una vez operativo el Gateway, la interfaz web seguía mostrando errores de conexión.

Problema encontrado

El navegador mostraba:

Origin Not Allowed
Connect Failed
Errores de WebSocket
Análisis realizado

Se revisó:

Docker Compose
Configuración Gateway
Variables de entorno
Configuración de red
Security Groups AWS
9. Implementación de HTTPS

Se identificó que el problema estaba relacionado con restricciones de seguridad del navegador para conexiones WebSocket remotas.

Solución aplicada

Implementación de Nginx como Reverse Proxy.

Arquitectura final:

Internet
↓
HTTPS
↓
Nginx
↓
OpenClaw Gateway
↓
Docker Compose
↓
AWS EC2

Configuración realizada
Instalación de Nginx.
Configuración Reverse Proxy.
Configuración SSL.
Certificado Autofirmado.
Habilitación de tráfico HTTPS.
10. Resultado Final

La plataforma OpenClaw quedó completamente operativa y accesible mediante navegador web.

Validaciones realizadas
Gateway Healthy.
Docker Containers Healthy.
Acceso remoto funcional.
Comunicación HTTPS.
Persistencia de datos operativa.
Plataforma IA disponible desde Internet.
