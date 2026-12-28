---
title: "Estafas de falso soporte técnico y acceso remoto: cómo evitar que vacíen tu banco con AnyDesk o TeamViewer"
date: 2026-12-28 18:10:00 +0100
categories: [Divulgación y Guías, Prevención de Fraudes]
tags: [soporte-tecnico, acceso-remoto, anydesk, teamviewer, vishing, banca-online]
image:
  path: /assets/img/portada-auditor-falso-soporte-acceso-remoto.jpg
  alt: Ordenador portátil y teléfono sobre escritorio de madera con un escudo digital azul translúcido representando la protección frente al falso soporte técnico
download_file: auditor-falso-soporte-acceso-remoto.zip
download_sha256: 60bd1fb6bceb9af9b563728613d1430ab6e0ca827b0233d7f532033ecefe14d6
---

Las estafas de **falso soporte técnico** (*tech support scam*) combinan el miedo a una infección informática o a un robo bancario con la instalación de herramientas legítimas de asistencia remota. Una vez que la víctima concede acceso a su pantalla, los delincuentes toman el control del ordenador o del móvil y operan su banca online en tiempo real.

En esta guía explicamos cómo funcionan las dos variantes más activas en España y qué hacer en los primeros 60 segundos si alguien intenta tomar el control de tu dispositivo.

> Ningún banco, ni Microsoft, ni tu operadora de telefonía te pedirá jamás que instales **AnyDesk, TeamViewer, QuickSupport o RustDesk** para cancelar una transferencia o limpiar un virus.
{: .prompt-danger }

---

## 1. La ventana de falso virus a pantalla completa

El primer vector comienza mientras navegas por Internet (a menudo tras hacer clic en un anuncio malicioso o una web comprometida):

1. **Bloqueo visual y alarma sonora:** Se abre una pestaña a pantalla completa que simula una alerta crítica de Windows o del navegador, acompañada de una locución repetitiva advirtiendo que tus contraseñas y datos bancarios están siendo robados.
2. **El número de teléfono trampa:** La pantalla muestra un supuesto número gratuito de "soporte técnico oficial" e insiste en no apagar el equipo.
3. **El acceso remoto:** Si la víctima llama, el falso operador le guía paso a paso para descargar un programa de control remoto, finge ejecutar un diagnóstico en la consola de comandos y le exige el pago de una "licencia de reparación" o accede directamente a las contraseñas guardadas en el navegador.

### Cómo salir de la pantalla bloqueada sin llamar
No es un virus real dentro de tu ordenador, sino una simple página web en modo pantalla completa. Para cerrarla al instante:
* En **Windows**, pulsa `Alt + F4` o abre el Administrador de tareas con `Ctrl + Shift + Esc` y finaliza el proceso del navegador.
* En **macOS**, pulsa `Cmd + Q` para cerrar el navegador por completo.

---

## 2. La llamada del "departamento de seguridad" del banco

La segunda variante es aún más peligrosa porque se apoya en el *vishing* y el *spoofing* telefónico:

* **El pretexto de urgencia:** Recibes una llamada en la que afirman que se está ejecutando una transferencia no autorizada de varios miles de euros desde tu cuenta y que deben bloquearla de inmediato.
* **Instalación de asistencia remota en el móvil:** Te piden instalar una app de soporte remoto desde Google Play o App Store y dictarles el **código numérico de 9 o 10 dígitos** que aparece en pantalla.
* **La cortina negra:** Una vez conectados, activan la función de pantalla en negro (*privacy screen*) en tu dispositivo para que no veas lo que hacen mientras te piden que inicies sesión en tu banca online y valides códigos SMS de confirmación.

---

## 3. Protocolo de corte si ya has dado acceso remoto

Si te das cuenta durante la llamada de que estás ante un engaño y el supuesto técnico ya está dentro de tu pantalla, **actúa en este orden exacto**:

1. **Corta Internet físicamente:** Apaga el router Wi-Fi, desenchufa el cable de red o activa el **Modo Avión** en el móvil. Al perder la conexión, el atacante queda expulsado al instante.
2. **Cuelga el teléfono:** No atiendas a ninguna amenaza ni vuelvas a conectar el dispositivo a la red hasta haber eliminado la aplicación remota.
3. **Desinstala el cliente de acceso remoto:** Entra en la lista de aplicaciones instaladas de tu sistema y borra AnyDesk, TeamViewer, QuickSupport, RustDesk o cualquier herramienta instalada durante la llamada.
4. **Contacta con tu banco desde otro dispositivo:** Llama al teléfono oficial de atención al cliente (el que figura en el reverso de tu tarjeta) para bloquear las credenciales de banca digital y revisar los últimos movimientos.

Si quieres completar tu defensa frente a las llamadas y mensajes con los que inician estos engaños, revisa nuestras guías sobre [clonación de voz con IA y secuestro de WhatsApp](/posts/estafas-clonacion-voz-ia-secuestro-whatsapp/) y [smishing y spoofing de SMS](/posts/estafas-smishing-sms-suplantacion-marca/).

> Nunca autorices una operación en tu aplicación bancaria si alguien al teléfono te está dictando los pasos con la pantalla compartida.
{: .prompt-warning }

---

## 4. Utilidad Offline #42: Auditor de Falso Soporte Técnico y Acceso Remoto

Para ayudarte a identificar una pantalla fraudulenta o guiar paso a paso el corte de emergencia y desinfección de un equipo, he preparado la **Utilidad Offline #42**. Funciona 100 % en local en tu navegador (*zero-knowledge*), sin conexión a Internet ni envío de datos.

* [Descargar Utilidad Offline #42 — auditor-falso-soporte-acceso-remoto.zip](/assets/downloads/auditor-falso-soporte-acceso-remoto.zip)

<details>
<summary>Verificación criptográfica (SHA-256)</summary>

Comprueba la integridad del paquete descargado verificando su huella SHA-256 antes de abrir el archivo HTML en tu navegador:

```text
Archivo: auditor-falso-soporte-acceso-remoto.zip
SHA-256: 60bd1fb6bceb9af9b563728613d1430ab6e0ca827b0233d7f532033ecefe14d6
```

En Linux o macOS ejecuta `sha256sum auditor-falso-soporte-acceso-remoto.zip` y en Windows PowerShell utiliza `Get-FileHash auditor-falso-soporte-acceso-remoto.zip -Algorithm SHA256`.

</details>

> Recuerda que tras desplegar nuevas entradas en este blog, si tu navegador mantiene en caché una versión anterior del *Service Worker*, puedes forzar la recarga completa limpiando los datos del sitio desde el icono del candado o pulsando `Ctrl + Shift + R`.
{: .prompt-tip }
