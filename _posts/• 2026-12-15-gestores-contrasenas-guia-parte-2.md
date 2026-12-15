---
title: "Gestores de contraseñas (Parte 2): Cómo crear tu contraseña maestra e instalar Bitwarden o Proton Pass paso a paso"
date: 2026-12-15 01:15:00 +0100
categories: [Protección Personal, Contraseñas]
tags: [contraseñas, gestor de contraseñas, bitwarden, proton pass, windows, linux, macos, android]
image:
  path: /assets/img/portada-gestores-instalacion.jpg
  alt: Ordenador portátil y teléfono móvil sincronizados en un escritorio representando la instalación multiplataforma de un gestor de contraseñas
---

En la [primera parte de esta guía](/posts/gestores-contrasenas-guia-parte-1/) vimos por qué repetir contraseñas es el mayor riesgo para tus cuentas y comparamos las dos mejores opciones gratuitas y de código abierto del mercado: **Bitwarden** y **Proton Pass**.

Ahora pasamos a la práctica. El orden más cómodo para configurarlo todo sin líos es crear tu cuenta maestra y configurar la extensión del navegador en el ordenador primero, y después instalar las aplicaciones en el resto de tus dispositivos (Windows, Mac, Linux y móvil).

---

## Fase 1: Preparación inicial (hazlo una sola vez)

Antes de descargar programas en cada sistema operativo, crea tu cuenta principal desde cualquier navegador web:

* **Para Bitwarden:** Entra en [bitwarden.com](https://bitwarden.com) y pulsa en **Crear cuenta**.
* **Para Proton Pass:** Entra en [pass.proton.me](https://proton.me) y pulsa en **Crear una cuenta gratuita**.

### Cómo crear una contraseña maestra fuerte y fácil de recordar

No uses símbolos imposibles ni fechas de nacimiento. El método más seguro y cómodo hoy en día es una **frase de paso** (*passphrase*) formada por 4 o 5 palabras aleatorias sin relación entre sí separadas por guiones y un número:

* **Ejemplo:** `Cafetera-Verde-Montaña-Reloj-84` o `Silla-Naranja-Teclado-Invierno-92`.

Es muy fácil de teclear y memorizar para una persona, pero prácticamente imposible de descifrar para un ordenador.

> Apunta tu contraseña maestra inmediatamente en tu libreta física y guárdala en un cajón bajo llave en casa. Activa también la [verificación en dos pasos (2FA)](/posts/guia-autenticacion-dos-pasos-2fa-passkeys/) en esa cuenta maestra: si alguien llegara a descubrir tu clave maestra, seguirá sin poder abrir tu bóveda sin ese segundo código.
{: .prompt-warning }

---

## Fase 2: Configuración por sistema operativo

### 1. Navegador web (el paso más importante en ordenador)

La aplicación de escritorio sirve para administrar tu bóveda con comodidad, pero lo que rellena contraseñas automáticamente al navegar por Internet es la **extensión del navegador** (Chrome, Firefox, Edge o Brave):

1. Entra en la tienda oficial de extensiones de tu navegador e instala **Bitwarden** o **Proton Pass**.
2. **Fija el icono en la barra superior:** Pulsa el icono de la pieza de puzle (arriba a la derecha) y haz clic en la **chincheta** junto al gestor para tenerlo siempre visible.
3. Inicia sesión con tu correo y tu contraseña maestra.
4. **Desactiva el gestor integrado del navegador:** Ve a los ajustes de Chrome, Edge o Firefox > *Contraseñas* y desactiva la opción **"Ofrecer guardar contraseñas"** para evitar que dos gestores compitan en pantalla cada vez que entres en una web.

---

### 2. Windows (10 y 11)

#### Bitwarden en Windows
1. Descarga el instalador `.exe` desde [https://bitwarden.com](https://bitwarden.com) (o instálalo desde la Microsoft Store).
2. Abre la aplicación, inicia sesión y entra en **Archivo > Ajustes**.
3. Activa **Desbloquear con Windows Hello** (si usas huella dactilar, reconocimiento facial o PIN de Windows) para no tener que escribir la contraseña maestra entera cada vez.

#### Proton Pass en Windows
1. Descarga la aplicación de escritorio desde [proton.me/pass/download](https://proton.me).
2. Ejecuta el instalador, inicia sesión y ve a **Ajustes > Seguridad** para activar el desbloqueo rápido con **PIN o Windows Hello**.

---

### 3. macOS (Mac)

#### Bitwarden en Mac
1. Descárgalo desde la **Mac App Store** (es necesario usar la versión de la App Store si quieres desbloquear con huella dactilar).
2. Abre la app, inicia sesión y entra en **Ajustes > Seguridad** para activar **Desbloquear con Touch ID**.

#### Proton Pass en Mac
1. Descarga el archivo `.dmg` desde [proton.me/pass/download](https://proton.me) y arrastra el icono a la carpeta **Aplicaciones**.
2. Inicia sesión y activa **Touch ID** dentro de los ajustes de seguridad de la aplicación.

---

### 4. Linux (Ubuntu, Debian, Fedora, Arch...)

#### Bitwarden en Linux
* **Ubuntu / Debian / Linux Mint:** Descarga el paquete `.deb` desde [https://bitwarden.com](https://bitwarden.com) o instálalo desde la terminal mediante Snap o Flatpak:

```bash
flatpak install flathub com.bitwarden.desktop
```

* **Fedora / Red Hat:** Descarga el paquete oficial `.rpm` desde su página de descargas.
* **Cualquier distribución (Universal):** También ofrece un archivo `AppImage` portátil que funciona sin necesidad de instalación.

#### Proton Pass en Linux
* **Ubuntu / Debian / Linux Mint:** Descarga el paquete `.deb` desde [proton.me/pass/download](https://proton.me) e instálalo con doble clic o desde la terminal:

```bash
sudo apt install ./ProtonPass*.deb
```

* **Fedora / Red Hat:** Descarga el paquete `.rpm` desde la misma página oficial.
* **Otras distribuciones:** Puedes usar Proton Pass directamente a través de la extensión del navegador o desde su versión web (`pass.proton.me`).

---

### 5. Android (y iPhone)

El paso fundamental en el móvil es decirle al sistema operativo que deje de usar el gestor de Google o Apple y utilice el nuevo como herramienta principal:

1. Descarga **Bitwarden** o **Proton Pass** desde Google Play Store (o App Store en iPhone) e inicia sesión.
2. **Activa el autocompletado del sistema:**
   * En **Android:** Abre la app del gestor, ve a **Ajustes > Autocompletar** (*Autofill*) y activa el interruptor. El teléfono te llevará a *Ajustes > Contraseñas y cuentas > Servicio de autocompletar*: selecciona **Bitwarden** o **Proton Pass** en lugar de Google.
   * En **iPhone (iOS):** Ve a los *Ajustes del iPhone > General > Autorrelleno y contraseñas*, activa la casilla de tu nuevo gestor y desmarca la app Contraseñas de Apple si quieres evitar duplicados.
3. **Activa la biometría:** Dentro de los ajustes de seguridad de la app, activa **Desbloquear con huella dactilar / biometría** (o Face ID) para abrir tus claves con un toque en un segundo.

> Al activar el desbloqueo biométrico o por PIN en tus dispositivos, el gestor seguirá pidiéndote la contraseña maestra completa tras reiniciar el equipo o si pasan varios días sin usarlo, asegurando que nunca la olvides.
{: .prompt-tip }

---

**En la Parte 3 y última entrega de esta serie** veremos cómo importar de golpe todas las contraseñas que tenías guardadas en tu navegador, cómo borrarlas por completo tanto de tu ordenador como de la nube (para protegerte de virus *infostealers*) y cómo hacer copias de seguridad cifradas en un pendrive.
