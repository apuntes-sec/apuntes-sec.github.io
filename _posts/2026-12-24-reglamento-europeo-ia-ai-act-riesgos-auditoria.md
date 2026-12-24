---
title: "Reglamento Europeo de IA (AI Act) en la práctica: niveles de riesgo, ciberseguridad y auditoría"
date: 2026-12-24 18:35:00 +0100
categories: [Sistemas y Seguridad, Arquitectura y Normativa]
tags: [inteligencia-artificial, ai-act, aesia, rgpd, ens, normativa, gobernanza]
download_file: clasificador-riesgo-ai-act.zip
download_sha256: f75a1ab74930d8dc77b48ed5a507e1ef24d57016b102d0109f03a500bc40dbdc
image:
  path: /assets/img/portada-clasificador-riesgo-ai-act.jpg
  alt: Escritorio moderno con portátil mostrando matriz de cumplimiento normativo de IA y escudo digital azul translúcido
---

Adoptar inteligencia artificial en una empresa o administración pública ya no es solo una decisión técnica: el **Reglamento (UE) 2024/1689**, conocido como **Ley Europea de Inteligencia Artificial (*AI Act*)**, establece el primer marco jurídico vinculante del mundo basado en el nivel de riesgo que cada sistema supone para la seguridad y los derechos fundamentales.

En España, la supervisión y el asesoramiento técnico recaen sobre la **Agencia Española de Supervisión de la Inteligencia Artificial ([AESIA](https://aesia.digital.gob.es/))**, en coordinación con la **AEPD** cuando se tratan datos personales y con el **CCN-CERT** en el ámbito del sector público y el Esquema Nacional de Seguridad.

> El AI Act no regula la tecnología en abstracto, sino el **uso concreto** que haces de ella: el mismo modelo de lenguaje puede tener riesgo mínimo si resume actas internas o considerarse de **alto riesgo** si filtra candidatos en un proceso de selección.
{: .prompt-info }

---

## 1. La pirámide de riesgos del Reglamento Europeo de IA

Para saber qué obligaciones te aplican antes de poner en producción cualquier herramienta con IA, debes ubicarla en uno de estos cuatro escalones:

| Nivel de Riesgo | Ejemplos Prácticos | Régimen Legal y Exigencias |
| :--- | :--- | :--- |
| **Riesgo Inaceptable** | Puntuación social ciudadana, reconocimiento de emociones en el trabajo o aulas, extracción masiva indiscriminada de rostros. | **Prohibido** desde febrero de 2025 (multas de hasta 35 M€ o el 7 % de la facturación global). |
| **Alto Riesgo** | Cribado de currículums (RR. HH.), evaluación crediticia, diagnóstico médico, gestión de infraestructuras críticas o evaluación educativa. | **Permitido bajo requisitos estrictos:** gestión de riesgos, supervisión humana, trazabilidad (*logs*), calidad de datos y ciberseguridad (Art. 15). |
| **Riesgo Limitado** | *Chatbots* de atención al cliente, generadores de imagen, audio o vídeo sintético (*deepfakes*). | **Deber de transparencia (Art. 50):** avisar al usuario de que interactúa con una IA y etiquetar el contenido sintético. |
| **Riesgo Mínimo** | Filtros *antispam*, traductores, resúmenes internos de documentos no sensibles o motores de recomendación básicos. | **Sin obligaciones adicionales**, salvo el deber general de alfabetización en IA para el personal (Art. 4). |

---

## 2. El artículo 15 del AI Act: la ciberseguridad como requisito legal obligatorio

Para los sistemas clasificados como de **alto riesgo**, el artículo 15 del Reglamento convierte la ciberseguridad en una exigencia jurídica auditable. No basta con que el modelo sea preciso; debe ser **resiliente frente a manipulaciones adversarias**:

* **Defensa frente a *Prompt Injection* y evasión:** Proteger los flujos de entrada y sistemas RAG para que terceros no alteren el comportamiento del sistema mediante instrucciones ocultas (como analizamos en nuestra guía sobre [Prompt Injection y OWASP Top 10 for LLM](/posts/prompt-injection-owasp-top-10-llm-seguridad-ia/)).
* **Protección contra envenenamiento de datos (*Data Poisoning*):** Garantizar la integridad y procedencia de los conjuntos de entrenamiento y bases de conocimiento.
* **Trazabilidad y registro de eventos (*Logging*, Art. 12):** Conservar registros automáticos inalterables que permitan reconstruir qué datos entraron, qué versión del modelo intervino y qué persona supervisó el resultado.
* **Soberanía y aislamiento del entorno:** En tratamientos con datos especialmente sensibles, priorizar arquitecturas controladas o despliegues privados como vimos en nuestra guía de [IA 100 % local y soberana en Linux con Ollama](/posts/ia-local-soberana-linux-ollama-hardening/).

> Aunque tu sistema de IA sea de riesgo mínimo o limitado bajo el AI Act, si procesa datos de personas físicas sigue sujeto íntegramente al **RGPD** y a las directrices de la **AEPD**.
{: .prompt-warning }

---

## 3. Hoja de ruta de cumplimiento en 4 pasos para empresas y organismos

Si vas a implantar soluciones de IA en tu organización, aplica este protocolo preventivo antes del despliegue:

1. **Inventario de casos de uso:** Registra qué herramientas de IA utiliza cada departamento (incluyendo funciones de IA integradas en suites ofimáticas o CRM) y quién es el proveedor.
2. **Clasificación de riesgo y rol:** Determina si actúas como **responsable del despliegue** (*deployer*) o como **proveedor** (*provider*) y verifica si el caso de uso entra en el Anexo III (alto riesgo).
3. **Alfabetización del personal (Art. 4):** Forma a los empleados que operan estas herramientas tanto en sus límites técnicos (alucinaciones y sesgos) como en seguridad (no introducir datos confidenciales en cuentas públicas).
4. **Cláusulas contractuales y evaluación técnica:** Exige al proveedor documentación técnica, garantías de no entrenamiento con tus datos y pruebas de resiliencia antes de firmar.

> Si además tu organización es una entidad pública o presta servicios bajo el **Esquema Nacional de Seguridad**, recuerda alinear la auditoría del sistema de IA con los controles de [PILAR, CLARA e INÉS del CCN-CERT](/posts/pilar-clara-ines-ccn-cert-auditoria-cumplimiento-ens/).
{: .prompt-tip }

---

## 4. Utilidad Offline #39: Clasificador de Riesgo y Obligaciones AI Act

Para evaluar cualquier proyecto o herramienta de IA de tu empresa en segundos y obtener la lista exacta de obligaciones técnicas y documentales (AI Act + RGPD + ENS), hemos desarrollado el **Clasificador de Riesgo y Obligaciones AI Act (UE)**. Funciona 100 % en local en tu navegador (*zero-knowledge*).

* **Descargar herramienta:** [clasificador-riesgo-ai-act.zip](/assets/downloads/clasificador-riesgo-ai-act.zip)

<details>
<summary><strong>Verificación de integridad del archivo (SHA-256)</strong></summary>

Verifica antes de abrir el paquete que su huella criptográfica coincide exactamente con la siguiente firma:

```text
f75a1ab74930d8dc77b48ed5a507e1ef24d57016b102d0109f03a500bc40dbdc
```

**En Linux o macOS:**
```bash
sha256sum clasificador-riesgo-ai-act.zip
```

**En Windows (PowerShell):**
```powershell
Get-FileHash .\clasificador-riesgo-ai-act.zip -Algorithm SHA256
```
</details>
