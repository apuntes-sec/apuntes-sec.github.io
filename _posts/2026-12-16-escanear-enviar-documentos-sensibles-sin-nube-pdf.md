---
title: "Cómo escanear y enviar documentos sensibles sin que acaben en la nube"
date: 2026-12-16 19:35:00 +0100
categories: [Divulgación y Guías, Privacidad e Identidad]
tags: [escaner, pdf, privacidad, nube, movil]
image:
  path: /assets/img/portada-escanear-documentos-sin-nube.jpg
  alt: Teléfono móvil escaneando un documento en papel sobre un escritorio protegido por un escudo digital azul
---

Hacer una foto con la cámara normal del móvil a un contrato, una nómina o un certificado médico y enviarla sin más es arriesgado incluso cuando el destinatario es un banco o una administración pública. El verdadero peligro no suele estar en el envío, sino en **dónde se queda guardada esa copia por el camino**: cuando usas la cámara estándar, la imagen se almacena sin cifrar en tu galería y suele subirse automáticamente a la nube (Google Fotos, iCloud o OneDrive).

En esta segunda entrega de nuestra serie sobre **Protección de Documentos e Identidad en el Móvil** vemos cómo funcionan los escáneres de los distintos teléfonos, qué herramientas trabajan 100 % en local y cómo proteger un PDF con contraseña antes de enviarlo.

## 1. Cómo gestionan el escaneo los distintos fabricantes

Por norma general, el recorte y la generación del PDF en las cámaras nativas de los teléfonos se procesan dentro del propio dispositivo, pero el riesgo real está en la **sincronización automática posterior** con la nube de cada marca:

| Fabricante | ¿Dónde se procesa el escaneo? | ¿Dónde acaba el archivo por defecto? |
| :--- | :--- | :--- |
| **Apple (iPhone)** | 100 % en local mediante el motor neuronal del chip (desde *Notas* o *Archivos*). | Se guarda en la nota o carpeta elegida. Si tienes iCloud activo, sube cifrado a los servidores de Apple. |
| **Google Pixel** | El recorte se hace en local desde la app de *Cámara*, pero al guardar ofrece subirlo a Drive. | Si guardas en Google Drive, el archivo ya está en la nube; elige almacenamiento local si quieres evitarlo. |
| **Samsung (Galaxy)** | En local desde la app de *Cámara* (mediante el *Optimizador de escenas*). | Se guarda en la Galería como imagen. Cuidado si tienes activa la sincronización con OneDrive o Google Fotos. |
| **Honor / Xiaomi** | En local desde el modo *Documentos* o *Escanear* de la cámara nativa. | Se guarda en el gestor de archivos o galería local. Revisa que Honor Cloud, Xiaomi Cloud o Google Fotos no lo suban. |

> **La prueba definitiva del Modo Avión:** Si alguna vez dudas de si la herramienta de tu teléfono o una app de escaneo envía datos a servidores externos, activa el **Modo Avión** (con el Wi-Fi también apagado) antes de escanear. Si te permite recortar y guardar el PDF sin conexión a Internet, el procesamiento es 100 % local.
{: .prompt-tip }

## 2. Herramientas gratuitas para escanear sin subir archivos a Internet

Muchas aplicaciones populares de escaneo suben tus documentos a sus propios servidores por defecto para aplicar reconocimiento de texto. Estas alternativas trabajan íntegramente en tu dispositivo:

* **OSS Document Scanner (Android e iOS):** Aplicación gratuita, de código abierto, sin anuncios y que no requiere cuenta ni conexión a Internet. Todo se procesa y guarda únicamente en tu teléfono.
* **App Notas nativa (iPhone y iPad):** Permite escanear documentos directamente dentro de una nota y bloquear esa nota con **Face ID** o contraseña para que nadie más pueda abrirla.
* **NAPS2 (Windows y macOS):** Programa gratuito y de código abierto para ordenador, ideal si tienes un escáner físico en casa y quieres generar archivos PDF limpios sin pasar por servicios web.

## 3. Cómo poner contraseña a un PDF antes de enviarlo por correo

Si no tienes más remedio que enviar un documento sensible (como una declaración de la renta, un contrato o unas escrituras) por correo electrónico a una asesoría o particular, **protégelo siempre con contraseña**:

* **En ordenador con LibreOffice Writer (Gratis):** Abre o pega el documento, ve a *Archivo > Exportar como > Exportar en formato PDF*, entra en la pestaña **Seguridad** y pulsa en **Establecer contraseñas**.
* **En Mac con Vista Previa:** Abre el PDF, ve a *Archivo > Exportar*, marca la casilla **Encriptar** e introduce una clave segura.
* **En iPhone con la app Archivos:** Mantén pulsado el archivo PDF, toca en *Acciones rápidas > Bloquear PDF* y asigna una contraseña.
* **En Windows con PDF24 Creator:** Si usas herramientas PDF, descarga la versión de escritorio gratuita de **PDF24 Creator** en lugar de subir documentos confidenciales a páginas web externas.

> **Regla de oro al enviar archivos cifrados:** Envía el PDF protegido por correo electrónico y manda la contraseña **por un canal distinto** (por ejemplo, mediante un SMS, una llamada telefónica o un mensaje temporal de WhatsApp). Nunca escribas la clave en el mismo correo donde adjuntas el archivo.
{: .prompt-danger }
