---
title: "Cómo proteger tu cuenta de Google paso a paso (Parte 2): verificación en dos pasos, Authenticator y llaves de acceso"
description: "Aprende clic a clic a activar la verificación en dos pasos en Google, configurar una app Authenticator, crear una llave de acceso y eliminar el SMS."
date: 2026-12-31 12:45:00 +0100
categories: [Divulgación y Guías, Privacidad e Identidad]
tags: [google, 2fa, authenticator, passkeys, seguridad]
image:
  path: /assets/img/portada-guia-seguridad-cuenta-google-parte-2.jpg
  alt: "Escritorio cálido de madera con un ordenador y un móvil conectados por un escudo digital azul translúcido"
---

En la [primera parte de esta guía](/posts/proteger-cuenta-google-paso-a-paso-parte-1/) revisamos tu contraseña principal, las vías de rescate y los dispositivos conectados. Sin embargo, hoy en día **una contraseña por sí sola ya no basta**: si alguien la adivina o la filtra en otra web, podría entrar en tu correo.

En esta **Parte 2** vamos a colocar el segundo candado en tu cuenta de Google: la **verificación en dos pasos**. Te explicamos clic a clic cómo funciona, cómo configurar una aplicación de códigos temporales y cómo dejar de depender de los mensajes SMS.

> Si aún no has revisado tu contraseña ni cerrado sesiones antiguas, te recomendamos completar primero la [Parte 1 de esta serie](/posts/proteger-cuenta-google-paso-a-paso-parte-1/). En la **Parte 3** prepararemos tus códigos de respaldo en papel por si algún día pierdes el móvil.
{: .prompt-info }

## Paso 1: Entrar en Verificación en dos pasos

Abre `https://google.com`, entra en **Seguridad e inicio de sesión** (en el menú izquierdo) y haz clic en **Verificación en dos pasos**. Tras confirmar tu contraseña, verás el panel central donde Google agrupa todos tus métodos de protección adicionales:

![Panel principal de Verificación en dos pasos mostrando los cinco métodos disponibles en Segundos pasos](/assets/img/google-p11-11.png)

Fíjate en la lista bajo el título **Segundos pasos**. Aquí tienes cinco opciones diferentes, pero **no todas ofrecen la misma seguridad**. Vamos a configurar las más fuertes y a retirar las más débiles.

---

## Paso 2: Configurar una aplicación Authenticator (códigos temporales)

La forma más fiable y universal de proteger tu cuenta es usar una aplicación de autenticación en tu móvil (como **Google Authenticator**, **Aegis**, **Ente Auth** o **2FAS**). Estas aplicaciones generan un código numérico de 6 dígitos que cambia cada 30 segundos y **funcionan incluso sin cobertura ni conexión a Internet**.

En la pantalla anterior, haz clic en **Authenticator**:

![Pantalla de Aplicación Authenticator mostrando el autenticador vinculado y la opción para cambiar de teléfono](/assets/img/google-p12-12.png)

1. Si aún no tienes ninguna configurada, pulsa en **+ Configurar aplicación Authenticator** (si ya tenías una y quieres pasarla a otro móvil, pulsa en **Cambiar aplicación de autenticación**).
2. Google mostrará en pantalla un **código QR cuadrado**. Abre la app de autenticación en tu móvil, pulsa el botón `+` para escanear ese código con la cámara y escribe los 6 dígitos que aparezcan en tu teléfono para confirmar.

> Nunca hagas capturas de pantalla ni envíes por WhatsApp el código QR que te muestra Google al configurar Authenticator: cualquier persona que vea esa imagen podría duplicar tus códigos temporales.
{: .prompt-warning }

---

## Paso 3: Revisar las Llaves de acceso (Passkeys) y Mensajes de Google

Volvemos atrás a la pantalla de **Verificación en dos pasos** y entramos en la primera opción: **Llaves de acceso y llaves de seguridad**:

![Pantalla de Llaves de acceso y llaves de seguridad mostrando los dispositivos autorizados con huella o bloqueo de pantalla](/assets/img/google-p13-13.png)

Las **llaves de acceso** (o *Passkeys*) te permiten iniciar sesión usando directamente la huella dactilar, el reconocimiento facial o el PIN de desbloqueo de tu propio teléfono u ordenador. Es un sistema imposible de engañar mediante páginas falsas (*phishing*). Si pulsas en **+ Crear llave de acceso** desde un dispositivo compatible, quedará guardada en ese equipo.

Por otro lado, si entras en **Notificación de Google** (la segunda opción de *Segundos pasos*), verás en qué teléfonos recibes los avisos emergentes en pantalla (*"¿Estás intentando iniciar sesión?"*):

![Pantalla de Mensajes de Google mostrando el teléfono autorizado para recibir avisos de inicio de sesión](/assets/img/google-p14-14.png)

Este aviso es cómodo, pero recuerda que solo llegará si ese teléfono tiene conexión a Internet en ese momento.

---

## Paso 4: El paso clave que casi todos olvidan: quitar el SMS

Cuando activas por primera vez la verificación en dos pasos, Google suele dejar marcado tu **Número de teléfono** para enviarte códigos por mensaje SMS o llamada. El problema es que los mensajes SMS son el punto más débil: si un estafador consigue duplicar tu tarjeta SIM (*SIM Swapping*) o te roban el móvil y ven la vista previa del mensaje en la pantalla bloqueada, podría interceptar ese código.

Una vez que ya tienes funcionando **Authenticator** (y tu llave de acceso), vuelve atrás y entra en **Número de teléfono** (dentro de *Segundos pasos*):

![Pantalla de Teléfonos de verificación en dos pasos mostrando el icono de la papelera para eliminar el número](/assets/img/google-p15-15.png)

Pulsa en el **icono de la papelera** situado a la derecha de tu número para eliminarlo como método de verificación en dos pasos.

> Quitar tu número de esta pantalla **no borra tu Teléfono de recuperación** (el que revisamos en la Parte 1). Tu número seguirá guardado únicamente como vía de rescate por si olvidas la contraseña, pero ya no podrá usarse para saltarse tu segundo factor de seguridad.
{: .prompt-tip }

---

## Resumen de lo que has logrado en esta Parte 2

Con estos ajustes completados, tu cuenta de Google ahora cuenta con:
* Un generador de códigos temporales offline (**Authenticator**) inmunes a los cortes de red y al duplicado de tarjeta SIM.
* Configuradas tus **llaves de acceso** y revisados los teléfonos que reciben notificaciones.
* Eliminado el envío de códigos por **SMS** como puerta de entrada secundaria.

En la **Parte 3** (el cierre de esta trilogía) veremos cómo descargar y custodiar tus **10 códigos de respaldo en papel** para no quedarte nunca fuera de tu cuenta si pierdes o se te rompe el teléfono móvil.
