---
title: "Ciberataques a ayuntamientos y diputaciones (caso Badajoz): cómo protegen la ley y la arquitectura pública tus trámites"
date: 2026-12-22 16:45:00 +0100
categories: [Divulgación y Guías, Actualidad y Administración Digital]
tags: [ciberataque, diputacion badajoz, administracion publica, ley 39 2015, plazos administrativos, ccn-cert, segmentacion]
download_file: asistente-tramites-sedes-caidas.zip
download_sha256: ffe78ab76df10bfcac2aea58a7d5a185d7eac529ad67101e5c0bdff18ca5976e
image:
  path: /assets/img/portada-asistente-tramites-sedes-caidas.jpg
  alt: Ordenador portátil con documentación administrativa sobre escritorio de madera protegido por un escudo digital azul
---

El reciente [ciberataque sufrido por la Diputación de Badajoz el 21 de diciembre de 2026](https://www.europapress.es/extremadura/noticia-diputacion-badajoz-sufre-ciberataque-suspende-forma-preventiva-servicios-informaticos-ayuntamientos-20261221204742.html), que obligó a suspender de forma preventiva la **Red Provincial de Comunicaciones Seguras** y dejó temporalmente sin acceso telemático a decenas de ayuntamientos de la provincia, vuelve a poner sobre la mesa una pregunta muy concreta para cualquier ciudadano: **¿qué ocurre con mis trámites, mis datos y los plazos legales cuando una administración desconecta sus servidores por seguridad?**

Comprender por qué los técnicos apagan la red entera y qué garantías ofrece la legislación española evita alarmas innecesarias y permite actuar con seguridad si tienes un plazo abierto.

> **Por qué se apaga toda la red ante una alerta:** Cuando una institución detecta actividad anómala interna, desconectar puestos de trabajo y cortar las comunicaciones con los ayuntamientos no significa necesariamente que los datos hayan sido robados. Es el protocolo estándar de contención preventiva para impedir que un posible *ransomware* o intruso realice **movimiento lateral** hacia las bases de datos municipales o los servidores de nóminas.
{: .prompt-info }

---

## 1. ¿Puede un ciberataque administrativo afectar al agua, la basura o la policía?

En escenarios graves o en redes mal diseñadas, un ataque podría llegar a impactar en servicios físicos, pero en la Administración española la **segmentación de redes** evita que una caída administrativa paralice la calle:

| Servicio esencial | Riesgo técnico teórico | Por qué suele mantenerse operativo |
| :--- | :--- | :--- |
| **Suministro de agua** | Depende de sistemas industriales (**OT / SCADA**) que controlan bombeo y potabilización. | Las redes industriales operan aisladas de la red administrativa de trámites (IT) y el corte preventivo frena el salto entre redes. |
| **Recogida de basuras** | Un cifrado en servidores de logística o pesaje puede desorganizar rutas. | La operativa física sobre el terreno y las concesionarias funcionan con sistemas independientes a la sede electrónica municipal. |
| **Policía Local y emergencias** | Podría bloquear el acceso administrativo a bases de datos de oficina. | Las comunicaciones por radio (como la red **TETRA**) y las patrullas operan sobre infraestructuras críticas separadas. |

---

## 2. Cómo te protege la Ley 39/2015 si tienes un plazo abierto

Si un ayuntamiento o diputación sufre una caída técnica o ciberincidente, la **Ley 39/2015 del Procedimiento Administrativo Común (LPAC)** impide que pierdas tus derechos o que caduque un plazo por causas ajenas a ti:

1. **Ampliación o suspensión de plazos (Art. 32.4):** Cuando una incidencia técnica imposibilita el funcionamiento ordinario de la sede electrónica, la Administración puede acordar una **ampliación general de los plazos no vencidos** o declarar inhábiles los días afectados, publicando la resolución oficial en cuanto se restablezca el servicio.
2. **Validez de registros alternativos (Art. 16.4):** Si necesitas presentar un escrito urgente con fecha improrrogable ante un ayuntamiento afectado, puedes presentarlo válidamente en cualquier otro registro público operativo —como el **Registro Electrónico General (REG)** de la Administración General del Estado, la ventanilla única de tu comunidad autónoma o mediante **correo administrativo en una oficina de Correos**— conservando la fecha de entrega original.

---

## 3. Cuatro resguardos que debes guardar durante un corte

* **Justificante oficial del registro alternativo:** El recibo electrónico o presencial donde figuren la fecha, la hora exacta y el organismo de destino.
* **Copia sellada del escrito:** Si acudes presencialmente o usas Correos, exige el sello fechado en la primera página de tu copia.
* **Captura de pantalla del fallo:** Una imagen con fecha y hora donde se aprecie el error de acceso a la sede electrónica afectada o el aviso oficial de suspensión.
* **Resolución de ampliación de plazos:** Una vez restablecida la normalidad, descarga el acuerdo oficial que declara los días inhábiles o el nuevo margen de presentación.

> Si necesitas orientación ante incidentes digitales o dudas sobre notificaciones sospechosas aprovechando una caída de servicio, recuerda que en España cuentas con el teléfono gratuito **017** de **INCIBE** ([https://www.incibe.es](https://www.incibe.es)), mientras que la gestión técnica de incidentes en el sector público corresponde al **CCN-CERT** ([https://www.ccn-cert.cni.es](https://www.ccn-cert.cni.es)).
{: .prompt-tip }

---

## 4. Herramienta offline: Asistente de Trámites ante Caídas de Sedes

Para organizar tus justificantes legales y tener a mano los pasos de la Ley 39/2015 durante cualquier interrupción de servicio público, tienes disponible nuestra utilidad gratuita **100 % offline (*zero-knowledge*)**:

* **Checklist legal paso a paso:** Verifica qué evidencias y justificantes conservar según los artículos 16.4 y 32.4 de la LPAC.
* **Generador de hoja de control de expediente:** Registra en local el organismo afectado, el trámite, la fecha límite y el asiento del registro alternativo utilizado, descargándolo en `.txt`.

[Descargar Asistente de Trámites y Ley 39/2015 (.zip)](/assets/downloads/asistente-tramites-sedes-caidas.zip)

---

## Verificación de integridad del archivo (SHA-256)

Antes de abrir el paquete descargado, puedes comprobar que su huella criptográfica coincide exactamente con la original publicada:

* **Archivo:** `asistente-tramites-sedes-caidas.zip`
* **SHA-256:** `ffe78ab76df10bfcac2aea58a7d5a185d7eac529ad67101e5c0bdff18ca5976e`

**En Linux o macOS (Terminal):**

```bash
sha256sum asistente-tramites-sedes-caidas.zip
```

**En Windows (PowerShell):**

```powershell
Get-FileHash .\asistente-tramites-sedes-caidas.zip -Algorithm SHA256
```
