---
title: "Estrenar móvil, tablet o PC en Reyes y Navidad: guía paso a paso para configurarlo seguro desde el primer minuto"
date: 2026-12-22 00:50:00 +0100
categories: [Divulgación y Guías, Dispositivos y Hogar]
tags: [estrenar movil, configurar android seguro, configurar iphone seguro, cifrado bitlocker, privacidad dispositivos, navidad]
download_file: asistente-configuracion-dispositivo-nuevo.zip
download_sha256: d519056aa2b0016a0fc96204b50063dd75ef02819147e7b62c8097d02f9eb607
image:
  path: /assets/img/portada-asistente-configuracion-dispositivo-nuevo.jpg
  alt: Escudo digital azul sobre un teléfono móvil nuevo, una tableta y un ordenador portátil en un escritorio de madera
  ---

Estrenar un teléfono móvil, una tableta o un ordenador portátil durante las fiestas es uno de los momentos más ilusionantes del año, pero también el instante en el que solemos cometer más descuidos de seguridad por las prisas de pasar fotos, instalar aplicaciones y empezar a usarlo.

Dedicar **quince minutos antes de migrar tus cuentas bancarias o tu correo principal** marca la diferencia entre tener un dispositivo blindado frente a robos y rastreadores o dejar expuestos tus datos desde el primer encendido.
> **Descarga la utilidad interactiva gratuita:** Puedes [descargar asistente-configuracion-dispositivo-nuevo.zip]({{ '/assets/downloads/asistente-configuracion-dispositivo-nuevo.zip' | relative_url }}) directamente desde aquí para abrir en tu navegador (100 % *offline*, sin conexiones externas) un asistente interactivo con listas de verificación separadas para **Android**, **iPhone/iPad** y **ordenadores Windows/macOS**.
{: .prompt-tip }
## 1. Antes de iniciar sesión: actualizaciones y bloqueo físico

El primer impulso al sacar un dispositivo de la caja es introducir tu cuenta de Google, Apple o Microsoft y restaurar la copia de seguridad. Sin embargo, los equipos suelen llevar meses almacenados desde su fabricación y llegan sin los últimos parches de seguridad.

* **Actualiza el sistema operativo antes de nada:** Conéctate al Wi-Fi de casa, omite si es posible el inicio de sesión inicial (o complétalo sin restaurar aún aplicaciones de terceros) y acude directamente a *Actualización del sistema* o *Windows Update* hasta que no queden parches pendientes.
* **Configura un código robusto de desbloqueo:** Descarta los PIN de 4 cifras o los patrones sencillos dibujados sobre la pantalla (fáciles de deducir por la marca de grasa en el cristal). Usa un código numérico de **al menos 6 dígitos** o alfanumérico, y activa la biometría (huella o reconocimiento facial) para el uso cotidiano.
* **Activa la localización y el bloqueo antirrobo:** Asegúrate de tener encendido *Encontrar mi dispositivo* en Android o *Buscar mi iPhone* junto con la *Protección en caso de robo del dispositivo* en iOS.

## 2. Privacidad inicial y limpieza de software innecesario

Muchos teléfonos y ordenadores nuevos incluyen aplicaciones promocionales preinstaladas (*bloatware*), permisos de telemetría activados por defecto y vistas previas que muestran tus códigos SMS en la pantalla bloqueada.

| Ajuste clave | Qué debes revisar al estrenar | Por qué te protege |
| :--- | :--- | :--- |
| **Notificaciones en bloqueo** | Oculta el contenido sensible de mensajes y notificaciones cuando la pantalla está bloqueada. | Evita que cualquiera que coja tu móvil de la mesa lea códigos de verificación bancaria o mensajes privados. |
| **Aplicaciones preinstaladas** | Desinstala o deshabilita juegos, navegadores duplicados y antivirus de prueba que no vayas a usar. | Reduce la superficie de exposición, ahorra batería y evita conflictos con la protección nativa del sistema. |
| **DNS privado / cifrado** | Configura un DNS cifrado con filtrado básico (por ejemplo, `dns.quad9.net`) en los ajustes de red. | Bloquea dominios maliciosos conocidos y reduce el rastreo publicitario en todas las aplicaciones. |
| **Cifrado de disco (PC)** | Comprueba que **BitLocker** (Windows) o **FileVault** (macOS) están activos y guarda la clave fuera del equipo. | Si te roban el portátil, nadie podrá extraer el disco SSD para leer tus documentos y fotos. |

> **Cuidado con las claves de recuperación:** Si activas el cifrado completo del disco en tu ordenador nuevo o la protección avanzada de datos en la nube, anota la clave de recuperación en papel y guárdala bajo llave. Si olvidas tu contraseña y pierdes esa clave, ni el fabricante ni ningún técnico podrá descifrar tus archivos.
{: .prompt-warning }

## 3. Cómo migrar tus cuentas y retirar el dispositivo antiguo sin riesgos

Uno de los errores más habituales al cambiar de móvil es borrar el teléfono antiguo antes de comprobar que las aplicaciones de autenticación en dos pasos (2FA) y la banca digital funcionan en el nuevo.

1. **Traslada primero el gestor de contraseñas y la app Authenticator:** Abre tu aplicación de autenticación en el móvil nuevo, importa tus cuentas (o escanéalas desde tu respaldo) y verifica que genera los mismos códigos de 6 dígitos que el teléfono viejo.
2. **Vincula la banca móvil y los certificados digitales:** Accede a tus entidades bancarias y autoriza el nuevo terminal como dispositivo de confianza. Si tenías certificado digital de la FNMT o Cl@ve instalada, expórtalo con contraseña o vuelve a activarlo en el nuevo equipo.
3. **Anota el IMEI y el código PUK:** Marca `*#06#` en el teclado de llamadas del teléfono nuevo y apunta el número **IMEI** junto con el **PUK** de tu tarjeta SIM/eSIM. En caso de robo o extravío en España, necesitarás el IMEI para que tu operadora bloquee el terminal y para presentarlo en la denuncia ante la Policía Nacional o la Guardia Civil.
4. **Borra el dispositivo antiguo de forma segura:** Solo cuando hayas comprobado que tienes acceso completo a tu correo, mensajería, nube y bancos desde el equipo nuevo, cierra tus sesiones en el dispositivo anterior y ejecuta un **restablecimiento a valores de fábrica**.

Si tienes dudas durante la migración o detectas algún mensaje sospechoso haciéndose pasar por el servicio técnico de tu nuevo dispositivo, recuerda que en España cuentas con la línea gratuita y confidencial **017** de [INCIBE](https://www.incibe.es/linea-de-ayuda-en-ciberseguridad "Línea de ayuda en ciberseguridad 017 de INCIBE").

## Verificación de integridad del archivo (SHA-256)

Para comprobar antes de abrir el archivo que el paquete descargado coincide exactamente con el publicado en el blog, ejecuta en tu terminal:

* **Linux / macOS:**
  ```bash
  sha256sum asistente-configuracion-dispositivo-nuevo.zip
  ```
* **Windows (PowerShell):**
  ```powershell
  Get-FileHash .\asistente-configuracion-dispositivo-nuevo.zip -Algorithm SHA256
  ```

La huella digital `SHA-256` esperada es:

```text
d519056aa2b0016a0fc96204b50063dd75ef02819147e7b62c8097d02f9eb607
```
