---
title: "Multas falsas de la DGT, aduanas de Correos y avisos de Hacienda: cómo detectar el engaño"
date: 2026-12-22 15:10:00 +0100
categories: [Divulgación y Guías, Prevención de Fraudes]
tags: [smishing, phishing, dgt, aeat, correos, estafas, sms, incibe]
download_file: verificador-notificaciones-oficiales.zip
download_sha256: b90d6264a94ddf96075758212d8ec8f94826e80b42553ab3ea94d61bde730ad2
image:
  path: /assets/img/portada-verificador-notificaciones-oficiales.jpg
  alt: Teléfono móvil sobre escritorio de madera mostrando un mensaje de texto bloqueado junto a un escudo digital azul
---

Las campañas masivas de **SMS fraudulentos (*smishing*)** y correos electrónicos suplantando a organismos públicos son hoy la vía número uno de robo de tarjetas bancarias en España. Los mensajes suelen llegar a cualquier hora con el mismo patrón: **una supuesta multa de la DGT a punto de caducar**, un **paquete retenido en aduanas por falta de 1,99 €** o una **devolución pendiente de la Agencia Tributaria**.

Todos buscan provocar una reacción impulsiva antes de que te pares a mirar la dirección web a la que apunta el enlace.

> **Aviso fundamental:** Ni la **Dirección General de Tráfico (DGT)**, ni la **Agencia Tributaria (AEAT)**, ni **Correos** envían enlaces por SMS o WhatsApp para cobrar multas, tasas de aduana o tramitar devoluciones de impuestos. Si recibes un SMS con un enlace de pago de cualquiera de estos organismos, es un fraude al 100 %.
{: .prompt-danger }

---

## 1. Cómo funciona la trampa paso a paso

1. **El gancho de urgencia:** Recibes un mensaje corto como *"DGT: Tiene una sanción pendiente de 100 EUR. Evite el recargo pagando hoy en..."* o *"CORREOS: Su envío está detenido por tasas aduaneras"*.
2. **El dominio camuflado:** El enlace imita las siglas oficiales mezcladas con guiones o terminaciones genéricas (por ejemplo, `dgt-sede-multas.com` o `correos-aduanas-es.info`) para engañar a simple vista en la pantalla pequeña del móvil.
3. **La pasarela de pago falsa:** Al abrirlo, aparece una página clonada con los logotipos oficiales que pide tu nombre, dirección y **los datos completos de tu tarjeta bancaria** (número, caducidad y código CVV), seguidos de una pantalla que solicita el código SMS de confirmación de tu banco para autorizar un cargo muy superior al anunciado.

---

## 2. Tabla comparativa: notificación real frente a fraude por SMS/email

| Característica | Notificación Oficial Real | Mensaje Fraudulento (*Smishing*) |
| :--- | :--- | :--- |
| **Canal de envío** | Carta certificada postal, **DEV** (Dirección Electrónica Vial) o **Carpeta Ciudadana** | SMS desde número móvil normal, mensaje masivo o correo genérico |
| **Dominio web** | Siempre termina en `.gob.es`, `dgt.es`, `agenciatributaria.es` o `correos.es` | Dominios inventados (`.com`, `.top`, `.xyz`, `.info`) con guiones |
| **Datos en el aviso** | Identifica tu expediente, matrícula o NIF sin pedir claves por enlace | Saludo genérico (*"Estimado usuario"*) sin datos reales del trámite |
| **Forma de pago** | Pasarela oficial dentro de la Sede Electrónica tras identificarte | Formulario directo pidiendo tarjeta bancaria y código SMS del banco |

---

## 3. Cómo comprobar si tienes realmente una multa o notificación pendiente

Si te queda la duda de si podrías tener una sanción o trámite real, **nunca pulses el enlace del mensaje**. Comprúebalo siempre por canales oficiales escribiendo tú mismo la dirección en el navegador:

1. **Para multas de tráfico:** Accede directamente a la Sede Electrónica de la DGT ([https://sede.dgt.gob.es](https://sede.dgt.gob.es)) o abre la aplicación oficial **miDGT** en tu teléfono móvil.
2. **Para avisos de Hacienda:** Entra en la Sede Electrónica de la Agencia Tributaria ([https://sede.agenciatributaria.gob.es](https://sede.agenciatributaria.gob.es)) y revisa el apartado *Mis notificaciones*.
3. **Para envíos de paquetería:** Abre la web oficial de Correos ([https://www.correos.es](https://www.correos.es)) e introduce manualmente el código de seguimiento de tu pedido.
4. **Para cualquier administración pública:** Consulta **Mi Carpeta Ciudadana** ([https://carpetaciudadana.gob.es](https://carpetaciudadana.gob.es)), donde se centralizan las notificaciones oficiales de toda España.

> **¿Qué hacer si ya has pulsado y puesto tu tarjeta?** Llama de inmediato al teléfono de emergencias de tu entidad bancaria para bloquear la tarjeta y anular posibles cargos, guarda capturas del SMS y del enlace, y presenta denuncia ante la Policía Nacional o la Guardia Civil. Puedes recibir orientación gratuita paso a paso llamando al **017** de **INCIBE** ([https://www.incibe.es](https://www.incibe.es)).
{: .prompt-warning }

---

## 4. Herramienta offline: Verificador de Notificaciones Oficiales

Para analizar cualquier enlace sospechoso sin necesidad de abrirlo en el navegador ni enviarlo a ningún servidor externo, tienes disponible nuestra utilidad gratuita **100 % offline (*zero-knowledge*)**:

* **Analizador local de dominios:** Pega la dirección recibida y comprueba al instante si el dominio raíz pertenece realmente a `.gob.es`, `dgt.es` o `correos.es`, o si es un dominio impostor.
* **Tabla de referencia rápida:** Consulta de un vistazo los dominios oficiales de los principales organismos en España.
* **Checklist de señales de fraude:** Evalúa el mensaje recibido y obtén el protocolo inmediato de actuación.

[Descargar Verificador de Notificaciones Oficiales (.zip)](/assets/downloads/verificador-notificaciones-oficiales.zip)

---

## Verificación de integridad del archivo (SHA-256)

Antes de abrir el paquete descargado, puedes comprobar que su huella criptográfica coincide exactamente con la original publicada:

* **Archivo:** `verificador-notificaciones-oficiales.zip`
* **SHA-256:** `b90d6264a94ddf96075758212d8ec8f94826e80b42553ab3ea94d61bde730ad2`

**En Linux o macOS (Terminal):**

```bash
sha256sum verificador-notificaciones-oficiales.zip
```

**En Windows (PowerShell):**

```powershell
Get-FileHash .\verificador-notificaciones-oficiales.zip -Algorithm SHA256
```
