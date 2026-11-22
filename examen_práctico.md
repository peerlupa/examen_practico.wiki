# Examen Práctico de Interciclo — Infraestructura de Servicios de Red en Linux

**Asignatura:** Sistemas Operativos I (S01)  
**Institución:** Universidad de Cuenca — Instituto Superior Tecnológico del Azuay  
**Estudiante:** Patricio Pérez  
**Modalidad:** Individual  

---

## Resumen del Entorno Implementado

| Parámetro | Valor Configurado |
| :--- | :--- |
| **Sistema Operativo** | CentOS Stream (Modo Consola Pura / `multi-user.target`) |
| **Hostname del Servidor** | `servidor-perez` |
| **Usuario Administrador** | `peerlupa` |
| **Dirección IPv4 (Puente)** | `192.168.2.36/24` |
| **Dominio Local (DNS)** | `perez.lab` (`web.perez.lab`, `ssh.perez.lab`, `ns1.perez.lab`) |
| **Puerto SSH Personalizado** | `2222/tcp` |
| **Directorio de Respaldos** | `/root/backups_interciclo/` |

---

## Índice de Documentación Técnica

1. [[00 - Entorno Base, Hostname y Respaldos|00-Entorno-Base]]
2. [[01 - Servicio DNS (named / BIND)|01-DNS]]
3. [[02 - Servidor Web Apache (httpd)|02-HTTPD]]
4. [[03 - Acceso Remoto Seguro (SSH Puerto 2222)|03-SSH]]