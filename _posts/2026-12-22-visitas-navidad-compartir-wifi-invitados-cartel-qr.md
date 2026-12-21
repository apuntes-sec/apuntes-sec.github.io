---
title: "Visitas en casa por Navidad: cómo compartir tu Wi-Fi con seguridad y cartel QR"
date: 2026-12-22 00:25:00 +0100
categories: [Divulgación y Guías, Redes y Hogar]
tags: [wifi invitados, codigo qr, router, seguridad hogar, privacidad, navidad]
download_file: generador-qr-wifi-invitados.zip
download_sha256: a3e1e18d41d914484a126447bb747e5b3010ea8a4365b8922d5ea46489770dd8
image:
  path: /assets/img/portada-generador-qr-wifi-invitados.jpg
  alt: Router Wi-Fi doméstico moderno junto a un teléfono inteligente y un escudo digital de seguridad en un salón luminoso
---

Durante las reuniones de Navidad y Año Nuevo es habitual recibir familiares y amigos que vienen de fuera o que necesitan conectar sus teléfonos, tabletas y portátiles al Wi-Fi de casa. Darles directamente la contraseña de tu red principal parece lo más rápido, pero conlleva riesgos que conviene evitar: si un dispositivo invitado tiene *malware*, queda expuesto a tu red local o acaba sincronizando esa clave en la nube, tus equipos personales y discos compartidos quedan al alcance de cualquiera.

La solución más limpia, cómoda y segura consiste en habilitar una **red Wi-Fi de invitados aislada** en tu router y preparar un **cartel con código QR** para que se conecten apuntando con la cámara en dos segundos, sin dictar contraseñas letra por letra.

> **Descarga directa de la utilidad offline:** Si quieres crear tu propio cartel imprimible sin enviar la contraseña de tu Wi-Fi a páginas web externas, descarga el paquete [`generador-qr-wifi-invitados.zip`](/assets/downloads/generador-qr-wifi-invitados.zip) y ábrelo en local en tu navegador.
{: .prompt-tip }

## Por qué no debes dar la contraseña de tu Wi-Fi principal

Cuando conectas un teléfono invitado a tu red doméstica habitual, ese dispositivo pasa a compartir exactamente el mismo segmento de red que tu ordenador de trabajo, tu televisor, tus cámaras o tu almacenamiento en red (NAS):

* **Exposición de dispositivos internos:** Cualquier equipo dentro de la misma subred puede descubrir carpetas compartidas, impresoras en red o servicios locales sin autenticación fuerte.
* **Riesgo de propagación lateral:** Si el móvil o portátil de una visita arrastra algún programa malicioso o extensión comprometida, puede intentar escanear equipos vecinos dentro de la misma red local.
* **Pérdida de control sobre la clave:** Sistemas como Android, iOS o Windows permiten compartir o sincronizar contraseñas Wi-Fi guardadas entre dispositivos vinculados, de modo que tu clave principal acaba saliendo de tu control sin que lo sepas.

## Paso 1: Activa y aísla la red Wi-Fi de invitados en tu router

Casi todos los routers actuales de operadoras españolas (Movistar, Digi, Orange, Vodafone, O2 o Pepephone) y routers neutros permiten crear una segunda red inalámbrica independiente.

1. Accede al panel de administración de tu router desde el navegador (habitualmente en `http://192.168.1.1` o `http://192.168.0.1`, usando la clave de administración impresa en la etiqueta inferior del equipo).
2. Busca el apartado **Red de invitados** (*Guest Network* o *Wi-Fi Invitados*) y actívalo.
3. Asigna un nombre reconocible sin datos personales (por ejemplo, `Casa_Invitados`) y una contraseña distinta a la de tu red principal con cifrado **WPA2-PSK (AES)** o **WPA3**.
4. **Activa el aislamiento de clientes:** Marca la opción **Aislamiento AP** (*AP Isolation*, *Client Isolation* o *Bloquear acceso a la red local*). Esta casilla impide que los invitados vean tus equipos internos e incluso que se vean entre sí.

> **Consejo para después de las fiestas:** Si solo necesitas esta red durante unos días, puedes desactivarla con un clic desde el panel del router cuando terminen las visitas o cambiar su contraseña en segundos sin tener que reconfigurar todos los aparatos inteligentes de tu casa.
{: .prompt-info }

## Paso 2: Genera un cartel QR Wi-Fi 100 % en local (sin subir tu clave a Internet)

Existen muchas páginas web que prometen generar códigos QR para el Wi-Fi, pero introducir en ellas el nombre exacto de tu red y su contraseña supone entregar tus credenciales a un servidor de terceros.

Para evitarlo, hemos incluido en este artículo el **Generador Offline de Cartel QR Wi-Fi para Invitados**, un archivo HTML autónomo que funciona sin conexión a Internet directamente en tu navegador:

1. Descarga [`generador-qr-wifi-invitados.zip`](/assets/downloads/generador-qr-wifi-invitados.zip) y extrae el archivo `generador-qr-wifi-invitados.html`.
2. Haz doble clic sobre él para abrirlo en Firefox, Chrome, Edge o Safari (puedes incluso desconectar el Wi-Fi antes de abrirlo para comprobar que trabaja 100 % en local).
3. Escribe el **nombre de tu red de invitados (SSID)** y su **contraseña** (o pulsa en *Aleatoria* para generar una clave fácil de leer).
4. Pulsa **Imprimir / Guardar PDF** para sacar la tarjeta en papel o **Descargar imagen PNG** si prefieres mostrarla en la pantalla de una tableta en el salón.

> **Cómo funciona el estándar QR Wi-Fi:** El generador codifica tus datos en la cadena estándar `WIFI:T:WPA;S:NombreRed;P:Contraseña;;`, reconocida de forma nativa por la aplicación de Cámara tanto en **iPhone/iPad (iOS)** como en **Android** sin instalar aplicaciones adicionales.
{: .prompt-tip }

## Qué hacer si notas conexiones extrañas tras las reuniones

Si tras varios días de visitas notas lentitud inusual en la conexión o quieres asegurarte de que ningún dispositivo quedó conectado sin permiso:

* Revisa la lista de **Dispositivos conectados** dentro del panel de tu router (`192.168.1.1`) o mediante una herramienta de auditoría local como [Fing](https://www.fing.com/).
* Cambia la contraseña de la **red de invitados** o apágala hasta la próxima reunión familiar.
* Si sospechas que algún equipo de tu hogar ha quedado expuesto o infectado, puedes apoyarte en el **Servicio AntiBotnet** y la línea gratuita de ayuda en ciberseguridad **017** de [INCIBE](https://www.incibe.es/ciudadania/ayuda).

---

## Verificación de integridad del archivo (`SHA-256`)

Antes de abrir el paquete descargado, puedes comprobar que no ha sido alterado verificando su huella digital `SHA-256` oficial:

```text
a3e1e18d41d914484a126447bb747e5b3010ea8a4365b8922d5ea46489770dd8
```

* **En Linux o macOS (Terminal):**
  ```bash
  sha256sum generador-qr-wifi-invitados.zip
  ```
* **En Windows (PowerShell):**
  ```powershell
  Get-FileHash .\generador-qr-wifi-invitados.zip -Algorithm SHA256
  ```
