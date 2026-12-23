---
title: "Directiva NIS2 y cadena de suministro: qué cambia para empresas y proveedores del sector público"
date: 2026-12-23 01:20:00 +0100
categories: [Sistemas y Seguridad, Arquitectura y Normativa]
tags: [nis2, ens, ccn-cert, incibe-cert, cadena-suministro, normativa, cumplimiento]
download_file: evaluador-aplicabilidad-nis2-ens.zip
download_sha256: 753fc7b36a3f2b16b15a0b2de6f3630d5f7e5ba17b7591b69c89af0ec4005306
image:
  path: /assets/img/portada-evaluador-aplicabilidad-nis2-ens.jpg
  alt: Escritorio moderno con portátil mostrando diagrama de red de proveedores y escudo digital azul translúcido
---

Hasta hace poco, el cumplimiento estricto en ciberseguridad en España estaba concentrado en las Administraciones Públicas a través del Esquema Nacional de Seguridad (ENS) y en un grupo muy reducido de operadores de infraestructuras críticas. Ese escenario cambia de raíz con la **Directiva (UE) 2022/2555 (NIS2)** y su proyecto de transposición en España mediante la futura Ley de Coordinación y Gobernanza de la Ciberseguridad.

El impacto práctico va mucho más allá de las grandes corporaciones: al exigir el control de riesgos en la **cadena de suministro**, miles de pymes tecnológicas, proveedores de software, empresas de mantenimiento y consultoras quedan arrastradas por las exigencias de sus clientes regulados o del sector público.

> Aunque la tramitación parlamentaria de la ley nacional de transposición sigue su curso en España (manteniéndose entretanto en vigor el Real Decreto-ley 12/2018), la Directiva NIS2 ya marca el estándar europeo exigible en contratos públicos y privados y obliga a preparar los procedimientos de reporte y gobernanza con antelación.
{: .prompt-info }

---

## 1. A quién afecta NIS2: Entidades Esenciales vs. Entidades Importantes

La norma abandona el antiguo enfoque estrecho de NIS1 y clasifica a las organizaciones medianas y grandes (con carácter general, a partir de **50 empleados o 10 millones de euros** de volumen de negocio anual) en dos categorías según su sector de actividad:

* **Entidades Esenciales (Anexo I — Alta Criticidad):** Energía, transporte, banca, mercados financieros, sanidad, agua potable y residual, infraestructura digital (proveedores *cloud*, centros de datos, DNS), gestión de servicios TIC B2B, espacio y Administración Pública. Están sometidas a **supervisión proactiva** (auditorías e inspecciones periódicas sin necesidad de incidente previo).
* **Entidades Importantes (Anexo II — Otros Sectores Críticos):** Servicios postales y de mensajería, gestión de residuos, fabricación y distribución de sustancias químicas, producción y distribución de alimentos, fabricación crítica (dispositivos médicos, electrónica, maquinaria, automoción), proveedores digitales (mercados en línea, buscadores, redes sociales) e investigación. Están sometidas a **supervisión reactiva** (actuación tras un incidente o denuncia).

---

## 2. El efecto arrastre: la seguridad en la cadena de suministro

El punto que más pymes suele pillar desprevenidas es el **artículo 21.2.d de NIS2**, que obliga a las entidades esenciales e importantes a garantizar la seguridad de su **cadena de suministro** y las relaciones directas con sus proveedores.

En la práctica, esto se traduce en tres consecuencias inmediatas para cualquier empresa proveedora:

1. **Cláusulas contractuales estrictas:** Tu cliente te exigirá por contrato demostrar medidas técnicas mínimas (autenticación multifactor, cifrado, copias de seguridad aisladas y gestión de vulnerabilidades).
2. **Notificación acelerada de brechas:** Si sufres un incidente que pueda afectar al servicio que prestas, tendrás que avisar a tu cliente en cuestión de horas para que este pueda cumplir su propio plazo legal ante el CSIRT.
3. **Convergencia con el ENS (RD 311/2022):** Si además prestas servicios a cualquier organismo público español, sigues obligado a cumplir y certificar el Esquema Nacional de Seguridad en la categoría correspondiente.

> En NIS2 la ciberseguridad deja de ser un problema exclusivo del departamento técnico: el artículo 20 responsabiliza directamente a los **órganos de dirección** de aprobar las medidas de gestión de riesgos, supervisar su aplicación y recibir formación específica en la materia.
{: .prompt-warning }

---

## 3. Plazos de notificación de incidentes: la regla 24 h / 72 h / 1 mes

Cuando se produce un incidente significativo, NIS2 establece un calendario escalonado de reporte hacia el CSIRT nacional de referencia ([INCIBE-CERT](https://www.incibe.es/incibe-cert) para el sector privado o [CCN-CERT](https://www.ccn-cert.cni.es/) a través de LUCÍA para el sector público):

| Hito de Reporte | Plazo Máximo | Contenido Exigido |
| :--- | :--- | :--- |
| **1. Alerta temprana** | **24 horas** desde que se tiene constancia | Indicar si se sospecha que el incidente tiene origen ilícito o malicioso y si puede tener impacto transfronterizo. |
| **2. Notificación del incidente** | **72 horas** (24 h para prestadores de confianza) | Evaluación inicial de gravedad e impacto, junto con los indicadores de compromiso (IoC) disponibles. |
| **3. Informe intermedio** | A petición del CSIRT | Actualizaciones de estado y evolución de la contención mientras el incidente siga abierto. |
| **4. Informe final** | **1 mes** tras la notificación inicial | Descripción detallada, causa raíz (*root cause*), medidas de mitigación aplicadas e impacto transfronterizo. |

> Si necesitas revisar cómo clasificar la peligrosidad de un suceso técnico y preparar el borrador de apertura para el CCN-CERT, consulta nuestra guía anterior sobre [gestión de incidentes con LUCÍA y la guía CCN-STIC 817](/posts/lucia-ccn-cert-gestion-notificacion-incidentes-stic-817/).
{: .prompt-tip }

---

## 4. Utilidad Offline #35: Evaluador de Aplicabilidad NIS2 / ENS y Cadena de Suministro

Para ayudarte a comprobar en un minuto si tu organización encaja como entidad esencial, importante o proveedor arrastrado por cadena de suministro/ENS, hemos preparado el **Evaluador de Aplicabilidad NIS2 / ENS y Cadena de Suministro**. Es una utilidad 100 % *offline* y *zero-knowledge* (un único fichero HTML autocontenido sin envío de datos) que genera un dictamen ejecutivo exportable en `.txt`.

* **Descargar herramienta:** [evaluador-aplicabilidad-nis2-ens.zip](/assets/downloads/evaluador-aplicabilidad-nis2-ens.zip)

<details>
<summary><strong>Verificación de integridad del archivo (SHA-256)</strong></summary>

Verifica antes de abrir el paquete que su huella criptográfica coincide exactamente con la siguiente firma:

```text
753fc7b36a3f2b16b15a0b2de6f3630d5f7e5ba17b7591b69c89af0ec4005306
```

**En Linux o macOS:**
```bash
sha256sum evaluador-aplicabilidad-nis2-ens.zip
```

**En Windows (PowerShell):**
```powershell
Get-FileHash .\evaluador-aplicabilidad-nis2-ens.zip -Algorithm SHA256
```
</details>
