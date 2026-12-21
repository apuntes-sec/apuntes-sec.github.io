---
title: "Privacidad e inteligencia artificial en la oficina: cómo evitar fugas de datos al usar ChatGPT o Copilot"
date: 2026-12-21 23:45:00 +0100
categories: [Divulgación y Guías, Privacidad y Oficina]
tags: [inteligencia-artificial, privacidad, rgpd, aepd, oficina, chatgpt, anonimizacion]
download_file: anonimizador-textos-ia-oficina.zip
download_sha256: e9784b86348119b5635a1c6622faf27d093ab63cb420073e2aa3edcbec9660ed
image:
  path: /assets/img/portada-anonimizador-textos-ia-oficina.jpg
  alt: Escenario editorial con ordenador portátil, documentos de oficina y taza de café protegidos por un escudo digital azul
---

Pegar un correo de un cliente, un contrato laboral o una hoja con datos bancarios en un asistente de inteligencia artificial gratuito para pedirle un resumen o una respuesta rápida **es hoy una de las principales causas de brechas silenciosas de privacidad en oficinas y despachos**.

Una vez que envías un documento a un servicio público de IA sin controles empresariales, pierdes el control sobre dónde se almacena esa información, quién puede revisarla para mejorar el modelo y si estás incumpliendo el **Reglamento General de Protección de Datos (RGPD)**.

> **Descarga la utilidad gratuita 100 % offline:** Junto a esta guía tienes disponible el paquete [anonimizador-textos-ia-oficina.zip](/assets/downloads/anonimizador-textos-ia-oficina.zip). Sustituye automáticamente en tu propio navegador cualquier DNI/NIE, IBAN, correo electrónico, teléfono o dirección IP por etiquetas neutras (`[DNI_1]`, `[IBAN_1]`) antes de copiar el texto a una IA, y permite restaurarlos en local cuando la IA te devuelva el borrador.
{: .prompt-tip }

---

## 1. Qué datos nunca debes pegar en una IA pública

| Categoría de información | Ejemplos habituales en oficina | Riesgo principal (RGPD / Confidencialidad) |
| :--- | :--- | :--- |
| **Datos identificativos y fiscales** | Nombres completos, DNI, NIE, NIF, direcciones postales o teléfonos de clientes. | Tratamiento no autorizado de datos personales sin base legal ni contrato de encargado. |
| **Información financiera y bancaria** | Números de cuenta IBAN, tarjetas, nóminas, balances o condiciones de crédito. | Exposición de datos patrimoniales sensibles y riesgo de fraude dirigido. |
| **Propiedad intelectual y estrategia** | Código fuente interno, tarifas confidenciales, borradores de ofertas o contraseñas. | Pérdida de secreto empresarial y posible filtración en respuestas futuras. |
| **Datos de salud o recursos humanos** | Bajas médicas, evaluaciones de desempeño, expedientes disciplinarios o currículums. | Infracción grave de categorías especiales de datos supervisadas por la **AEPD**. |

---

## 2. Tres ajustes inmediatos para trabajar con IA de forma segura

1. **Desactiva el entrenamiento con tus conversaciones:** Entra en los ajustes de privacidad de tu asistente (por ejemplo, en *Controles de datos* de ChatGPT o en la configuración de privacidad de Copilot/Gemini) y desmarca la opción de mejorar el modelo para todos con tus chats.
2. **Usa cuentas corporativas con acuerdo de confidencialidad:** Si la empresa utiliza IA a diario, contrata planes profesionales (*Team*, *Enterprise* o entornos bajo contrato de encargado del tratamiento) que garantizan por contrato que los *prompts* no se usan para entrenar modelos públicos.
3. **Anonimiza siempre antes de pedir un resumen o redacción:** La IA no necesita saber el nombre real ni el IBAN de tu cliente para redactar una reclamación o resumir una cláusula; sustituye esos datos por marcadores neutros antes de enviar el texto.

> **Consulta oficial sobre IA y protección de datos:** La Agencia Española de Protección de Datos publica guías prácticas sobre el uso responsable de sistemas de inteligencia artificial y cumplimiento normativo en su [portal oficial de la AEPD](https://www.aepd.es/areas-de-actuacion/inteligencia-artificial). Si tu empresa sufre una exposición accidental de datos, puedes pedir orientación gratuita en el **017 de INCIBE**.
{: .prompt-info }

---

## 3. Cómo usar el Anonimizador Local incluido

1. **Descarga y descomprime** el archivo [anonimizador-textos-ia-oficina.zip](/assets/downloads/anonimizador-textos-ia-oficina.zip).
2. Abre **`anonimizador-textos-ia-oficina.html`** en tu navegador (funciona 100 % en local sin enviar ni una letra a Internet).
3. Pega el correo o texto sensible en el cuadro izquierdo y pulsa **Anonimizar Texto Ahora**.
4. Copia el **Texto Seguro** generado a la derecha, úsalo en tu IA y, cuando tengas la respuesta, pulsa **Restaurar datos en respuesta de IA** para volver a colocar los datos reales en local.

---

## Verificación de integridad del archivo (`SHA-256`)

Puedes comprobar la integridad del paquete descargado antes de abrirlo ejecutando el siguiente comando en tu terminal:

```bash
# En Linux / macOS:
sha256sum anonimizador-textos-ia-oficina.zip

# En Windows (PowerShell):
Get-FileHash anonimizador-textos-ia-oficina.zip -Algorithm SHA256
```

El resultado debe coincidir exactamente con esta huella digital:

```text
e9784b86348119b5635a1c6622faf27d093ab63cb420073e2aa3edcbec9660ed
```
