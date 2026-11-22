# 02 — Servidor Web Apache (`httpd`)

## 01 Arquitectura y Requisitos
* **Rol del servicio:** Servidor web HTTP que entrega contenido estático identificado para el laboratorio, accesible desde la máquina cliente mediante el dominio `web.perez.lab` resuelto por el servidor DNS local.
* **Hostname e IP:** `servidor-perez` (`192.168.2.36`).
* **Puerto utilizado:** `80/tcp` (servicio `http`).
* **Paquete instalado:** `httpd`.
* **Archivos de configuración y respaldo:**
  * Configuración principal: `/etc/httpd/conf/httpd.conf` (respaldo en `/root/backups_interciclo/httpd.conf.*.bak`).
  * Raíz documental web: `/var/www/html/index.html`.

---

## 02 Despliegue y Configuración

### Respaldo previo de `httpd.conf`
```bash
sudo cp /etc/httpd/conf/httpd.conf /root/backups_interciclo/httpd.conf.$(date +%F_%H%M).bak
```

### Creación de página web identificada (`/var/www/html/index.html`)
```bash
cat << 'EOF' | sudo tee /var/www/html/index.html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Servidor Web Apache - Patricio Pérez</title>
</head>
<body style="font-family: Arial, sans-serif; text-align: center; margin-top: 60px; background-color: #f4f6f9;">
    <div style="max-width: 600px; margin: auto; padding: 30px; background: white; border-radius: 10px; box-shadow: 0 2px 8px rgba(0,0,0,0.1);">
        <h1 style="color: #003366;">Servidor Web Apache (httpd) Operativo</h1>
        <hr>
        <h2>Estudiante: Patricio Pérez</h2>
        <p><strong>Asignatura:</strong> Sistemas Operativos I (S01)</p>
        <p><strong>Servidor:</strong> servidor-perez (web.perez.lab)</p>
    </div>
</body>
</html>
EOF
```

### Habilitación y arranque del servicio
```bash
sudo systemctl enable --now httpd
sudo systemctl status httpd
```

---

## 03 Aseguramiento Seguridad SELinux/Firewall
* **Contexto SELinux:** Se verificó y aplicó la etiqueta `httpd_sys_content_t` sobre `/var/www/html/index.html` para permitir la lectura por parte del demonio Apache bajo SELinux `Enforcing`:
  ```bash
  sudo restorecon -Rv /var/www/html/
  ls -Z /var/www/html/index.html
  ```
* **Regla de Firewall:** Se habilitó el servicio `http` (`80/tcp`) en `firewalld`:
  ```bash
  sudo firewall-cmd --permanent --add-service=http
  sudo firewall-cmd --reload
  ```

---

## 04 Pruebas de Aceptación y Troubleshooting

### Evidencia en servidor y navegador cliente
1. **Validación de contexto SELinux, firewall y estado de `httpd`:**
   ```bash
   ls -Z /var/www/html/index.html && sudo firewall-cmd --list-services && sudo systemctl is-active httpd
   ```

<img width="810" height="101" alt="3" src="https://github.com/user-attachments/assets/ad8a8837-4703-4c57-9d53-dc6fcc469c0e" />


2. **Acceso desde el navegador de Windows usando el dominio `http://web.perez.lab`:**

<img width="1887" height="823" alt="image" src="https://github.com/user-attachments/assets/8906f0af-813f-4954-9092-72833a09a5d8" />

### Incidentes encontrados y soluciones aplicadas
* **Incidente 1 (Pérdida del carácter inicial `<` en `index.html`):** Al pegar el código HTML directamente en el editor `nano`, se omitió el primer signo `<` de `<!DOCTYPE html>`, provocando que el navegador mostrara texto plano en pantalla. **Solución:** Se sobrescribió `/var/www/html/index.html` utilizando redirección limpia mediante `cat << 'EOF' | sudo tee` y se recargó el navegador.
* **Incidente 2 (Bloqueo de dominios `.lab` por DNS seguro en navegador):** Google Chrome ignoraba el servidor DNS local (`192.168.2.36`) debido a su función de *DNS seguro* (*DNS-over-HTTPS*), devolviendo `ERR_NAME_NOT_RESOLVED`. **Solución:** Se validó el acceso utilizando Microsoft Edge (que respeta la configuración DNS del sistema operativo Windows) y desactivando el DNS seguro del navegador.