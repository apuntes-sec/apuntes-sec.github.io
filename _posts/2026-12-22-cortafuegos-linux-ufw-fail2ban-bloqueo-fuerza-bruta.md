---
title: "Cortafuegos en Linux con UFW y Fail2Ban: cómo bloquear ataques de fuerza bruta automáticamente"
date: 2026-12-22 15:52:00 +0100
categories: [Sistemas y Seguridad, Linux y Servidores]
tags: [linux, ufw, fail2ban, firewall, ssh, debian, ubuntu, hardening]
download_file: generador-ufw-fail2ban-linux.zip
download_sha256: 842ca2da0fe91faed2e346a7e75bac6d45db86fbcff93f9e3b4526d6651146c7
image:
  path: /assets/img/portada-generador-ufw-fail2ban-linux.jpg
  alt: Ordenador portátil con terminal Linux sobre escritorio de madera protegido por un escudo digital azul
---

Cualquier servidor Linux conectado a Internet empieza a recibir cientos de intentos automatizados de inicio de sesión por minuto en cuanto su dirección IP pública queda expuesta. Aunque hayas deshabilitado el acceso por contraseña en SSH, mantener todos los puertos sin filtrar y permitir que los *bots* saturen los registros de autenticación desperdicia recursos y amplía la superficie de exposición.

La combinación de **UFW** (*Uncomplicated Firewall*) para aplicar una política estricta de **denegación por defecto** y **Fail2Ban** para expulsar dinámicamente las direcciones IP maliciosas ofrece una primera línea de defensa ligera, transparente y nativa en **Debian** y **Ubuntu**.

> **Precaución crítica antes de activar UFW:** Nunca ejecutes `sudo ufw enable` sin haber añadido primero una regla que permita el acceso a tu puerto SSH actual. Si activas el cortafuegos con la política `deny incoming` sin autorizar SSH, perderás la conexión remota al servidor al instante.
{: .prompt-danger }

---

## 1. Política de cierre por defecto con UFW

La regla de oro de cualquier cortafuegos perimetral consiste en bloquear todo el tráfico entrante no solicitado, permitir el tráfico saliente del sistema y abrir únicamente los puertos estrictamente necesarios:

```bash
sudo apt update && sudo apt install -y ufw fail2ban
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw limit 22/tcp comment 'SSH con limite de tasa'
sudo ufw allow 80/tcp comment 'HTTP'
sudo ufw allow 443/tcp comment 'HTTPS'
sudo ufw --force enable
sudo ufw status verbose
```

El parámetro `ufw limit` añade además un límite de velocidad en `iptables`/`nftables` que bloquea conexiones cuando una misma IP intenta abrir más de **6 conexiones en 30 segundos**, frenando el ruido básico incluso antes de que intervenga Fail2Ban.

---

## 2. Bloqueo activo con Fail2Ban y `backend = systemd`

En versiones modernas como **Debian 12/13** y **Ubuntu 22.04/24.04 LTS**, los registros de autenticación de SSH ya no siempre se vuelcan en `/var/log/auth.log` por defecto, sino directamente en el diario de **systemd** (`journald`). Por ese motivo, es imprescindible configurar `backend = systemd` en `/etc/fail2ban/jail.local`.

| Parámetro en `jail.local` | Valor recomendado | Función práctica |
| :--- | :--- | :--- |
| **`ignoreip`** | `127.0.0.1/8 ::1 <tu-ip>` | Lista blanca para evitar que te bloquees a ti mismo por error. |
| **`maxretry`** | `4` | Número máximo de fallos antes de expulsar la dirección IP. |
| **`findtime`** | `10m` | Ventana de tiempo en la que se contabilizan los intentos fallidos. |
| **`bantime`** | `24h` | Duración del bloqueo en el cortafuegos UFW. |
| **`banaction`** | `ufw` | Delega el bloqueo directamente en las reglas del cortafuegos UFW. |

### Activación y verificación de cárceles (*jails*)

```bash
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

Si en algún momento necesitas desbloquear manualmente una IP legítima que haya quedado atrapada, puedes hacerlo en un segundo sin reiniciar el servicio:

```bash
sudo fail2ban-client set sshd unbanip 203.0.113.25
```

> **Nunca edites `jail.conf` directamente:** Las actualizaciones del paquete `fail2ban` pueden sobrescribir `/etc/fail2ban/jail.conf`. Crea siempre tus reglas personalizadas en `/etc/fail2ban/jail.local` o dentro de `/etc/fail2ban/jail.d/`. Para ampliar las recomendaciones de bastinado en sistemas Linux, consulta las guías del **CCN-CERT** ([https://www.ccn-cert.cni.es](https://www.ccn-cert.cni.es)).
{: .prompt-tip }

---

## 3. Herramienta offline: Generador de Reglas UFW y Fail2Ban

Para construir sin errores sintácticos tus reglas de cortafuegos y el archivo `jail.local` adaptado al puerto SSH y servicios de tu servidor, tienes disponible nuestra utilidad gratuita **100 % offline (*zero-knowledge*)**:

* **Constructor de comandos UFW:** Configura puerto SSH personalizado, restricción por IP administrativa, límites de tasa y puertos públicos (HTTP, HTTPS, WireGuard).
* **Generador de `jail.local`:** Ajusta intentos máximos, tiempos de baneo, lista blanca (`ignoreip`) y exportación directa del archivo listo para subir a `/etc/fail2ban/jail.local`.

[Descargar Generador UFW y Fail2Ban (.zip)](/assets/downloads/generador-ufw-fail2ban-linux.zip)

---

## Verificación de integridad del archivo (SHA-256)

Antes de abrir el paquete descargado, puedes comprobar que su huella criptográfica coincide exactamente con la original publicada:

* **Archivo:** `generador-ufw-fail2ban-linux.zip`
* **SHA-256:** `842ca2da0fe91faed2e346a7e75bac6d45db86fbcff93f9e3b4526d6651146c7`

**En Linux o macOS (Terminal):**

```bash
sha256sum generador-ufw-fail2ban-linux.zip
```

**En Windows (PowerShell):**

```powershell
Get-FileHash .\generador-ufw-fail2ban-linux.zip -Algorithm SHA256
```
