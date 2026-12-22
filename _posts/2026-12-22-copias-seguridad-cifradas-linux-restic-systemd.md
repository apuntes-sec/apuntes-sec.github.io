---
title: "Copias de seguridad cifradas y automatizadas en Linux con Restic y systemd"
date: 2026-12-22 15:30:00 +0100
categories: [Sistemas y Seguridad, Linux y Servidores]
tags: [linux, backups, restic, cifrado, systemd, debian, ubuntu, servidores]
download_file: generador-backups-cifrados-linux.zip
download_sha256: ef647b10bf35083aad0e27e6395ecc83a4cdb9e4d6284dcbc93572faa96cca15
image:
  path: /assets/img/portada-generador-backups-cifrados-linux.jpg
  alt: Servidor y portátil con terminal Linux sobre escritorio de madera junto a un escudo digital azul
---

Hacer copias de seguridad comprimidas en archivos `.tar.gz` sin cifrar dejó de ser suficiente hace mucho tiempo. Si un atacante compromete tu servidor o accede al almacenamiento externo donde guardas los respaldos, podrá leer bases de datos, certificados y configuraciones privadas, o incluso cifrar tus copias con *ransomware* si están montadas de forma permanente.

Herramientas modernas como **Restic** (junto a alternativas como **BorgBackup**) resuelven este problema combinando **cifrado autenticado AES-256 de extremo a extremo**, **deduplicación por bloques** y copias incrementales ultrarrápidas tanto hacia discos locales como hacia servidores remotos por **SFTP** o almacenamiento compatible con **S3**.

> **La regla de oro del cifrado en copias:** Restic cifra todos los datos y metadatos en el propio servidor origen antes de enviar un solo byte a la red. Si pierdes la contraseña maestra del repositorio, **nadie podrá recuperar tus archivos**. Guarda siempre una copia impresa de esa clave en un lugar físico seguro fuera del servidor.
{: .prompt-danger }

---

## 1. Por qué Restic + `systemd` supera a los scripts tradicionales con `tar` y `cron`

| Característica | Script clásico (`tar` + `cron`) | Restic + `systemd` Timer |
| :--- | :--- | :--- |
| **Cifrado en origen** | Ninguno por defecto (archivos legibles) | **AES-256-CTR + Poly1305** obligatorio desde el inicio |
| **Eficiencia de espacio** | Repite archivos idénticos en cada copia completa | **Deduplicación a nivel de bloque** (solo sube cambios) |
| **Verificación de integridad** | Manual o inexistente | Comprobación criptográfica integrada (`restic check`) |
| **Gestión de ejecución** | `cron` (sin control de solapamientos ni reintentos) | **`systemd.timer`** con `Persistent=true` y límites de E/S |

---

## 2. Instalación e inicialización del repositorio en Debian / Ubuntu

### Paso 1: Instalar Restic y proteger la contraseña maestra
En **Debian 12/13** y **Ubuntu 22.04/24.04 LTS**, Restic está disponible directamente en los repositorios oficiales:

```bash
sudo apt update && sudo apt install -y restic
sudo mkdir -p /etc/restic
openssl rand -base64 32 | sudo tee /etc/restic/password > /dev/null
sudo chmod 600 /etc/restic/password
```

### Paso 2: Inicializar el repositorio cifrado
Puedes usar un disco dedicado, un servidor remoto por **SFTP** (ideal para copias fuera de sede con acceso restringido) o un bucket S3/Backblaze B2:

```bash
export RESTIC_REPOSITORY="sftp:backup@192.168.1.50:/srv/backups/servidor01"
export RESTIC_PASSWORD_FILE="/etc/restic/password"
restic init
```

### Paso 3: Crear el script de respaldo con retención y verificación
Guarda el siguiente script en `/usr/local/sbin/restic-backup.sh` con permisos `chmod 700`:

```bash
#!/usr/bin/env bash
set -euo pipefail

export RESTIC_REPOSITORY="sftp:backup@192.168.1.50:/srv/backups/servidor01"
export RESTIC_PASSWORD_FILE="/etc/restic/password"

restic backup /etc /srv/datos /var/www --exclude="*.tmp" --exclude="*.cache" --tag systemd-auto
restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune
restic check --read-data-subset=5%
```

---

## 3. Automatización limpia con `systemd` Timer y prueba de restauración

En lugar de usar `crontab`, crear un servicio `oneshot` y un temporizador de `systemd` permite lanzar la copia con baja prioridad de disco (`IOSchedulingClass=idle`) y ejecutarla automáticamente si el servidor estuvo apagado a la hora programada (`Persistent=true`):

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now restic-backup.timer
sudo systemctl list-timers restic-backup.timer
```

> **Una copia sin probar no es una copia:** Verifica periódicamente que puedes listar las instantáneas (`restic snapshots`) y restaurar un archivo concreto en un directorio temporal (`restic restore latest --target /tmp/prueba-restore --include /etc/hostname`) para garantizar que el flujo de recuperación funciona ante una emergencia real.
{: .prompt-tip }

Para consultar las directrices nacionales sobre continuidad de negocio y gestión segura de copias de respaldo en sistemas, puedes revisar las guías técnicas del **CCN-CERT** ([https://www.ccn-cert.cni.es](https://www.ccn-cert.cni.es)).

---

## 4. Herramienta offline: Generador de Backups Cifrados Linux

Para crear sin errores tipográficos tu script de respaldo, las exclusiones y las unidades `.service` / `.timer` de `systemd` adaptadas a tus rutas y política de retención, tienes disponible nuestra utilidad gratuita **100 % offline (*zero-knowledge*)**:

* **Constructor de `restic-backup.sh`:** Configura rutas de origen, destino (local, SFTP o S3), exclusiones y retención diaria, semanal y mensual.
* **Generador de unidades `systemd`:** Obtén listos para copiar tanto `restic-backup.service` como `restic-backup.timer`.
* **Descarga directa:** Exporta el script `.sh` listo para subir a `/usr/local/sbin/`.

[Descargar Generador de Backups Cifrados Linux (.zip)](/assets/downloads/generador-backups-cifrados-linux.zip)

---

## Verificación de integridad del archivo (SHA-256)

Antes de abrir el paquete descargado, puedes comprobar que su huella criptográfica coincide exactamente con la original publicada:

* **Archivo:** `generador-backups-cifrados-linux.zip`
* **SHA-256:** `ef647b10bf35083aad0e27e6395ecc83a4cdb9e4d6284dcbc93572faa96cca15`

**En Linux o macOS (Terminal):**

```bash
sha256sum generador-backups-cifrados-linux.zip
```

**En Windows (PowerShell):**

```powershell
Get-FileHash .\generador-backups-cifrados-linux.zip -Algorithm SHA256
```
