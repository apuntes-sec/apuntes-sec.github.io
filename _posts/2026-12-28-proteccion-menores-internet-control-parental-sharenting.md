---
title: "Protección de menores en Internet, control parental y sharenting: guía práctica de seguridad familiar"
date: 2026-12-28 18:45:00 +0100
categories: [Divulgación y Guías, Dispositivos y Hogar]
tags: [control-parental, menores, privacidad, sharenting, dns, family-link, seguridad-familiar]
image:
  path: /assets/img/portada-auditor-seguridad-familiar-control-parental.jpg
  alt: Tableta digital y teléfono inteligente sobre escritorio de madera con un escudo digital azul translúcido representando la protección familiar en Internet
download_file: auditor-seguridad-familiar-control-parental.zip
download_sha256: 5547b5f1901e74b76ca2d10135b690c853dd62b477ceb4552593e20449c8fab5
---

Entregar un teléfono, una tableta o una consola conectada a un menor sin una configuración previa equivale a dejarle solo en el centro de una gran ciudad sin indicaciones. Más allá del tiempo de pantalla, los riesgos reales pasan por el **contacto con desconocidos en chats de videojuegos**, las **compras accidentales dentro de aplicaciones**, el acceso a contenidos inadecuados y la huella digital que generamos los propios adultos mediante el ***sharenting***.

En esta guía repasamos las medidas técnicas y educativas esenciales para acompañar a los menores con seguridad y sin invadir su confianza.

> Nunca entregues a un menor un teléfono o tableta configurado con tu **cuenta principal de adulto** ni con tu tarjeta bancaria vinculada sin contraseña: basta un toque accidental en un juego gratuito para generar cargos elevados o exponer tus correos y fotografías privadas.
{: .prompt-danger }

---

## 1. Cuentas infantiles gestionadas y bloqueo de compras

Tanto Android como iOS permiten crear perfiles supervisados que evitan instalaciones no autorizadas sin necesidad de instalar aplicaciones espía de terceros:

1. **Google Family Link (Android):** Crea una cuenta infantil vinculada a la de los progenitores para aprobar cada descarga de Google Play, limitar horarios y bloquear compras integradas.
2. **En familia / Tiempo de uso (iPhone y iPad):** Activa *Solicitar la compra* y restringe los cambios de cuenta y privacidad mediante un código exclusivo de Tiempo de uso distinto al código de desbloqueo del terminal.
3. **Consolas de videojuegos:** Desactiva los chats de voz y texto con jugadores fuera de la lista de amigos aprobados y establece un PIN para cualquier transacción en la tienda digital.

---

## 2. Filtrado DNS familiar en casa y en datos móviles

Una capa muy eficaz y ligera para filtrar contenido adulto, sitios de apuestas y portales maliciosos es configurar servidores **DNS con filtro parental** tanto en el router doméstico como en el ajuste de *DNS privado* del teléfono del menor:

* **Cloudflare Familia:** `1.1.1.3` (primario) y `1.0.0.3` (secundario).
* **CleanBrowsing Family Filter:** `185.228.168.168` (primario) y `185.228.169.168` (secundario).

---

## 3. Cuidado con el sharenting: la huella digital que crean los adultos

El ***sharenting*** (publicar de forma habitual fotos, vídeos o anécdotas de hijos o sobrinos en redes sociales) construye un historial público antes de que el menor tenga capacidad de decidir sobre su imagen.

* **Evita datos identificativos:** No subas imágenes donde se distinga el escudo del colegio, la matrícula del coche, la calle donde vivís o etiquetas con ubicación en tiempo real.
* **Revisa quién ve tus publicaciones:** Comparte recuerdos familiares únicamente por canales privados cerrados y nunca en perfiles abiertos al público general.

Si quieres reforzar la red inalámbrica de casa o preparar dispositivos recién estrenados para la familia, consulta nuestras guías sobre [blindaje del router doméstico y Wi-Fi de invitados](/posts/blindaje-router-domestico-wifi-invitados-iot/) y [puesta a punto segura de dispositivos nuevos](/posts/estrenar-movil-tablet-pc-navidad-configuracion-segura/).

> Ningún control técnico sustituye al diálogo: acuerda con los menores que, si reciben un mensaje incómodo, una petición de fotos o sufren acoso en un juego, puedan contártelo de inmediato sin miedo a que les requiséis el dispositivo.
{: .prompt-tip }

---

## 4. Utilidad Offline #48: Auditor de Seguridad Digital Familiar

Para evaluar el nivel de protección actual de los dispositivos de tus hijos y generar una hoja de acuerdo familiar de uso seguro, he preparado la **Utilidad Offline #48**. Funciona 100 % en local en tu navegador (*zero-knowledge*), sin conexión a Internet ni envío de datos.

* [Descargar Utilidad Offline #48 — auditor-seguridad-familiar-control-parental.zip](/assets/downloads/auditor-seguridad-familiar-control-parental.zip)

<details>
<summary>Verificación criptográfica (SHA-256)</summary>

Comprueba la integridad del paquete descargado verificando su huella SHA-256 antes de abrir el archivo HTML en tu navegador:

```text
Archivo: auditor-seguridad-familiar-control-parental.zip
SHA-256: 5547b5f1901e74b76ca2d10135b690c853dd62b477ceb4552593e20449c8fab5
```

En Linux o macOS ejecuta `sha256sum auditor-seguridad-familiar-control-parental.zip` y en Windows PowerShell utiliza `Get-FileHash auditor-seguridad-familiar-control-parental.zip -Algorithm SHA256`.

</details>
