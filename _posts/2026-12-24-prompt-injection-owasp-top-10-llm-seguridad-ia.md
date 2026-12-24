---
title: "Prompt Injection y OWASP Top 10 for LLM: cómo atacan los modelos de lenguaje y cómo blindarlos"
date: 2026-12-24 18:10:00 +0100
categories: [Sistemas y Seguridad, Arquitectura y Normativa]
tags: [inteligencia-artificial, owasp-llm, prompt-injection, rag, ciberseguridad, blueteam]
download_file: auditor-prompt-injection-llm.zip
download_sha256: 472460fc6cb7ed7cfa0833fc6e1f9cf1fc8514f2e7e92476bcf3d4acf6eb9013
image:
  path: /assets/img/portada-auditor-prompt-injection-llm.jpg
  alt: Escritorio moderno con portátil mostrando arquitectura de aislamiento de IA y escudo digital azul translúcido
---

Cuando una empresa conecta un modelo de lenguaje (LLM) a su correo electrónico, a su base documental interna mediante **RAG (*Retrieval-Augmented Generation*)** o a herramientas que ejecutan acciones, surge una vulnerabilidad estructural que no existía en el software tradicional: el modelo **no distingue de forma nativa entre las instrucciones del administrador y los datos que lee**.

Ese fallo de separación entre código y datos encabeza el estándar internacional [OWASP Top 10 for Large Language Model Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) bajo el código **LLM01: Prompt Injection**, y constituye hoy el principal vector de ataque contra asistentes corporativos y agentes autónomos.

> En un modelo de lenguaje todo entra como una única secuencia de tokens: si un documento externo contiene texto redactado como una orden imperativa, el modelo puede obedecerlo por encima de tus reglas internas.
{: .prompt-info }

---

## 1. Prompt Injection directa frente a inyección indirecta (RAG)

Para defender un despliegue de IA es imprescindible diferenciar los dos mecanismos mediante los cuales un atacante manipula el comportamiento del sistema:

* **Inyección directa (*Jailbreak* y secuestro de sesión):** El usuario escribe deliberadamente instrucciones diseñadas para anular el *system prompt* original (por ejemplo, ordenando ignorar las políticas previas o forzando cambios de rol para extraer información restringida, riesgo catalogado como **LLM07: System Prompt Leakage**).
* **Inyección indirecta (*Indirect Prompt Injection*):** El ataque no llega por el teclado del usuario, sino oculto dentro de una página web, un correo electrónico, un PDF o un currículum que el sistema RAG indexa o resume. El atacante puede esconder texto en fuente blanca, metadatos o caracteres Unicode invisibles para que, cuando el empleado pida resumir el documento, la IA ejecute una orden oculta sin que el usuario la vea.

---

## 2. Los riesgos críticos del OWASP Top 10 for LLM en entornos reales

Más allá de la manipulación del texto, integrar modelos generativos sin controles de arquitectura expone cuatro frentes críticos:

| Código OWASP | Riesgo Técnico | Impacto Práctico en la Organización |
| :--- | :--- | :--- |
| **LLM01** | **Prompt Injection** | Secuestro del flujo de conversación y ejecución de instrucciones insertadas en documentos externos. |
| **LLM02** | **Sensitive Information Disclosure** | Filtración de datos confidenciales incluidos en el entrenamiento o en el contexto RAG hacia usuarios sin permisos. |
| **LLM06** | **Excessive Agency** | Un agente conectado por API o plugins envía correos, borra registros o consulta bases de datos sin confirmación humana. |
| **LLM07** | **System Prompt Leakage** | Extracción de las reglas internas, lógica de negocio o credenciales incrustadas en la configuración del asistente. |

> Nunca incrustes claves API, contraseñas ni reglas de autorización críticas dentro del *system prompt* de un modelo: asume siempre que un usuario persistente acabará logrando que el modelo repita sus instrucciones internas.
{: .prompt-danger }

---

## 3. Arquitectura de defensa en profundidad para aplicaciones con LLM

Dado que ningún filtro basado únicamente en palabras clave detiene al 100 % las variantes de ingeniería de *prompts*, la mitigación efectiva exige aplicar controles arquitectónicos fuera del propio modelo:

1. **Delimitación estricta y separación de privilegios:** Encapsular siempre cualquier texto procedente de usuarios o documentos externos dentro de etiquetas estructurales claras (XML/JSON) e instruir al modelo para que trate ese bloque exclusivamente como datos pasivos.
2. **Control de permisos a nivel de recuperación (RAG seguro):** Antes de inyectar fragmentos de documentos en el contexto del modelo, el motor de búsqueda vectorial debe verificar que el usuario autenticado tiene permisos reales de lectura sobre cada documento recuperado.
3. **Principio de mínimo privilegio y *Human-in-the-Loop*:** Si el asistente tiene capacidad de invocar funciones o APIs internas, limitar sus permisos al mínimo indispensable y exigir confirmación explícita del usuario antes de ejecutar cualquier acción de escritura o envío externo.
4. **Saneamiento de entradas y salidas:** Eliminar caracteres Unicode invisibles (*Zero-Width*) en la entrada y filtrar en la salida el renderizado automático de imágenes Markdown (`![...](https://...)`) hacia dominios externos, una técnica habitual para exfiltrar datos mediante parámetros en la URL.

> Si además quieres evitar fugas de información confidencial cuando tu equipo utiliza asistentes públicos en la oficina, revisa nuestra guía práctica sobre [privacidad e IA en la oficina y anonimización de textos](/posts/privacidad-inteligencia-artificial-oficina-fugas-datos/).
{: .prompt-tip }

---

## 4. Utilidad Offline #37: Auditor y Simulador de Prompt Injection (OWASP LLM)

Para probar cómo funcionan distintos vectores de ataque (inyección directa, inyección oculta en RAG, extracción de *system prompt* y caracteres invisibles) y generar bloques encapsulados seguros antes de pasar datos a un modelo, hemos desarrollado el **Auditor y Simulador de Prompt Injection (OWASP LLM)**. Funciona 100 % en local en tu navegador (*zero-knowledge*), sin enviar ningún texto a Internet.

* **Descargar herramienta:** [auditor-prompt-injection-llm.zip](/assets/downloads/auditor-prompt-injection-llm.zip)

<details>
<summary><strong>Verificación de integridad del archivo (SHA-256)</strong></summary>

Verifica antes de abrir el paquete que su huella criptográfica coincide exactamente con la siguiente firma:

```text
472460fc6cb7ed7cfa0833fc6e1f9cf1fc8514f2e7e92476bcf3d4acf6eb9013
```

**En Linux o macOS:**
```bash
sha256sum auditor-prompt-injection-llm.zip
```

**En Windows (PowerShell):**
```powershell
Get-FileHash .\auditor-prompt-injection-llm.zip -Algorithm SHA256
```
</details>
