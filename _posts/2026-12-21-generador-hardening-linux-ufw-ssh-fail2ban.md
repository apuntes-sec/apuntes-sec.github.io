---
title: "Hardening inicial en servidores Debian y Ubuntu: cortafuegos UFW, SSH y Fail2ban paso a paso"
date: 2026-12-21 18:35:00 +0100
categories: [Sistemas y Seguridad, Linux y Servidores]
tags: [linux, hardening, ufw, ssh, fail2ban, debian, ubuntu, seguridad]
download_file: generador-hardening-linux-ufw.zip
download_sha256: d8b394a5791bd3407666b7b1306ea4d80d54da502374fb817da11abd06100d54
image:
  path: /assets/img/portada-generador-hardening-linux-ufw.jpg
  alt: Escenario técnico editorial con ordenador portátil mostrando una terminal Linux y configuración de cortafuegos protegida por un escudo digital azul
---

Cuando despliegas un servidor VPS o un equipo Linux conectado a Internet (Debian o Ubuntu), los escaneos automatizados comienzan a probar combinaciones de usuario y contraseña sobre el puerto `22` en cuestión de minutos. **Dejar la configuración por defecto expone el sistema a ataques de fuerza bruta y servicios innecesarios abiertos al exterior**.

En esta guía práctica del laboratorio técnico repasamos los **tres pilares del endurecimiento (*hardening*) inicial** y ponemos a tu disposición un generador local de *scripts* Bash auditados para aplicarlo sin errores sintácticos.

> **Descarga la utilidad gratuita 100 % offline:** Junto a esta entrada tienes disponible el paquete [generador-hardening-linux-ufw.zip](/assets/downloads/generador-hardening-linux-ufw.zip). Contiene una herramienta web local que genera al instante tu *script* `hardening-linux.sh` personalizado para Debian y Ubuntu con reglas `UFW`, ajustes modulares de `sshd_config.d` y bloqueo activo mediante `Fail2ban`.
{: .prompt-tip }

---

## 1. Pilar 1: Endurecer el acceso remoto por SSH (`/etc/ssh/sshd_config.d/`)

En versiones modernas de Debian y Ubuntu, la forma limpia y segura de personalizar el demonio SSH sin modificar el archivo principal del paquete consiste en crear un fichero independiente dentro de `/etc/ssh/sshd_config.d/99-hardening.conf`:

* **Bloquear el inicio directo como `root` (`PermitRootLogin no`):** Obliga a iniciar sesión con un usuario estándar sin privilegios y escalar mediante `sudo` únicamente cuando sea necesario.
* **Priorizar llaves criptográficas (`PasswordAuthentication no`):** Una vez verificada tu clave pública Ed25519 o RSA, desactivar la autenticación por contraseña elimina por completo el riesgo de fuerza bruta.
* **Limitar usuarios autorizados (`AllowUsers`):** Restringe explícitamente qué cuentas del sistema tienen permiso para abrir sesión remota.
* **Validar antes de recargar:** Ejecuta siempre `sshd -t` antes de reiniciar el servicio para comprobar que no existe ningún error de sintaxis que pueda dejarte fuera del servidor.

> **Regla de oro antes de cerrar tu terminal:** Siempre que cambies el puerto SSH o desactives el acceso por contraseña, **mantén abierta tu sesión SSH actual** y abre una **segunda ventana de terminal** para verificar que puedes conectar con la nueva configuración.
{: .prompt-danger }

---

## 2. Pilar 2: Cortafuegos perimetral con `UFW` (*Uncomplicated Firewall*)

El principio de mínimo privilegio en red dicta bloquear todo el tráfico entrante por defecto y abrir exclusivamente los puertos imprescindibles:

| Regla / Comando `UFW` | Función de seguridad |
| :--- | :--- |
| `ufw default deny incoming` | Bloquea cualquier conexión entrante no autorizada explícitamente. |
| `ufw default allow outgoing` | Permite las conexiones salientes del servidor (actualizaciones, DNS, repositorios). |
| `ufw limit 22/tcp` | Permite SSH aplicando limitación de tasa (*rate-limiting*): bloquea IPs que intentan 6 o más conexiones en 30 segundos. |
| `ufw allow 443/tcp` | Abre únicamente el tráfico web cifrado HTTPS si el equipo aloja un servidor web o proxy inverso. |

---

## 3. Pilar 3: Bloqueo activo ante intrusiones con `Fail2ban`

Mientras `UFW` filtra puertos, **`Fail2ban`** supervisa en tiempo real los registros de autenticación (`systemd` / `auth.log`) y banea automáticamente a nivel de red las direcciones IP que acumulan intentos fallidos repetidos:

```ini
# /etc/fail2ban/jail.d/sshd-hardening.local
[sshd]
enabled = true
port = 22
backend = systemd
maxretry = 3
bantime = 86400
findtime = 600
```

Con esta política, cualquier dirección IP que falle **3 veces en menos de 10 minutos** queda bloqueada durante **24 horas** (`86400` segundos). Puedes consultar en cualquier momento las IPs expulsadas ejecutando:

```bash
sudo fail2ban-client status sshd
```

---

## 4. Cómo usar el Generador de Scripts Offline incluido

1. **Descarga y descomprime** el paquete [generador-hardening-linux-ufw.zip](/assets/downloads/generador-hardening-linux-ufw.zip).
2. Abre **`generador-hardening-linux-ufw.html`** en tu navegador (funciona 100 % en local sin conexión a Internet).
3. Selecciona tu puerto SSH, el usuario permitido, los servicios que necesita tu servidor (`HTTP`, `HTTPS`, `WireGuard`, etc.) y los parámetros de `Fail2ban`.
4. Pulsa **Copiar script** o **Descargar `hardening-linux.sh`**, revísalo en tu servidor y ejecútalo con privilegios de administración (`sudo bash hardening-linux.sh`).

---

## Verificación de integridad del archivo (`SHA-256`)

Puedes comprobar la integridad del paquete descargado antes de abrirlo ejecutando el siguiente comando en tu terminal:

```bash
# En Linux / macOS:
sha256sum generador-hardening-linux-ufw.zip

# En Windows (PowerShell):
Get-FileHash generador-hardening-linux-ufw.zip -Algorithm SHA256
```

El resultado debe coincidir exactamente con esta huella digital:

```text
d8b394a5791bd3407666b7b1306ea4d80d54da502374fb817da11abd06100d54
```
