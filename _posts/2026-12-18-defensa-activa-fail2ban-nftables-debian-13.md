---
title: "Defensa activa en Debian 13 (Parte 1/3): Fail2ban y nftables frente a fuerza bruta"
date: 2026-12-18 17:50:00 +0100
categories: [Laboratorio Técnico, Hardening y Defensa]
tags: [linux, debian, fail2ban, nftables, ssh, blueteam]
image:
  path: /assets/img/portada-fail2ban-nftables-debian-13.jpg
  alt: Mini servidor Linux y portátil sobre un escritorio protegidos por un escudo digital azul
---

En la primera serie técnica construimos la base de nuestro entorno sobre [Debian 13 con segmentación VLAN y Docker Rootless](/posts/arquitectura-laboratorio-blueteam-debian-vlans-docker/), endurecimos los puntos de montaje en `/etc/fstab` y desplegamos un recolector de inteligencia con verificación de integridad. Sin embargo, un servidor bien aislado sigue expuesto al ruido constante de escaneos automatizados e intentos de acceso por fuerza bruta.

En esta segunda serie (*Monitorización y Detección en Debian 13*) vamos a dotar al sistema de capacidad de reacción autónoma. En esta primera entrega configuraremos **Fail2ban** integrado directamente con **nftables** —el subsistema nativo de filtrado de paquetes del kernel Linux en Debian— para bloquear atacantes en tiempo real sin depender de reglas obsoletas de `iptables`.

## Por qué combinar Fail2ban con nftables en Debian 13

Desde Debian 10 en adelante, `nftables` sustituye de forma nativa al antiguo marco `iptables`. Integrar Fail2ban directamente con `nftables` aporta tres ventajas críticas en un entorno de producción o laboratorio Blue Team:

* **Filtrado a nivel de kernel con menor latencia:** `nftables` utiliza conjuntos dinámicos (*sets*) indexados en memoria. Bloquear miles de direcciones IP maliciosas no degrada el rendimiento de red como ocurría con largas listas lineales en `iptables`.
* **Lectura directa desde `systemd-journald`:** En Debian 13, servicios como OpenSSH vuelcan sus eventos directamente en el *journal* binario del sistema en lugar de archivos planos en `/var/log/auth.log`. Fail2ban lee estos eventos mediante `python3-systemd` sin sobrecargar el disco.
* **Baneo progresivo (*recidive*):** Permite castigar con bloqueos de semanas a las direcciones IP reincidentes que vuelven a atacar en cuanto expira su primera sanción.

| Característica | Configuración clásica (`iptables` + archivos log) | Arquitectura moderna en Debian 13 (`nftables` + `systemd`) |
| :--- | :--- | :--- |
| **Motor de bloqueo** | Reglas secuenciales en espacio de usuario/legacy. | Conjuntos dinámicos (*nft sets*) evaluados en el kernel. |
| **Fuente de eventos** | Lectura de texto plano (`/var/log/auth.log`). | Consulta directa al *journal* (`backend = systemd`). |
| **Impacto en RAM/CPU** | Crece linealmente con el número de IPs bloqueadas. | Mínimo y constante gracias a tablas *hash* en el kernel. |

## 1. Instalación de paquetes necesarios

Partimos de una instalación limpia de Debian 13 (*Trixie*) con `nftables` activo. Instalamos `fail2ban` junto con el conector de Python para `systemd`:

```bash
sudo apt update
sudo apt install -y fail2ban python3-systemd nftables
```

Verificamos que el servicio `nftables` esté habilitado y en ejecución antes de delegar bloqueos sobre él:

```bash
sudo systemctl enable --now nftables
sudo nft list ruleset
```

> Nunca modifiques directamente el archivo `/etc/fail2ban/jail.conf`, ya que cualquier actualización del paquete sobrescribirá tus cambios. Toda personalización debe realizarse siempre en archivos `.local` dentro de `/etc/fail2ban/`.
{: .prompt-warning }

## 2. Configuración global y enlace con nftables (`jail.local`)

Creamos el archivo `/etc/fail2ban/jail.local` definiendo el uso de `systemd` como fuente de registros, `nftables` como acción de bloqueo y una lista blanca estricta para nuestra red de administración local:

```ini
[DEFAULT]
# Direcciones excluidas del baneo (loopback y subred de administración)
ignoreip = 127.0.0.1/8 ::1 192.168.10.0/24

# Backend nativo de Debian 13 sin depender de rsyslog
backend = systemd

# Política base: 3 fallos en 10 minutos -> bloqueo de 1 hora
bantime  = 1h
findtime = 10m
maxretry = 3

# Acción nativa sobre nftables (bloquea todos los puertos del atacante)
banaction = nftables-multiport
banaction_allports = nftables-allports

# Baneo incremental para atacantes persistentes
bantime.increment = true
bantime.factor = 2
bantime.maxtime = 4w
```

Fíjate en la directiva `bantime.increment = true`: si una IP bloqueada durante una hora vuelve a fallar tras cumplirse el plazo, Fail2ban multiplicará automáticamente su castigo hasta un máximo de cuatro semanas (`4w`).

## 3. Cárceles (*jails*) personalizadas: SSH y servicios expuestos

En el mismo archivo `/etc/fail2ban/jail.local` activamos la protección sobre el demonio SSH en modo agresivo (`mode = aggressive`), capaz de detectar tanto contraseñas erróneas como intentos de negociación de claves inválidas o desconexiones prematuras típicas de escáneres:

```ini
[sshd]
enabled  = true
port     = ssh
filter   = sshd
mode     = aggressive
maxretry = 3
findtime = 10m
bantime  = 2h
```

### Protección de contenedores en Docker Rootless

Cuando ejecutamos servicios web o proxies inversos dentro de contenedores **Docker Rootless**, el tráfico entra a través del puente de red en espacio de usuario (`slirp4netns` o `pasta`). Para que `nftables` bloquee eficazmente al atacante antes de que alcance el puerto publicado por el contenedor, es fundamental que la acción utilice la cadena `input` de la familia `inet` (que filtra tanto IPv4 como IPv6):

```ini
[nginx-http-auth]
enabled  = true
port     = http,https
logpath  = /home/blueteam/logs/nginx/error.log
backend  = auto
maxretry = 4
bantime  = 6h
```

> Si publicas servicios web detrás de un contenedor Rootless, asegúrate de montar el directorio de registros en modo solo lectura o accesible para el grupo de auditoría para que Fail2ban pueda leerlos sin elevar privilegios innecesarios.
{: .prompt-tip }

## 4. Activación y verificación a nivel de kernel

Reiniciamos el servicio y comprobamos que no existan errores de sintaxis en las cárceles definidas:

```bash
sudo systemctl enable --now fail2ban
sudo fail2ban-client status
sudo fail2ban-client status sshd
```

Para confirmar que la integración con el kernel funciona correctamente, podemos inspeccionar las tablas dinámicas creadas por Fail2ban dentro de `nftables`:

```bash
sudo nft list table inet f2b-table
```

Cuando una IP maliciosa (por ejemplo, `203.0.113.45`) supere el umbral de intentos, aparecerá listada dentro del conjunto `addr-set-sshd` y sus paquetes serán descartados silenciosamente (`drop`) antes de consumir recursos de aplicación.

Si necesitamos realizar una prueba controlada desde una máquina auxiliar o retirar un bloqueo accidental durante el ajuste del laboratorio, utilizamos:

```bash
# Bloquear manualmente una IP de prueba
sudo fail2ban-client set sshd banip 203.0.113.45

# Desbloquearla tras verificar la regla en nftables
sudo fail2ban-client set sshd unbanip 203.0.113.45
```

En la **segunda entrega** de esta serie daremos un paso más hacia el interior del sistema operativo configurando **auditd**, el subsistema de auditoría del kernel Linux, para detectar en tiempo real cualquier lectura o modificación sospechosa sobre archivos críticos como `/etc/passwd`, `/etc/shadow` o las claves autorizadas de SSH.
