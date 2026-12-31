---
title: "Actualización de seguridad en Debian 13 (Trixie): parches para el kernel Linux (DSA-6739-1) e ImageMagick (DSA-6741-1)"
description: "El equipo de seguridad de Debian ha publicado parches importantes para el kernel 6.12.123-1 y la suite ImageMagick en Debian 13 (Trixie). Te explicamos qué corrigen y cómo actualizar."
date: 2026-12-31 11:15:00 +0100
categories: [Sistemas y Seguridad, Linux y Redes]
tags: [debian, linux, kernel, seguridad, parches]
image:
  path: /assets/img/portada-actualizacion-seguridad-debian-13-kernel-imagemagick.jpg
  alt: "Escritorio cálido de madera con un equipo ejecutando Debian Linux junto a un escudo digital azul translúcido flotando sobre la escena"
---

El equipo de seguridad de Debian (*Debian Security Team*) ha cerrado el año publicando dos importantes boletines de seguridad que afectan a la rama estable actual, **Debian 13 (Trixie)**: los avisos **DSA-6739-1** (núcleo Linux) y **DSA-6741-1** (ImageMagick).

Si administras servidores, contenedores o equipos de escritorio con Debian 13, conviene aplicar estas actualizaciones cuanto antes para mitigar riesgos de escalada de privilegios y ejecución arbitraria de código.

> Esta entrada corresponde a una nota técnica de actualización rápida (**Artículo #106**) y no requiere descarga de utilidad `.zip` externa.
{: .prompt-info }

## Resumen de los avisos publicados

| Aviso oficial | Paquete afectado | Versión corregida en Trixie | Riesgo principal |
| :--- | :--- | :--- | :--- |
| **DSA-6739-1** | `linux` (`linux-image-amd64`) | `6.12.123-1` | Escalada de privilegios, denegación de servicio (DoS) y fuga de información en memoria. |
| **DSA-6741-1** | `imagemagick` | `8:7.1.1.43+dfsg1-1+deb13u16` | Ejecución arbitraria de código, denegación de servicio y elusión de políticas al procesar imágenes manipuladas. |

---

## 1. Parche del kernel Linux (DSA-6739-1)

El boletín **DSA-6739-1** corrige múltiples vulnerabilidades detectadas en distintos subsistemas del núcleo Linux (`6.12`). En un entorno multiusuario o de servidores expuestos, el aprovechamiento de estos fallos podría permitir a un atacante local elevar sus privilegios en el sistema, provocar un bloqueo del kernel (*Kernel Panic* / DoS) o leer áreas sensibles de la memoria.

* **Paquete principal:** `linux-image-6.12.123+deb13-amd64` (o la variante correspondiente a tu arquitectura, como `cloud-amd64` o `arm64`).
* **Requiere reinicio:** Sí. Al tratarse de una actualización del núcleo, el parche no entra en vigor hasta reiniciar el sistema.

## 2. Parche de seguridad en ImageMagick (DSA-6741-1)

Por su parte, el aviso **DSA-6741-1** soluciona 28 vulnerabilidades en **ImageMagick**, la conocida biblioteca de procesamiento de imágenes utilizada por numerosos servicios web, gestores de contenido y herramientas de conversión en segundo plano.

Un atacante remoto que consiga que un servidor procese una imagen especialmente manipulada podría provocar el cierre inesperado del servicio, extraer información de memoria o llegar a ejecutar código arbitrario.

---

## Cómo aplicar la actualización en Debian 13

Para instalar ambos parches desde los repositorios oficiales de seguridad (`trixie-security`), abre una terminal con permisos de administración y ejecuta:

```bash
sudo apt update && sudo apt upgrade
```

> Al tratarse de una actualización del paquete `linux-image`, el nuevo núcleo no estará activo hasta reiniciar la máquina. Planifica una ventana de mantenimiento si se trata de un servidor en producción.
{: .prompt-warning }

Una vez finalizada la instalación de los paquetes, **reinicia el equipo** para cargar el nuevo núcleo:

```bash
sudo reboot
```

### Verificación tras el reinicio

Cuando el sistema vuelva a arrancar, comprueba que estás ejecutando la versión corregida del kernel con el comando:

```bash
uname -r
```

La salida debería mostrar **`6.12.123+deb13-amd64`** (o superior).

## Referencias oficiales

* [Rastreador de seguridad de Debian para el paquete Linux](https://debian.org)
* [Boletín oficial DSA-6741-1 (ImageMagick) en Debian Security Tracker](https://debian.org)
