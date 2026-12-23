---
title: "Gestión y notificación de ciberincidentes: así funciona LUCÍA y la guía CCN-STIC 817"
date: 2026-12-23 00:45:00 +0100
categories: [Sistemas y Seguridad, Arquitectura y Normativa]
tags: [ccn-cert, lucia, ccn-stic-817, incidentes, ens, rgpd, aepd]
download_file: clasificador-incidentes-lucia-817.zip
download_sha256: 7023861f9f67be5d422c7d927fa09013f815c4a5c49636777efabe82d8b888fc
image:
  path: /assets/img/portada-clasificador-incidentes-lucia-817.jpg
  alt: Escritorio de estudio con portátil mostrando matriz de clasificación de incidentes y escudo digital azul translúcido
---

Detectar una intrusión en el puesto o en la red es solo el primer paso. Cuando se confirma un compromiso real en una administración pública o en una entidad adherida al Esquema Nacional de Seguridad (ENS), comienza una carrera contrarreloj para contener el daño, preservar pruebas y comunicar el suceso por los canales oficiales. En España, ese proceso se articula a través de la plataforma **LUCÍA** y la guía metodológica **CCN-STIC 817**.

En esta segunda entrega de la trilogía sobre el ecosistema del [CCN-CERT](https://www.ccn-cert.cni.es/) explicamos cómo clasificar un ciberincidente sin improvisar bajo presión, qué niveles de peligrosidad existen y cómo coordinar la notificación técnica con las obligaciones legales de protección de datos.

> La notificación temprana al CCN-CERT no es un mero trámite burocrático: permite correlacionar campañas activas entre organismos, recibir indicadores de compromiso (IoC) actualizados y acceder a soporte especializado en contención.
{: .prompt-info }

---

## 1. Qué es LUCÍA y cuál es el papel de la guía CCN-STIC 817

**LUCÍA** (*Listado Unificado de Coordinación de Incidentes y Amenazas*) es la plataforma centralizada de gestión y notificación de ciberincidentes del CCN-CERT. Funciona como el punto único de intercambio seguro entre los equipos de respuesta de los organismos afectados (CSIRT/SOC internos) y los analistas del Centro Criptológico Nacional.

Por su parte, la guía [CCN-STIC 817](https://www.ccn-cert.cni.es/es/guias/guias-series-ccn-stic/800-guia-esquema-nacional-de-seguridad.html) establece el marco común de referencia para que todos los actores hablen el mismo idioma técnico:

* **Taxonomía unificada:** Define categorías estándar para clasificar cada suceso (código dañino, intrusión, disponibilidad, seguridad de la información, fraude o recopilación de información).
* **Matriz de peligrosidad:** Cruza el impacto técnico, el alcance operativo y la categoría del sistema en el ENS para asignar un nivel objetivo (**Bajo, Medio, Alto, Muy Alto o Crítico**).
* **Ciclo de vida estructurado:** Ordena las fases desde la preparación y detección hasta la contención, erradicación, recuperación y lecciones aprendidas.

---

## 2. Niveles de peligrosidad y tiempos de actuación

Uno de los errores más habituales durante una crisis es retrasar la apertura del incidente esperando a tener el informe forense completo. La metodología CCN-STIC 817 exige realizar una **notificación inicial temprana** con los datos disponibles y ampliar la información mediante actualizaciones periódicas.

| Nivel de Peligrosidad | Escenario Típico | Notificación Inicial en LUCÍA | Seguimiento Recomendado |
| :--- | :--- | :--- | :--- |
| **Crítico** | Interrupción de servicios esenciales, compromiso de controlador de dominio o impacto en Red SARA. | Inmediata (< 1 hora) | Cada 4 horas |
| **Muy Alto** | *Ransomware* en expansión, exfiltración confirmada o sistemas ENS de categoría Alta afectados. | Menos de 2 horas | Cada 12 horas |
| **Alto** | Intrusión confirmada en servidores internos o compromiso de cuentas con privilegios acotados. | Entre 4 y 8 horas | Cada 24 horas |
| **Medio** | Infección aislada en un puesto de usuario contenida por el EDR sin movimiento lateral. | Menos de 24 horas | Cada 48 horas |
| **Bajo** | Intentos de escaneo bloqueados o anomalías menores sin impacto operativo. | 24 a 48 horas (opcional) | Al cierre |

---

## 3. Doble vía legal: notificación técnica (LUCÍA) vs. brecha de datos (AEPD)

Cuando un incidente compromete la confidencialidad, integridad o disponibilidad de datos personales (por ejemplo, robo de bases de datos de ciudadanos, nóminas o expedientes), la organización se enfrenta a dos obligaciones paralelas e independientes:

1. **Notificación técnica al CCN-CERT (vía LUCÍA):** Centrada en la amenaza, los vectores de ataque, los indicadores de compromiso (hashes, IPs, dominios C2) y la recuperación del servicio conforme al ENS.
2. **Notificación de brecha de seguridad a la [AEPD](https://www.aepd.es/) (vía Sede Electrónica):** Exigida por el artículo 33 del RGPD en un **plazo máximo de 72 horas** desde que se tiene constancia de la brecha, siempre que exista riesgo para los derechos y libertades de las personas físicas.

> No mezcles ambos canales ni sustituyas uno por otro: informar a la AEPD no exime de reportar el incidente en LUCÍA bajo el ENS, ni abrir un ticket en el CCN-CERT cumple por sí solo con el plazo de 72 horas del RGPD ante la autoridad de control.
{: .prompt-warning }

---

## 4. Preservación de evidencias antes de limpiar o restaurar

Antes de formatear un equipo o restaurar una copia de seguridad, asegúrate de reunir el paquete mínimo de evidencias que te solicitarán en LUCÍA:

* **Cronología exacta (en UTC o CET con zona horaria):** Cuándo se produjo el primer acceso, cuándo saltó la alerta y cuándo se aisló el activo.
* **Indicadores de compromiso (IoC):** Hashes SHA-256 de los binarios sospechosos, direcciones IP externas, dominios consultados y rutas de persistencia en el sistema.
* **Registros y muestras:** Cabeceras completas de correos maliciosos (`.eml`), registros de acceso de VPN/cortafuegos y capturas de memoria volátil si hubo ejecución en RAM.

> Si en el triaje previo con sensores de red y puesto necesitas correlacionar procesos sospechosos con anomalías de tráfico antes de abrir el expediente, consulta la primera entrega sobre [detección activa con CLAUDIA y CARMEN](/posts/claudia-carmen-ccn-cert-deteccion-amenazas-endpoint-red/).
{: .prompt-tip }

---

## 5. Utilidad Offline #33: Clasificador de Incidentes LUCÍA / CCN-STIC 817

Para facilitar la toma de decisiones en los primeros minutos de un incidente, hemos creado el **Clasificador de Incidentes LUCÍA / Guía CCN-STIC 817**. Es una herramienta 100 % *offline* y *zero-knowledge* (un único archivo HTML autocontenido sin conexión externa) que calcula el nivel de peligrosidad, muestra los plazos aplicables (LUCÍA y AEPD) y genera un borrador listo para copiar o descargar en `.txt`.

* **Descargar herramienta:** [clasificador-incidentes-lucia-817.zip](/assets/downloads/clasificador-incidentes-lucia-817.zip)

<details>
<summary><strong>Verificación de integridad del archivo (SHA-256)</strong></summary>

Comprueba antes de descomprimir que la huella criptográfica del paquete coincide exactamente con la siguiente firma:

```text
7023861f9f67be5d422c7d927fa09013f815c4a5c49636777efabe82d8b888fc
```

**En Linux o macOS:**
```bash
sha256sum clasificador-incidentes-lucia-817.zip
```

**En Windows (PowerShell):**
```powershell
Get-FileHash .\clasificador-incidentes-lucia-817.zip -Algorithm SHA256
```
</details>
