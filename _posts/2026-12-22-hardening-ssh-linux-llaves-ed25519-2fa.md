---
title: "Hardening de SSH en Linux: llaves Ed25519, bloqueo de root y segundo factor (2FA)"
date: 2026-12-22 15:00:00 +0100
categories: [Sistemas y Seguridad, Linux y Servidores]
tags: [linux, ssh, hardening, ed25519, debian, ubuntu, 2fa, servidores]
download_file: generador-hardening-ssh-linux.zip
download_sha256: c836541663b68edc1c98acc141171564f0b0693af9bfe38c2464e26b7ea23782
image:
  path: /assets/img/portada-generador-hardening-ssh-linux.jpg
  alt: Terminal Linux en portátil sobre escritorio de madera con llave criptográfica y escudo digital azul
---

Cualquier servidor **Debian** o **Ubuntu** expuesto a Internet con el puerto `22` abierto y autenticación por contraseña recibe miles de intentos automatizados de fuerza bruta cada día. Aunque herramientas como Fail2ban ayudan a frenar el ruido, la verdadera defensa perimetral consiste en **eliminar por completo el acceso mediante contraseña** y exigir criptografía de clave pública moderna (**Ed25519**).

Aplicar un endurecimiento (*hardening*) modular en `/etc/ssh/sshd_config.d/` reduce de forma drástica la superficie de ataque y mantiene tu configuración limpia ante futuras actualizaciones del sistema.

> **Advertencia anti-bloqueo antes de tocar SSH:** Nunca reinicies el demonio `sshd` ni cierres tu sesión administrativa actual sin haber probado antes la conexión con tu nueva llave Ed25519 y el nuevo puerto en una **segunda ventana de terminal independiente**.
{: .prompt-danger }

---

## 1. Por qué Ed25519 y configuración modular en `sshd_config.d`

En distribuciones modernas como **Debian 12/13** y **Ubuntu 22.04/24.04 LTS**, el archivo principal `/etc/ssh/sshd_config` incluye por defecto la directiva `Include /etc/ssh/sshd_config.d/*.conf`.

Trabajar con un archivo propio (por ejemplo, `99-hardening.conf`) ofrece tres ventajas operativas:
* **Sin conflictos en actualizaciones:** Cuando `apt upgrade` actualiza el paquete `openssh-server`, no sobrescribe ni pide fusionar tus reglas personalizadas.
* **Criptografía Ed25519 superior a RSA:** Las llaves `ed25519` son mucho más cortas, rápidas de verificar y resistentes frente a ataques de canal lateral que las antiguas llaves RSA de 2048 bits.
* **Auditoría inmediata:** Con un solo comando (`sudo sshd -T`) puedes comprobar qué directivas están activas realmente en memoria.

---

## 2. Tabla comparativa: configuración por defecto frente a SSH endurecido

| Directiva `sshd_config` | Valor por Defecto | Configuración Recomendada | Impacto de Seguridad |
| :--- | :--- | :--- | :--- |
| **`PermitRootLogin`** | `prohibit-password` / `yes` | `no` | Impide ataques directos contra el usuario `root` |
| **`PasswordAuthentication`** | `yes` | `no` | Neutraliza el 100 % de los ataques de diccionario |
| **`PubkeyAuthentication`** | `yes` | `yes` (llaves `ed25519`) | Exige posesión física de la clave privada |
| **`AllowUsers`** | Todos los usuarios | `sysadmin` (lista explícita) | Limita el acceso SSH solo a cuentas autorizadas |
| **`MaxAuthTries` / `LoginGraceTime`** | `6` / `120` seg | `3` / `30` seg | Corta conexiones ociosas y reduce intentos por socket |
| **`X11Forwarding` / `AllowTcpForwarding`** | `yes` | `no` | Evita pivotes de red o túneles no autorizados |

---

## 3. Despliegue paso a paso sin perder el acceso

### Paso 1: Generar el par de llaves Ed25519 en tu equipo cliente
En tu ordenador local (Linux, macOS o Windows con OpenSSH), genera una llave protegida con una *passphrase* robusta:

```bash
ssh-keygen -t ed25519 -a 100 -C "admin-portatil-2026" -f ~/.ssh/id_ed25519_servidor
```

A continuación, copia la clave pública al servidor (todavía usando tu puerto y usuario actuales):

```bash
ssh-copy-id -i ~/.ssh/id_ed25519_servidor.pub sysadmin@192.0.2.10
```

### Paso 2: Abrir el nuevo puerto en el cortafuegos antes de cambiar `sshd`
Si vas a mover SSH del puerto `22` a un puerto alto (por ejemplo, `2222`) para reducir el escaneo automatizado de bots, ábrelo primero en **UFW** o **nftables**:

```bash
sudo ufw allow 2222/tcp comment "SSH Hardened"
```

### Paso 3: Crear el bloque modular `/etc/ssh/sshd_config.d/99-hardening.conf`

```ini
Port 2222
AddressFamily inet
Protocol 2
AllowUsers sysadmin
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
PermitEmptyPasswords no
KbdInteractiveAuthentication no
UsePAM yes
AuthenticationMethods publickey
MaxAuthTries 3
MaxSessions 2
LoginGraceTime 30
ClientAliveInterval 300
ClientAliveCountMax 2
X11Forwarding no
AllowAgentForwarding no
AllowTcpForwarding no
PermitTunnel no
LogLevel VERBOSE
```

### Paso 4: Validar la sintaxis y probar en una segunda terminal
Antes de recargar el servicio, verifica que no hay errores tipográficos en el archivo de configuración:

```bash
sudo sshd -t && sudo systemctl reload ssh
```

> Sin cerrar la terminal donde acabas de ejecutar el cambio, abre **otra terminal nueva** y conéctate usando explícitamente tu llave privada y el nuevo puerto: `ssh -i ~/.ssh/id_ed25519_servidor -p 2222 sysadmin@192.0.2.10`. Solo cuando confirmes que entras correctamente podrás cerrar el puerto `22` antiguo en el cortafuegos.
{: .prompt-tip }

### Paso 5 (Opcional): Añadir segundo factor TOTP (Google Authenticator)
Para servidores críticos o bastiones expuestos a Internet, puedes exigir **llave Ed25519 + código temporal de 6 dígitos (TOTP)**:

1. Instala el módulo PAM oficial en Debian/Ubuntu: `sudo apt install -y libpam-google-authenticator`.
2. Ejecuta `google-authenticator -t -d -f -r 3 -R 30 -w 3` con tu usuario administrador y escanea el código QR con tu app 2FA.
3. Añade `auth required pam_google_authenticator.so` al final de `/etc/pam.d/sshd` (comentando `@include common-auth` si no deseas que pida la contraseña de Linux) y ajusta en `99-hardening.conf` las directivas `KbdInteractiveAuthentication yes` y `AuthenticationMethods publickey,keyboard-interactive`.

Para profundizar en las guías oficiales de bastinado de sistemas Linux en España, puedes consultar las recomendaciones técnicas del **CCN-CERT** ([https://www.ccn-cert.cni.es](https://www.ccn-cert.cni.es)).

---

## 4. Herramienta offline: Generador de Hardening SSH Linux

Para evitar errores de sintaxis en `sshd_config` y generar al instante los comandos adaptados a tu usuario y puerto, tienes disponible nuestra utilidad gratuita **100 % offline (*zero-knowledge*)**:

* **Configurador visual de `99-hardening.conf`:** Activa o desactiva bloqueo de `root`, autenticación solo por llave, segundo factor TOTP y deshabilitación de túneles.
* **Secuencia de comandos lista para copiar:** Genera automáticamente los comandos `ssh-keygen`, `ssh-copy-id`, apertura en UFW y validación `sshd -t` con tus datos.
* **Exportación directa:** Descarga el fichero `99-hardening.conf` listo para subir a `/etc/ssh/sshd_config.d/`.

[Descargar Generador de Hardening SSH Linux (.zip)](/assets/downloads/generador-hardening-ssh-linux.zip)

---

## Verificación de integridad del archivo (SHA-256)

Antes de abrir el paquete descargado, puedes comprobar que su huella criptográfica coincide exactamente con la original publicada:

* **Archivo:** `generador-hardening-ssh-linux.zip`
* **SHA-256:** `c836541663b68edc1c98acc141171564f0b0693af9bfe38c2464e26b7ea23782`

**En Linux o macOS (Terminal):**

```bash
sha256sum generador-hardening-ssh-linux.zip
```

**En Windows (PowerShell):**

```powershell
Get-FileHash .\generador-hardening-ssh-linux.zip -Algorithm SHA256
```
