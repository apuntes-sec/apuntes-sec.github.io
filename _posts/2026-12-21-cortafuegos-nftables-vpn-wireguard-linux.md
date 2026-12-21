---
title: "Cortafuegos nftables y VPN WireGuard en Linux: guía práctica para blindar tu servidor"
date: 2026-12-21 19:30:00 +0100
categories: [Sistemas y Seguridad, Linux y Redes]
tags: [linux, nftables, wireguard, vpn, firewall, servidores, debian, ubuntu]
download_file: generador-nftables-wireguard-linux.zip
download_sha256: 0ee45cb71b6d50197dac54aaa27bd73ff804b359c1156cfc70006af9749bb1d2
image:
  path: /assets/img/portada-generador-nftables-wireguard-linux.jpg
  alt: Escenario técnico editorial con ordenador portátil mostrando consola Linux y módulo de red protegidos por un escudo digital azul
---

En distribuciones modernas como **Debian 12/13** y **Ubuntu 24.04 LTS**, el motor nativo de filtrado de paquetes en el kernel es **`nftables`**, que sustituye al veterano `iptables` con una sintaxis más limpia, atómica y eficiente. Si lo combinamos con un túnel VPN ligero como **WireGuard**, podemos ocultar incluso el puerto de administración SSH detrás de una red privada cifrada.

> **Descarga la utilidad gratuita 100 % offline:** Junto a esta guía tienes disponible el paquete [generador-nftables-wireguard-linux.zip](/assets/downloads/generador-nftables-wireguard-linux.zip). Genera en local tanto el conjunto de reglas completo para **`/etc/nftables.conf`** (con NAT/Masquerade incluido) como la plantilla base de **`/etc/wireguard/wg0.conf`**.
{: .prompt-tip }

---

## 1. Instalación y generación de claves de WireGuard

Antes de activar el cortafuegos, instala los paquetes oficiales y genera el par de claves criptográficas en tu servidor:

```bash
sudo apt update && sudo apt install -y nftables wireguard
umask 077
wg genkey | tee /etc/wireguard/server_private.key | wg pubkey > /etc/wireguard/server_public.key
```

Para permitir que los clientes conectados por VPN naveguen a través del servidor, habilita el reenvío de paquetes IPv4 en el kernel:

```bash
echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-wireguard.conf
sudo sysctl --system
```

---

## 2. Validación y puesta en marcha sin perder la sesión SSH

Uno de los mayores aciertos de `nftables` es que permite comprobar la sintaxis completa del archivo antes de aplicarlo al kernel:

```bash
# Validar sintaxis sin aplicar cambios
sudo nft -c -f /etc/nftables.conf

# Aplicar reglas y habilitar al arranque
sudo systemctl enable --now nftables
sudo systemctl restart nftables

# Levantar el túnel WireGuard
sudo systemctl enable --now wg-quick@wg0
```

> **Mantén una sesión SSH abierta mientras pruebas:** Antes de cerrar tu consola actual, abre una segunda terminal y verifica que puedes conectarte por SSH (o a través del túnel WireGuard si marcaste la opción de restringir SSH exclusivamente a `wg0`).
{: .prompt-danger }

---

## 3. Cómo usar el Generador Offline incluido

1. **Descarga y descomprime** el archivo [generador-nftables-wireguard-linux.zip](/assets/downloads/generador-nftables-wireguard-linux.zip).
2. Abre **`generador-nftables-wireguard-linux.html`** en tu navegador (funciona 100 % en local sin conexión a Internet).
3. Indica tu interfaz de red (`eth0`, `ens3` o `enp1s0`), el puerto SSH y los parámetros del túnel VPN.
4. Copia directamente los bloques generados en `/etc/nftables.conf` y `/etc/wireguard/wg0.conf`.

---

## Verificación de integridad del archivo (`SHA-256`)

Puedes comprobar la integridad del paquete descargado antes de abrirlo ejecutando el siguiente comando en tu terminal:

```bash
# En Linux / macOS:
sha256sum generador-nftables-wireguard-linux.zip

# En Windows (PowerShell):
Get-FileHash generador-nftables-wireguard-linux.zip -Algorithm SHA256
```

El resultado debe coincidir exactamente con esta huella digital:

```text
0ee45cb71b6d50197dac54aaa27bd73ff804b359c1156cfc70006af9749bb1d2
```
