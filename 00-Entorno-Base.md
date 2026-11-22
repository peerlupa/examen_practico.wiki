# 00 — Entorno Base, Identificación y Gestión de Respaldos

## 01 Arquitectura y Requisitos
* **Rol del nodo:** Servidor Linux multipropósito en modo consola pura (`multi-user.target`) que aloja de forma integrada los servicios de resolución de nombres (`named`), servidor web (`httpd`) y acceso remoto seguro (`sshd`).
* **Hostname asignado:** `servidor-perez` (cumpliendo el formato en minúsculas, sin espacios ni caracteres especiales).
* **Direccionamiento IP:** `192.168.2.36/24` mediante adaptador de red en modo Puente (*Bridge*) para comunicación directa con la máquina hospedadora Windows.
* **Paquetes base instalados:** `bind`, `bind-utils`, `httpd`, `policycoreutils-python-utils`, `nano`.
* **Ruta dedicada de respaldos:** `/root/backups_interciclo/` (con copias con marca de tiempo `AAAA-MM-DD_HHMM.bak` previas a toda modificación).

---

## 02 Despliegue y Configuración

### Identificación de red y configuración de Hostname
```bash
ip a
whoami && systemctl get-default
sudo hostnamectl set-hostname servidor-perez
exec bash
```

### Prueba de conectividad externa (10 paquetes ICMP)
```bash
ping -c 10 8.8.8.8
```

### Creación de carpeta de respaldos e instalación de paquetes
```bash
sudo mkdir -p /root/backups_interciclo
sudo dnf install bind bind-utils httpd policycoreutils-python-utils nano -y
```

### Respaldos preventivos realizados antes de intervenir servicios
```bash
sudo cp /etc/named.conf /root/backups_interciclo/named.conf.$(date +%F_%H%M).bak
sudo cp /etc/httpd/conf/httpd.conf /root/backups_interciclo/httpd.conf.$(date +%F_%H%M).bak
sudo cp /etc/ssh/sshd_config /root/backups_interciclo/sshd_config.$(date +%F_%H%M).bak
sudo ls -la /root/backups_interciclo/
```

---

## 03 Aseguramiento Seguridad SELinux/Firewall
* Se mantuvo activo **SELinux en modo `Enforcing`** (`getenforce`) desde el arranque del sistema, evitando deshabilitar los controles de acceso obligatorio (MAC).
* Se mantuvo activo el servicio **`firewalld`** con política restrictiva por defecto, habilitando únicamente los puertos requeridos conforme se desplegó cada servicio (`53/tcp-udp`, `80/tcp` y `2222/tcp`).
* Se protegió el directorio `/root/backups_interciclo/` bajo propiedad de `root` para evitar alteraciones accidentales sobre las configuraciones originales.

---

## 04 Pruebas de Aceptación y Troubleshooting

### Evidencia de validación en servidor
Comando ejecutado para validar usuario, hostname, IP, salida a Internet y existencia de respaldos:
```bash
whoami && hostname && hostname -I && ping -c 10 8.8.8.8 && sudo ls -la /root/backups_interciclo/
```

> **[PEGAR AQUÍ CAPTURA 1 — Terminal del servidor mostrando `peerlupa@servidor-perez`, IP `192.168.2.36`, los 10 paquetes de `ping` con 0% de pérdida y los tres archivos `.bak` dentro de `/root/backups_interciclo/`]**

### Incidente encontrado y solución aplicada
* **Incidente:** La consola directa del hipervisor (VirtualBox/VMware) en modo texto (`multi-user.target`) no permitía copiar y pegar bloques de configuración desde la máquina hospedadora Windows, generando riesgo de errores tipográficos.
* **Solución:** Se estableció una sesión de administración remota inicial desde Windows mediante **MobaXterm** hacia `192.168.2.36`, permitiendo transferir los bloques de configuración de forma íntegra y documentar salidas limpias identificando `peerlupa@servidor-perez`.