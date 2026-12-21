---
title: "Cabeceras de seguridad HTTP esenciales (CSP, HSTS, X-Frame-Options) en Nginx y Apache"
date: 2026-12-21 19:05:00 +0100
categories: [Sistemas y Seguridad, Web y Servidores]
tags: [http, cabeceras, csp, hsts, nginx, apache, seguridad-web, hardening]
download_file: generador-cabeceras-seguridad-http.zip
download_sha256: da5daf10760e6861b331a43dd0d2d9a982c922a2c92758142f241a5db64fd3bb
image:
  path: /assets/img/portada-generador-cabeceras-seguridad-http.jpg
  alt: Escenario técnico editorial con ordenador portátil mostrando configuración de servidor web y cabeceras HTTP protegidas por un escudo digital azul
---

Tener un certificado SSL/TLS activo (`HTTPS`) cifra el tráfico entre el visitante y tu servidor, pero **no protege por sí solo al navegador frente a ataques en el lado del cliente** como la inyección de *scripts* (`XSS`), el secuestro de clics (*Clickjacking*) o el robo de sesión por degradación de protocolo.

Configurar correctamente las **cabeceras de respuesta HTTP** permite indicar al navegador qué políticas estrictas debe aplicar antes de renderizar una sola línea de tu web.

> **Descarga la utilidad gratuita 100 % offline:** Junto a esta guía tienes disponible el paquete [generador-cabeceras-seguridad-http.zip](/assets/downloads/generador-cabeceras-seguridad-http.zip). Incluye un configurador local para generar al instante las directivas exactas listas para copiar y pegar en **Nginx** o **Apache (`.htaccess`)**.
{: .prompt-tip }

---

## 1. Las seis cabeceras de seguridad imprescindibles

| Cabecera HTTP | Qué ataque previene | Valor recomendado |
| :--- | :--- | :--- |
| **`Strict-Transport-Security` (HSTS)** | Ataques *Man-in-the-Middle* y degradación a `HTTP` sin cifrar. | `max-age=31536000; includeSubDomains` |
| **`Content-Security-Policy` (CSP)** | Inyección de código malicioso (*Cross-Site Scripting* / `XSS`). | `default-src 'self'; object-src 'none'; frame-ancestors 'self'` |
| **`X-Frame-Options`** | *Clickjacking* (incrustar tu web en un `<iframe>` invisible ajeno). | `SAMEORIGIN` |
| **`X-Content-Type-Options`** | *MIME Sniffing* (ejecutar archivos subidos como si fueran código). | `nosniff` |
| **`Referrer-Policy`** | Fuga de rutas internas o parámetros sensibles al pulsar enlaces externos. | `strict-origin-when-cross-origin` |
| **`Permissions-Policy`** | Acceso no autorizado a cámara, micrófono o ubicación desde *scripts* incrustados. | `camera=(), microphone=(), geolocation=()` |

---

## 2. Cómo verificar las cabeceras de tu servidor desde la terminal

Una vez aplicadas las reglas y recargado tu servidor (`sudo nginx -t && sudo systemctl reload nginx` o `sudo systemctl reload apache2`), puedes comprobar directamente desde tu terminal Linux que el servidor las está entregando correctamente:

```bash
curl -I https://tu-dominio.es
```

> **Precaución antes de activar `Content-Security-Policy` (CSP) estricta:** Si tu aplicación web carga hojas de estilo, fuentes o analíticas desde dominios externos autorizados, prueba primero la política en modo informe (`Content-Security-Policy-Report-Only`) o añade los orígenes explícitos necesarios para no bloquear recursos legítimos de tu interfaz.
{: .prompt-warning }

---

## 3. Cómo usar el Generador Offline incluido

1. **Descarga y descomprime** el archivo [generador-cabeceras-seguridad-http.zip](/assets/downloads/generador-cabeceras-seguridad-http.zip).
2. Abre **`generador-cabeceras-seguridad-http.html`** en tu navegador (funciona 100 % en local sin conexión a Internet).
3. Selecciona tu servidor (**Nginx** o **Apache**) y marca las cabeceras que deseas activar.
4. Pulsa **Copiar configuración** y pégala en tu bloque `server` o archivo `.htaccess`.

---

## Verificación de integridad del archivo (`SHA-256`)

Puedes comprobar la integridad del paquete descargado antes de abrirlo ejecutando el siguiente comando en tu terminal:

```bash
# En Linux / macOS:
sha256sum generador-cabeceras-seguridad-http.zip

# En Windows (PowerShell):
Get-FileHash generador-cabeceras-seguridad-http.zip -Algorithm SHA256
```

El resultado debe coincidir exactamente con esta huella digital:

```text
da5daf10760e6861b331a43dd0d2d9a982c922a2c92758142f241a5db64fd3bb
```
