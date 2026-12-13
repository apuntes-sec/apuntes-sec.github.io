¡Impecable! Ahí están las tres (hogar-privacidad.jpg, portada-camaras.jpg y salon-vigilancia.jpg) listas dentro de assets/img.
Pulsa ya el botón verde Commit changes de abajo.
En cuanto se guarden, ya puedes crear tu primer artículo con las tres fotos colocadas en su sitio:
1. Haz clic arriba a la izquierda en <> Code -> Add file -> Create new file.
2. Escribe como nombre del archivo:
_posts/2026-12-13-seguridad-camaras-ip-redes-domesticas.md
3. Copia y pega este texto completo (ya incluye tu portada arriba y las otras dos imágenes repartidas en el texto):
markdown
---
title: Guía de seguridad para cámaras IP y redes domésticas
date: 2026-12-13 21:15:00 +0100
categories: [Redes y Hogar, Privacidad]
tags: [camaras ip, router, ipv6, nmap, seguridad domestica]
image:
  path: /assets/img/portada-camaras.jpg
  alt: Monitorización de redes y ciberseguridad doméstica
---

Muchas personas instalan cámaras de vigilancia en sus hogares pensando que las imágenes solo se ven en su teléfono móvil o que se envían de forma privada a un servidor. Sin embargo, es frecuente descubrir que cualquiera desde otro país puede estar viendo esas grabaciones en directo.

Esta guía explica por qué ocurre este problema, cómo funcionan las redes actuales con IPv4 e IPv6 y cómo auditar tu conexión desde casa usando herramientas propias, sin depender de páginas web externas.

---

## 1. ¿Por qué alguien desde otro país puede ver una cámara doméstica?

Existen dos formas principales en las que una cámara conectada a internet transmite sus imágenes:

* **Vía servidor intermedio (FTP o Nube / P2P):** Es el método de las cámaras modernas. La cámara inicia una conexión hacia afuera para enviar vídeos a un servidor o a la nube del fabricante. El router bloquea cualquier acceso directo desde el exterior.
* **Acceso directo (Servidor web integrado):** Muchos modelos antiguos, económicos o profesionales funcionan como una pequeña página web independiente. Si en el router se abre un puerto (manualmente o de forma automática mediante la función UPnP), la cámara queda expuesta directamente a internet.

### El mito de "nadie sabe mi dirección IP"

En internet no existe la seguridad por oscuridad. Existen motores de búsqueda especializados (como Shodan o Censys) y programas automatizados que escanean todas las direcciones IPv4 del mundo en cuestión de horas buscando puertos de cámaras abiertos. Cuando encuentran uno, registran su ubicación y cualquiera puede intentar acceder usando las contraseñas de fábrica (como `admin / admin` o `123456`).

![Escena cotidiana en el salón de un hogar](/assets/img/hogar-privacidad.jpg)

---

## 2. Cómo funciona tu red hoy: IPv4 frente a IPv6

Actualmente, la mayoría de las operadoras utilizan un sistema dual (*Dual Stack*), lo que significa que en tu red conviven dos protocolos a la vez:

| Característica | IPv4 (Sistema tradicional) | IPv6 (Sistema moderno) |
| :--- | :--- | :--- |
| **Quién tiene IP pública** | Solo el router (compartida por toda la casa). | Cada dispositivo recibe su propia IPv6 pública. |
| **Dirección local** | Privada (ej. `192.168.1.35`). | Local de enlace (empieza por `fe80::`). |
| **Seguridad por defecto** | El router oculta los equipos tras NAT; solo hay peligro si se abren puertos. | El router incluye un cortafuegos (*Firewall IPv6*) que bloquea todo tráfico entrante por defecto. |
| **Riesgo de escaneo masivo** | Alto (solo hay 4.300 millones de direcciones). | Nulo al azar (hay 340 sextillones de direcciones). |

> **Nota clave sobre IPv6:** Aunque cada dispositivo de tu hogar tenga su propia IPv6 pública, no es necesario auditar los aparatos uno por uno desde internet. El Firewall IPv6 del router actúa como un guardián perimetral para toda la vivienda: si bloquea el acceso hacia un dispositivo de tu red, bloquea el acceso hacia todos.
{: .prompt-info }

---

## 3. Cómo auditar la seguridad de tu red paso a paso

Para comprobar si tu hogar tiene alguna puerta abierta hacia internet sin utilizar páginas web de terceros con rastreadores, divide la prueba en dos fases.

### Fase 1: Obtener tus direcciones (Conectado a tu red local)

Estando conectado al Wi-Fi o al cable de tu casa, abre la terminal o consola de tu sistema y anota tus direcciones públicas.

**En Linux (Debian / Ubuntu) y macOS:**

* IPv4 pública del router:
  ```bash
  curl -4 -w "\n" -s ifconfig.me
  ```

* IPv6 pública del dispositivo:
  ```bash
  curl -6 -w "\n" -s ifconfig.me
  ```

**En Windows 10 / 11 (PowerShell o CMD):**

* IPv4 pública del router:
  ```powershell
  curl.exe -4 -s ifconfig.me
  ```

* IPv6 pública del dispositivo:
  ```powershell
  curl.exe -6 -s ifconfig.me
  ```

**En Android (usando la app Termux desde F-Droid):**

1. Instala la herramienta:
   ```bash
   pkg update && pkg install curl -y
   ```
2. Ejecuta los mismos comandos `curl -4` y `curl -6` indicados para Linux.

> Si el comando con `-6` devuelve un error, significa que tu operadora aún no ofrece conexión IPv6 y solo utilizas IPv4. Además, si vas a desconectar este equipo en la Fase 2 para auditar IPv6, anota la IPv6 de otro aparato que sí vaya a quedarse conectado al Wi-Fi de casa.
{: .prompt-tip }

---

### Fase 2: Escanear tus puertos desde el exterior (Usando datos móviles)

Si escaneas tu red desde dentro de tu casa, el router puede devolver resultados falsos (*NAT Loopback*). Para simular un ataque real desde internet:

1. Desconecta tu ordenador del Wi-Fi o del cable de casa.
2. Activa la **zona Wi-Fi (punto de acceso)** en tu teléfono móvil usando datos móviles (asegúrate de tener el Wi-Fi del teléfono apagado) y conecta el ordenador a esa red.
3. Instala **Nmap** (herramienta estándar de auditoría de redes, disponible en los repositorios de Linux, en [nmap.org](https://nmap.org) para Windows/macOS o mediante `pkg install nmap` en Termux).
4. Ejecuta el escaneo contra las direcciones que anotaste en la Fase 1:

* **Auditar el router por IPv4:**
  ```bash
  sudo nmap -sS -Pn -T4 TU_IPV4_PUBLICA
  ```

* **Auditar el cortafuegos perimetral por IPv6** (si tu red móvil soporta IPv6):
  ```bash
  sudo nmap -6 -sS -Pn TU_IPV6_PUBLICA
  ```

*(En Windows, abre la consola como Administrador y ejecuta el comando sin la palabra `sudo`).*

#### Cómo interpretar los resultados

* **`filtered` o `closed` (Filtrado o cerrado):** Tu red está protegida. El cortafuegos del router está bloqueando las peticiones no solicitadas desde internet.
* **`open` (Abierto):** Existe una puerta abierta hacia algún dispositivo de tu casa. Si no la has configurado tú expresamente, debes revisar el router.

---

## 4. Medidas esenciales para blindar tus cámaras y tu router

![Salón vacío vigilado por cámara doméstica](/assets/img/salon-vigilancia.jpg)

1. **Cambia las contraseñas por defecto:** Nada más encender una cámara nueva, sustituye su clave de fábrica por una contraseña larga y única.
2. **Desactiva el UPnP en el router:** Entra en la configuración de tu router (habitualmente en `http://192.168.1.1`) y deshabilita la opción **UPnP** (*Universal Plug and Play*). Esto impide que las cámaras o dispositivos abran puertos hacia internet sin tu consentimiento.
3. **Revisa las reglas de Port Forwarding y Firewall IPv6:** Asegúrate de que no haya redirecciones de puertos manuales ni reglas de entrada activas en el cortafuegos del router.
4. **Usa una VPN para ver tus cámaras fuera de casa:** Si necesitas acceder a una cámara IP local desde el exterior y no quieres usar la nube del fabricante, configura un servidor VPN doméstico (como WireGuard) en lugar de abrir puertos directamente hacia la cámara.
Usa el código con precaución.
4. Pulsa Commit changes... y confirma.
Guarda el artículo en _posts, espera a que salga el cartelito azul de Update en la pestaña de tu blog y cuéntame cómo se ve ya publicado con las fotos y el menú en español.
