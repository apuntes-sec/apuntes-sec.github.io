---
title: "Auditoría y cumplimiento del ENS: el papel de PILAR, CLARA e INÉS"
date: 2026-12-23 01:10:00 +0100
categories: [Sistemas y Seguridad, Arquitectura y Normativa]
tags: [ccn-cert, ens, pilar, clara, ines, auditoria, rgpd]
download_file: calculadora-madurez-ens-pilar-clara.zip
download_sha256: b1b1a93c0e7c91447d3b9504f10343099ba5ee898d2f8944feae7846f75131e0
image:
  path: /assets/img/portada-calculadora-madurez-ens-pilar-clara.jpg
  alt: Escritorio moderno con portátil mostrando panel de cumplimiento normativo y escudo digital azul translúcido
---

De nada sirve desplegar sensores de detección avanzada o protocolos de notificación de incidentes si la organización desconoce qué activos críticos protege, qué riesgos asume o si sus controles técnicos cumplen la ley. En el sector público español y en los proveedores tecnológicos que trabajan con él, la gobernanza de la ciberseguridad pivota sobre el **Esquema Nacional de Seguridad (ENS, Real Decreto 311/2022)** y tres herramientas clave del [CCN-CERT](https://www.ccn-cert.cni.es/): **PILAR**, **CLARA** e **INÉS**.

Con esta tercera entrega cerramos la trilogía sobre el ecosistema de ciberdefensa institucional analizando cómo se evalúa el riesgo, cómo se audita el cumplimiento técnico y cómo se rinde cuentas a nivel nacional.

> El cumplimiento del ENS no es una foto fija para colgar en la pared tras una auditoría: es un ciclo continuo de gestión de riesgos, verificación técnica y mejora permanente que además sirve de base para demostrar la diligencia exigida por el RGPD.
{: .prompt-info }

---

## 1. PILAR: análisis y gestión de riesgos sobre metodología MAGERIT

Antes de comprar tecnología o redactar normativas internas, toda entidad debe saber qué protege y cuánto le costaría perderlo. [PILAR](https://www.ccn-cert.cni.es/es/soluciones-seguridad/pilar.html) es la herramienta oficial del CCN-CERT diseñada para ejecutar análisis y gestión de riesgos siguiendo la metodología española **MAGERIT**.

### Qué permite hacer PILAR en la práctica
* **Modelado de activos y dependencias:** Permite inventariar servicios esenciales, datos, aplicaciones, servidores, redes e instalaciones, trazando cómo el fallo de un elemento inferior arrastra a los servicios superiores.
* **Cálculo de riesgo intrínseco y residual:** Cruza las amenazas catalogadas con las dimensiones de seguridad (**Confidencialidad, Integridad, Disponibilidad, Autenticidad y Trazabilidad**) para medir el impacto potencial antes y después de aplicar salvaguardas.
* **Declaración de Aplicabilidad del ENS:** Genera de forma estructurada qué medidas del Anexo II del RD 311/2022 aplican según la categoría del sistema (**Básica, Media o Alta**) y justifica las decisiones ante una auditoría de certificación.

---

## 2. CLARA: auditoría técnica y verificación de cumplimiento

Si PILAR responde a la pregunta *"¿qué riesgos tenemos y qué controles deberíamos aplicar?"*, [CLARA](https://www.ccn-cert.cni.es/es/soluciones-seguridad/clara.html) responde a *"¿están realmente implantadas y bien configuradas esas medidas en nuestros sistemas?"*.

CLARA actúa como una plataforma integral de auditoría y verificación del cumplimiento normativo:

* **Listas de comprobación estructuradas:** Desglosa cada medida del ENS (marco organizativo, marco operacional y medidas de protección) en preguntas verificables y evidencias documentales o técnicas concretas.
* **Integración con el análisis de riesgos:** Permite importar el perfil generado en PILAR para que el equipo auditor compruebe exactamente los controles exigibles a cada sistema.
* **Gestión de planes de adecuación:** Identifica brechas (*gaps*), asigna responsables, fija plazos de subsanación y calcula el grado real de madurez antes de someterse a una entidad de certificación acreditada.

---

## 3. INÉS: el termómetro nacional de ciberseguridad

El tercer pilar de este bloque es **INÉS** (*Informe Nacional del Estado de la Seguridad*), la plataforma del CCN-CERT encargada de recopilar, consolidar y analizar los indicadores de cumplimiento del ENS en todo el sector público español.

A través de INÉS, los organismos remiten periódicamente sus métricas sobre:

* Nivel de adecuación al ENS por categorías de sistemas.
* Recursos dedicados a ciberseguridad y formación del personal.
* Capacidades de prevención, detección y respuesta desplegadas (como la adhesión a sistemas tipo CLAUDIA, CARMEN o LUCÍA).

---

## 4. Resumen del ecosistema completo del CCN-CERT

A lo largo de esta trilogía hemos recorrido las tres capas que sostienen la defensa institucional moderna en España:

| Capa Operativa | Herramientas CCN-CERT | Función Principal | Entrega de la Serie |
| :--- | :--- | :--- | :--- |
| **1. Detección Activa** | **CLAUDIA / microCLAUDIA / CARMEN** | Telemetría en *endpoint*, vacunación anti-*ransomware* y análisis de anomalías de red (NDR). | [Entrega 1: Detección en equipo y red](/posts/claudia-carmen-ccn-cert-deteccion-amenazas-endpoint-red/) |
| **2. Respuesta y Crisis** | **LUCÍA + Guía CCN-STIC 817** | Clasificación taxonómica de incidentes, notificación temprana y coordinación técnica. | [Entrega 2: Gestión con LUCÍA](/posts/lucia-ccn-cert-gestion-notificacion-incidentes-stic-817/) |
| **3. Gobierno y Auditoría** | **PILAR / CLARA / INÉS** | Análisis de riesgos MAGERIT, auditoría de controles ENS y métricas nacionales. | **Entrega 3 (Este artículo)** |

> Recuerda la convergencia legal: conforme a la Disposición Adicional Primera de la LOPDGDD, las medidas de seguridad implantadas bajo el ENS en el sector público (y en sus encargados de tratamiento) sirven también para acreditar el cumplimiento técnico exigido por el artículo 32 del RGPD.
{: .prompt-tip }

---

## 5. Utilidad Offline #34: Autoevaluador de Madurez ENS y Cumplimiento RGPD

Para ayudarte a realizar una primera fotografía interna antes de afrontar una auditoría formal, hemos desarrollado el **Autoevaluador de Madurez ENS y Cumplimiento RGPD (PILAR / CLARA)**. Es una herramienta 100 % *offline* y *zero-knowledge* (un único fichero HTML autocontenido sin dependencias externas ni envío de información) que calcula tu porcentaje de madurez y genera una hoja de remediación en `.txt`.

* **Descargar herramienta:** [calculadora-madurez-ens-pilar-clara.zip](/assets/downloads/calculadora-madurez-ens-pilar-clara.zip)

<details>
<summary><strong>Verificación de integridad del archivo (SHA-256)</strong></summary>

Verifica antes de abrir el paquete que su huella criptográfica coincide exactamente con la siguiente firma:

```text
b1b1a93c0e7c91447d3b9504f10343099ba5ee898d2f8944feae7846f75131e0
```

**En Linux o macOS:**
```bash
sha256sum calculadora-madurez-ens-pilar-clara.zip
```

**En Windows (PowerShell):**
```powershell
Get-FileHash .\calculadora-madurez-ens-pilar-clara.zip -Algorithm SHA256
```
</details>
