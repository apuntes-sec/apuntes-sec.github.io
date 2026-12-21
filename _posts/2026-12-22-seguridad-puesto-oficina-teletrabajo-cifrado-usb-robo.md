---
title: "Seguridad en el puesto de oficina y teletrabajo: cifrado, USB y qué hacer si pierdes el portátil"
date: 2026-12-22 00:01:00 +0100
categories: [Divulgación y Guías, Oficina y Teletrabajo]
tags: [teletrabajo, oficina, bitlocker, filevault, cifrado, usb, rgpd, incibe]
download_file: auditor-puesto-trabajo-robo-equipo.zip
download_sha256: 1b15edea9057bbdadbda9189eeba9bd5ddab5148f5465580bc044430097a5f28
image:
  path: /assets/img/portada-auditor-puesto-trabajo-robo-equipo.jpg
  alt: Escenario editorial con ordenador portátil en escritorio de oficina y escudo digital azul de protección en movilidad
---

Entre el trabajo híbrido, las reuniones fuera del despacho y los desplazamientos en tren o avión, el mayor punto débil de una empresa suele estar fuera del perímetro de la oficina. Un portátil olvidado sin cifrar o una memoria USB encontrada en el suelo bastan para comprometer contratos, nóminas y credenciales corporativas.

> **Descarga la utilidad gratuita 100 % offline:** Junto a esta guía tienes disponible el paquete [auditor-puesto-trabajo-robo-equipo.zip](/assets/downloads/auditor-puesto-trabajo-robo-equipo.zip). Incluye una ficha local imprimible para registrar el número de serie del equipo, evaluar los 6 controles esenciales del puesto y tener a mano el protocolo de reacción en los primeros 30 minutos ante pérdida o robo.
{: .prompt-tip }

---

## 1. Cifrado completo de disco: tu mejor seguro ante un robo físico

Si alguien sustrae tu ordenador portátil y el disco no está cifrado, basta con extraer la unidad SSD y conectarla a otro equipo para leer todos los archivos sin necesidad de conocer tu contraseña de Windows o macOS.

* **En Windows Pro / Enterprise:** Activa **BitLocker** desde *Panel de control > Sistema y seguridad > Cifrado de unidad BitLocker* y guarda la clave de recuperación de 48 dígitos en tu gestor de contraseñas corporativo (nunca en un papel pegado al maletín).
* **En macOS:** Activa **FileVault** en *Ajustes del Sistema > Privacidad y seguridad > FileVault*.
* **Por qué importa también a nivel legal:** Bajo el RGPD, si un portátil robado contiene datos personales de clientes o empleados pero estaba **íntegramente cifrado con una clave segura**, el riesgo de acceso no autorizado se mitiga drásticamente a la hora de evaluar la brecha ante la Agencia Española de Protección de Datos (AEPD).

---

## 2. Riesgos cotidianos en la oficina y en movilidad

| Amenaza habitual | Cómo se produce en el día a día | Medida preventiva inmediata |
| :--- | :--- | :--- |
| **Memorias USB desconocidas o cargadores públicos** | Conectar un pendrive encontrado en recepción o usar puertos USB abiertos en estaciones y hoteles (*juice jacking* / *BadUSB*). | No conectar nunca soportes externos no verificados y utilizar un adaptador de corriente propio o un bloqueador de datos USB (*USB data blocker*). |
| **Miradas indiscretas (*Shoulder surfing*)** | Trabajar con hojas de cálculo, nóminas o correos confidenciales en cafeterías, trenes o salas de espera. | Colocar un filtro de privacidad polarizado en la pantalla del portátil y bloquear sesión siempre (`Win + L` o `Ctrl + Cmd + Q`) al levantarse. |
| **Redes Wi-Fi abiertas sin cifrar** | Conectarse al Wi-Fi gratuito de un hotel o aeropuerto sin túnel cifrado. | Compartir datos desde el teléfono móvil o activar siempre la **VPN corporativa** antes de abrir el correo o carpetas compartidas. |

---

## 3. Qué hacer en los primeros 30 minutos si pierdes o te roban el equipo

1. **Bloqueo y borrado remoto inmediato (Minutos 0 a 5):** Accede desde otro dispositivo a tu cuenta de administración (**Microsoft Intune**, **Google Workspace** o **Buscar de Apple**) para lanzar la orden de bloqueo y borrado remoto. Si el portátil tenía módem LTE/5G o se ha perdido también el móvil de empresa, llama a la operadora para suspender la SIM.
2. **Revocación de sesiones activas (Minutos 5 a 15):** Cierra todas las sesiones abiertas en el correo electrónico, el gestor de contraseñas, la VPN y las aplicaciones en la nube, y cambia la contraseña maestra.
3. **Notificación interna y denuncia (Minutos 15 a 30):** Avisa al departamento de sistemas o al Delegado de Protección de Datos (DPD) y acude a comisaría aportando el **Número de Serie (`S/N`)** o **IMEI** que dejaste anotado en tu ficha preventiva. Si necesitas orientación urgente en España, puedes llamar al teléfono gratuito **017 de INCIBE**.

> **El error más común tras un robo:** Esperar a la mañana siguiente para avisar por miedo o vergüenza. Los primeros 15 minutos son decisivos para revocar los *tokens* de sesión antes de que el atacante acceda al correo corporativo.
{: .prompt-danger }

---

## Verificación de integridad del archivo (`SHA-256`)

Puedes comprobar la integridad del paquete descargado antes de abrirlo ejecutando el siguiente comando en tu terminal:

```bash
# En Linux / macOS:
sha256sum auditor-puesto-trabajo-robo-equipo.zip

# En Windows (PowerShell):
Get-FileHash auditor-puesto-trabajo-robo-equipo.zip -Algorithm SHA256
```

El resultado debe coincidir exactamente con esta huella digital:

```text
1b15edea9057bbdadbda9189eeba9bd5ddab5148f5465580bc044430097a5f28
```
