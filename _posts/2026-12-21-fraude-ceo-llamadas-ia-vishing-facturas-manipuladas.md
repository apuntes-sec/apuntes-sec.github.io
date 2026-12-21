---
title: "Fraude del CEO, llamadas clonadas con IA (vishing) y facturas manipuladas: guía de defensa en oficina"
date: 2026-12-21 23:40:00 +0100
categories: [Divulgación y Guías, Correo y Estafas]
tags: [fraude-ceo, vishing, inteligencia-artificial, facturas, iban, pymes, incibe]
download_file: protocolo-antifraude-facturacion-ia.zip
download_sha256: 3d0547381f54659d6f05a9669a68ed730a8c1b9b21e28d07b53f5803ee5eb601
image:
  path: /assets/img/portada-protocolo-antifraude-facturacion-ia.jpg
  alt: Escenario editorial de oficina con ordenador portátil, documento de facturación y smartphone protegidos por un escudo digital azul
---

Los ataques de suplantación contra departamentos de administración, despachos y usuarios particulares han dado un salto cualitativo con la **inteligencia artificial generativa**. Ya no llegan correos llenos de faltas de ortografía: hoy los ciberdelincuentes redactan mensajes impecables con el tono exacto de tu proveedor habitual, **clonan la voz de un directivo con apenas unos segundos de audio** o interceptan una factura legítima en PDF para cambiar únicamente los 24 dígitos del IBAN.

> **Descarga la utilidad gratuita 100 % offline:** Junto a esta guía tienes disponible el paquete [protocolo-antifraude-facturacion-ia.zip](/assets/downloads/protocolo-antifraude-facturacion-ia.zip). Contiene un **checklist interactivo de validación por doble canal** para imprimir o tener en el escritorio de administración antes de autorizar transferencias o cambios de cuenta bancaria.
{: .prompt-tip }

---

## 1. Las tres variantes más frecuentes hoy en España

| Modalidad de engaño | Cómo operan los atacantes | Señal de alerta inmediata |
| :--- | :--- | :--- |
| **Fraude de cambio de IBAN (*BEC*)** | Comprometen el buzón de un proveedor real, esperan a que emita una factura verdadera y envían un correo avisando de un «cambio de cuenta bancaria por auditoría». | El nuevo IBAN pertenece a un banco extranjero o distinto al habitual, o el teléfono del pie de firma ha cambiado. |
| **Fraude del CEO con voz clonada (*Vishing* IA)** | Llaman por teléfono imitando la voz del gerente o director financiero pidiendo una transferencia urgente y «confidencial» para cerrar una operación. | Presión psicológica extrema, prohibición de comentarlo con compañeros y exigencia de pago inmediato. |
| **Suplantación de gestor o administración** | Envían al usuario particular un correo o llamada avisando de un supuesto embargo o recargo urgente en una cuenta alternativa. | Solicitan ingresos en cuentas diferentes a las domiciliaciones habituales sin notificación previa verificable. |

---

## 2. Regla de oro en oficina: verificación obligatoria por doble canal

Para neutralizar tanto el correo comprometido como la clonación de voz por IA, implanta estas **4 reglas innegociables** en tu equipo:

1. **Nunca llames al teléfono que figura en el correo o en la nueva factura:** Si un proveedor comunica un cambio de cuenta bancaria, llama siempre al **número histórico que ya tenías guardado en tu agenda o ERP** antes de recibir ese mensaje.
2. **Establece una palabra clave interna para órdenes urgentes:** En pymes y equipos pequeños, acordar una palabra o frase de verificación fuera del correo electrónico detiene en seco cualquier intento de suplantación telefónica por IA.
3. **Exige certificado bancario oficial de titularidad:** Antes de modificar un IBAN en el programa de contabilidad, solicita el certificado emitido por la entidad financiera donde figuren el nombre fiscal y el CIF/NIF exactos del proveedor.
4. **Actúa en los primeros minutos si ya se emitió el pago:** Si detectas el engaño tras ordenar la transferencia, llama de inmediato a tu banco para solicitar la **retrocesión urgente de la transferencia SEPA** por fraude, presenta denuncia policial y contacta con el teléfono gratuito **017 de INCIBE**.

> **Revisa el dominio letra por letra:** Los atacantes registran dominios casi idénticos al real (por ejemplo, cambiando `m` por `rn` o usando terminaciones `.eu` / `.com` en lugar de `.es`). Configurar correctamente las protecciones `SPF`, `DKIM` y `DMARC` en el correo corporativo reduce drásticamente estas suplantaciones.
{: .prompt-warning }

---

## 3. Cómo usar el Protocolo Offline incluido

1. **Descarga y descomprime** el archivo [protocolo-antifraude-facturacion-ia.zip](/assets/downloads/protocolo-antifraude-facturacion-ia.zip).
2. Abre **`protocolo-antifraude-facturacion-ia.html`** en tu navegador (funciona 100 % en local sin conexión a Internet).
3. Introduce el proveedor, importe y marca cada uno de los **5 controles de doble canal** tras verificarlos.
4. Pulsa **Imprimir / Guardar Ficha de Validación PDF** para adjuntarlo como justificante interno de control.

---

## Verificación de integridad del archivo (`SHA-256`)

Puedes comprobar la integridad del paquete descargado antes de abrirlo ejecutando el siguiente comando en tu terminal:

```bash
# En Linux / macOS:
sha256sum protocolo-antifraude-facturacion-ia.zip

# En Windows (PowerShell):
Get-FileHash protocolo-antifraude-facturacion-ia.zip -Algorithm SHA256
```

El resultado debe coincidir exactamente con esta huella digital:

```text
3d0547381f54659d6f05a9669a68ed730a8c1b9b21e28d07b53f5803ee5eb601
```
