---
title: "Qué hacer si te roban o pierdes el móvil: protocolo de bloqueo en los primeros 15 minutos"
date: 2026-12-22 15:45:00 +0100
categories: [Divulgación y Guías, Dispositivos y Hogar]
tags: [robo movil, imei, bloquear sim, buscar mi iphone, encontrar mi dispositivo, incibe]
download_file: ficha-emergencia-robo-movil.zip
download_sha256: 6c30002311e2c2dd2a22bc60793b38e4017022b18cfde682db768736edbe8e55
image:
  path: /assets/img/portada-ficha-emergencia-robo-movil.jpg
  alt: Escritorio de madera con libreta de emergencia, llave y teléfono móvil protegido por un escudo digital azul
---

Perder el teléfono móvil o sufrir un robo al descuido genera un bloqueo mental inmediato, pero **los primeros quince minutos son decisivos**. Hoy en día un teléfono no solo contiene tus fotos y conversaciones: es la llave de acceso a tu correo electrónico, a tu banca digital y a los códigos SMS de verificación en dos pasos.

Seguir un **orden estricto de actuación** evita que los delincuentes puedan tomar el control de tus cuentas financieras antes de que llegues a casa.

> **Por qué debes bloquear la tarjeta SIM antes que nada:** Si el ladrón extrae tu tarjeta SIM física y la introduce en otro teléfono (especialmente si no habías cambiado el PIN por defecto o usabas una eSIM sin bloqueo), podrá recibir tus SMS de recuperación de contraseñas y autorizar operaciones bancarias. Llamar a tu operadora para suspender la línea es siempre el paso número uno.
{: .prompt-danger }

---

## 1. Cronograma de reacción en los primeros 15 minutos

| Franja de tiempo | Acción prioritaria | Cómo ejecutarla rápido |
| :--- | :--- | :--- |
| **Minutos 0 a 3** | **Suspender la tarjeta SIM / eSIM** | Llama desde el teléfono de un acompañante o fijo al número de atención urgente de tu operadora y solicita bloqueo inmediato por robo o extravío. |
| **Minutos 3 a 6** | **Activar el Modo Perdido y bloqueo remoto** | Accede desde un ordenador a [Google Encontrar mi dispositivo](https://www.google.com/android/find) o [Apple Buscar (iCloud)](https://www.icloud.com/find) para bloquear la pantalla y ver su última ubicación. |
| **Minutos 6 a 10** | **Bloquear tarjetas y banca digital** | Contacta con tu entidad bancaria para suspender las tarjetas vinculadas a Google Pay / Apple Pay y revocar el móvil como dispositivo de confianza. |
| **Minutos 10 a 13** | **Cambiar contraseña del correo principal** | Cambia la clave de tu cuenta de Google o Apple ID y pulsa *Cerrar sesión en todos los dispositivos* para cortar el acceso a tus copias en la nube. |
| **Minutos 13 a 15** | **Borrado remoto y bloqueo por IMEI** | Si confirmas que se trata de un robo, lanza el borrado de fábrica remoto desde el panel de localización y pide a tu operadora bloquear el **IMEI** de 15 dígitos. |

---

## 2. Qué hacer después: denuncia y trampa del falso mensaje de recuperación

1. **Presenta denuncia presencial en comisaría:** Acude a la Policía Nacional, Guardia Civil o policía autonómica llevando el **código IMEI** del terminal (puedes consultarlo hoy mismo marcando `*#06#` en el teclado de llamadas o mirándolo en la caja original y en la factura de compra).
2. **Desconfía de los SMS diciendo que tu móvil ha aparecido:** Es muy habitual que, horas o días después del robo, recibas un SMS o correo suplantando a Apple o Google con un enlace para *"ver la ubicación exacta de tu teléfono recuperado"*. Es una trampa de *phishing* para capturar tu contraseña y eliminar el bloqueo antirrobo de fábrica.

> **Prevención en dos minutos antes de que ocurra:** Guarda hoy mismo tu número **IMEI**, el **código PUK** de tu tarjeta SIM y los teléfonos de emergencia de tus bancos en una hoja impresa en casa. Cuando te quedas sin móvil, no puedes consultar esos números dentro del propio teléfono. Si necesitas orientación tras un incidente, recuerda que en España tienes disponible la línea gratuita **017** de **INCIBE** ([https://www.incibe.es](https://www.incibe.es)).
{: .prompt-warning }

---

## 3. Herramienta offline: Ficha de Emergencia y Checklist Rápido

Para tener preparado tu plan de respuesta antes de cualquier susto, tienes disponible nuestra utilidad gratuita **100 % offline (*zero-knowledge*)**:

* **Checklist cronológico de 15 minutos:** Guía paso a paso para no olvidar ningún bloqueo crítico bajo presión.
* **Ficha preventiva rellenable en local:** Anota modelo, IMEI, operadora, código PUK y teléfonos de tus bancos sin que ningún dato salga de tu ordenador.
* **Exportación `.txt` e impresión limpia:** Descarga la ficha o imprímela directamente para guardarla junto a tu documentación importante en casa.

[Descargar Ficha de Emergencia Móvil (.zip)](/assets/downloads/ficha-emergencia-robo-movil.zip)

---

## Verificación de integridad del archivo (SHA-256)

Antes de abrir el paquete descargado, puedes comprobar que su huella criptográfica coincide exactamente con la original publicada:

* **Archivo:** `ficha-emergencia-robo-movil.zip`
* **SHA-256:** `6c30002311e2c2dd2a22bc60793b38e4017022b18cfde682db768736edbe8e55`

**En Linux o macOS (Terminal):**

```bash
sha256sum ficha-emergencia-robo-movil.zip
```

**En Windows (PowerShell):**

```powershell
Get-FileHash .\ficha-emergencia-robo-movil.zip -Algorithm SHA256
```
