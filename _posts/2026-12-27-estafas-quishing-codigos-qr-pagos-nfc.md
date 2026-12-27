---
title: "Quishing y pagos sin contacto: cómo detectar códigos QR manipulados y proteger tu tarjeta NFC"
date: 2026-12-27 14:30:00 +0100
categories: [Divulgación y Guías, Prevención de Fraudes]
tags: [quishing, codigos-qr, nfc, pagos-sin-contacto, phishing, tarjetas-bancarias]
image:
  path: /assets/img/portada-auditor-quishing-qr-pagos-nfc.jpg
  alt: Tarjeta bancaria sin contacto junto a un teléfono inteligente sobre escritorio de madera con un escudo digital azul translúcido
download_file: auditor-quishing-qr-pagos-nfc.zip
download_sha256: 3811a37b0a447ceab107ca330d9b0316650ae80134341d3cc78579b30866e436
---

Escanear un código QR para ver la carta de un restaurante, pagar el estacionamiento regulado o cargar un vehículo eléctrico se ha convertido en un gesto automático. Precisamente esa confianza cotidiana es la que explotan las campañas de **quishing** (*phishing* mediante códigos QR) y las manipulaciones físicas en puntos de pago sin contacto.

A diferencia de un enlace en un correo electrónico, un código QR oculta visualmente la dirección web de destino hasta que la cámara lo lee, lo que permite a los atacantes sustituir códigos legítimos por pegatinas falsas o distribuir cartas postales fraudulentas que esquivan los filtros antispam tradicionales.

> Antes de abrir cualquier enlace procedente de un código QR en la vía pública o de introducir datos bancarios tras escanear un cartel, audita la dirección con la utilidad offline disponible al final de esta guía.
{: .prompt-warning }

---

## 1. Qué es el quishing y dónde aparecen los códigos trampa

El *quishing* combina un soporte físico o gráfico (una pegatina, un cartel o un documento PDF) con una página web fraudulenta diseñada para robar credenciales bancarias o instalar aplicaciones maliciosas.

### Escenarios más habituales en España
* **Parquímetros y cargadores eléctricos:** Los delincuentes colocan una pegatina adhesiva con un QR falso justo encima del código original de la máquina. Al escanearlo, la víctima aterriza en una pasarela de pago clonada que captura el número de tarjeta, la fecha de caducidad y el código CVV.
* **Cartas postales y multas falsas:** Avisos impresos depositados en el buzón (suplantando a entidades bancarias, empresas de paquetería o administraciones) que incluyen un QR para "regularizar un pago urgente" o "desbloquear una cuenta".
* **Mesas de terrazas y restaurantes:** Pegatinas superpuestas que redirigen a descargas de archivos ejecutables (`.apk` en Android) camuflados como supuestas aplicaciones de menú digital.

---

## 2. Riesgos reales y mitos en los pagos sin contacto (NFC)

La tecnología NFC (*Near Field Communication*) utilizada en tarjetas *contactless* y teléfonos móviles cifra cada transacción mediante protocolos EMV, lo que impide clonar una tarjeta completa simplemente pasando cerca en el transporte público. Sin embargo, existen riesgos prácticos que conviene acotar:

1. **Cobros no autorizados por importe bajo:** En España, los pagos inferiores a **50 euros** suelen procesarse sin solicitar el PIN de la tarjeta física. Si pierdes la tarjeta o te la sustraen, un atacante puede encadenar varios cobros rápidos antes de que la bloquees.
2. **Datáfonos (TPV) manipulados o con importe oculto:** Aceptar un cobro acercando la tarjeta sin comprobar la cifra exacta en la pantalla del terminal puede ocultar un recargo fraudulento.
3. **Robo de credenciales mediante *relay* o ingeniería social:** Aplicaciones maliciosas instaladas fuera de tiendas oficiales pueden intentar leer datos públicos de la tarjeta NFC mientras el usuario realiza otra operación.

---

## 3. Cinco medidas prácticas para blindar tus pagos diarios

Aplica estos ajustes sencillos para reducir al mínimo la superficie de exposición:

1. **Desactiva la apertura automática de QR en tu cámara:** Revisa los ajustes de la app de Cámara de tu móvil para que muestre siempre la URL completa en pantalla y te pida confirmación antes de abrir el navegador.
2. **Pasa el dedo por el borde del QR en la calle:** Si notas el relieve de una pegatina adhesiva superpuesta sobre el soporte metálico o plástico del parquímetro, no la escanees y abre directamente la aplicación oficial del servicio.
3. **Prioriza el pago con móvil o reloj inteligente:** Utilizar Apple Pay, Google Wallet o Samsung Pay añade una capa de **tokenización** (el comercio nunca recibe el número real de tu tarjeta) y exige tu huella dactilar o reconocimiento facial incluso para importes inferiores a 50 euros.
4. **Activa alertas instantáneas en tu app bancaria:** Configura notificaciones *push* para cualquier movimiento desde 0,01 euros. Detectar un cargo extraño al segundo te permite apagar la tarjeta desde el móvil al instante.
5. **Revisa las conexiones del navegador y extensiones:** Si realizas compras online desde el ordenador, complementa estas pautas con nuestra guía sobre [privacidad en navegadores, cookies y extensiones peligrosas](/posts/privacidad-navegadores-cookies-notificaciones-extensiones/).

> Si detectas una pegatina QR sospechosa en un parquímetro o cargador público, no introduzcas ningún dato bancario y notifícalo al servicio municipal o a la empresa operadora para que la retiren.
{: .prompt-danger }

---

## 4. Utilidad Offline #38: Auditor de Quishing y Pagos NFC/TPV

He preparado la **Utilidad Offline #38** para que puedas analizar al instante cualquier enlace extraído de un código QR antes de abrirlo en tu navegador y revisar las señales de manipulación física en puntos de cobro. Funciona 100 % en local (*zero-knowledge*), sin conexión a Internet ni envío de datos externos.

* [Descargar Utilidad Offline #38 — auditor-quishing-qr-pagos-nfc.zip](/assets/downloads/auditor-quishing-qr-pagos-nfc.zip)

<details>
<summary>Verificación criptográfica (SHA-256)</summary>

Comprueba la integridad del paquete descargado verificando su huella SHA-256 antes de ejecutar el archivo HTML:

```text
Archivo: auditor-quishing-qr-pagos-nfc.zip
SHA-256: 3811a37b0a447ceab107ca330d9b0316650ae80134341d3cc78579b30866e436
```

En Linux o macOS ejecuta `sha256sum auditor-quishing-qr-pagos-nfc.zip` y en Windows PowerShell utiliza `Get-FileHash auditor-quishing-qr-pagos-nfc.zip -Algorithm SHA256`.

</details>

> Si tras subir la entrada al repositorio tu navegador muestra la versión anterior de la portada del blog, fuerza la recarga del *Service Worker* pulsando `Ctrl + Shift + R`.
{: .prompt-tip }
