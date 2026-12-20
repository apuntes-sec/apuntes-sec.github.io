---
title: "Protocolo de Rescate Digital (Parte 1): Cómo preparar tu respaldo 2FA antes de perder o reparar el móvil"
date: 2026-12-16 23:30:00 +0100
categories: [Divulgación y Guías, Privacidad e Identidad]
download_file: ficha-recuperacion-2fa.zip
download_sha256: 3a9ba1af29808d348b223f1bc0040577983e2440da62196e265c0ad5ca7a39e6

tags: [2fa, autenticacion, copias de seguridad, privacidad, emergencias, hardening]
image: /assets/img/portada-respaldo-frio-ficha-2fa.jpg
pin: false
---

La verificación en dos pasos (2FA) es una de las barreras más eficaces para proteger nuestras cuentas principales (correo electrónico, banca online, almacenamiento en la nube o repositorios de código). Sin embargo, también introduce un **punto único de fallo** que muchos usuarios descubren demasiado tarde: **¿qué ocurre si tu teléfono se rompe, te lo roban o tienes que enviarlo al servicio técnico (SAT)?**

Cuando el dispositivo que genera los códigos temporales desaparece, la seguridad que nos protegía puede convertirse en un muro infranqueable. La solución no es rebajar nuestra seguridad, sino **convertir el pánico en procedimiento** mediante un respaldo físico en frío (*Cold Storage*).

---

## 1. La trampa del «huevo y la gallina» en la nube

Muchos usuarios confían ciegamente en la sincronización en la nube de aplicaciones como Google Authenticator o Microsoft Authenticator. El problema técnico es evidente: si formateas tu teléfono o compras uno nuevo, **para descargar tu copia de seguridad de la nube primero debes iniciar sesión en tu cuenta principal**, la cual te pedirá precisamente un código 2FA que está atrapado dentro de esa misma nube.

A esto se suman otros errores habituales al preparar un dispositivo para reparación o sustitución:

* **Fotografiar el QR de exportación sin cifrar:** Cuando apps como Google Authenticator generan un QR de transferencia (`otpauth-migration://`), codifican todas tus semillas secretas en texto plano. Si sacas una foto con otro móvil y la envías por mensajería o se sube automáticamente a la nube (Google Fotos, iCloud), acabas de exponer tus llaves maestras a terceros.
* **Olvidar el PIN de la SIM y el PUK:** De nada sirve tener el SMS como método alternativo si, al introducir tu tarjeta SIM en un teléfono de sustitución, bloqueas la tarjeta por no recordar el PIN y no tienes a mano los 8 dígitos del PUK.
* **Perder el acceso a cuentas cifradas de extremo a extremo:** Servicios como **Proton** protegen el contenido de tus correos con una **Frase de Recuperación de 12 palabras**. Si restableces la contraseña sin esas palabras o sin tu clave de recuperación, recuperarás la dirección de correo (`usuario@ejemplo.com`), pero perderás el descifrado de todo tu historial anterior.

> **Advertencia sobre copias digitales:** Si guardas una fotografía del código QR de exportación en una memoria USB, hazlo siempre dentro de un contenedor cifrado (como un volumen **VeraCrypt** o un archivo `.7z` con cifrado **AES-256** y contraseña robusta).
{: .prompt-warning }

---

## 2. Protocolo previo antes de entregar un móvil a reparar (SAT)

Si vas a llevar tu teléfono a un servicio técnico o vas a formatearlo, ejecuta esta lista de comprobación antes de borrar nada:

1. **Descarga los códigos de recuperación de un solo uso:** Entra en los ajustes de seguridad de tus cuentas críticas (Google, Proton, GitHub, Amazon) y descarga los códigos de respaldo de 8-10 dígitos.
2. **Exporta tus semillas TOTP de forma segura:** Si exportas el QR desde tu app Authenticator, hazle una fotografía utilizando una cámara sin conexión o la webcam local de tu ordenador.
3. **Anota los identificadores del terminal:** Marca `*#06#` en el teclado de llamadas y guarda los números **IMEI 1 e IMEI 2** junto con el número de serie.
4. **Cierra sesiones y borra rastros:** Elimina cualquier captura temporal de tu galería y de la papelera antes de restablecer el teléfono a valores de fábrica.

---

## 3. Herramienta: Generador Offline de Ficha Maestra de Recuperación

Para centralizar toda esta información sin depender de servicios externos, hemos diseñado una **Ficha Maestra de Recuperación (Cold Storage)** lista para imprimir en una sola hoja A4 y guardar en una carpeta física bajo llave.

### Características de privacidad (*Zero-Knowledge* local)

* **100 % Offline:** Es un archivo HTML autocontenido con JavaScript puro que se ejecuta exclusivamente en la memoria RAM de tu navegador. Ningún dato, contraseña ni imagen QR se envía por Internet ni se almacena en caché o cookies.
* **Pegado inteligente:** Si copias tu lista de códigos de respaldo o tu frase semilla de 12 palabras y la pegas en la primera casilla, el formulario reparte cada elemento automáticamente en su hueco correspondiente.
* **Carga local de código QR:** Permite incrustar la imagen de tu QR de exportación directamente en el recuadro de impresión.
* **Datos de dispositivo y dependencias:** Incluye apartados para el PIN de pantalla, PIN/PUK de la SIM, IMEI y un bloque final para anotar qué entidades bancarias, organismos oficiales (Cl@ve, Agencia Tributaria) o dominios dependen de esa cuenta.

> **Herramienta gratuita y 100 % offline:** Descarga el generador interactivo, descomprímelo, ábrelo en tu navegador (incluso desconectando Internet), rellena tus datos e imprime tu ficha en papel:
> 👉 [Descargar Generador de Ficha Maestra de Recuperación (.zip)](/assets/downloads/ficha-recuperacion-2fa.zip)
{: .prompt-tip }

<details>
  <summary><small>Verificación técnica (SHA-256) — opcional</small></summary>
  <p><small>Si deseas comprobar que el archivo no ha sido alterado antes de abrirlo offline, su suma de verificación SHA-256 es:</small></p>
  <code>8718eae805ff9e71c218d37caae596e34fe1afc49dc63baaa89c9bbf29075722</code>
</details>

---

## 4. Cómo custodiar la ficha una vez impresa

* **Custodia física:** Guárdala en un sobre cerrado dentro de una carpeta bajo llave o caja ignífuga en tu domicilio. Nunca la dejes a la vista ni la fotografíes con el móvil.
* **Usa pistas mnemotécnicas si lo prefieres:** Si te preocupa anotar la contraseña maestra completa en papel, escribe una pista que solo tú puedas reconstruir o guarda únicamente las claves de recuperación y los códigos 2FA, manteniendo la contraseña en tu gestor local (como **KeePassXC**).
* **Carpeta de incidentes:** En la [segunda parte de esta serie](/posts/protocolo-rescate-digital-robo-movil-suplantacion/) vemos cómo utilizar esta misma carpeta física para adjuntar denuncias policiales y activar alertas preventivas en organismos públicos y ficheros financieros en España en caso de robo o suplantación de identidad.
