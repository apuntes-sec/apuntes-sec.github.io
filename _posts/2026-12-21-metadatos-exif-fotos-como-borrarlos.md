---
title: "Qué son los metadatos EXIF en tus fotos y cómo borrarlos antes de compartirlas"
date: 2026-12-21 19:15:00 +0100
categories: [Divulgación y Guías, Privacidad y Navegación]
tags: [privacidad, metadatos, exif, gps, fotografias, documentos, incibe]
download_file: visor-limpiador-metadatos-exif.zip
download_sha256: 7044ef4de125add94f11664f8743c716ef6f0da89782474fce916a779150c448
image:
  path: /assets/img/portada-visor-limpiador-metadatos-exif.jpg
  alt: Escenario editorial con ordenador portátil, cámara fotográfica y smartphone protegidos por un escudo digital azul
---

Cada vez que haces una fotografía con tu teléfono móvil, el archivo de imagen no guarda únicamente los píxeles de la escena. **En su interior se incrusta una ficha técnica invisible llamada metadatos EXIF** que puede revelar el modelo exacto de tu teléfono, la fecha y hora precisas y, si tienes la ubicación activa en la cámara, **las coordenadas GPS exactas del lugar donde estabas**.

Compartir esa imagen como documento adjunto en WhatsApp, Telegram, correo electrónico o portales de compraventa de segunda mano entrega esa ubicación privada a cualquier persona que descargue el archivo.

> **Descarga la utilidad gratuita 100 % offline:** Junto a esta guía tienes disponible el paquete [visor-limpiador-metadatos-exif.zip](/assets/downloads/visor-limpiador-metadatos-exif.zip). Contiene una aplicación web local que analiza las cabeceras EXIF de tus fotos y genera una **copia limpia sin metadatos ni coordenadas GPS** sin subir nunca la imagen a Internet.
{: .prompt-tip }

---

## 1. Qué información personal suelen ocultar tus fotos y PDFs

| Dato incrustado | Dónde aparece | Riesgo para tu privacidad |
| :--- | :--- | :--- |
| **Coordenadas GPS (Latitud y Longitud)** | Fotos de móvil con ubicación activa en la *app* Cámara. | Permite situar en un mapa tu domicilio, colegio o lugar de trabajo habitual. |
| **Marca, modelo y versión de sistema** | Cabecera `Make` / `Model` / `Software` de archivos JPEG. | Facilita el perfilado del dispositivo y posibles vulnerabilidades asociadas. |
| **Fecha y hora exactas de captura** | Etiqueta `DateTimeOriginal`. | Revela rutinas horarias o cuándo una vivienda estuvo vacía. |
| **Nombre de autor y equipo en documentos** | Propiedades de archivos PDF, Word o LibreOffice. | Expone tu nombre real o usuario interno al publicar documentos en la web. |

---

## 2. Cómo evitar que tu móvil guarde la ubicación en las fotos

1. **En Android:** Abre la aplicación **Cámara** > entra en **Ajustes** (icono del engranaje) > desactiva la opción **Guardar ubicación** o **Etiquetas de ubicación**.
2. **En iPhone (iOS):** Ve a **Ajustes** > **Privacidad y seguridad** > **Localización** > **Cámara** > selecciona **Nunca**.
3. **Al enviar fotos por mensajería:** Cuando envías una foto como imagen estándar por WhatsApp, la plataforma suele recomprimirla y eliminar los metadatos; sin embargo, si la envías como **«Documento»** para mantener la calidad original, **los metadatos EXIF y el GPS viajan intactos**.

> **Revisa tus fotos antes de subirlas a anuncios o foros:** Si vas a publicar fotografías de artículos en plataformas de segunda mano o redes sociales desde casa, limpia siempre los metadatos antes de subirlas para no revelar la dirección exacta de tu vivienda. Ante cualquier duda sobre privacidad digital en España, puedes consultar gratuitamente en el **017 de INCIBE**.
{: .prompt-warning }

---

## 3. Cómo usar el Visor y Limpiador Offline incluido

1. **Descarga y descomprime** el archivo [visor-limpiador-metadatos-exif.zip](/assets/downloads/visor-limpiador-metadatos-exif.zip).
2. Abre **`visor-limpiador-metadatos-exif.html`** en tu navegador (funciona 100 % en local sin conexión a Internet).
3. Selecciona la fotografía (`JPEG`, `PNG` o `WebP`) para inspeccionar si conserva cabeceras EXIF, fabricante o etiquetas GPS.
4. Pulsa **Descargar copia limpia (sin EXIF/GPS)** para obtener una versión re-codificada lista para compartir con total tranquilidad.

---

## Verificación de integridad del archivo (`SHA-256`)

Puedes comprobar la integridad del paquete descargado antes de abrirlo ejecutando el siguiente comando en tu terminal:

```bash
# En Linux / macOS:
sha256sum visor-limpiador-metadatos-exif.zip

# En Windows (PowerShell):
Get-FileHash visor-limpiador-metadatos-exif.zip -Algorithm SHA256
```

El resultado debe coincidir exactamente con esta huella digital:

```text
7044ef4de125add94f11664f8743c716ef6f0da89782474fce916a779150c448
```
