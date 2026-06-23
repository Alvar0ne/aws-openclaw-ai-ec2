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
