---
title: "Qué ha pasado con las actualizaciones de Microsoft de diciembre de 2026: por qué todos hablan de estos parches"
date: 2026-12-14 02:15:00 +0100
categories: [Actualidad Comentada, Vulnerabilidades]
tags: [microsoft, windows update, parches, cve, ciberataques, incibe]
image:
  path: /assets/img/portada-parches-microsoft.jpg
  alt: Ordenador portátil mostrando un icono de actualización de seguridad en un escritorio moderno
---

En el artículo anterior analizamos el ciberataque sufrido por la Dirección General del Tesoro de Francia tras aprovecharse *"una vulnerabilidad crítica reciente en un software de Microsoft"*. Esta semana de diciembre de 2026 ha sido especialmente intensa en materia de seguridad para el ecosistema Windows.

El **8 de diciembre**, durante su actualización mensual habitual (*Patch Tuesday*), Microsoft publicó soluciones para **1.329 vulnerabilidades**. Apenas dos días después, el **10 de diciembre**, la compañía tuvo que lanzar un **parche de emergencia fuera de calendario** al detectar ataques activos contra servidores web Windows. En este apunte explicamos en lenguaje sencillo qué ha fallado y cómo comprobar que tu equipo está protegido.

---

## El boletín de diciembre en cifras

Según el aviso oficial publicado por el **INCIBE** (Instituto Nacional de Ciberseguridad de España), la actualización de diciembre corrige fallos en Windows, Microsoft Office, Exchange Server, SharePoint, Azure y .NET Framework:

* **1.329 vulnerabilidades corregidas** en total (más de 800 afectan directamente a distintas versiones de Windows y más de 200 a Office).
* **30 fallos clasificados como críticos**, capaces de permitir que un atacante tome el control de un sistema o eleve sus permisos sin autorización.

---

## Las 4 vulnerabilidades más peligrosas de esta semana

Aunque la lista técnica es enorme, los expertos en ciberseguridad han puesto el foco en cuatro fallos concretos porque ya estaban siendo aprovechados por atacantes o tienen un impacto muy alto:

### 1. El parche de emergencia en servidores web IIS (`CVE-2026-105519`)
Es el fallo que obligó a Microsoft a publicar una actualización urgente el jueves 10 de diciembre, fuera de su calendario normal. Afecta a **Internet Information Services (IIS)**, el programa integrado en Windows que utilizan miles de empresas y organismos públicos para alojar sus páginas web y portales internos. Permite a un atacante remoto saltarse las barreras de acceso sin tener usuario ni contraseña y ejecutar código en el servidor.

### 2. *NemesIIS* en .NET Framework (`CVE-2026-142748`)
Bautizada por los investigadores como **NemesIIS**, esta vulnerabilidad crítica en el componente ASP.NET permite a un atacante enviar una petición web manipulada a un servidor Windows y ejecutar programas maliciosos de forma remota, sin que nadie haga clic en ningún enlace. Horas después de hacerse pública su existencia, ya se detectaron escaneos masivos en Internet buscando servidores sin actualizar.

### 3. Suplantación en servidores de correo Exchange (`CVE-2026-145693`)
Afecta a **Microsoft Exchange Server** (el sistema de correo que emplean muchas organizaciones) y permite realizar ataques de suplantación (*spoofing*) a través de la red para engañar a los usuarios o interceptar sesiones.

### 4. Salto de bloqueo físico en Windows Narrator (`CVE-2026-135312`)
Este fallo afecta directamente a equipos de escritorio con Windows. Permite que una persona con **acceso físico al ordenador** (por ejemplo, un portátil perdido o desatendido en una oficina o cafetería) utilice la herramienta de accesibilidad *Narrador* desde la pantalla de bloqueo para saltarse el inicio de sesión y ejecutar código con permisos elevados.

> **Por qué los ataques empiezan horas después de salir el parche:** Cuando Microsoft publica una actualización, los grupos de ciberdelincuentes comparan el código antiguo con el nuevo para descubrir exactamente dónde estaba el fallo y automatizar ataques contra quienes tardan días o semanas en actualizar.
{: .prompt-warning }

---

## ¿Me afecta esto en mi ordenador personal de casa?

Si utilizas **Windows 10 o Windows 11** en casa para navegar, trabajar o estudiar, la respuesta es tranquilizadora pero requiere acción:

* **Los fallos más graves (`CVE-2026-105519` y `NemesIIS`)** apuntan principalmente a **servidores web empresariales e institucionales** que están expuestos directamente a Internet. Un ordenador doméstico normal no suele tener activado el servidor web IIS.
* **Sin embargo, tu PC sí recibe cientos de correcciones críticas** este mes (incluidas mejoras en Windows, Office, DirectX y Defender) que cierran puertas a virus y troyanos habituales.

---

## Cómo comprobar en 1 minuto que tienes los parches instalados

1. Pulsa la tecla **Windows** y escribe **Buscar actualizaciones** (o entra en *Inicio > Configuración > Windows Update*).
2. Haz clic en el botón **Buscar actualizaciones**.
3. Si aparecen actualizaciones pendientes de diciembre de 2026 (por ejemplo, paquetes acumulativos como `KB5143578` o `KB5143579` en Windows 11, o `KB5143583` en Windows 10), deja que se descarguen y **reinicia el ordenador** para que los cambios queden aplicados.
4. **Activa el bloqueo automático de pantalla:** Para protegerte de fallos físicos como el del Narrador, configura tu portátil para que pida contraseña o PIN en cuanto cierres la tapa o pasen 2 minutos de inactividad, y nunca lo dejes desatendido en lugares públicos.

> **En el próximo apunte de esta serie:** Veremos qué ocurre después de una gran brecha de datos y cómo blindarte paso a paso frente a las campañas de *phishing* que utilizan información real filtrada para engañarte.
{: .prompt-tip }
