---
title: "Arquitectura de Laboratorio Blue Team (Parte 1): defensa en profundidad con Debian 13, VLANs y Docker Rootless"
date: 2026-12-16 10:00:00 +0100
categories: [Laboratorio Técnico, Arquitectura Defensiva]
tags: [linux, hardening, debian, blueteam, docker, vlans, cti]
image:
  path: /assets/img/portada-arquitectura-laboratorio-blueteam.jpg
  alt: Servidor doméstico y switch gestionable protegidos por segmentación de red y cortafuegos
---

Desplegar un entorno de laboratorio seguro no requiere servidores empresariales de miles de euros. Con hardware modesto (en este caso, un equipo con procesador Intel Pentium, 4 GB de RAM y almacenamiento híbrido SSD + HDD) es posible construir una arquitectura de defensa en profundidad (*Defense in Depth*) aplicando principios reales de **Blue Team** y endurecimiento de sistemas (*Hardening*).

> **Serie: Laboratorio Blue Team Hardened**
> * **Parte 1:** Arquitectura de red, segmentación VLAN, Docker Rootless e Inteligencia de Amenazas *(este artículo)*.
> * **Parte 2:** Hardening en Linux: cómo blindar puntos de montaje en `/etc/fstab` con `noexec`, `nosuid`, `nodev` y `ro`.
> * **Parte 3:** Recolector automatizado de Inteligencia de Amenazas (CTI) en Python.
{: .prompt-info }

---

## 1. Principios de diseño: por qué segmentar y aislar

Un error habitual al montar servicios autoalojados (*self-hosted*) o laboratorios de análisis es conectar todo en la misma red plana y ejecutar contenedores con privilegios de superusuario (`root`). Si un servicio expuesto resulta comprometido, el atacante obtiene acceso directo a la red doméstica y al sistema anfitrión.

Esta arquitectura corrige ese riesgo mediante cuatro pilares:

1. **Aislamiento de red (VLANs):** Separación estricta entre la red de estaciones de trabajo y la red de servidores.
2. **Mínimo privilegio (Docker Rootless):** Ejecución de contenedores sin demonios como `root`.
3. **Recolección CTI efímera:** Automatización programada para descargar boletines oficiales de seguridad (INCIBE, CCN-CERT, CISA) en ventanas cortas de tiempo.
4. **Resiliencia y recuperación (3-2-1):** Instantáneas inmutables y copias cifradas automatizadas.

---

## 2. Topología de red segmentada por VLANs

En lugar de compartir dominio de difusión (*broadcast*), el tráfico se divide mediante un router o switch compatible con **802.1Q (VLANs)**:

| Segmento | Rango IP | Dispositivos y función | Reglas de tráfico |
| :--- | :--- | :--- | :--- |
| **VLAN 10 · Clientes** | `192.168.10.0/24` | Estación de trabajo de administración (`192.168.10.10`) y dispositivos personales. | Sin servicios expuestos. Solo puede iniciar conexiones hacia la VLAN 20 por los puertos `443/TCP` y `2222/TCP`. |
| **VLAN 20 · Servicios** | `192.168.20.0/24` | Servidor Debian 13 (*Trixie*) (`192.168.20.20`) ejecutando contenedores aislados. | Bloqueado todo tráfico entrante no autorizado. Resolución DNS forzada hacia Pi-hole. |

> **Impacto defensivo:** Al eliminar el tráfico *broadcast* compartido, un posible compromiso en la VLAN de servicios impide ataques de *ARP Spoofing* o desplazamiento lateral hacia los equipos personales de la VLAN 10.
{: .prompt-tip }

---

## 3. Defensa en profundidad: 7 compartimentos estancos

La seguridad del servidor se estructura en siete capas independientes:

1. **Contenedores en modo Solo Lectura (`:ro`):** Los servicios internos se despliegan con sistema de archivos raíz inmutable y la bandera `--security-opt=no-new-privileges`.
2. **Proxy Inverso + WAF + 2FA:** Nginx Proxy Manager gestiona el cifrado TLS en el puerto `443`, exige autenticación de doble factor (TOTP) y filtra peticiones maliciosas mediante Coraza WAF y listas de control de acceso (`access_list`) restringidas a la IP de administración.
3. **IDS/IPS Colaborativo (CrowdSec):** Motor ligero (~50 MB de RAM) que analiza registros en tiempo real, bloquea intentos de intrusión en el cortafuegos y comparte inteligencia de amenazas con la comunidad.
4. **Túnel VPN con Kill-Switch (Egress aislado):** El tráfico saliente de investigación se enruta exclusivamente a través de una interfaz virtual (`tun0`) con reglas `iptables` que bloquean cualquier paquete si el túnel cae.
5. **Privacidad de origen (Tor Daemon bajo demanda):** Servicio activado únicamente mediante tareas programadas para consultar repositorios oficiales y *mirrors* `.onion` verificados sin exponer la IP residencial.
6. **DNS Cifrado (Pi-hole + DoT):** Bloqueo de dominios maliciosos y rastreadores en toda la red local, resolviendo peticiones externas mediante DNS-over-TLS (`853/TCP`).
7. **Cuarentena y Antimalware (ClamAV):** Todo archivo descargado para revisión pasa primero por una partición aislada con `noexec,nosuid,nodev` y es escaneado antes de su indexación.

---

## 4. Inteligencia de Amenazas (CTI) automatizada

Para mantenerse al día sin sobrecargar el hardware, un contenedor efímero (**CTI-Collector**) se ejecuta durante 20 minutos al día (de `03:55` a `04:15 AM`) mediante `cron` para sincronizar boletines y alertas públicas (RSS/JSON) de organismos oficiales:

* **Ámbito Nacional (España):** Boletines de alertas tempranas de **INCIBE** y guías/avisos críticos del **CCN-CERT**.
* **Ámbito Europeo:** Informes de panorama de amenazas de **ENISA** y avisos técnicos del **CERT-EU**.
* **Ámbito Internacional:** Catálogo de vulnerabilidades explotadas activamente (**KEV**) de **CISA**, matriz de tácticas **MITRE ATT&CK** y base de datos **NIST NVD**.

Una vez descargados y verificados sus *hashes* SHA-256, el contenedor se destruye automáticamente, dejando el servidor en silencio operativo durante el resto del día.

---

## 5. Recetario esencial de endurecimiento (Debian 13)

### Cortafuegos en el anfitrión (UFW)

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.10.0/24 to any port 443 proto tcp
sudo ufw allow from 192.168.10.10 to any port 2222 proto tcp
sudo ufw enable
```

### Despliegue de Docker Rootless (sin privilegios root)

```bash
sudo apt update && sudo apt install -y uidmap dbus-user-session
curl -fsSL https://get.docker.com/rootless | sh
systemctl --user enable --now docker
```

### Endurecimiento del acceso SSH (Ed25519)

```text
# /etc/ssh/sshd_config
Port 2222
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AuthenticationMethods publickey
MaxAuthTries 3
AllowUsers admin_lab
```

### Detección de intrusiones con CrowdSec

```bash
curl -s https://install.crowdsec.net | sudo sh
sudo cscli collections install crowdsecurity/linux
sudo cscli collections install crowdsecurity/nginx
sudo cscli collections install crowdsecurity/docker
```

### Copias de seguridad cifradas 3-2-1 (`borgbackup`)

```bash
sudo apt install -y borgbackup
borg init --encryption=repokey /mnt/backups/repo.borg
borg create /mnt/backups/repo.borg::$(date +%Y-%m-%d) /etc /home/admin_lab --exclude '*.cache'
borg check /mnt/backups/repo.borg
```

---

## 6. Siguiente paso: Blindaje del almacenamiento

Una vez asegurada la red y los servicios, el siguiente eslabón crítico es impedir que cualquier archivo almacenado en disco pueda ejecutarse o alterar el sistema.

👉 **Continúa leyendo la Parte 2:** *Hardening en Linux: cómo blindar puntos de montaje en `/etc/fstab` con `noexec`, `nosuid`, `nodev` y `ro`*.
