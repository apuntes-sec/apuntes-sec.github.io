---
title: "Gestores de contraseñas (Parte 3): Migrar claves desde el navegador, borrarlas de la nube y copias de seguridad"
date: 2026-12-15 01:45:00 +0100
categories: [Protección Personal, Contraseñas]
tags: [contraseñas, gestor de contraseñas, bitwarden, proton pass, copias de seguridad, privacidad, navegador]
image:
  path: /assets/img/portada-gestores-copia-seguridad.jpg
  alt: Memoria USB metálica y llave física sobre un escritorio junto a un ordenador representando la copia de seguridad cifrada
---

En las dos entregas anteriores vimos [por qué dejar de repetir claves](/posts/gestores-contrasenas-guia-parte-1/) y [cómo instalar Bitwarden o Proton Pass paso a paso](/posts/gestores-contrasenas-guia-parte-2/) en todos tus dispositivos.

Para terminar la transición con total seguridad quedan dos pasos igual de importantes: **sacar tus contraseñas antiguas del navegador** (y borrarlas de sus servidores para que ningún virus pueda leerlas) y **crear una copia de seguridad cifrada** para no depender nunca de un único servicio.

---

## Por qué debes sacar tus contraseñas del navegador

Guardar contraseñas directamente en Chrome, Edge o Firefox es muy cómodo, pero es mucho menos seguro que usar un gestor dedicado. Si alguien accede un momento a tu ordenador desbloqueado o entra un programa malicioso ladrón de información (*infostealer*), puede extraer todas las claves almacenadas en el navegador en cuestión de segundos.

Dejar las contraseñas duplicadas en el navegador después de haberlas pasado a Bitwarden o Proton Pass anula gran parte de la protección que acabas de ganar.

---

## Paso 1: Exporta tus contraseñas del navegador e impórtalas

### 1. Exportar desde el navegador
* **En Google Chrome, Brave o Microsoft Edge:**
  1. Abre el menú de los tres puntos (arriba a la derecha) > **Contraseñas y autocompletar** > *Gestor de contraseñas de Google* (o *Contraseñas* en Edge/Brave).
  2. Entra en **Configuración** (en el menú de la izquierda).
  3. Pulsa en **Exportar contraseñas** (te pedirá la clave o PIN de tu ordenador para confirmar) y guarda el archivo `.csv` en tu carpeta de *Descargas*.
* **En Mozilla Firefox:**
  1. Abre el menú de las tres rayas > **Contraseñas**.
  2. Pulsa en los tres puntos de la esquina superior derecha > **Exportar contraseñas...** y guarda el archivo `.csv`.

### 2. Importar en tu nuevo gestor
* **En Bitwarden:** Entra en tu bóveda web (`https://bitwarden.com`) > **Herramientas** > **Importar datos**. Selecciona el formato de tu navegador (por ejemplo, *Chrome (csv)* o *Firefox (csv)*) y sube el archivo.
* **En Proton Pass:** Entra en `pass.proton.me` > **Ajustes** (icono de engranaje) > **Importar**. Elige tu navegador y sube el archivo `.csv`.

> Ese archivo `.csv` contiene todas tus contraseñas escritas en texto legible sin ningún tipo de cifrado. En cuanto compruebes que tus cuentas aparecen correctamente dentro de Bitwarden o Proton Pass, **borra el archivo `.csv` de Descargas y vacía la papelera de reciclaje** inmediatamente.
{: .prompt-danger }

---

## Paso 2: Borra las contraseñas del navegador (local y nube)

Si tienes activada la sincronización del navegador (con tu cuenta de Google, Microsoft o Firefox), el borrado funciona en cadena, pero conviene hacerlo en este orden exacto para asegurarte de que no quedan copias en los servidores:

1. **Verifica primero la importación:** Abre tu nuevo gestor y comprueba que están todas tus cuentas bien guardadas antes de eliminar nada.
2. **Borra las contraseñas con la sincronización aún encendida:**
   * **En Chrome, Edge o Brave:** Ve a **Configuración > Privacidad y seguridad > Eliminar datos de navegación > Configuración avanzada**. Elige el intervalo **"Desde siempre"**, marca **únicamente** la casilla *Contraseñas y otros datos de inicio de sesión* (desmarca historial o cookies si no quieres perderlos) y pulsa **Eliminar datos**. Al tener la sesión iniciada, el borrado se replica en los servidores de Google o Microsoft.
   * **En Firefox:** Ve a **Ajustes > Contraseñas**, pulsa en los tres puntos superiores y elige **Eliminar todas las contraseñas**.
3. **Comprueba la nube manualmente:** Entra en `https://google.com` (si usabas Chrome) o revisa tu cuenta de Microsoft (si usabas Edge) para verificar que la lista aparece completamente vacía.
4. **Apaga el guardado automático:** En los ajustes de contraseñas de tu navegador, desactiva **"Ofrecer guardar contraseñas"** e **"Iniciar sesión automáticamente"** para que no vuelva a almacenar ninguna clave por accidente.
5. **Revisa otros dispositivos:** Si tenías el mismo navegador en el móvil o en otro ordenador, ábrelo conectado a Internet un momento para que reciba la orden de borrado y comprueba que su lista queda a cero.

---

## Paso 3: Qué pasa si un gestor cierra y cómo hacer copias de seguridad

Una duda muy razonable es: *"¿Qué ocurre si el día de mañana Bitwarden o Proton Pass cierran o quiero cambiarme a otro programa?"*.

No te quedarías atrapado por tres motivos:
* **Importación directa:** Todos los gestores serios incluyen herramientas para importar datos de otras aplicaciones mediante archivos estándar `.csv` o `.json`.
* **Estándar abierto y local:** Si algún día no quisieras depender de ninguna nube, puedes importar tu archivo en **KeePassXC**, un programa gratuito de código abierto que guarda la bóveda únicamente en un archivo local en tu ordenador.
* **Caché sin conexión:** Las aplicaciones instaladas en tu móvil y ordenador conservan una copia local cifrada. Aunque el servidor dejara de funcionar de golpe, podrías abrir la app sin Internet y exportar tus datos.

### Cómo funcionan los formatos de exportación

| Formato | ¿Está protegido con clave? | ¿Sirve para cambiar de app? | Uso recomendado |
| :--- | :--- | :--- | :--- |
| **JSON cifrado** | **Sí.** Nadie puede leerlo sin tu contraseña. | **No.** Solo lo entiende la misma app que lo creó. | Copia de seguridad rápida en un pendrive para restaurar en el mismo gestor. |
| **CSV (o JSON sin cifrar)** | **No.** Es texto plano legible (como una tabla). | **Sí.** Es el estándar universal compatible con todos los gestores. | Migrar de una app a otra o crear un respaldo universal cifrado aparte. |

### Cómo crear una copia de seguridad universal y segura

Si quieres guardar un respaldo en un pendrive dentro de tu cajón bajo llave que sirva para cualquier aplicación futura sin dejar tus claves al descubierto:

1. Entra desde el ordenador en tu gestor (**Herramientas > Exportar bóveda**) y exporta en formato **CSV** (o JSON sin cifrar).
2. Mete ese archivo dentro de un archivo **ZIP protegido con contraseña** usando programas gratuitos como **7-Zip** (en Windows) o **Keka** (en Mac/Linux), seleccionando el cifrado **AES-256**.
3. **Borra inmediatamente** el archivo `.csv` original sin cifrar de tu ordenador y vacía la papelera.

> Una vez importadas tus claves, entra en el apartado **Informes / Salud de contraseñas** de Bitwarden o Proton Pass. Te señalará qué contraseñas tienes repetidas o son débiles para que vayas sustituyéndolas poco a poco por claves aleatorias nuevas, empezando por tu correo, tu banco y tus redes sociales.
{: .prompt-tip }

Si en algún momento necesitas ayuda gratuita y confidencial para recuperar una cuenta comprometida o reforzar la seguridad de tus dispositivos en España, recuerda que puedes llamar al **017**, la Línea de Ayuda en Ciberseguridad de **INCIBE**.
