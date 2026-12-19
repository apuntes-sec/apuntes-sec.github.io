---
title: "Guía práctica de gestores de contraseñas: Bitwarden, Proton Pass y cómo migrar sin riesgos"
date: 2026-12-19 22:30:00 +0100
categories: [Divulgación y Guías, Contraseñas y Cuentas]
tags: [contraseñas, bitwarden, proton-pass, privacidad, seguridad-personal, incibe]
image:
  path: /assets/img/portada-guia-practica-gestores-contrasenas.jpg
  alt: Escenario editorial cálido con ordenador portátil, libreta de notas sobre escritorio de madera y escudo digital azul translúcido
---

Reutilizar contraseñas es el eslabón más débil y el fallo más común en la seguridad personal. Cuando una sola web sufre un robo de datos, los atacantes prueban esa misma combinación de correo y clave en todos los demás servicios, una técnica conocida como *credential stuffing*.

El problema no suele ser la pereza, sino que la memoria humana no está diseñada para recordar decenas de claves largas y distintas.

## Por qué es tan peligroso (el efecto dominó)

1. **Caes por culpa de terceros:** Aunque tengas mucho cuidado y no caigas en correos falsos (*phishing*), si una tienda online pequeña donde compraste hace tres años sufre un ataque, tu correo y tu contraseña acabarán en listas públicas en Internet.
2. **Ataques automatizados:** Existen programas que toman millones de esas combinaciones filtradas y las prueban automáticamente en bancos, correos electrónicos (Gmail, Outlook), redes sociales o plataformas de streaming. Si usas la misma clave, entran a la primera.

---

## Cómo solucionarlo sin volvernos locos (en 3 pasos)

La solución estándar hoy en día no es intentar memorizar más contraseñas, sino delegar esa tarea en herramientas seguras:

### 1. Usa un gestor de contraseñas

Es una caja fuerte digital cifrada donde guardas todas tus claves. Solo tienes que recordar una **única contraseña maestra** (larga y segura) para abrirlo; el programa genera y rellena automáticamente claves aleatorias e imposibles de adivinar para cada web.

* **Opciones gratuitas y fiables:** **Bitwarden** (código abierto y auditado), **Proton Pass**, o los gestores integrados en tu ecosistema si usas un solo tipo de dispositivo (**Contraseña de Apple / Llavero de iCloud** o el **Gestor de contraseñas de Google**).

### 2. Activa la verificación en dos pasos (2FA)

Incluso si alguien consigue adivinar o robar tu contraseña, no podrá entrar sin un segundo código temporal que llega a tu móvil.

* **Prioridad máxima:** Actívalo hoy mismo en tu **correo electrónico principal** (es la llave maestra para recuperar el resto de cuentas), en tu **banca online** y en tus **redes sociales**.
* **Mejor opción:** Usa una aplicación de códigos como *Google Authenticator*, *Ente Auth* o el propio gestor de contraseñas en lugar de los mensajes SMS, que son más vulnerables.

> En la sección **Divulgación y Guías** del menú tienes nuestra guía dedicada a la **Autenticación en dos pasos (2FA)**, donde explicamos cómo activar este segundo escudo paso a paso y qué hacer si pierdes el móvil.
{: .prompt-info }

### 3. Comprueba si tus datos ya se han filtrado

Puedes revisar de forma gratuita si tu correo electrónico aparece en alguna brecha de seguridad conocida:

* Entra en [Have I Been Pwned](https://haveibeenpwned.com) e introduce tu dirección de correo. Te dirá exactamente en qué webs se filtraron tus datos. Si ves alguna, cambia la contraseña de ese sitio y de cualquier otro donde hubieras usado la misma.

> **Consejo práctico para empezar hoy:** No hace falta que cambies 100 contraseñas de golpe. Empieza instalando un gestor y cambia únicamente las **4 o 5 más críticas**: tu correo principal, tu banco, tu cuenta de Apple/Google y la del operador de telefonía. El resto las vas cambiando poco a poco cada vez que inicies sesión en una web.
{: .prompt-tip }

---

## ¿Y una libreta, un boli y un cajón bajo llave en casa?

La libreta, el boli y el cajón bajo llave son una opción totalmente válida y mucho más segura que reutilizar contraseñas, aunque en el día a día tienen limitaciones importantes frente a un gestor digital en la nube.

De hecho, los expertos en ciberseguridad suelen recomendar un **sistema híbrido**: usar un gestor digital para el día a día y guardar en papel (en un sitio seguro en casa) la **contraseña maestra** y los códigos de recuperación de emergencia.

### Comparativa rápida: Gestor digital vs. Libreta en papel

| Característica | Gestor en la nube (ej. Bitwarden) | Papel y boli en un cajón |
| :--- | :--- | :--- |
| **Si se rompe el móvil o PC** | **No pierdes nada.** Instalas la app en un dispositivo nuevo, pones tu clave maestra y reaparece todo. | **No pierdes nada** (salvo incendio, robo o extravío físico). |
| **Protección contra phishing** | **Alta.** El gestor detecta si la web es falsa y no rellena la clave. | **Nula.** Si entras en una web clonada, tú mismo teclearás la clave sin darte cuenta. |
| **Comodidad de uso** | **Muy alta.** Genera y rellena claves de 20 caracteres aleatorios con un clic. | **Baja.** Acabas creando claves cortas y fáciles de teclear a mano, más débiles. |
| **Acceso fuera de casa** | **Inmediato** desde tu móvil en cualquier lugar. | **Imposible** si no llevas la libreta encima (y llevarla encima es arriesgado). |
| **Riesgo de ataque remoto** | **Muy bajo** (los datos viajan y se guardan cifrados de extremo a extremo). | **Cero.** Nadie puede hackear un papel desde Internet. |

---

## Por qué el gestor digital no te deja tirado si se rompe el aparato

Es un miedo muy lógico, pero los gestores modernos (como **Bitwarden**, **Proton Pass**, **1Password** o los de Apple/Google) no guardan tus contraseñas únicamente dentro de tu teléfono o tu ordenador:

1. **Copia sincronizada y cifrada:** Tus claves se guardan en los servidores del servicio totalmente cifradas (ni siquiera la empresa del gestor puede leerlas). Si hoy se te cae el móvil al agua o se quema el disco duro del ordenador, basta con iniciar sesión desde otro aparato con tu correo y tu contraseña maestra para recuperar todo al instante.
2. **Puedes exportar una copia:** Todos permiten descargar cada cierto tiempo un archivo con tus contraseñas para guardarlo en un pendrive o imprimirlo.

### La combinación ganadora (lo mejor de ambos mundos)

Si te da tranquilidad tener el respaldo físico en casa, esta es la forma más segura de combinarlos:

1. **Usa un gestor digital para el uso diario:** Te permite tener claves largas y únicas en cada web sin esfuerzo y te protege de páginas falsas.
2. **Usa la libreta y el cajón bajo llave como "caja negra":** Apunta en ese papel únicamente tu **contraseña maestra** del gestor y los códigos de recuperación de tu correo principal y tu banco. Así nunca te quedarás fuera aunque te falle la memoria o se rompan todos tus dispositivos a la vez.

---

## Bitwarden vs. Proton Pass: cuál elegir

Para cubrir **Windows, Mac, Android y Linux** sin pagar nada, **Bitwarden** es una opción extraordinaria por solidez y código abierto, aunque **Proton Pass** es una alternativa excelente si buscas una interfaz más moderna o funciones extra como alias de correo.

Ambos tienen aplicaciones nativas para Windows, Mac, Linux y Android, además de extensiones para todos los navegadores y cifrado de extremo a extremo.

### Comparativa: Bitwarden vs. Proton Pass (Versiones gratuitas)

| Característica | Bitwarden | Proton Pass |
| :--- | :--- | :--- |
| **Precio y límites** | **100 % gratuito** e ilimitado en todos tus dispositivos. | **Gratuito** e ilimitado en contraseñas y dispositivos. |
| **Código abierto y auditorías** | Código abierto y auditado anualmente por expertos independientes. | Código abierto y auditado (respaldado por los creadores de Proton Mail en Suiza). |
| **Soporte en Linux** | Excelente (paquetes oficiales `.deb`, `.rpm`, AppImage, Snap y Flatpak). | Muy bueno (paquetes `.deb`, `.rpm` y extensión web). |
| **Códigos 2FA integrados** | De pago (10 $/año), aunque puedes usar apps gratuitas aparte como *Ente Auth*. | **Incluidos gratis** (para las primeras cuentas). |
| **Alias de correo** | Requiere conectarlo con servicios externos. | **Incluidos gratis** (hasta 10 alias para ocultar tu correo real en webs). |
| **Diseño y uso** | Más sobrio y funcional; lleva más años en el mercado y es extremadamente estable. | Más moderno, visual y fácil de entender al principio. |

### Cuándo elegir cada uno

* **Elige Bitwarden si:** Buscas la opción más veterana, ligera, con mejor integración en **Linux** y sin ningún tipo de restricción ni aviso para pasarte a un plan de pago en el uso básico. Si algún día quieres las funciones extra (como el generador de códigos 2FA integrado), su plan de pago cuesta apenas 10 dólares al año.
* **Elige Proton Pass si:** Ya usas o te interesa el ecosistema de **Proton** (Proton Mail, Proton VPN), valoras una interfaz más moderna o quieres usar los **alias de correo** (direcciones temporales que reenvían mensajes a tu correo real para no dar tu email en tiendas online).

---

## Cómo empezar hoy mismo: guía paso a paso

Para configurar tanto **Bitwarden** como **Proton Pass** en todos tus sistemas, el orden más cómodo es crear la cuenta y la extensión en el ordenador primero, y después instalar las aplicaciones en el resto de dispositivos.

### Fase 1: Preparación inicial (Hazlo una sola vez)

Antes de instalar nada en cada sistema, crea tu cuenta principal desde cualquier navegador web:

* **Para Bitwarden:** Entra en [bitwarden.com](https://bitwarden.com) y pulsa en *Crear cuenta*.
* **Para Proton Pass:** Entra en [pass.proton.me](https://pass.proton.me) y pulsa en *Crear una cuenta gratuita*.

> **Consejo clave:** Usa como contraseña maestra una frase larga de 4 o 5 palabras aleatorias sin relación entre sí (por ejemplo: `Cafetera-Verde-Montaña-Reloj-84` o `Silla-Naranja-Teclado-Invierno-92`). Es muy fácil de teclear y recordar, pero imposible de descifrar para un ordenador. Apúntala inmediatamente en tu libreta bajo llave y activa también la verificación en dos pasos (2FA) de esa cuenta maestra.
{: .prompt-tip }

### Fase 2: Configuración por sistema operativo

#### 1. Navegador Web (Lo más importante en Windows, Mac y Linux)

La aplicación de escritorio sirve para gestionar tu bóveda, pero lo que rellena contraseñas automáticamente al navegar es la **extensión del navegador** (Chrome, Firefox, Edge o Brave):

1. Entra en la tienda de extensiones de tu navegador e instala [Bitwarden](https://bitwarden.com/download/) o [Proton Pass](https://proton.me/pass/download).
2. Fija el icono de la extensión en la barra superior del navegador (pulsando el icono de la pieza de puzle y luego la chincheta) para tenerlo siempre a mano.
3. Inicia sesión con tu correo y contraseña maestra.
4. **Desactiva el gestor del navegador:** Ve a los ajustes de Chrome/Edge/Firefox > *Contraseñas* y desactiva *"Ofrecer guardar contraseñas"* para evitar que dos gestores compitan en pantalla.

#### 2. Windows (10 y 11)

* **Bitwarden:**
  1. Descarga el instalador `.exe` desde [bitwarden.com](https://bitwarden.com/download/) (o búscalo en la *Microsoft Store*).
  2. Instala, inicia sesión y entra en *Archivo > Ajustes*: activa **Desbloquear con Windows Hello** (si usas huella, reconocimiento facial o PIN de Windows) para no tener que escribir la contraseña maestra entera cada vez.
* **Proton Pass:**
  1. Descarga la app de escritorio para Windows desde [proton.me/pass/download](https://proton.me/pass/download).
  2. Ejecuta el instalador, inicia sesión y en *Ajustes > Seguridad* activa el desbloqueo con PIN o Windows Hello.

#### 3. macOS (Mac)

* **Bitwarden:**
  1. Descárgalo desde la *Mac App Store* o desde [bitwarden.com](https://bitwarden.com/download/) (es necesario usar la versión de la App Store si quieres desbloquear con Touch ID).
  2. Abre la app, inicia sesión y ve a *Ajustes > Seguridad* para activar **Desbloquear con Touch ID**.
* **Proton Pass:**
  1. Descarga el archivo `.dmg` desde [proton.me/pass/download](https://proton.me/pass/download) y arrastra el icono a la carpeta *Aplicaciones*.
  2. Inicia sesión y activa **Touch ID** en los ajustes de seguridad de la aplicación.

#### 4. Linux (Ubuntu, Debian, Fedora, Arch, etc.)

* **Bitwarden:**
  * **En Ubuntu / Debian / Mint:** Descarga el paquete `.deb` desde su web oficial o instala por terminal:
    ```bash
    sudo snap install bitwarden
    ```
    O mediante Flatpak:
    ```bash
    flatpak install flathub com.bitwarden.desktop
    ```
  * **En Fedora / Red Hat:** Descarga el paquete `.rpm` desde su web oficial.
  * **Universal:** También ofrece un archivo **AppImage** que funciona en cualquier distribución sin instalar nada.
* **Proton Pass:**
  * **En Ubuntu / Debian / Mint:** Descarga el paquete `.deb` desde [proton.me/pass/download](https://proton.me/pass/download) e instálalo con doble clic o por terminal:
    ```bash
    sudo apt install ./ProtonPass*.deb
    ```
  * **En Fedora / Red Hat:** Descarga el paquete `.rpm` desde la misma página.
  * *(Nota: Si usas otra distribución, puedes usar Proton Pass directamente desde la extensión del navegador o su web `pass.proton.me`).*

#### 5. Android

El paso fundamental en Android es decirle al sistema que deje de usar el gestor de Google y use el nuevo:

1. Descarga **Bitwarden** o **Proton Pass** desde *Google Play Store* e inicia sesión.
2. **Activa el autocompletado:**
   * En la propia app, ve a *Ajustes > Autocompletar (o Autofill)* y activa el interruptor.
   * Android te llevará a los ajustes del sistema (*Ajustes > Contraseñas y cuentas > Servicio de autocompletar*): selecciona **Bitwarden** o **Proton Pass** en lugar de Google.
3. **Activa la biometría:** Dentro de los ajustes de seguridad de la app, activa **Desbloquear con huella dactilar / biometría** para abrir tus claves con el dedo en un segundo.

---

## Exportar una copia de seguridad y qué pasa si una app cierra

Cuando ya hayas guardado tus contraseñas principales, entra desde el ordenador a tu gestor (*Herramientas > Exportar bóveda*), elige el formato **JSON cifrado**, protégelo con una contraseña y guarda ese archivo en un pendrive dentro de tu cajón bajo llave. Así tendrás un respaldo completo aunque ocurra cualquier fallo.

### ¿Qué pasa si una de estas apps se abandona o quieres migrar a otra?

El archivo JSON cifrado solo sirve para volver a importarlo dentro de la misma aplicación, mientras que un **archivo CSV (o JSON sin cifrar) sí permite migrar tus contraseñas de un gestor a otro** sin problema.

Cada empresa utiliza su propio método para cifrar el archivo exportado, por lo que Proton Pass no puede abrir un JSON cifrado por Bitwarden (y viceversa). Sin embargo, todos los gestores serios incluyen herramientas de importación directa pensadas precisamente para cambiar de programa o rescatar tus datos si un servicio cierra:

1. **Importación directa entre gestores:** Tanto Proton Pass como Bitwarden (y otros como 1Password, KeePass o el propio Chrome/Firefox) tienen un menú de *Importar* donde seleccionas el nombre del gestor anterior y subes el archivo `.csv` o `.json` sin cifrar.
2. **Estándar abierto (KeePass):** Si un día no quisieras depender de ninguna empresa en la nube, puedes exportar ese `.csv` e importarlo en **KeePassXC**, un programa gratuito de código abierto que guarda tus contraseñas únicamente en un archivo local en tu ordenador.
3. **Almacenamiento en caché local:** Si un día el servidor de Bitwarden o Proton Pass dejara de funcionar de golpe sin previo aviso, las aplicaciones instaladas en tu móvil y ordenador conservan una copia local descargada. Podrías abrir la app sin conexión a Internet y exportar tus datos igualmente.

### Cómo funcionan los formatos de exportación

| Formato | ¿Está protegido con clave? | ¿Sirve para cambiar de app? | Uso recomendado |
| :--- | :--- | :--- | :--- |
| **JSON cifrado** | **Sí.** Nadie puede leerlo sin tu contraseña. | **No.** Solo lo entiende la misma app que lo creó. | **Copia de seguridad a largo plazo** en un pendrive o nube. |
| **CSV (o JSON sin cifrar)** | **No.** Es texto plano legible (como una tabla de Excel). | **Sí.** Es el estándar universal que entienden casi todos los gestores. | **Migración inmediata** de una app a otra (borrando el archivo al terminar). |

### Cómo hacer una copia de seguridad universal y segura

Si quieres tener un respaldo en tu pendrive que sirva para **cualquier aplicación futura** sin dejar tus claves al descubierto:

1. Exporta tu bóveda en formato **CSV** (o JSON sin cifrar).
2. Guarda ese archivo dentro de un **archivo ZIP protegido con contraseña** (con programas gratuitos como *7-Zip* en Windows o *Keka* en Mac/Linux, usando cifrado AES-256).
3. Borra inmediatamente el archivo `.csv` original sin cifrar de tu carpeta de Descargas y vacía la papelera.

---

## Cómo migrar y limpiar tus contraseñas del navegador

Lo ideal es exportar las contraseñas del navegador hacia tu nuevo gestor, borrarlas del navegador y desactivar su guardado automático, para evitar tener tus claves duplicadas en un lugar menos seguro.

> Los navegadores (como Chrome, Edge o Firefox) guardan las contraseñas en un formato mucho más vulnerable que un gestor dedicado: si alguien accede a tu ordenador desbloqueado o entra un virus ladrón de información (*infostealer*), puede leerlas todas en segundos.
{: .prompt-warning }

### Paso 1: Exporta las contraseñas desde tu navegador

* **En Google Chrome / Brave / Microsoft Edge:**
  1. Abre el menú de los tres puntos (arriba a la derecha) > **Contraseñas y autocompletar > Gestor de contraseñas de Google** (o *Contraseñas* en Edge/Brave).
  2. Entra en **Configuración** (en el menú izquierdo).
  3. Pulsa en **Exportar contraseñas** (te pedirá la contraseña o PIN de tu ordenador para confirmar) y guarda el archivo `.csv` en tu carpeta de Descargas.
* **En Mozilla Firefox:**
  1. Abre el menú de las tres rayas > **Contraseñas**.
  2. Pulsa en los tres puntos de la esquina superior derecha > **Exportar contraseñas...** y guarda el archivo `.csv`.

### Paso 2: Impórtalas en tu nuevo gestor

* **En Bitwarden:** Entra en [bitwarden.com](https://bitwarden.com) > **Herramientas > Importar datos**. Selecciona el formato de tu navegador (ej. *Chrome (csv)* o *Firefox (csv)*) y sube el archivo.
* **En Proton Pass:** Entra en [pass.proton.me](https://pass.proton.me) > **Ajustes** (icono de engranaje) > **Importar**. Elige tu navegador y sube el archivo `.csv`.

### Paso 3: Borra el archivo `.csv` de tu ordenador

> Ese archivo `.csv` tiene todas tus contraseñas escritas en texto legible sin protección. Una vez compruebes que aparecen en Bitwarden o Proton Pass, **borra el archivo `.csv` de Descargas y vacía la papelera de reciclaje inmediatamente**.
{: .prompt-danger }

### Paso 4: Asegúrate de que se borran de local y de la nube

Si tienes activada la sincronización del navegador (con tu cuenta de Google, Microsoft, Firefox o Apple), el borrado funciona en cadena, pero conviene verificarlo en este orden:

1. **Verifica primero la importación:** Abre tu nuevo gestor (Bitwarden o Proton Pass) y comprueba que están todas tus cuentas, usuarios y contraseñas bien importadas antes de borrar nada.
2. **Borra las contraseñas con la sincronización aún encendida:**
   * **En Chrome / Edge / Brave:** Ve a *Configuración > Privacidad y seguridad > Eliminar datos de navegación > Configuración avanzada*. Elige el intervalo **"Desde siempre"**, marca únicamente la casilla **Contraseñas y otros datos de inicio de sesión** (desmarca historial o cookies si no quieres perderlos) y pulsa *Eliminar datos*. Al tener la sesión iniciada, este borrado se replica automáticamente en los servidores de Google/Microsoft y en el resto de tus dispositivos.
   * **En Firefox:** Ve a *Ajustes > Contraseñas*, pulsa en los tres puntos superiores y elige **Eliminar todas las contraseñas**.
3. **Comprueba la nube manualmente (para quedarte 100 % tranquilo):**
   * Si usabas Chrome, entra en [passwords.google.com](https://passwords.google.com) y verifica que la lista aparece vacía.
   * Si usabas Microsoft Edge, revisa tu cuenta de Microsoft en el apartado de privacidad/contraseñas o comprueba desde otro dispositivo sincronizado que ya no aparecen.
4. **Apaga el guardado automático del navegador:** En los ajustes de contraseñas de tu navegador, desactiva *"Ofrecer guardar contraseñas"* e *"Iniciar sesión automáticamente"* para que no vuelva a almacenar ninguna clave nueva por accidente.
5. **Revisa otros dispositivos:** Si tenías el mismo navegador instalado en tu móvil Android o en otro ordenador, ábrelo conectado a Internet un momento para que reciba la orden de borrado y comprueba en sus ajustes que la lista de contraseñas ha quedado a cero.

> **Un último detalle de limpieza:** Asegúrate de que no ha quedado ningún archivo `.csv` en tu carpeta de **Descargas**, en el **Escritorio** ni dentro de la **Papelera de reciclaje**. Si tienes dudas o necesitas ayuda adicional con la seguridad de tus cuentas en España, recuerda que puedes llamar gratis al **017**, la Línea de Ayuda en Ciberseguridad de [INCIBE](https://www.incibe.es/linea-de-ayuda-en-ciberseguridad).
{: .prompt-info }

### Paso final: Ve cambiando las que estén repetidas

Una vez dentro de Bitwarden o Proton Pass, ambos tienen un apartado de **Informes de seguridad / Salud de contraseñas** que te señalará automáticamente cuáles tienes repetidas o son débiles. No hace falta cambiarlas todas el mismo día: ve generando una clave nueva aleatoria para las más importantes (correo, banco, tiendas) poco a poco.

---

## Siguientes pasos recomendados en el blog

* **Verificación en dos pasos (2FA):** Consulta en la sección *Divulgación y Guías* nuestra entrada sobre **Autenticación en dos pasos (2FA)** para ver por qué es mejor usar una app de códigos que los mensajes SMS.
* **Comprobar filtraciones de datos:** Revisa también nuestra guía de [Auditoría de huella digital con Have I Been Pwned](/posts/auditoria-huella-digital-filtraciones-have-i-been-pwned/) para saber si tu correo o tus contraseñas antiguas han aparecido en brechas de seguridad.
