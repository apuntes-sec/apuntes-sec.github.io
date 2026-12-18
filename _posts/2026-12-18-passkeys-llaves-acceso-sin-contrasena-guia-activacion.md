---
title: "Passkeys (llaves de acceso sin contraseña): qué son y cómo activarlas en Google, Apple y Microsoft"
date: 2026-12-18 19:35:00 +0100
categories: [Divulgación y Guías, Seguridad de Cuentas]
tags: [passkeys, contraseñas, privacidad, phishing, android, iphone]
image:
  path: /assets/img/portada-passkeys-llaves-acceso-sin-contrasena.jpg
  alt: Teléfono móvil y ordenador portátil sobre un escritorio protegidos por un escudo digital azul y una llave criptográfica
---

Durante décadas hemos confiado la seguridad de nuestras cuentas digitales a combinaciones de letras, números y símbolos que debemos memorizar o apuntar. El problema es que cualquier contraseña —por compleja que sea— puede filtrarse en una brecha de datos o ser robada mediante una página web falsa (*phishing*).

Para resolver este fallo estructural, los principales gigantes tecnológicos han impulsado las **Passkeys** (o *llaves de acceso*), un estándar abierto que sustituye las contraseñas tradicionales por verificación biométrica o PIN local en tus propios dispositivos.

## Cómo funciona una Passkey sin que tengas que recordar nada

A diferencia de una contraseña clásica que viaja por internet cada vez que inicias sesión, una Passkey se basa en **criptografía de clave pública** (estándar FIDO2 / WebAuthn) y divide la seguridad en dos piezas matemáticas:

1. **Clave pública:** Se guarda en los servidores del servicio (por ejemplo, en Google o Microsoft). Si unos ciberdelincuentes roban esa base de datos, esa clave por sí sola no sirve para entrar en tu cuenta.
2. **Clave privada:** Permanece cifrada dentro del chip de seguridad de tu teléfono, ordenador o gestor de contraseñas. **Nunca sale de tu dispositivo ni se envía por la red.**

Cuando vas a iniciar sesión, el servicio envía un reto matemático que solo tu dispositivo puede firmar tras confirmar tu identidad mediante **huella dactilar, reconocimiento facial (Face ID / Windows Hello) o el PIN de desbloqueo** del equipo.

> **Inmunes al phishing clásico:** Una Passkey está vinculada criptográficamente al dominio real de la web donde se creó. Si recibes un enlace fraudulento que imita a tu banco o a tu correo electrónico, tu móvil o navegador se negará automáticamente a firmar el acceso porque la dirección web no coincide.
{: .prompt-info }

| Característica | Contraseña + SMS | Passkey (Llave de acceso) |
| :--- | :--- | :--- |
| **¿Se puede adivinar o filtrar?** | Sí, en brechas de bases de datos o ataques de fuerza bruta. | No: no existe ningún texto secreto que el servidor almacene. |
| **Resistencia al *phishing*** | Vulnerable si introduces tus claves en una web clonada. | Total: el dispositivo verifica el dominio oficial antes de firmar. |
| **Comodidad de uso** | Requiere escribir claves largas y esperar códigos por SMS. | Un solo toque con huella o reconocimiento facial en 2 segundos. |

## Cómo activar las Passkeys paso a paso en tus cuentas principales

No necesitas cambiar todos tus servicios de golpe. Lo más recomendable es empezar blindando tus tres cuentas raíz (el correo principal y los ecosistemas de tu móvil y ordenador):

### 1. En tu cuenta de Google (Gmail, YouTube, Drive)
1. Entra en la gestión de tu cuenta (`https://google.com`) e inicia sesión.
2. En el menú lateral izquierdo, selecciona **Seguridad**.
3. Dentro del bloque *Cómo inicias sesión en Google*, pulsa en **Llaves de acceso y contraseñas**.
4. Haz clic en **Crear una llave de acceso** y confirma con la huella, el rostro o el PIN de tu dispositivo.
5. *(Opcional recomendado)*: En el mismo menú de seguridad, activa la opción **Omitir contraseña siempre que sea posible** para que Google priorice tu Passkey frente a la contraseña antigua.

### 2. En tu cuenta de Apple (iPhone, iPad y Mac)
En dispositivos Apple con iOS 16, iPadOS 16 o macOS Ventura y versiones posteriores, las Passkeys vienen activadas por defecto y se sincronizan de forma cifrada de extremo a extremo mediante el **Llavero de iCloud**:

1. Asegúrate de tener activa la autenticación de doble factor en *Ajustes > [Tu nombre] > Inicio de sesión y seguridad*.
2. Comprueba en *Ajustes > [Tu nombre] > iCloud > Contraseñas y llavero* que la sincronización esté encendida.
3. A partir de ese momento, cuando entres en una web o app compatible desde Safari o tu iPhone, el sistema te ofrecerá guardar una Passkey con Face ID o Touch ID sin tener que configurar nada adicional.

### 3. En tu cuenta de Microsoft (Outlook, OneDrive, Windows)
1. Accede al panel de tu cuenta (`https://microsoft.com`) con tu usuario.
2. Dirígete a la pestaña **Seguridad** y entra en **Opciones de seguridad avanzadas**.
3. Pulsa en **Agregar una nueva forma de iniciar sesión o verificar** y elige **Usar un dispositivo Windows, iPhone, iPad o Android (Passkey)**.
4. Sigue el asistente para registrar el sensor biométrico o PIN de Windows Hello de tu ordenador o escanea el código QR con tu teléfono móvil.

## ¿Qué ocurre si pierdo el móvil o cambio de ordenador?

Es el miedo más habitual antes de dar el paso, pero las Passkeys modernas están diseñadas para sobrevivir a la pérdida de un dispositivo:

* **Sincronización en nube cifrada:** Tanto el Llavero de iCloud (Apple) como el Gestor de Contraseñas de Google o gestores independientes (Bitwarden, KeePassXC, 1Password) sincronizan tus llaves de acceso de forma cifrada entre todos tus dispositivos vinculados.
* **Acceso cruzado mediante QR:** Si estás frente a un ordenador nuevo y tu Passkey está en tu teléfono móvil, puedes elegir *Usar otro dispositivo*, escanear un código QR en pantalla y autorizar el inicio de sesión por Bluetooth de proximidad.

> Antes de activar Passkeys o eliminar métodos antiguos de acceso, asegúrate de tener a buen recaudo tus métodos de respaldo offline. Puedes apoyarte en nuestra [ficha imprimible de recuperación 2FA](/posts/ficha-recuperacion-2fa-offline-imprimible/) para guardar tus códigos de emergencia fuera de internet.
{: .prompt-tip }

Si tienes dudas sobre cómo configurar la seguridad de tus cuentas o sospechas que alguien ha intentado acceder a tu correo, recuerda que puedes contactar de forma gratuita y confidencial con la **Línea de Ayuda en Ciberseguridad de INCIBE llamando al 017**.
