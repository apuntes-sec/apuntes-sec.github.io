---
title: "Smishing y spoofing de SMS: por qué los mensajes falsos de bancos, DGT y paquetería aparecen en el mismo hilo oficial"
date: 2026-12-28 17:00:00 +0100
categories: [Divulgación y Guías, Prevención de Fraudes]
tags: [smishing, sms, spoofing, phishing, dgt, paqueteria, bancos]
image:
  path: /assets/img/portada-auditor-smishing-sms-suplantacion.jpg
  alt: Teléfono inteligente junto a un paquete de mensajería sobre escritorio de madera con un escudo digital azul translúcido
download_file: auditor-smishing-sms-suplantacion.zip
download_sha256: d6650c7c19358701e165af83692ab92a7223797e0a082d753fbee5c4899b073e
---

Recibir un mensaje de texto que aparenta venir de tu banco, de Correos o de la Dirección General de Tráfico —y que incluso se agrupa dentro del mismo hilo de conversación donde antes recibiste códigos legítimos— es una de las trampas más efectivas del cibercrimen actual. Esta técnica combina **smishing** (*phishing* por SMS) con **spoofing de identificador alfanumérico**.

Comprender por qué el teléfono agrupa ese mensaje falso junto a los auténticos y qué reglas aplican los organismos reales en España permite neutralizar el engaño antes de pulsar ningún enlace.

> Si acabas de recibir un SMS alarmante sobre un paquete retenido, una multa urgente o un supuesto bloqueo bancario, no pulses el enlace y analízalo primero con la utilidad offline disponible al final de este artículo.
{: .prompt-danger }

---

## 1. Por qué el SMS falso aparece dentro del hilo real de tu banco o empresa

El protocolo tradicional de mensajería SMS permite enviar mensajes utilizando un **remitente alfanumérico** (un nombre como `MiBanco` o `CORREOS` en lugar de un número de teléfono) sin verificar criptográficamente quién lo envía.

Cuando un atacante contrata pasarelas SMS internacionales sin filtros de origen y configura exactamente el mismo nombre de remitente que tu entidad, **el sistema operativo del teléfono agrupa automáticamente ambos mensajes en la misma conversación** por simple coincidencia de texto. Que un SMS esté en el hilo oficial **no garantiza** que sea auténtico.

---

## 2. Los cuatro anzuelos más frecuentes en España

Aunque el texto cambia cada semana, prácticamente todas las campañas de *smishing* repiten cuatro patrones reconocibles:

1. **Falsa tasa aduanera o entrega fallida:** Mensajes que reclaman un pago simbólico (habitualmente entre `1,99 €` y `3,50 €`) para liberar un paquete. El objetivo real no son esos dos euros, sino capturar la numeración completa de tu tarjeta y el código CVV para realizar cargos elevados minutos después.
2. **Multas de la DGT con plazo de 24 horas:** Avisos que amenazan con la pérdida del descuento o el embargo inmediato. La Dirección General de Tráfico **nunca** notifica sanciones por SMS ni por correo electrónico; solo lo hace por correo postal certificado o a través de la Dirección Electrónica Vial (DEV) y la app oficial `miDGT`.
3. **Bloqueo bancario o acceso no autorizado:** Enlaces que redirigen a copias idénticas de la banca online para robar usuario, contraseña y el código OTP de confirmación.
4. **Devoluciones fiscales o ayudas públicas:** Campañas que suplantan a la Agencia Tributaria o a la Seguridad Social prometiendo un reembolso inmediato si introduces tu tarjeta bancaria.

---

## 3. Reglas de verificación en 10 segundos

Antes de interactuar con cualquier mensaje de texto, aplica este filtro rápido:

* **Desconfía por defecto de cualquier enlace en un SMS:** Las entidades bancarias en Europa no incluyen enlaces clicables en mensajes de alerta para iniciar sesión ni validar operaciones.
* **Cierra el SMS y abre la aplicación oficial:** Si dudas sobre un cargo o un envío, sal de la app de mensajes, abre directamente la app oficial de tu banco o escribe la dirección de la empresa de transporte en tu navegador.
* **Revisa la extensión del dominio:** Los organismos públicos españoles operan bajo `.gob.es` o `.es`. Dominios terminados en `.top`, `.xyz`, `.click`, `.info` o acortadores (`bit.ly`, `rb.gy`) son señales inequívocas de fraude.
* **Activa el filtro antispam de mensajes en tu móvil:** Tanto *Mensajes de Google* en Android como la app *Mensajes* en iOS permiten filtrar remitentes desconocidos y bloquear automáticamente campañas masivas de spam.

Si además quieres proteger tus cuentas frente al robo de contraseñas y códigos de verificación, revisa nuestra guía sobre [gestores de contraseñas y autenticación en dos pasos (2FA)](/posts/gestores-contrasenas-2fa-autenticacion-dos-pasos/), o consulta cómo blindar tu terminal frente a llamadas fraudulentas en [clonación de voz con IA y secuestro de WhatsApp](/posts/estafas-clonacion-voz-ia-secuestro-whatsapp/).

> Si has llegado a introducir los datos de tu tarjeta en una web abierta desde un SMS, no esperes a ver un cargo: apaga la tarjeta desde la app de tu banco al instante y solicita una nueva por fraude.
{: .prompt-warning }

---

## 4. Utilidad Offline #39: Auditor de Smishing y Suplantación de Marca

Para ayudarte a analizar el texto y el remitente de cualquier SMS sospechoso sin riesgos, he preparado la **Utilidad Offline #39**. Se ejecuta 100 % en local en tu navegador (*zero-knowledge*), sin dependencias externas ni envío de datos a Internet.

* [Descargar Utilidad Offline #39 — auditor-smishing-sms-suplantacion.zip](/assets/downloads/auditor-smishing-sms-suplantacion.zip)

<details>
<summary>Verificación criptográfica (SHA-256)</summary>

Comprueba la integridad del paquete descargado verificando su huella SHA-256 antes de abrir el archivo HTML en tu navegador:

```text
Archivo: auditor-smishing-sms-suplantacion.zip
SHA-256: d6650c7c19358701e165af83692ab92a7223797e0a082d753fbee5c4899b073e
```

En Linux o macOS ejecuta `sha256sum auditor-smishing-sms-suplantacion.zip` y en Windows PowerShell utiliza `Get-FileHash auditor-smishing-sms-suplantacion.zip -Algorithm SHA256`.

</details>

> Recuerda que tras desplegar nuevas entradas en este blog, si tu navegador mantiene en caché una versión anterior del *Service Worker*, puedes forzar la recarga completa limpiando los datos del sitio desde el icono del candado o pulsando `Ctrl + Shift + R`.
{: .prompt-tip }
