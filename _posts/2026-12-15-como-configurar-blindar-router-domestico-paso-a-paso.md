---
title: "El router de tu casa (Parte 2): cómo entrar y blindarlo en 10 minutos paso a paso"
date: 2026-12-15 00:15:00 +0100
categories: [Hogar Conectado, Seguridad en el Router]
tags: [router, wifi, wpa3, wps, upnp, contraseñas, seguridad hogar]
image:
  path: /assets/img/portada-router-configuracion.jpg
  alt: Ordenador portátil junto a un router doméstico mostrando ajustes de seguridad activados
---

En la primera entrega de esta serie vimos cómo funciona la red de tu vivienda: la diferencia entre Internet y tu red local, qué son las direcciones IP y cómo hacen de escudo el NAT y el cortafuegos.

Ahora toca pasar a la acción. No necesitas ser informático ni tocar configuraciones complicadas para proteger el router de tu operadora: siguiendo estos **6 pasos sencillos** dejarás tu conexión doméstica blindada en menos de diez minutos.

---

## Paso 1: Cómo entrar al panel de configuración de tu router

Para cambiar los ajustes del router tienes que entrar en su página interna de administración (solo funciona si estás conectado al Wi-Fi o por cable dentro de tu propia casa):

1.  **Mira la pegatina de abajo o detrás del router:** Ahí vienen impresos tres datos clave:
    *   La **dirección web de acceso** (habitualmente `http://192.168.1.1` o `http://192.168.0.1`).
    *   El **usuario** de administrador (suele ser `admin` o `1234`).
    *   La **contraseña de acceso al router** (ojo: no la confundas con la clave del Wi-Fi, aunque en algunos modelos recientes ambas vengan en la misma pegatina).
2.  Abre un navegador en tu ordenador o móvil (Chrome, Firefox, Edge o Safari), escribe `192.168.1.1` en la barra de direcciones y pulsa **Enter**.
3.  Introduce el usuario y la contraseña de la pegatina para entrar.

*(Nota: Si utilizas la app oficial de tu operadora como **Smart WiFi** de Movistar/O2, **Mi Vodafone**, **Mi Orange** o **Mi Digi**, muchos de estos cambios también puedes hacerlos directamente desde el móvil sin entrar en la web interna).*

---

## Paso 2: Cambia la contraseña de administración del router

Es el ajuste más importante. Muchos routers vienen con contraseñas predecibles o calculables a partir del modelo del aparato. Si un programa malicioso dentro de casa (como vimos con las Smart TV o TV Box) intenta entrar al router, lo primero que probará es la clave de fábrica.

*   Ve al apartado **Administración / Sistema / Gestión del dispositivo** (*Management* o *System Tools*).
*   Busca **Cambiar contraseña de administrador** (*Change Password*).
*   Pon una clave larga y distinta de la contraseña del Wi-Fi, y apúntala en tu gestor de contraseñas o en una libreta en casa (si algún día la olvidas, siempre puedes pulsar el botón físico *Reset* del router con un palillo para volver a la de fábrica).

---

## Paso 3: Pon una contraseña Wi-Fi fuerte y activa el cifrado WPA2 / WPA3

Entra en el menú **Wi-Fi / Red inalámbrica / Seguridad** (*Wireless Security*) y revisa estos dos puntos:

*   **Tipo de cifrado (*Security Mode*):** Selecciona **WPA2-PSK (AES)** o, si tu router es moderno y tus dispositivos lo soportan, **WPA3** (o el modo mixto **WPA2/WPA3**). Evita siempre modos antiguos como *WEP* o *TKIP*, que se pueden descifrar en segundos.
*   **Contraseña del Wi-Fi:** Cambia la clave que viene de fábrica por una frase larga de al menos 12–16 caracteres combinando letras, números y símbolos. *(Consejo: en muchos routers modernos puedes generar un código QR desde el menú para que tus visitas se conecten escaneándolo sin tener que dictarles la clave).*

---

## Paso 4: Desactiva el botón mágico WPS

El **WPS** (*Wi-Fi Protected Setup*) es esa función pensada para conectar impresoras o repetidores pulsando un botón físico en el router o introduciendo un PIN de 8 dígitos.

*   **Por qué es un riesgo:** El sistema por PIN tiene un fallo de diseño conocido que permite a un vecino con herramientas gratuitas averiguar tu clave Wi-Fi en pocas horas mediante fuerza bruta.
*   **Qué hacer:** Busca la opción **WPS** dentro de los ajustes de *Wi-Fi* y déjala **Desactivada (*Disabled*)**.

---

## Paso 5: Apaga el UPnP automático

Como vimos en la primera parte, el **UPnP** (*Universal Plug and Play*) permite que cualquier aparato o aplicación de tu casa abra puertos en el router hacia Internet de forma automática sin pedirte permiso.

*   Ve a **Configuración avanzada / Red / NAT / UPnP** y desactiva la casilla **Habilitar UPnP**.
*   Si en algún momento necesitas abrir un puerto concreto para una videoconsola o un programa específico, es mucho más seguro abrir únicamente ese puerto de forma manual que dejar la puerta automática abierta para todos los dispositivos.

---

## Paso 6: Revisa qué dispositivos hay conectados ahora mismo

Antes de cerrar el panel del router, entra en **Dispositivos conectados / Lista de clientes DHCP** (*Connected Devices* o *LAN Status*):

*   Comprueba uno por uno los aparatos que aparecen conectados por cable y por Wi-Fi.
*   Si ves algún dispositivo desconocido que no corresponde a ningún móvil, ordenador, tele o electrodoméstico de tu casa, **cambia la contraseña del Wi-Fi** (Paso 3) para expulsarlo al instante.

---

## Lista rápida de verificación del router

| Ajuste | Estado recomendado | Dónde suele estar en el menú |
| :--- | :---: | :--- |
| **Clave de administrador** | Cambiada (distinta a la del Wi-Fi) | *Administración / Sistema* |
| **Cifrado Wi-Fi** | **WPA2-AES** o **WPA2/WPA3** | *Wi-Fi / Seguridad inalámbrica* |
| **WPS** | **Desactivado** | *Wi-Fi / WPS* |
| **UPnP** | **Desactivado** | *Red / NAT / Avanzado* |
| **Lista de dispositivos** | Revisada sin intrusos | *Inicio / Red Local (LAN)* |

> **En la tercera y última entrega (Parte 3):** Veremos cómo llevar tu router al siguiente nivel creando una **Red de Invitados** para aislar tus aparatos inteligentes (Smart TV, cámaras, enchufes), bloqueando el acceso remoto desde Internet y cambiando los servidores **DNS** para navegar más rápido y bloquear webs maliciosas desde la raíz.
{: .prompt-tip }
