---
title: "Ciberseguridad intergeneracional: cómo proteger a mayores y menores en casa sin invadir su privacidad"
date: 2026-12-22 00:05:00 +0100
categories: [Divulgación y Guías, Familia y Hogar]
tags: [ciberseguridad familiar, personas mayores, menores, control parental, dns privado, estafas, incibe]
download_file: guia-configuracion-familiar-segura.zip
download_sha256: 9d471d432572d74f971bea93cef8270655318cae5a2474917ae3cb41d00749ac
image:
  path: /assets/img/portada-guia-configuracion-familiar-segura.jpg
  alt: "Portada sobre ciberseguridad familiar para proteger a personas mayores y menores en el hogar"
---

En la mayoría de los hogares conviven dos perfiles con necesidades digitales muy distintas pero igual de expuestos a los engaños actuales: las **personas mayores**, objetivo prioritario de las estafas telefónicas, los SMS bancarios falsos y el fraude del hijo en apuros por WhatsApp; y los **menores**, expuestos a compras accidentales, retos virales, contacto con desconocidos y robo de cuentas de videojuegos.

Proteger ambos entornos no consiste en instalar programas invasivos ni en prohibir el uso de la tecnología, sino en aplicar **barreras técnicas silenciosas** (como el filtrado DNS y los límites bancarios) acompañadas de acuerdos claros en familia.

> **Descarga la utilidad interactiva 100 % *offline*:** Puedes bajar el paquete `guia-configuracion-familiar-segura.zip` desde el botón de esta entrada o desde la sección **Herramientas y Descargas** para generar e imprimir una ficha personalizada para mayores o menores sin que ningún dato salga de tu navegador.
{: .prompt-tip }

## 1. Perfil Personas Mayores: frenar el engaño antes de que ocurra

Los ciberdelincuentes aprovechan la urgencia emocional y el respeto a la autoridad para lograr que la víctima realice una transferencia o instale una aplicación de control remoto. Estas cinco medidas reducen drásticamente ese riesgo sin complicar el uso diario del teléfono:

* **Filtro antispam de llamadas y Lista Robinson:** Activa el identificador y bloqueo de llamadas sospechosas en la aplicación *Teléfono* de Android o iOS y registra la línea en la Lista Robinson para reducir el ruido comercial y las llamadas fraudulentas.
* **La regla de la doble llamada (anti-estafa WhatsApp):** Acuerda en familia que, si llega un mensaje desde un número desconocido pidiendo dinero urgente (*«se me ha roto el móvil, hazme una transferencia»*), **nunca se responde por escrito**: se cuelga y se llama siempre al número antiguo guardado en la agenda.
* **DNS privado con bloqueo de *phishing*:** Configurar un servidor DNS filtrante gratuito como `dns.quad9.net` o `family.cloudflare-dns.com` en los ajustes de red del móvil bloquea automáticamente miles de webs falsas de bancos, Correos o la DGT antes de que lleguen a abrirse.
* **Topes diarios bajos en Bizum y transferencias:** Desde la aplicación de su entidad bancaria, ajusta el límite diario de Bizum y transferencias inmediatas a una cantidad pequeña acorde a sus gastos habituales.
* **Cero aplicaciones de asistencia remota por llamada entrante:** Explica con claridad que ningún banco, operadora ni técnico de Microsoft llama por teléfono pidiendo instalar `AnyDesk`, `TeamViewer` o `QuickSupport`.

> **Atención a la falsificación de voz con IA (*Vishing*):** Hoy bastan unos pocos segundos de audio extraídos de un vídeo público para imitar el timbre de voz de un familiar. Establecer una **palabra clave familiar** para emergencias reales neutraliza este engaño al instante.
{: .prompt-warning }

## 2. Perfil Menores: acompañar y filtrar sin espiar

Con niños y adolescentes, el control basado únicamente en revisar mensajes a escondidas suele romper la confianza y provoca que oculten los problemas cuando realmente necesitan ayuda. Es mucho más eficaz combinar **límites técnicos transparentes** con diálogo abierto:

| Ámbito | Medida técnica recomendada | Objetivo práctico |
| :--- | :--- | :--- |
| **Navegación y red** | DNS familiar (`family.cloudflare-dns.com`) en el router y en el móvil | Bloquea contenido adulto, webs maliciosas y rastreadores sin instalar software pesado. |
| **Tiendas y pagos** | *Family Link* (Android) o *En Familia* (Apple) con aprobación de compra | Impide descargas de aplicaciones no adecuadas y cargos accidentales dentro de juegos. |
| **Redes sociales** | Cuentas privadas por defecto y mensajes directos restringidos | Evita que desconocidos puedan escribirles o ver su ubicación e historial de publicaciones. |
| **Cuentas y juegos** | Autenticación en dos pasos (2FA) con app autenticadora | Protege perfiles de Steam, Roblox, PlayStation, Nintendo y correo frente a robos. |
| **Privacidad física** | Revisión de permisos de cámara, micrófono y ubicación exacta | Limita el acceso de aplicaciones de terceros únicamente a lo imprescindible. |

## 3. Cómo usar el Generador Offline de Perfiles Familiares

La utilidad incluida en **`guia-configuracion-familiar-segura.zip`** es un único archivo HTML autónomo pensado para preparar en cinco minutos una hoja de referencia práctica para casa:

1. **Descomprime el archivo `.zip`** en tu ordenador y haz doble clic sobre `guia-configuracion-familiar-segura.html` (funciona sin conexión a Internet).
2. **Elige el perfil adecuado** (*Personas Mayores* o *Menores y Adolescentes*) y marca las medidas que vayas dejando configuradas en su teléfono, tableta u ordenador.
3. **Imprime o guarda la ficha en PDF** con los teléfonos oficiales de ayuda en España (**017 de INCIBE**, **091**, **062** y teléfono de bloqueo bancario) para tenerla a mano junto al router o en la agenda de casa.

## 4. Verificación de integridad del archivo (`SHA-256`)

Para comprobar que el paquete descargado no ha sido alterado, ejecuta uno de estos comandos en tu terminal:

* **Linux / macOS:**
  ```bash
  sha256sum guia-configuracion-familiar-segura.zip
  ```
* **Windows (PowerShell):**
  ```powershell
  Get-FileHash .\guia-configuracion-familiar-segura.zip -Algorithm SHA256
  ```

La huella `SHA-256` oficial de esta versión debe coincidir exactamente con:

```text
9d471d432572d74f971bea93cef8270655318cae5a2474917ae3cb41d00749ac
```
