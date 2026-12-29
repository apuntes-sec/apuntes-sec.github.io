---
title: "DNS sobre HTTPS (DoH), DNS sobre TLS (DoT) y DNSSEC: cómo cifrar y autenticar tus consultas de red"
date: 2026-12-29 18:30:00 +0100
categories: [Sistemas y Seguridad, Linux y Redes]
tags: [dns, doh, dot, dnssec, privacidad-red, linux]
image:
  path: /assets/img/portada-generador-configuracion-doh-dot-dnssec.jpg
  alt: Router y servidor de red sobre escritorio de madera con un escudo digital azul translúcido representando el cifrado DNS DoH y DoT
download_file: generador-configuracion-doh-dot-dnssec.zip
download_sha256: b8eebe78c94fe6310e334415eda15017fc9ef7f957676b104d13fa94830669c7
---

Aunque hoy casi toda la navegación web utiliza HTTPS, el primer paso antes de abrir cualquier página sigue siendo una consulta al **Sistema de Nombres de Dominio (DNS)** para traducir el nombre del sitio (`ejemplo.com`) en su dirección IP. Por defecto, esa consulta viaja en **texto claro por el puerto UDP 53**, permitiendo que cualquier intermediario en redes Wi-Fi públicas o proveedores de acceso observe cada dominio que visitas y manipule las respuestas mediante *DNS spoofing*.

En esta guía técnica explicamos cómo cerrar esa brecha combinando **DNS sobre TLS (DoT)**, **DNS sobre HTTPS (DoH)** y validación criptográfica **DNSSEC**.

> Cifrar el transporte (DoT/DoH) y validar la autenticidad de la respuesta (DNSSEC) resuelven problemas complementarios: DoT/DoH impiden que terceros espíen o alteren la consulta en tránsito, mientras que DNSSEC garantiza mediante firmas digitales que el registro devuelto por el servidor autoritativo no ha sido falsificado.
{: .prompt-info }

---

## 1. Diferencias técnicas entre DNS tradicional, DoT, DoH y DNSSEC

Antes de configurar tus equipos o tu red local, conviene distinguir qué protege cada estándar:

| Protocolo / Estándar | Puerto y transporte | ¿Qué protege? | Ventaja principal |
| :--- | :--- | :--- | :--- |
| **DNS Clásico** | `53/UDP` (y `53/TCP`) | Nada (viaja en texto plano) | Compatibilidad universal legacy |
| **DoT (DNS over TLS)** | `853/TCP` dedicado | Confidencialidad e integridad del canal | Fácil de auditar y filtrar en cortafuegos corporativos |
| **DoH (DNS over HTTPS)** | `443/TCP` (tráfico HTTPS) | Confidencialidad e integridad del canal | Evita bloqueos en redes restrictivas al mezclarse con HTTPS |
| **DNSSEC** | Extensión criptográfica DNS | Autenticidad de origen del dominio | Impide el envenenamiento de caché y redirecciones falsas |

---

## 2. Cómo activar DNS cifrado y validación DNSSEC en tus dispositivos

### En Linux con `systemd-resolved` (DoT + DNSSEC)
En distribuciones modernas como Debian 13 o Ubuntu, puedes forzar el cifrado TLS estricto y la validación DNSSEC creando un archivo de configuración en `/etc/systemd/resolved.conf.d/dns-seguro.conf`:

```ini
[Resolve]
DNS=9.9.9.9#dns.quad9.net 149.112.112.112#dns.quad9.net
DNSOverTLS=yes
DNSSEC=yes
```

Tras reiniciar el servicio con `sudo systemctl restart systemd-resolved`, comprueba con `resolvectl status` que la interfaz activa muestra `+DNSOverTLS` y `+DNSSEC`.

### En Android, Windows 11 y navegadores
* **Android (9 o superior):** Entra en *Ajustes → Redes e Internet → DNS privado*, selecciona *Nombre de host del proveedor de DNS privado* e introduce el dominio DoT (por ejemplo, `dns.quad9.net` o `protective.joindns4.eu`).
* **Windows 11:** En *Configuración → Red e Internet → Propiedades de red*, edita la asignación DNS en manual, introduce la IP (`9.9.9.9`) y activa **DNS sobre HTTPS (plantilla manual)** con `https://dns.quad9.net/dns-query`.
* **Firefox / LibreWolf:** Activa *DNS sobre HTTPS → Protección máxima* para impedir que el navegador degrade silenciosamente a consultas UDP 53 sin cifrar si el servidor tarda en responder.

> Si gestionas un servidor o cortafuegos perimetral, recuerda bloquear el tráfico saliente al puerto `53/UDP` y `53/TCP` hacia Internet desde los clientes internos (permitiéndolo solo hacia tu resolvedor local) para evitar fugas DNS de aplicaciones mal configuradas. Puedes complementar esta configuración con nuestras guías sobre [cortafuegos nftables y VPN WireGuard en Linux](/posts/cortafuegos-nftables-vpn-wireguard-linux/) y [blindaje del router doméstico y Wi-Fi de invitados](/posts/blindaje-router-domestico-wifi-invitados-iot/).
{: .prompt-tip }

---

## 3. Utilidad Offline #54: Generador de Configuración DoH/DoT y Auditor DNSSEC

Para generar al instante los bloques de configuración listos para Linux, Windows 11, Android o Firefox con proveedores europeos y sin registros, además de auditar posibles fugas DNS, he preparado la **Utilidad Offline #54**. Funciona 100 % en local en tu navegador (*zero-knowledge*).

* [Descargar Utilidad Offline #54 — generador-configuracion-doh-dot-dnssec.zip](/assets/downloads/generador-configuracion-doh-dot-dnssec.zip)

<details>
<summary>Verificación criptográfica (SHA-256)</summary>

Comprueba la integridad del paquete descargado verificando su huella SHA-256 antes de abrir el archivo HTML en tu navegador:

```text
Archivo: generador-configuracion-doh-dot-dnssec.zip
SHA-256: b8eebe78c94fe6310e334415eda15017fc9ef7f957676b104d13fa94830669c7
```

En Linux o macOS ejecuta `sha256sum generador-configuracion-doh-dot-dnssec.zip` y en Windows PowerShell utiliza `Get-FileHash generador-configuracion-doh-dot-dnssec.zip -Algorithm SHA256`.

</details>
