---
title: "Estafas en compraventa de segunda mano y Bizum inverso: cómo protegerte al vender o comprar por Internet"
date: 2026-12-28 18:00:00 +0100
categories: [Divulgación y Guías, Prevención de Fraudes]
tags: [bizum-inverso, wallapop, compraventa, phishing, mensajeria, pagos-seguros]
image:
  path: /assets/img/portada-auditor-compraventa-bizum-inverso.jpg
  alt: Smartphone y paquete de envío sobre escritorio de madera con un escudo digital azul translúcido representando la protección en compraventas online
download_file: auditor-compraventa-bizum-inverso.zip
download_sha256: 08ecd90992661af9e89c4702253098dea71030727c1f863e7179465fc3dce306
---

Las plataformas de compraventa entre particulares se han convertido en un objetivo prioritario para las redes de ciberestafa. A diferencia del *phishing* masivo tradicional, aquí el delincuente aprovecha que la víctima **está esperando activamente cobrar o pagar un producto** para colarle una solicitud de pago inversa o una pasarela falsa de transporte.

En esta guía repasamos los tres engaños más extendidos en España al vender o comprar artículos de segunda mano y las reglas para blindar cada operación.

> Para recibir un pago por Bizum **nunca tienes que aceptar ninguna notificación ni introducir tu clave bancaria**. Si la aplicación te pide pulsar "Aceptar", no estás cobrando: estás autorizando un envío de dinero desde tu cuenta hacia la del estafador.
{: .prompt-danger }

---

## 1. La estafa del Bizum inverso (solicitud de pago disfrazada de ingreso)

Es la trampa más frecuente cuando publicas un anuncio para vender un objeto de cierto valor (electrónica, bicicletas, muebles o entradas).

### Cómo ejecuta el engaño el falso comprador
1. **Interés inmediato sin regateo:** A los pocos minutos de publicar el anuncio, un supuesto comprador acepta el precio sin hacer preguntas y pide continuar la conversación por WhatsApp.
2. **La excusa de la reserva:** Asegura que quiere pagarte ya por Bizum para que no se lo vendas a nadie más.
3. **El envío de una solicitud de dinero:** En lugar de enviarte un pago, utiliza la función *"Solicitar dinero"* de Bizum por el importe acordado.
4. **La confusión en la notificación:** A tu móvil llega un aviso de tu banco indicando que esa persona *te solicita* esa cantidad. Si lees con prisas y pulsas **Aceptar**, el dinero se transfiere al instante de tu cuenta a la suya.

---

## 2. Pasarelas falsas de mensajería y "seguro de transporte"

Cuando el vendedor no cae en el Bizum inverso, los atacantes recurren a la suplantación de la propia plataforma de compraventa o de empresas de transporte (Correos, Seur, DHL o GLS).

* **El enlace trampa:** El comprador afirma que ya ha pagado el producto a través del sistema de envíos de la plataforma y te envía un enlace por WhatsApp o correo electrónico para que "confirmes la recogida y recibas el dinero".
* **Robo de credenciales de tarjeta:** Ese enlace lleva a una web clonada que imita el diseño de la plataforma y pide los **16 dígitos de tu tarjeta, fecha de caducidad, código CVV e incluso el saldo disponible en tu cuenta**. Al introducirlos, los delincuentes vacían tu tarjeta mediante compras online o cargos no autorizados.

---

## 3. Estafas al comprador: la señal de reserva y los alquileres fantasma

Cuando actúas como comprador, el riesgo principal reside en los anuncios gancho con precios anormalmente bajos (móviles de última generación, videoconsolas, vehículos o pisos de alquiler en temporada alta).

1. **Presión artificial:** El falso vendedor asegura tener a otros tres compradores listos para pagar y exige una transferencia o Bizum urgente en concepto de "señal de reserva".
2. **Desaparición tras el pago:** Una vez recibido el dinero, bloquea al comprador en mensajería y borra el anuncio.

---

## 4. Cinco reglas de oro para operar sin riesgos

* **Nunca salgas del chat oficial:** Mantén toda la negociación dentro de la aplicación de compraventa; las plataformas protegen las transacciones realizadas en su sistema interno y detectan enlaces maliciosos.
* **No hagas clic en enlaces de cobro:** Ningún servicio de paquetería te pedirá los datos de tu tarjeta bancaria para ingresarte el dinero de una venta.
* **Verifica el texto de tu banco:** Lee siempre si la notificación dice *"Has recibido"* (ingreso automático) o *"Solicitud de dinero"* (cargo que requiere tu confirmación).
* **Prioriza el trato en mano en lugares públicos:** Si vendes en persona, comprueba que el saldo aparece reflejado en tu aplicación bancaria antes de entregar el artículo; nunca te fíes de capturas de pantalla mostradas en el móvil del comprador.
* **Desconfía de perfiles recién creados:** Revisa la antigüedad de la cuenta, las valoraciones de otros usuarios y busca las fotos del anuncio en Internet para comprobar si han sido robadas de otra web.

Si quieres aprender a detectar los mensajes SMS fraudulentos con los que también suplantan a empresas de paquetería y bancos, revisa nuestra guía sobre [smishing y spoofing de SMS](/posts/estafas-smishing-sms-suplantacion-marca/), o consulta cómo evaluar ofertas sospechosas en [ofertas de empleo falsas y mulas bancarias](/posts/estafas-ofertas-empleo-falsas-mulas-bancarias/).

> Si has introducido los datos de tu tarjeta en una página falsa de transporte, apaga y bloquea la tarjeta de inmediato desde la aplicación de tu banco y solicita una nueva por fraude.
{: .prompt-warning }

---

## 5. Utilidad Offline #41: Auditor de Compraventa y Bizum Inverso

Para ayudarte a verificar cualquier operación de segunda mano antes de aceptar un Bizum o pulsar un enlace de envío, he preparado la **Utilidad Offline #41**. Funciona 100 % en local en tu navegador (*zero-knowledge*), sin conexión a Internet ni envío de datos.

* [Descargar Utilidad Offline #41 — auditor-compraventa-bizum-inverso.zip](/assets/downloads/auditor-compraventa-bizum-inverso.zip)

<details>
<summary>Verificación criptográfica (SHA-256)</summary>

Comprueba la integridad del paquete descargado verificando su huella SHA-256 antes de abrir el archivo HTML en tu navegador:

```text
Archivo: auditor-compraventa-bizum-inverso.zip
SHA-256: 08ecd90992661af9e89c4702253098dea71030727c1f863e7179465fc3dce306
```

En Linux o macOS ejecuta `sha256sum auditor-compraventa-bizum-inverso.zip` y en Windows PowerShell utiliza `Get-FileHash auditor-compraventa-bizum-inverso.zip -Algorithm SHA256`.

</details>

> Recuerda que tras desplegar nuevas entradas en este blog, si tu navegador mantiene en caché una versión anterior del *Service Worker*, puedes forzar la recarga completa limpiando los datos del sitio desde el icono del candado o pulsando `Ctrl + Shift + R`.
{: .prompt-tip }
