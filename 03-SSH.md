# 03 — Acceso Remoto Seguro (`sshd` en Puerto 2222)

## 01 Arquitectura y Requisitos
* **Rol del servicio:** Servicio de administración remota cifrada OpenSSH configurado en un puerto no estándar (`2222/tcp`) para reducir la exposición frente a escaneos automatizados al puerto 22, accesible desde el cliente mediante el dominio `ssh.perez.lab`.
* **Hostname e IP:** `servidor-perez` (`192.168.2.36`).
* **Puerto utilizado:** `2222/tcp` (puerto `22` estándar retirado del firewall).
* **Paquetes utilizados:** `openssh-server` y `policycoreutils-python-utils` (`semanage`).
* **Archivo de configuración y respaldo:** `/etc/ssh/sshd_config` (respaldo en `/root/backups_interciclo/sshd_config.*.bak`).

---

## 02 Despliegue y Configuración

### Respaldo previo de `sshd_config`
```bash
sudo cp /etc/ssh/sshd_config /root/backups_interciclo/sshd_config.$(date +%F_%H%M).bak
```

### Modificación del puerto en `/etc/ssh/sshd_config`
Se editó el archivo principal descomentando y estableciendo la directiva `Port 2222`:
```ini
Port 2222
```

### Reinicio y verificación del servicio
```bash
sudo systemctl restart sshd
sudo systemctl status sshd
```

---

## 03 Aseguramiento Seguridad SELinux/Firewall
* **Registro de puerto en SELinux:** Debido a que SELinux en modo `Enforcing` solo permite que el demonio `sshd` escuche en puertos etiquetados como `ssh_port_t`, se registró el puerto `2222/tcp`:
  ```bash
  sudo semanage port -a -t ssh_port_t -p tcp 2222
  sudo semanage port -l | grep ssh
  ```
* **Endurecimiento en Firewalld:** Se habilitó el puerto `2222/tcp` y se retiró el servicio `ssh` por defecto (puerto 22) para dejar abiertos únicamente los puertos estrictamente necesarios:
  ```bash
  sudo firewall-cmd --permanent --add-port=2222/tcp
  sudo firewall-cmd --permanent --remove-service=ssh
  sudo firewall-cmd --reload
  ```

---

## 04 Pruebas de Aceptación y Troubleshooting

### Evidencia en servidor y conexión desde cliente Windows
1. **Validación de puerto en `sshd_config`, SELinux, firewall y servicio activo:**
   ```bash
   sudo grep "^Port" /etc/ssh/sshd_config && sudo semanage port -l | grep ssh && sudo firewall-cmd --list-ports && sudo systemctl is-active sshd
   ```

<img width="1598" height="125" alt="4" src="https://github.com/user-attachments/assets/4d48ed9d-1862-4dd8-8c4c-d6e436ec35d5" />

2. **Conexión SSH desde Windows utilizando el nombre de dominio y el puerto personalizado:**
   ```cmd
   ssh -p 2222 peerlupa@ssh.perez.lab
   ```

<img width="928" height="362" alt="image" src="https://github.com/user-attachments/assets/940d5223-a5f2-4d5d-a584-d9fc6b5e123d" />

### Incidentes encontrados y soluciones aplicadas
* **Incidente 1 (Restricción de SELinux sobre puertos personalizados):** En distribuciones RHEL/CentOS con SELinux en modo `Enforcing`, cambiar `Port 2222` en `sshd_config` sin actualizar las políticas provoca un error de enlace (`Permission denied` al iniciar `sshd`). **Solución:** Se registró explícitamente el puerto en la política de contexto mediante `sudo semanage port -a -t ssh_port_t -p tcp 2222` antes de reiniciar el demonio.
* **Incidente 2 (`Could not resolve hostname ssh.perez.lab` en cliente Windows):** Al ejecutar `ssh -p 2222 peerlupa@ssh.perez.lab` desde CMD antes de limpiar la caché DNS con privilegios elevados, el cliente devolvió `Host desconocido`. **Solución:** Se vació la caché DNS en PowerShell como Administrador (`ipconfig /flushdns`) tras fijar `192.168.2.36` como servidor DNS único, logrando la resolución y autenticación inmediata.