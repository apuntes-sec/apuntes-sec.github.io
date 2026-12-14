---
title: "Autenticación en dos pasos (2FA) y Passkeys: cómo funciona, qué apps usar y guía paso a paso"
date: 2026-12-14 23:45:00 +0100
categories: [Protección Personal, Contraseñas y Cuentas]
tags: [2fa, authenticator, passkeys, contraseñas, seguridad movil, privacidad]
image:
  path: /assets/img/portada-2fa-passkeys.jpg
  alt: Teléfono móvil junto a un ordenador portátil mostrando un icono de candado y llave biométrica
---

Hoy en día, tener una contraseña larga y distinta en cada servicio es indispensable, pero **ya no es suficiente**. Las filtraciones masivas de bases de datos y los ataques de *phishing* hacen que millones de claves acaben circulando por Internet cada año.

Para evitar que alguien entre en tus cuentas aunque consiga tu contraseña, existe la **autenticación en dos pasos (2FA)** y su evolución más moderna: las **llaves de acceso o *Passkeys***. En esta guía veremos cómo funciona, qué herramientas existen y un tutorial paso a paso para configurar las aplicaciones de autenticación más utilizadas (**Google Authenticator** y **Microsoft Authenticator**).

---

## Los tres pilares del 2FA: saber, tener y ser

La **autenticación en dos pasos** (también llamada verificación en dos factores o *MFA*) consiste en combinar al menos dos pruebas distintas de tu identidad antes de dejarte pasar:

1. **Algo que sabes:** Tu contraseña habitual o un código PIN.
2. **Algo que tienes:** Un objeto físico en tu poder, como tu teléfono móvil (donde recibes un aviso o generas un código) o una llave física de seguridad USB/NFC (como una *YubiKey*).
3. **Algo que eres:** Un rasgo biométrico único, como tu huella dactilar o el reconocimiento facial.

De este modo, aunque un ciberdelincuente robe lo primero (*tu contraseña*), **se quedará bloqueado en la puerta** porque no tiene lo segundo (*tu móvil o tu huella*).

---

## De menos seguro a más seguro: qué métodos existen

No todos los métodos de segundo factor protegen igual:

### 1. Códigos por SMS o llamada telefónica (el más habitual, pero poco seguro)
Es el sistema que siguen usando muchos bancos y servicios antiguos: te envían un mensaje de texto con 6 cifras. Aunque es mejor que no tener nada, tiene dos fallos importantes:
* **Depende de tu tarjeta SIM:** Si te roban el móvil o sufres un duplicado fraudulento de SIM (*SIM Swapping*), el atacante recibe tus SMS.
* **No protege frente a webs falsas:** Si entras por error en una página de *phishing*, los estafadores te piden ese código SMS en tiempo real y lo introducen ellos en la web real.

### 2. Aplicaciones de autenticación (*Authenticator*) — Muy recomendable
Son aplicaciones gratuitas que instalas en tu teléfono y que generan códigos temporales de 6 dígitos que cambian cada **30 segundos**.
* **Por qué son mucho más seguras que el SMS:** Los códigos se calculan matemáticamente dentro de tu teléfono **sin viajar por la red telefónica y sin necesidad de cobertura ni Internet**. Nadie puede interceptarlos mediante un duplicado de SIM.

### 3. Notificaciones *Push* con confirmación de número
Cuando inicias sesión desde un ordenador, te salta una ventana en tu móvil preguntando *"¿Eres tú quien intenta entrar?"* y te pide pulsar en tu pantalla el mismo número de dos cifras que ves en el ordenador.

### 4. *Passkeys* (Llaves de acceso) — El estándar más seguro y cómodo
Sustituyen por completo a las contraseñas. Tu móvil o PC guarda una llave criptográfica en su chip interno y solo te pide confirmar con tu **huella dactilar, rostro o PIN del dispositivo**. Además, son **inmunes al phishing**, porque el teléfono comprueba que la dirección web sea la auténtica antes de responder.

---

## Qué aplicación autenticadora elegir

Existen varias aplicaciones gratuitas y fiables; estas son las más recomendables hoy:

* **Google Authenticator:** Muy sencilla, ligera y compatible con prácticamente cualquier web. Permite sincronizar los códigos con tu cuenta de Google para no perderlos si cambias de móvil.
* **Microsoft Authenticator:** Muy completa y cómoda, especialmente si usas cuentas de Outlook/Hotmail, Windows o Microsoft 365 (permite aprobar inicios de sesión con un toque sin tener que teclear los 6 dígitos).
* **Ente Auth o 2FAS:** Alternativas gratuitas y de código abierto muy valoradas en ciberseguridad porque cifran tus códigos de extremo a extremo y no te atan a un único ecosistema.

---

## Tutorial paso a paso: cómo configurar una app Authenticator

El proceso es casi idéntico en cualquier página web (Gmail, Outlook, Amazon, Facebook, Instagram, PayPal, etc.) y se hace una sola vez por cuenta.

### Paso 1: Instala la aplicación en tu móvil
1. Abre **Google Play Store** (Android) o **App Store** (iPhone).
2. Busca **Google Authenticator** (desarrollada por *Google LLC*) o **Microsoft Authenticator** (desarrollada por *Microsoft Corporation*) e instálala.
3. **Importante:** Al abrirla por primera vez, inicia sesión con tu cuenta o activa la **copia de seguridad en la nube** de la propia app. Así, si pierdes el teléfono o compras uno nuevo, recuperarás tus códigos al instante.

### Paso 2: Activa el 2FA en la cuenta que quieras proteger
*(Ejemplo práctico para tu cuenta de Google o de Microsoft desde el ordenador)*:

* **Si quieres proteger tu cuenta de Google (Gmail):**
  1. Entra en [https://google.com](https://google.com).
  2. Pulsa en **Verificación en dos pasos** y sigue los pasos iniciales.
  3. Baja hasta el apartado **Authenticator** (o *Aplicación de autenticación*) y pulsa **Configurar autenticación**.
  4. Aparecerá en la pantalla del ordenador un **código QR**.

* **Si quieres proteger tu cuenta de Microsoft (Outlook / Hotmail):**
  1. Entra en [https://microsoft.com](https://microsoft.com) y pulsa en **Administrar cómo inicio sesión** (o *Opciones de seguridad avanzadas*).
  2. Elige **Agregar una nueva forma de iniciar sesión o verificar** → **Usar una aplicación**.
  3. Te mostrará en pantalla un **código QR** para vincularla.

### Paso 3: Escanea el código QR con tu teléfono
1. Abre **Google Authenticator** o **Microsoft Authenticator** en tu móvil.
2. Pulsa el botón **`+`** (Añadir cuenta) y selecciona **Escanear un código QR** (en Microsoft Authenticator elige *Cuenta personal* o *Cuenta profesional/educativa* según corresponda).
3. Apunta con la cámara del móvil al código QR de la pantalla de tu ordenador.
4. Verás que inmediatamente aparece una nueva línea en tu móvil con el nombre de tu cuenta y un **código de 6 cifras** junto a un relojito que cuenta atrás 30 segundos.
5. Escribe ese código de 6 cifras en el recuadro que te pide el ordenador para confirmar que funciona, ¡y listo!

> **Paso obligatorio para no quedarte fuera nunca:** Al terminar de activar el 2FA, todas las plataformas te ofrecen descargar o apuntar unos **códigos de respaldo (o códigos de recuperación) de un solo uso**. Guárdalos impresos en un cajón seguro en casa: son tu llave de emergencia si algún día pierdes el móvil y no tienes otro dispositivo a mano.
{: .prompt-warning }

---

## Por qué cuentas deberías empezar hoy mismo

No hace falta configurarlo en todas tus webs de golpe. Dedica 5 minutos a activar tu app *Authenticator* en estas **cuatro cuentas críticas**:

1. **Tu correo electrónico principal (Gmail, Outlook, iCloud, Proton):** Es la llave maestra con la que se recuperan las contraseñas de todos tus demás servicios.
2. **Tu cuenta de Apple ID o Google del móvil:** Protege tus fotos, contactos y el rastreo antirrobo del dispositivo.
3. **Tu gestor de contraseñas** (si utilizas Bitwarden, 1Password, etc.).
4. **Tus redes sociales y WhatsApp:** En WhatsApp, ve a *Ajustes > Cuenta > Verificación en dos pasos* y activa un **PIN de 6 dígitos** para blindar tu número frente a secuestros de cuenta.

> **Consejo extra:** Una vez tengas configurada tu app *Authenticator*, revisa los ajustes de seguridad de tu cuenta y **elimina el SMS como método de recuperación principal** siempre que la plataforma te lo permita, dejando únicamente la app autenticadora, tus códigos de respaldo o una **Passkey**.
{: .prompt-tip }
