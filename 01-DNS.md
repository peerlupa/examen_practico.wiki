# 01 — Servicio DNS (`named` / BIND)

## 01 Arquitectura y Requisitos
* **Rol del servicio:** Servidor DNS autoritativo maestro para la zona directa local `perez.lab`, encargado de resolver los nombres de dominio hacia la IP del servidor (`192.168.2.36`).
* **Hostname e IP:** `servidor-perez` (`192.168.2.36`).
* **Puertos utilizados:** `53/tcp` y `53/udp` (servicio `dns`).
* **Paquetes instalados:** `bind` y `bind-utils`.
* **Archivos de configuración y respaldo:**
  * Configuración principal: `/etc/named.conf` (respaldo en `/root/backups_interciclo/named.conf.*.bak`).
  * Archivo de zona directa: `/var/named/perez.lab.zone`.

---

## 02 Despliegue y Configuración

### Respaldo previo de `named.conf`
```bash
sudo cp /etc/named.conf /root/backups_interciclo/named.conf.$(date +%F_%H%M).bak
```

### Configuración en `/etc/named.conf`
Se habilitaron las escuchas en la IP del servidor, consultas desde la subred local `192.168.2.0/24` y la declaración de la zona maestra `perez.lab`:
```text
options {
    listen-on port 53 { 127.0.0.1; 192.168.2.36; };
    allow-query     { localhost; 192.168.2.0/24; };
};

zone "perez.lab" IN {
    type master;
    file "perez.lab.zone";
    allow-update { none; };
};
```

### Definición de zona directa `/var/named/perez.lab.zone`
```text
$TTL 86400
@   IN  SOA ns1.perez.lab. admin.perez.lab. (
            2026112201  ; Serial
            3600        ; Refresh
            1800        ; Retry
            604800      ; Expire
            86400 )     ; Minimum TTL
;
@       IN  NS      ns1.perez.lab.
ns1     IN  A       192.168.2.36
@       IN  A       192.168.2.36
web     IN  A       192.168.2.36
ssh     IN  A       192.168.2.36
admin   IN  A       192.168.2.36
```

### Validación de sintaxis y arranque del servicio
```bash
sudo named-checkconf
sudo named-checkzone perez.lab /var/named/perez.lab.zone
sudo systemctl enable --now named
sudo systemctl status named
```

---

## 03 Aseguramiento Seguridad SELinux/Firewall
* **Permisos y contexto SELinux:** Se asignó propiedad al grupo `named` y se restauró el contexto SELinux `named_zone_t` sobre el archivo de zona sin desactivar SELinux:
  ```bash
  sudo chown root:named /var/named/perez.lab.zone
  sudo chmod 640 /var/named/perez.lab.zone
  sudo restorecon -Rv /var/named/perez.lab.zone
  ```
* **Regla de Firewall:** Se permitió exclusivamente el tráfico del servicio `dns` en `firewalld`:
  ```bash
  sudo firewall-cmd --permanent --add-service=dns
  sudo firewall-cmd --reload
  ```

---

## 04 Pruebas de Aceptación y Troubleshooting

### Evidencia en servidor y cliente Windows
1. **Validación interna en CentOS:**
   ```bash
   sudo named-checkzone perez.lab /var/named/perez.lab.zone && sudo firewall-cmd --list-services && getenforce && sudo systemctl is-active named && dig @127.0.0.1 web.perez.lab +short
   ```

<img width="808" height="184" alt="2" src="https://github.com/user-attachments/assets/ef959e90-f245-42f8-801e-857bf39145b6" />

2. **Resolución desde la máquina cliente Windows:**
   ```powershell
   nslookup web.perez.lab
   nslookup ssh.perez.lab
   ```

<img width="598" height="411" alt="image" src="https://github.com/user-attachments/assets/9e75a44b-5766-4b75-b2c7-1f24a006c61e" />

### Incidentes encontrados y soluciones aplicadas
* **Incidente 1 (Sintaxis y alcance de red en `named.conf`):** Al configurar inicialmente `allow_update` con guion bajo en lugar de `allow-update` y restringir `allow-query` únicamente a la IP `.36`, se prevenía el arranque correcto y las consultas externas. **Solución:** Se corrigió la directiva a `allow-update { none; };` y se amplió `allow-query` al segmento `192.168.2.0/24`, validando con `named-checkconf` antes de reiniciar `named`.
* **Incidente 2 (Prioridad DNS IPv6 y caché en Windows):** Al consultar desde Windows (`Resolve-DnsName web.perez.lab`), el cliente devolvía `DNS_ERROR_RCODE_NAME_ERROR` porque el adaptador priorizaba el DNS IPv6 del router y conservaba caché negativa (`ipconfig /flushdns` requería elevación). **Solución:** Se ejecutó PowerShell como Administrador, se deshabilitó temporalmente el enlace IPv6 (`Disable-NetAdapterBinding -ComponentID ms_tcpip6`), se fijó `192.168.2.36` como único DNS IPv4 y se vació la caché con `ipconfig /flushdns`.