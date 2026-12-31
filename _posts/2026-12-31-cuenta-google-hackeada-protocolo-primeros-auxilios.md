---
title: "Me han hackeado mi cuenta de Google: protocolo de primeros auxilios para recuperarla paso a paso"
description: "Guía de emergencia ante el robo de una cuenta de Google: qué hacer en los primeros 5 minutos, cómo recuperarla, limpiar trampas ocultas en Gmail y recoger pruebas."
date: 2026-12-31 15:15:00 +0100
categories: [Divulgación y Guías, Privacidad e Identidad]
tags: [google, seguridad, recuperacion, incidentes, emergencias]
image:
  path: /assets/img/portada-cuenta-google-hackeada-primeros-auxilios.jpg
  alt: Escritorio cálido de madera con un portátil, un móvil y un escudo digital azul translúcido simbolizando rescate de emergencia
download_file: asistente-primeros-auxilios-cuenta-hackeada.zip
download_sha256: 8434cf928e79769c152244504858ab13227e37af11b4e6e6ae1f174ea9ce9acd
---

Descubrir que alguien ha entrado en tu cuenta de Google —o que te han cambiado la contraseña y te han dejado fuera— genera una sensación inmediata de bloqueo. Sin embargo, **los primeros minutos son decisivos**: actuar con calma y en el orden adecuado marca la diferencia entre recuperar el control en diez minutos o perder tus fotos, correos y accesos bancarios.

Esta guía está pensada como un **manual de primeros auxilios digitales** para cualquier persona. Te explicamos qué hacer paso a paso según tu situación y ponemos a tu disposición una herramienta gratuita y 100 % offline para guiarte durante la emergencia.

> Si aún no has sufrido ningún incidente y quieres blindar tu cuenta para evitar que esto ocurra, sigue nuestra trilogía preventiva: [Parte 1 (contraseñas y limpieza)](/posts/proteger-cuenta-google-paso-a-paso-parte-1/), [Parte 2 (Authenticator y llaves)](/posts/proteger-cuenta-google-paso-a-paso-parte-2/) y [Parte 3 (códigos de respaldo y legado)](/posts/proteger-cuenta-google-paso-a-paso-parte-3/).
{: .prompt-info }

---

## Regla de los primeros 5 minutos: qué NO debes hacer

Antes de tocar ningún ajuste, frena tres errores muy habituales que aprovechan los estafadores:

1. **No busques teléfonos de «soporte de Google» en Internet:** Google no tiene un teléfono gratuito de atención al público para recuperar cuentas. Los números que aparecen en anuncios o foros son estafas diseñadas para pedirte dinero o códigos de verificación.
2. **No respondas a mensajes privados de supuestos «expertos»:** En redes sociales abundan cuentas falsas que prometen «hackear de vuelta» tu perfil. Son fraudes secundarios.
3. **No intentes iniciar sesión desde un ordenador sospechoso:** Si sospechas que entraron porque descargaste un programa pirata o una extensión maliciosa en tu PC, realiza todo el proceso de rescate desde **tu teléfono móvil usando datos móviles** o desde otro equipo limpio.

---

## Paso 1: Identifica tu escenario y ejecuta el rescate

Dependiendo de hasta dónde haya llegado el intruso, debes seguir una de estas tres vías:

### Escenario A: Aún puedes entrar en tu cuenta
Si todavía tienes sesión abierta pero ves avisos de inicio de sesión desde otro país o correos enviados que tú no escribiste, actúa antes de que te expulsen:

1. Entra en `https://google.com`, ve a **Seguridad e inicio de sesión → Contraseña** y pon una clave nueva y exclusiva de al menos 14 caracteres.
2. Baja hasta **Tus dispositivos → Gestionar todos los dispositivos** y pulsa **Cerrar sesión** en todos los equipos que no sean el que tienes delante.
3. Revisa que no hayan cambiado tu **Teléfono de recuperación** ni añadido un **Correo de recuperación** desconocido.
4. Entra en **Aplicaciones vinculadas** y revoca cualquier permiso sospechoso.

### Escenario B: Han cambiado tu contraseña, pero conservas tu móvil o códigos de respaldo
Si al intentar entrar te dice que la contraseña se cambió hace poco:

1. Abre el navegador en **un ordenador o teléfono donde ya hubieras iniciado sesión antes** y conectado al **Wi-Fi habitual de tu casa** (Google comprueba tanto el dispositivo como tu red conocida para confiar en ti).
2. Entra en `https://google.com`, escribe tu correo y pulsa **¿Has olvidado tu contraseña?**.
3. Cuando te pida la contraseña nueva, pulsa en **Probar otro método** hasta que te ofrezca verificar tu identidad con un aviso en tu móvil, tu aplicación **Authenticator** o uno de tus **códigos de respaldo de 8 dígitos** (los que preparamos en el [Protocolo de Rescate Digital](/posts/protocolo-rescate-digital-ficha-recuperacion-2fa/)).

### Escenario C: Bloqueo total (han cambiado contraseña, teléfono y correo)
Si el atacante ha cambiado todos tus datos de recuperación:

* **Comprueba si has sufrido un duplicado de SIM (*SIM Swapping*):** Si tu móvil se ha quedado de repente sin cobertura («Sin servicio»), llama inmediatamente a tu operadora desde otro teléfono para bloquear la SIM fraudulenta y recuperar tu línea.
* **No satures el formulario:** Realiza un intento cuidadoso desde tu ordenador y Wi-Fi habituales pulsando **Probar otro método**. Si el sistema bloquea temporalmente las pruebas por exceso de intentos, espera entre **48 y 72 horas** antes de volver a intentarlo.
* **Si tenías un canal de YouTube vinculado:** Contacta con el equipo oficial de soporte para creadores (`@TeamYouTube` en X/Twitter) indicando el secuestro del canal; disponen de un formulario específico de verificación.

---

## Paso 2: Limpieza profunda tras recuperar el control (las trampas ocultas)

Muchos usuarios recuperan su cuenta, cambian la contraseña y creen que el peligro ha pasado. Sin embargo, los atacantes suelen dejar **puertas traseras ocultas dentro de Gmail** para seguir recibiendo copia de tus correos:

1. **Revisa el reenvío automático en Gmail:** Abre Gmail desde un ordenador, pulsa el icono de la rueda dentada (arriba a la derecha) → **Ver todos los ajustes** → pestaña **Reenvío y correo POP/IMAP**. Si ves una dirección desconocida configurada en *Reenviar una copia del correo entrante*, elimínala al instante.
2. **Comprueba los filtros ocultos:** En esa misma pantalla de ajustes de Gmail, entra en la pestaña **Filtros y direcciones bloqueadas**. Borra cualquier regla que reenvíe mensajes o que mande directamente a la papelera los correos de tu banco o de Google.
3. **Regenera tus códigos de respaldo:** Entra en **Verificación en dos pasos → Códigos de verificación alternativos** y pulsa el icono de recarga (`↻`) para anular los 10 códigos antiguos y generar una lista nueva en papel.

---

## Paso 3: Contención externa y denuncia en España

Si tu cuenta de Google estaba vinculada a tu banco, tarjetas o identificaciones oficiales, protege también tu entorno externo:

* **Banca y tarjetas:** Llama al teléfono de emergencias de tu banco para bloquear temporalmente la banca online y revisar movimientos recientes.
* **Organismos públicos:** Comprueba el estado de tus credenciales de **Cl@ve** y notificaciones electrónicas.
* **Denuncia y asesoramiento:** Acude a una comisaría de la **Policía Nacional** o puesto de la **Guardia Civil** llevando impresa tu Acta de Evidencias y las capturas de los avisos recibidos. Puedes consultar previamente con el teléfono gratuito **017 de INCIBE**. Para más detalles sobre los trámites legales en España, consulta nuestra guía [Protocolo de Rescate Digital (Parte 2): Qué hacer ante el robo del móvil o suplantación de identidad](/posts/protocolo-rescate-digital-robo-movil-suplantacion-espana/).

> Todas las utilidades interactivas publicadas en este blog funcionan **100 % en local en tu navegador (*zero-knowledge*)**, sin dependencias externas, sin telemetría y con verificación criptográfica SHA-256.
{: .prompt-info }

---

## Utilidad Offline #51: Asistente de Primeros Auxilios ante Cuenta Hackeada

Para ayudarte a mantener la calma durante una emergencia y generar un acta ordenada con las pruebas del incidente, he creado la **Utilidad Offline #51**: un asistente interactivo que te guía paso a paso según tu escenario (acceso parcial, expulsión o bloqueo total) e incluye un generador imprimible de **Acta de Evidencias** para denuncia policial.

* [Descargar Utilidad Offline #51 — asistente-primeros-auxilios-cuenta-hackeada.zip](/assets/downloads/asistente-primeros-auxilios-cuenta-hackeada.zip)

<details>
<summary>Verificación criptográfica (SHA-256)</summary>

Comprueba la integridad del paquete descargado verificando su huella SHA-256 antes de abrir el archivo HTML en tu navegador:

```text
Archivo: asistente-primeros-auxilios-cuenta-hackeada.zip
SHA-256: 8434cf928e79769c152244504858ab13227e37af11b4e6e6ae1f174ea9ce9acd
```

En Linux o macOS ejecuta `sha256sum asistente-primeros-auxilios-cuenta-hackeada.zip` y en Windows PowerShell utiliza `Get-FileHash asistente-primeros-auxilios-cuenta-hackeada.zip -Algorithm SHA256`.

</details>
