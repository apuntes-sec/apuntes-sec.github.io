---
title: "Reglamento DORA: resiliencia operativa digital en banca, seguros y proveedores TIC críticos"
date: 2026-12-29 18:10:00 +0100
categories: [Sistemas y Seguridad, Arquitectura y Normativa]
tags: [dora, normativa-europea, banca, resiliencia-operativa, tlpt, ciberseguridad]
image:
  path: /assets/img/portada-clasificador-incidentes-checklist-dora.jpg
  alt: Infraestructura financiera digital y servidores sobre escritorio de madera con un escudo digital azul translúcido representando el Reglamento DORA
download_file: clasificador-incidentes-checklist-dora.zip
download_sha256: 689713c8ba610814008e1d65051aae7a652414314cb1562845b6f201aa008a2a
---

El sistema financiero europeo depende hoy de una compleja red de servicios en la nube, pasarelas de pago y proveedores tecnológicos externos. Para evitar que un ciberataque o una caída técnica en un proveedor TIC provoque un efecto dominó en bancos, aseguradoras o empresas de inversión, la Unión Europea aprobó el **Reglamento DORA (*Digital Operational Resilience Act*, Reglamento (UE) 2022/2554)**, de plena aplicación desde enero de 2025.

En esta guía técnica desglosamos los cinco pilares de DORA, sus plazos ultrarrápidos de notificación de incidentes y su encaje como *lex specialis* frente a la Directiva NIS2.

> DORA actúa como normativa sectorial específica (*lex specialis*) sobre la Directiva NIS2 para más de 20 tipos de entidades financieras (bancos, aseguradoras, entidades de pago, gestoras de fondos, proveedores de criptoactivos MiCA) y extiende por primera vez la supervisión directa a sus **proveedores terceros de servicios TIC críticos**.
{: .prompt-info }

---

## 1. Los 5 pilares de la resiliencia operativa digital bajo DORA

A diferencia de marcos centrados únicamente en la solvencia de capital, DORA exige demostrar capacidad técnica real para resistir, responder y recuperarse ante disrupciones TIC:

1. **Gestión de riesgos TIC y gobernanza:** El consejo de administración asume responsabilidad directa sobre la estrategia de seguridad digital, manteniendo un inventario vivo de activos, dependencias y planes de continuidad probados periódicamente.
2. **Gestión, clasificación y notificación de incidentes:** Implantación de sistemas de detección temprana capaces de clasificar la gravedad de un incidente según criterios cuantitativos (clientes afectados, duración, impacto económico y acceso malicioso a sistemas críticos).
3. **Pruebas de resiliencia operativa digital (TLPT / TIBER-EU):** Además de escaneos y auditorías anuales, las entidades financieras sistémicas deben someterse cada tres años a pruebas de penetración avanzadas guiadas por inteligencia de amenazas reales (**TLPT**, siguiendo el marco europeo **TIBER-EU**).
4. **Gestión del riesgo de terceros TIC:** Obligación de mantener un **Registro de Información** completo de todos los contratos con proveedores tecnológicos, incluyendo cláusulas contractuales obligatorias de auditoría, localización de datos y estrategias de salida (*exit plans*) sin interrupción del servicio.
5. **Intercambio de inteligencia de amenazas:** Fomento de comunidades seguras entre entidades financieras para compartir indicadores de compromiso (IoCs) y tácticas de atacantes.

---

## 2. Plazos de notificación de incidentes: DORA vs. NIS2 y CRA

Uno de los puntos más críticos para los equipos SOC y Blue Team del sector financiero es la reducción drástica de los tiempos de reporte ante autoridades supervisoras (en España, **Banco de España**, **CNMV** o **DGSFP**):

| Fase del reporte | Reglamento DORA (Sector Financiero) | Directiva NIS2 / Reglamento CRA |
| :--- | :--- | :--- |
| **Aviso inicial temprano** | **4 horas** tras clasificarlo como grave (máx. 24 h desde detección) | **24 horas** desde el conocimiento del incidente |
| **Informe intermedio detallado** | **72 horas** desde la notificación inicial | **72 horas** desde el conocimiento del incidente |
| **Informe final de causa raíz** | **1 mes** desde el informe intermedio | **1 mes** (NIS2) / **14 días** tras parche (CRA) |

> Si un incidente grave bajo DORA compromete además datos personales de clientes, la entidad deberá coordinar este reporte con la notificación de brecha de seguridad en **72 horas** ante la **Agencia Española de Protección de Datos (AEPD)** conforme al RGPD.
{: .prompt-warning }

Para profundizar en el resto del marco normativo europeo que convive con DORA, puedes consultar nuestras guías sobre la [Directiva NIS2 y seguridad en la cadena de suministro](/posts/nis2-cadena-suministro-empresas-proveedores-ens/) y el [Reglamento Europeo de Ciberresiliencia (CRA) y listas SBOM](/posts/reglamento-europeo-ciberresiliencia-cra-sbom-marcado-ce/).

---

## 3. Utilidad Offline #52: Clasificador de Incidentes y Checklist DORA

Para evaluar si un incidente técnico supera los umbrales de notificación obligatoria y auditar el grado de implantación de los cinco pilares de DORA, he preparado la **Utilidad Offline #52**. Funciona 100 % en local en tu navegador (*zero-knowledge*), sin dependencias externas ni envío de datos.

* [Descargar Utilidad Offline #52 — clasificador-incidentes-checklist-dora.zip](/assets/downloads/clasificador-incidentes-checklist-dora.zip)

<details>
<summary>Verificación criptográfica (SHA-256)</summary>

Comprueba la integridad del paquete descargado verificando su huella SHA-256 antes de abrir el archivo HTML en tu navegador:

```text
Archivo: clasificador-incidentes-checklist-dora.zip
SHA-256: 689713c8ba610814008e1d65051aae7a652414314cb1562845b6f201aa008a2a
```

En Linux o macOS ejecuta `sha256sum clasificador-incidentes-checklist-dora.zip` y en Windows PowerShell utiliza `Get-FileHash clasificador-incidentes-checklist-dora.zip -Algorithm SHA256`.

</details>
