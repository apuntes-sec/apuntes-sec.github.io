---
title: "Cómo revisar y limpiar tu cuenta de Gmail por dentro: filtros ocultos, reenvíos y accesos POP/IMAP"
description: "Guía visual paso a paso para comprobar que nadie está leyendo tus correos en silencio tras un susto o robo de contraseña: revisa delegación, filtros y reenvíos en Gmail."
date: 2026-12-31 15:45:00 +0100
categories: [Divulgación y Guías, Privacidad e Identidad]
tags: [gmail, google, privacidad, seguridad, correo]
image:
  path: /assets/img/portada-auditoria-limpieza-gmail-filtros-reenvio.jpg
  alt: "Escritorio cálido de madera con un portátil mostrando una bandeja de correo limpia junto a un escudo digital azul translúcido"
---

Cuando alguien sufre un acceso no autorizado en su cuenta de Google —o simplemente sospecha que otra persona pudo entrar en su ordenador o móvil—, lo primero que suele hacer es cambiar la contraseña. Es el paso correcto, pero **no siempre es suficiente**.

En Gmail existen **tres puertas traseras silenciosas** que un intruso puede dejar configuradas en apenas diez segundos: el reenvío automático, los filtros ocultos y la delegación de cuenta. Si no las revisas, esa persona **seguirá recibiendo copia de tus correos bancarios y personales aunque hayas cambiado tu clave**.

En esta guía visual vamos a recorrer una por una esas pantallas (sin tecnicismos) para asegurarnos de que tu correo está completamente limpio.

> Si has sufrido un incidente reciente y necesitas recuperar el control de tu cuenta o generar un acta de pruebas para denunciar, utiliza nuestra herramienta offline en [Me han hackeado mi cuenta de Google: protocolo de primeros auxilios](/posts/cuenta-google-hackeada-protocolo-primeros-auxilios/).
{: .prompt-info }

---

## Paso 1: Entrar en la configuración completa de Gmail

Abre Gmail en el navegador de tu ordenador (`https://google.com`). En la esquina superior derecha verás el icono de una **rueda dentada (Configuración)** junto a tu foto o inicial. Pulsa sobre la rueda dentada y haz clic en el botón **Ver todos los ajustes**.

Se abrirá la pantalla principal de **Configuración**, que tiene varias pestañas en la parte superior (*General*, *Etiquetas*, *Recibidos*, *Cuentas e importación*, *Filtros y direcciones bloqueadas*, *Reenvío y correo POP/IMAP*...):

![Pantalla principal de Configuración completa de Gmail mostrando las pestañas superiores](/assets/img/gmail-limpieza-1.png)

No hace falta tocar nada en la pestaña *General*. Vamos a revisar directamente las **tres pestañas críticas de seguridad**.

---

## Paso 2: Comprobar «Cuentas e importación» (delegación de correo)

Haz clic en la cuarta pestaña superior: **Cuentas e importación**, y baja hasta el apartado llamado **Conceder acceso a tu cuenta**:

![Apartado Conceder acceso a tu cuenta dentro de Cuentas e importación en Gmail](/assets/img/gmail-limpieza-2.png)

Esta función permite que otro usuario de Gmail abra tu bandeja de entrada, lea tus mensajes y envíe correos en tu nombre sin necesidad de conocer tu contraseña.

* **Qué debes comprobar:** Si este bloque está limpio (como en la imagen, donde solo aparece la opción azul *Añadir otra cuenta*), nadie tiene delegación activa.
* **Qué hacer si ves una dirección desconocida:** Pulsa inmediatamente en **Eliminar** junto a ese correo para cortarle el acceso al instante.

---

## Paso 3: Revisar «Filtros y direcciones bloqueadas» (reglas trampa)

A continuación, haz clic en la quinta pestaña superior: **Filtros y direcciones bloqueadas**:

![Pestaña Filtros y direcciones bloqueadas mostrando el listado de reglas aplicadas a los correos entrantes](/assets/img/gmail-limpieza-3.png)

Los atacantes suelen crear un filtro invisible con dos objetivos muy concretos:
1. **Reenviar en silencio** todos los correos que contengan palabras como *"banco"*, *"factura"*, *"código"* o *"recuperación"* a una dirección externa.
2. **Borrar o archivar automáticamente** las alertas de seguridad que envía Google cuando detecta un inicio de sesión sospechoso, para que nunca te enteres.

* **Qué debes comprobar:** Si nunca has creado reglas tú mismo, la parte superior bajo *"Se aplican los siguientes filtros a todos los correos entrantes"* debe estar vacía.
* **Qué hacer si ves un filtro extraño:** Haz clic en **Eliminar** a la derecha de esa regla y revisa también las carpetas **Papelera** y **Spam** por si hubiera correos importantes ocultos allí.

---

## Paso 4: Auditar «Reenvío y correo POP/IMAP»

Por último, haz clic en la sexta pestaña superior: **Reenvío y correo POP/IMAP**:

![Pestaña Reenvío y correo POP/IMAP mostrando el estado del reenvío automático y los protocolos de descarga](/assets/img/gmail-limpieza-4.png)

Aquí debes revisar tres bloques de arriba abajo:

1. **Reenvío (arriba):** Si ves una dirección de correo ajena marcada con *"Reenviar una copia del correo entrante a..."*, despliega el menú y selecciona **Quitar dirección** (y marca **Inhabilitar reenvío**).
2. **Descarga de correo POP:** Asegúrate de que aparece **Estado: El correo POP está inhabilitado** (como en la captura), salvo que uses algún programa antiguo configurado expresamente para descargar correos por POP.
3. **Acceso IMAP:** Este protocolo permite conectar programas externos en el ordenador o móvil (como Mozilla Thunderbird, Apple Mail o Outlook) para sincronizar tu bandeja. Si solo lees tu correo desde la web de Gmail o la app oficial del móvil y no usas ningún programa externo, puedes desactivar el acceso IMAP para reducir vías de conexión innecesarias (recuerda pulsar **Guardar cambios** abajo del todo si modificas algo).

> Como comprobación final, baja hasta la esquina inferior derecha de la bandeja de entrada principal de Gmail y pulsa en **Detalles** (justo debajo de *"Última actividad de la cuenta"*): verás una ventana con las últimas conexiones recientes y un botón para **Cerrar todas las demás sesiones web de Gmail** con un solo clic.
{: .prompt-tip }

---

## Resumen de verificación rápida

Si has completado estos cuatro pasos:
* Nadie tiene delegación de acceso en **Cuentas e importación**.
* No existen reglas ocultas en **Filtros y direcciones bloqueadas**.
* El **Reenvío automático** está limpio y los accesos **POP/IMAP** ajustados a lo que realmente utilizas.

Con esta revisión de Gmail cerramos el bloque completo dedicado al ecosistema de Google, desde la prevención inicial hasta la limpieza profunda post-incidente.
