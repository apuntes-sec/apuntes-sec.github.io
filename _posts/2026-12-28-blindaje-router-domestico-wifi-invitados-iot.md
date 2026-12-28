---
title: "Blindaje del router doméstico y Wi-Fi de invitados: cómo proteger la red de tu hogar paso a paso"
date: 2026-12-28 18:30:00 +0100
categories: [Divulgación y Guías, Dispositivos y Hogar]
tags: [router, wifi, wpa3, wps, upnp, dns, iot, red-invitados]
image:
  path: /assets/img/portada-auditor-blindaje-router-domestico-wifi.jpg
  alt: Router inalámbrico moderno sobre escritorio de madera con un escudo digital azul translúcido representando la protección de la red doméstica
download_file: auditor-blindaje-router-domestico-wifi.zip
download_sha256: 0976ec9cb7109df8132421ae0eb07adf7d38db4b817e1337894d4570dd6e1605
---

El router que instala tu operadora es la puerta de entrada de toda tu vida digital: ordenadores de teletrabajo, teléfonos móviles, televisores conectados, cámaras y enchufes inteligentes comparten la misma red local. Sin embargo, la mayoría de los equipos domésticos funcionan durante años con su configuración de fábrica, dejando abiertas funciones heredadas que facilitan intrusiones y rastreo.

En esta guía repasamos los seis ajustes fundamentales para blindar tu router doméstico sin necesidad de comprar hardware adicional.

> Nunca compartas la contraseña de tu **red Wi-Fi principal** con visitas ni la introduzcas en dispositivos domóticos baratos (bombillas, cámaras o enchufes): si uno de esos equipos sufre una vulnerabilidad, el atacante tendría acceso directo al resto de ordenadores de tu casa.
{: .prompt-danger }

---

## 1. Cambia la contraseña de administración del router

La clave impresa en la pegatina inferior del router suele servir tanto para conectarse al Wi-Fi como para entrar en su panel interno (habitualmente en `http://192.168.1.1` o `http://192.168.0.1`).

* **Separa ambas contraseñas:** Establece una contraseña exclusiva de al menos **16 caracteres aleatorios** para el usuario administrador del panel web y otra distinta para el acceso Wi-Fi.
* **Desactiva la administración remota (WAN):** Asegúrate de que el acceso al panel de configuración esté permitido únicamente desde la red local (LAN) y nunca desde Internet.

---

## 2. Desactiva WPS y exige cifrado WPA3 o WPA2-AES

El sistema **WPS** (*Wi-Fi Protected Setup*) permite conectar dispositivos pulsando un botón o mediante un PIN numérico de 8 dígitos que es vulnerable a ataques de fuerza bruta en pocas horas.

1. Entra en la sección **Inalámbrico / Wi-Fi** de tu router y deshabilita por completo el **WPS** (tanto por PIN como por botón).
2. Selecciona como modo de seguridad **WPA3-Personal** (o **WPA2/WPA3 Transición** si tienes dispositivos antiguos) y evita siempre los modos `WEP` o `TKIP`.

---

## 3. Apaga UPnP para evitar puertos abiertos en silencio

El protocolo **UPnP** (*Universal Plug and Play*) permite que cualquier aplicación o dispositivo conectado en tu casa ordene al router abrir puertos hacia Internet de forma automática y sin pedirte confirmación.

* Desactiva **UPnP** en el apartado *NAT / Reenvío de puertos* del router.
* Si realmente necesitas abrir un puerto concreto para un servicio legítimo, créalo de forma manual y controlada.

---

## 4. Crea una Red Wi-Fi de Invitados y aísla el IoT

La forma más sencilla de segmentar tu red doméstica sin conocimientos avanzados de VLAN es activar la **Red Wi-Fi de Invitados** (*Guest Network*):

* **Activa el aislamiento de clientes (*AP Isolation*):** Esta casilla impide que los dispositivos conectados a la red de invitados puedan verse entre sí o alcanzar tus ordenadores y discos en red.
* **Mueve ahí la domótica y las visitas:** Conecta a esa red secundaria los teléfonos de invitados, televisores, altavoces y dispositivos IoT.

---

## 5. Configura servidores DNS con bloqueo de malware

Por defecto, el router asigna a todos tus dispositivos los servidores DNS de tu operadora. Sustituirlos en el apartado **DHCP / LAN** por proveedores con filtrado de seguridad bloquea automáticamente el acceso a dominios maliciosos y campañas de *phishing* en toda la casa:

* **Quad9:** `9.9.9.9` (primario) y `149.112.112.112` (secundario).
* **Cloudflare Seguridad:** `1.1.1.2` (primario) y `1.0.0.2` (secundario).

Si además quieres auditar los permisos de los teléfonos conectados a tu red o configurar dispositivos recién estrenados, revisa nuestras guías sobre [privacidad móvil y recorte de permisos en Android e iOS](/posts/privacidad-movil-permisos-ubicacion-microfono-android-ios/) y [puesta a punto segura de dispositivos nuevos](/posts/estrenar-movil-tablet-pc-navidad-configuracion-segura/).

> Tras cambiar el nombre de la red (SSID) o la contraseña del Wi-Fi, recuerda actualizar la conexión en tus dispositivos y olvidar las redes antiguas guardadas en el móvil.
{: .prompt-tip }

---

## 6. Utilidad Offline #45: Auditor de Blindaje del Router Doméstico

Para evaluar el nivel de seguridad actual de tu router y generar contraseñas aleatorias mediante la API criptográfica local de tu navegador, he preparado la **Utilidad Offline #45**. Funciona 100 % en local (*zero-knowledge*), sin conexión a Internet ni envío de datos.

* [Descargar Utilidad Offline #45 — auditor-blindaje-router-domestico-wifi.zip](/assets/downloads/auditor-blindaje-router-domestico-wifi.zip)

<details>
<summary>Verificación criptográfica (SHA-256)</summary>

Comprueba la integridad del paquete descargado verificando su huella SHA-256 antes de abrir el archivo HTML en tu navegador:

```text
Archivo: auditor-blindaje-router-domestico-wifi.zip
SHA-256: 0976ec9cb7109df8132421ae0eb07adf7d38db4b817e1337894d4570dd6e1605
```

En Linux o macOS ejecuta `sha256sum auditor-blindaje-router-domestico-wifi.zip` y en Windows PowerShell utiliza `Get-FileHash auditor-blindaje-router-domestico-wifi.zip -Algorithm SHA256`.

</details>
