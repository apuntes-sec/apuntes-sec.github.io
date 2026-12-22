---
title: "Cómo se blindan las administraciones españolas por dentro: ENS, Red SARA, CCN-CERT y nubes soberanas"
date: 2026-12-22 17:10:00 +0100
categories: [Sistemas y Seguridad, Arquitectura y Normativa]
tags: [ens, red sara, ccn-cert, incibe, nube soberana, siem, honeypot, copias inmutables, worm]
download_file: explorador-defensa-ens-resiliencia.zip
download_sha256: a7d4a53cc3ef3ad64f1522a5ca9d6513e1f4ce2dd285015c78232c45fc1dc34b
image:
  path: /assets/img/portada-explorador-defensa-ens-resiliencia.jpg
  alt: Centro de operaciones de red y arquitectura segura en escritorio de madera con escudo digital azul
---

Cuando un organismo público sufre un incidente de seguridad como el ocurrido en la Diputación de Badajoz o el recordado ataque con *ransomware* Ryuk al SEPE en 2021, suele surgir la duda de dónde residen realmente los datos de los ciudadanos y qué mecanismos evitan que un ataque escale a toda la Administración.

En España, el sector público opera bajo el **Esquema Nacional de Seguridad (ENS — Real Decreto 311/2022)** aplicando un modelo híbrido de defensa en profundidad que combina infraestructura propia, redes privadas del Estado y nubes públicas certificadas.

---

## 1. CCN-CERT frente a INCIBE-CERT: quién protege cada entorno

España divide la respuesta ante incidentes cibernéticos en función de si la víctima pertenece al sector público o al ámbito privado y ciudadano:

| Característica | CCN-CERT | INCIBE (INCIBE-CERT) |
| :--- | :--- | :--- |
| **A quién protege** | Sector Público: ministerios, comunidades autónomas, diputaciones, ayuntamientos y empresas públicas. | Sector Privado y Ciudadanía: empresas, pymes, autónomos, ciudadanos y operadores privados. |
| **Dependencia orgánica** | Centro Criptológico Nacional, adscrito al **CNI** (Ministerio de Defensa). | Instituto Nacional de Ciberseguridad (Ministerio para la Transformación Digital y de la Función Pública). |
| **Marco principal** | Cumplimiento y auditoría del **Esquema Nacional de Seguridad (ENS)**. | Impulso a la ciberseguridad empresarial y línea gratuita **017** para ciudadanos. |

Cuando un incidente afecta a un proveedor privado que presta servicios tecnológicos a un ayuntamiento, ambos centros coordinan la respuesta técnica de forma conjunta.

---

## 2. Arquitectura híbrida: CPD propios, Red SARA y regiones soberanas

La Administración española no ha abandonado sus servidores físicos, sino que reparte las cargas según su criticidad:

1. **En casa (*On-premise*) y Nube-SARA:** Las bases de datos más sensibles (padrón municipal, nóminas, expedientes sancionadores) permanecen en los **Centros de Proceso de Datos (CPD)** físicos de cada institución o en la nube privada compartida **Nube-SARA**, interconectados mediante la **Red SARA** (una intranet cifrada y aislada del Internet comercial) y segmentados internamente por **VLANs y zonas desmilitarizadas (DMZ)**.
2. **Regiones soberanas en la nube (AWS, Microsoft Azure):** Se emplean de forma complementaria para portales web con picos de tráfico o respaldos remotos, exigiendo siempre certificación **ENS Nivel Alto**, centros de datos ubicados físicamente en la Unión Europea (como Madrid o Aragón), gestión por personal europeo y **claves de cifrado bajo control exclusivo de la Administración** para blindar los datos frente a leyes extranjeras como la *CLOUD Act*.

---

## 3. Detección temprana, señuelos y copias inmutables (WORM)

* **SIEM frente a *Honeypots*:** El **SIEM** es la central de correlación interna que analiza millones de registros (*logs*) para alertar al equipo de operaciones (**SOC**) cuando detecta comportamientos anómalos. Por su parte, un ***honeypot* ("tarro de miel")** es un servidor señuelo aislado que simula vulnerabilidades; como ningún empleado legítimo entra en él, cualquier intento de acceso alerta al instante a la **Red SAT (Sistema de Alerta Temprana)** del CCN-CERT para bloquear al atacante en el resto de administraciones españolas en cuestión de minutos.
* **Copias de seguridad inmutables (regla WORM y *Air-gap*):** Para impedir que un *ransomware* borre los respaldos antes de cifrar los servidores, el ENS exige copias bajo política **WORM (*Write Once, Read Many*)**, bloqueadas contra modificación o borrado durante un periodo fijado (30, 60 o 90 días) y aisladas de la red principal.

> Para apoyar especialmente a los ayuntamientos y diputaciones con menos recursos, el **CCN-CERT** ([https://www.ccn-cert.cni.es](https://www.ccn-cert.cni.es)) ofrece un catálogo gratuito de herramientas públicas como **CARMEN** (vigilancia de red), **CLAUDIA** (detección en puestos de trabajo), **LUCÍA** (gestión de incidentes) e **INES / AMPARO** (auditoría de cumplimiento ENS).
{: .prompt-tip }

---

## 4. Herramienta offline: Explorador de Defensa Institucional y Checklist ENS

Para consultar esta arquitectura y evaluar la resiliencia anti-ransomware de tu propia red u organización, tienes disponible nuestra utilidad gratuita **100 % offline (*zero-knowledge*)**:

* **Tablas comparativas interactivas:** Diferencias entre CCN-CERT e INCIBE-CERT, ecosistema SIEM / *Honeypots* / Red SAT y capas de alojamiento híbrido.
* **Checklist de resiliencia anti-ransomware:** Autoevaluación local de segmentación VLAN, copias inmutables WORM, MFA y desconexión preventiva.

[Descargar Explorador de Defensa ENS y Resiliencia (.zip)](/assets/downloads/explorador-defensa-ens-resiliencia.zip)

---

## Verificación de integridad del archivo (SHA-256)

Antes de abrir el paquete descargado, puedes comprobar que su huella criptográfica coincide exactamente con la original publicada:

* **Archivo:** `explorador-defensa-ens-resiliencia.zip`
* **SHA-256:** `a7d4a53cc3ef3ad64f1522a5ca9d6513e1f4ce2dd285015c78232c45fc1dc34b`

**En Linux o macOS (Terminal):**

```bash
sha256sum explorador-defensa-ens-resiliencia.zip
```

**En Windows (PowerShell):**

```powershell
Get-FileHash .\explorador-defensa-ens-resiliencia.zip -Algorithm SHA256
```
