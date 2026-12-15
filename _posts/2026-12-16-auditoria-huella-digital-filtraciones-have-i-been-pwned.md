---
title: "Auditoría de huella digital: cómo comprobar si tus datos se han filtrado y limpiar cuentas antiguas"
date: 2026-12-16 00:10:00 +0100
categories: [Protección Personal, Privacidad Digital]
tags: [privacidad, contraseñas, incibe, estafas]
image:
  path: /assets/img/portada-auditoria-huella-digital-filtraciones.jpg
  alt: Ordenador portátil sobre un escritorio cálido con una lupa digital y un escudo azul analizando la privacidad de una cuenta de correo
---

Cada semana alguna tienda online, foro o servicio digital sufre una brecha de seguridad y acaba publicando millones de correos electrónicos y contraseñas en Internet. Aunque tú no hayas hecho nada mal, tus datos pueden estar circulando por listas de ciberdelincuentes sin que lo sepas.

Hacer una **auditoría de huella digital** te permite averiguar en menos de dos minutos si tu correo o tus claves han quedado expuestas y cerrar cuentas olvidadas que siguen siendo una puerta abierta a tus datos personales.

---

## 1. Qué ocurre exactamente cuando se filtra tu correo

Cuando una empresa sufre un robo de datos, esa información suele acabar en bases de datos que los atacantes utilizan para dos cosas:

* **Ataques de relleno de credenciales (*Credential Stuffing*):** Prueban tu correo y contraseña filtrados en decenas de servicios distintos (bancos, tiendas, redes sociales) confiando en que uses la misma clave en varios sitios.
* **Correos de engaño personalizados (*Phishing*):** Si saben que tenías cuenta en una tienda concreta, te envían un correo falso haciéndose pasar por esa empresa para pedirte datos bancarios.

> **Nunca pagues ni des datos para comprobar una filtración:** Existen webs fraudulentas que prometen revisar tus contraseñas pidiéndote que escribas tu clave real. **Jamás introduzcas tus contraseñas** en ningún buscador de filtraciones; solo debes comprobar tu dirección de correo electrónico.
{: .prompt-danger }

---

## 2. Cómo comprobar tus cuentas con Have I Been Pwned

La herramienta de referencia mundial, gratuita y auditada por expertos en ciberseguridad, es **[Have I Been Pwned](https://haveibeenpwned.com/)**. No almacena tus búsquedas y te indica exactamente qué servicio sufrió el fallo y qué datos quedaron expuestos.

1. Entra en [haveibeenpwned.com](https://haveibeenpwned.com/) desde tu navegador.
2. Escribe tu dirección de correo electrónico principal en el cuadro central y pulsa el botón **pwned?**.
3. Revisa el resultado en pantalla:
   * **Pantalla verde (*Good news — no pwnage found*):** Tu correo no aparece en ninguna filtración pública conocida.
   * **Pantalla roja (*Oh no — pwned!*):** Tu dirección figura en una o varias brechas. Justo debajo verás el listado con el nombre de cada empresa afectada, la fecha del incidente y qué datos se filtraron (correo, contraseña, teléfono o dirección postal).

![Resultado de comprobación de filtraciones en Have I Been Pwned](/assets/img/captura-have-i-been-pwned.jpg)

---

## 3. Plan de acción según lo que aparezca filtrado

No todas las filtraciones tienen la misma gravedad. Sigue esta tabla para actuar según los datos que hayan quedado expuestos:

| Dato filtrado | Nivel de riesgo | Qué debes hacer de inmediato |
| :--- | :--- | :--- |
| **Solo correo electrónico** | Bajo | Aumenta la precaución frente a correos de *spam* o *phishing*. No necesitas cambiar de cuenta. |
| **Correo + Contraseña** | Crítico | Cambia la contraseña en ese servicio y en **cualquier otro sitio** donde usaras la misma clave. Activa la verificación en dos pasos (2FA). |
| **Correo + Teléfono o DNI** | Medio-Alto | Desconfía de llamadas o SMS pidiendo datos urgentes (*vishing* y *smishing*) y vigila posibles suplantaciones de identidad. |

> **Activa el aviso automático gratuito:** En la misma web de Have I Been Pwned puedes pulsar en **Notify me** para recibir un aviso por correo en el futuro si tu dirección aparece en una nueva brecha de seguridad.
{: .prompt-tip }

---

## 4. Cómo localizar y cerrar cuentas antiguas que ya no usas

Con el paso de los años acumulamos registros en tiendas, foros y aplicaciones que ya no utilizamos, pero que siguen guardando nuestro correo, dirección o historial de compras. Para reducir tu exposición:

1. **Busca en tu bandeja de entrada:** Entra en tu correo electrónico y escribe en el buscador palabras como `bienvenido`, `gracias por registrarte`, `verificar cuenta` o `confirmar correo`. Te aparecerán decenas de servicios antiguos donde te diste de alta.
2. **Revisa las contraseñas guardadas en tu navegador:** Entra en el gestor de contraseñas de Chrome, Firefox, Edge o Safari y repasa la lista de sitios web guardados.
3. **Elimina las cuentas innecesarias:** Entra en los servicios que ya no utilices, ve a los ajustes de perfil y pulsa **Eliminar cuenta** (o solicita la supresión de tus datos acogido al Reglamento General de Protección de Datos).
4. **Cierra accesos vinculados a Google o Apple:** Revisa en los ajustes de seguridad de tu cuenta de Google (`myaccount.google.com/permissions`) o Apple qué aplicaciones de terceros tienen permiso para leer tus datos y revoca las que no reconozcas.

En España, si detectas que están utilizando tus datos filtrados para suplantar tu identidad o realizar cargos no autorizados, puedes contactar de forma gratuita con la Línea de Ayuda en Ciberseguridad de **INCIBE** llamando al **017** para recibir orientación paso a paso.
