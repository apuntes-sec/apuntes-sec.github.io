---
title: "Reglamento Europeo de Ciberresiliencia (CRA): marcado CE, SBOM y seguridad obligatoria en productos digitales"
date: 2026-12-29 18:00:00 +0100
categories: [Sistemas y Seguridad, Arquitectura y Normativa]
tags: [cra, cyber-resilience-act, normativa-europea, sbom, iot, ciberseguridad]
image:
  path: /assets/img/portada-evaluador-cumplimiento-cra-cyber-resilience-act.jpg
  alt: Dispositivo conectado y placa electrónica sobre escritorio de madera con un escudo digital azul translúcido representando el Reglamento Europeo de Ciberresiliencia CRA
download_file: evaluador-cumplimiento-cra-cyber-resilience-act.zip
download_sha256: 9c049bd5f7f690c8ec859b976fde9652bc540487c0402bd12bf909f04e59e3e6
---

Durante décadas, la industria tecnológica ha lanzado al mercado dispositivos conectados y programas informáticos bajo la premisa de "publicar primero y parchear después", trasladando el riesgo de las vulnerabilidades al usuario final. El **Reglamento Europeo de Ciberresiliencia — CRA (*Cyber Resilience Act*, Reglamento (UE) 2024/2847)** cambia radicalmente las reglas del juego: ningún producto con elementos digitales podrá llevar el **marcado CE** ni comercializarse en la Unión Europea si no cumple requisitos estrictos de ciberseguridad desde su diseño.

En esta guía técnica analizamos a quién afecta el CRA, qué obligaciones impone a fabricantes e importadores y cómo preparar el inventario de componentes **SBOM**.

> El CRA abarca prácticamente cualquier producto de hardware o software conectado directa o indirectamente a un dispositivo o red: desde cámaras IP, routers domésticos y juguetes inteligentes hasta aplicaciones comerciales, sistemas operativos y bibliotecas de pago.
{: .prompt-info }

---

## 1. Clasificación de productos según su criticidad

El reglamento divide los productos con elementos digitales en cuatro niveles según el impacto potencial de un compromiso de seguridad:

| Nivel CRA | Ejemplos representativos | Evaluación de conformidad exigida |
| :--- | :--- | :--- |
| **Productos Estándar** (~90 %) | Aplicaciones generales, sensores domésticos, altavoces inteligentes, plugins | Autoevaluación interna (Módulo A) y Declaración UE de Conformidad |
| **Importantes — Clase I** | Gestores de contraseñas, VPN, navegadores, routers domésticos, SIEM, sistemas operativos | Normas armonizadas europeas u organismo notificado externo |
| **Importantes — Clase II** | Hipervisores, cortafuegos industriales, microprocesadores resistentes a manipulación | Evaluación obligatoria por organismo notificado acreditado |
| **Productos Críticos** | Tarjetas inteligentes, pasarelas de contadores inteligentes, módulos criptográficos hardware | Certificación europea de ciberseguridad (esquemas EUCC / CSA) |

*(Nota: Los proyectos de software libre desarrollados sin fines comerciales ni monetización directa quedan exentos de sanciones como fabricantes, aunque las empresas que los integren en productos comerciales sí deben auditarlos).*

---

## 2. Las cinco obligaciones técnicas esenciales del Anexo I

Para obtener el marcado CE bajo el Reglamento CRA, todo fabricante debe garantizar:

1. **Seguridad por defecto sin contraseñas universales:** Queda prohibido distribuir equipos con credenciales predeterminadas compartidas (como `admin` / `admin`). Cada unidad debe exigir configuración inicial segura o claves únicas.
2. **Actualizaciones de seguridad gratuitas y automáticas:** El fabricante debe proporcionar parches de seguridad sin coste adicional durante todo el periodo de soporte esperado (con un mínimo de **5 años**, salvo que la vida útil del producto sea inferior).
3. **Reducción de la superficie de ataque:** Puertos, servicios e interfaces innecesarios deben venir desactivados de fábrica, aplicando cifrado robusto para proteger la confidencialidad e integridad de los datos.
4. **Lista de Materiales de Software (SBOM):** Obligación de elaborar y mantener un inventario legible por máquina (en formatos estándar como **CycloneDX** o **SPDX**) que identifique todas las dependencias y bibliotecas de terceros incluidas en el producto.
5. **Notificación obligatoria de vulnerabilidades explotadas:** Si el fabricante detecta que una vulnerabilidad de su producto está siendo explotada activamente por atacantes, debe enviar una **alerta temprana en 24 horas** y una **notificación detallada en 72 horas** al CSIRT nacional (como **INCIBE-CERT** o **CCN-CERT** en España) y a la plataforma única de **ENISA**.

Si quieres conectar este marco regulatorio con el resto del ecosistema normativo europeo y español, revisa nuestras guías sobre la [Directiva NIS2 y seguridad en la cadena de suministro](/posts/nis2-cadena-suministro-empresas-proveedores-ens/) y [gestión y notificación de ciberincidentes con LUCÍA y CCN-STIC 817](/posts/lucia-ccn-cert-gestion-notificacion-incidentes-stic-817/).

> Para los importadores y distribuidores europeos, el CRA prohíbe introducir en el mercado dispositivos de terceros países que carezcan de marcado CE válido, punto de contacto para vulnerabilidades o soporte documentado de actualizaciones.
{: .prompt-warning }

---

## 3. Utilidad Offline #51: Evaluador de Cumplimiento CRA y Plantilla SBOM

Para clasificar tus productos digitales, auditar los requisitos esenciales del Anexo I y generar una estructura base de inventario **SBOM (CycloneDX)**, he preparado la **Utilidad Offline #51**. Funciona 100 % en local en tu navegador (*zero-knowledge*), sin dependencias externas ni envío de datos.

* [Descargar Utilidad Offline #51 — evaluador-cumplimiento-cra-cyber-resilience-act.zip](/assets/downloads/evaluador-cumplimiento-cra-cyber-resilience-act.zip)

<details>
<summary>Verificación criptográfica (SHA-256)</summary>

Comprueba la integridad del paquete descargado verificando su huella SHA-256 antes de abrir el archivo HTML en tu navegador:

```text
Archivo: evaluador-cumplimiento-cra-cyber-resilience-act.zip
SHA-256: 9c049bd5f7f690c8ec859b976fde9652bc540487c0402bd12bf909f04e59e3e6
```

En Linux o macOS ejecuta `sha256sum evaluador-cumplimiento-cra-cyber-resilience-act.zip` y en Windows PowerShell utiliza `Get-FileHash evaluador-cumplimiento-cra-cyber-resilience-act.zip -Algorithm SHA256`.

</details>
