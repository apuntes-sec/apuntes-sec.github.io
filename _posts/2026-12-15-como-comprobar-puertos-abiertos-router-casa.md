---
title: "Cómo comprobar si tu router tiene puertos abiertos a Internet: guía práctica paso a paso"
date: 2026-12-15 18:15:00 +0100
categories: [Seguridad en el Router, Hogar Conectado]
tags: [router, puertos, cortafuegos, privacidad, shodan, incibe]
image:
  path: /assets/img/portada-comprobar-puertos-router.jpg
  alt: Ordenador portátil y teléfono móvil mostrando una comprobación visual de seguridad en un router doméstico
---

En la primera entrega de esta serie vimos cómo el reciente ciberataque a cientos de supermercados europeos ocurrió por un fallo muy habitual: dejar puertos abiertos en el router hacia equipos internos sin protección. En una vivienda pasa exactamente lo mismo cuando se abren reglas de acceso remoto para ver cámaras de vigilancia, discos duros en red (NAS) o sistemas de domótica desde fuera de casa.

La buena noticia es que **no necesitas ser informático ni pagar programas caros** para averiguar qué ve exactamente cualquier persona en Internet cuando mira hacia la conexión de tu hogar. En esta guía práctica aprenderás a auditar tu propio router de forma segura en menos de diez minutos.

## Paso 1: Averigua cuál es tu dirección IP pública

Antes de revisar tu router desde fuera, necesitas saber cuál es la "matrícula" con la que tu conexión sale a Internet hoy (tu dirección IP pública).

1.  Conéctate al **Wi-Fi de tu casa** desde el móvil o el ordenador.
2.  Abre el navegador y entra en una herramienta gratuita de consulta de IP como `ifconfig.me` o `cualesmiip.com`.
3.  Anota el número que aparece en pantalla (por ejemplo, algo parecido a `83.45.120.14`).

> **Ojo con el CG-NAT:** Si al revisar la configuración de tu router ves que la IP que recibe en su puerto de Internet (WAN) empieza por `100.64...` hasta `100.127...` y no coincide con la IP pública que te muestra la web, tu operadora utiliza **CG-NAT** (compartes IP pública con otros vecinos). En ese caso, tu router ya está aislado de conexiones entrantes directas desde Internet y nadie puede alcanzar tus puertos abiertos desde fuera.
{: .prompt-info }

## Paso 2: Comprueba qué ve Internet desde fuera (desde el móvil)

Para que la prueba sea real, tienes que mirar tu casa **desde fuera de tu red Wi-Fi**. Si haces la comprobación conectado al mismo Wi-Fi, el router te responderá desde dentro y el resultado no será fiable.

### Opción A: Escaneo rápido y gratuito desde el navegador (sin instalar nada)

1.  **Desactiva el Wi-Fi de tu teléfono móvil** para navegar usando únicamente tus datos móviles (4G o 5G).
2.  Entra en la herramienta web gratuita **CanYouSeeMe** (`canyouseeme.org`) o en el escáner **ShieldsUP!** de GRC (`grc.com`).
3.  Introduce tu **IP pública** del Paso 1 y comprueba los puertos más habituales que suelen abrirse por error o por defecto:
    *   **Puerto `80` y `8080`:** Paneles web sin cifrar (muy típicos en cámaras IP antiguas y routers viejos).
    *   **Puerto `443` y `8443`:** Interfaces web con cifrado HTTPS o paneles de administración remota.
    *   **Puerto `22` y `23`:** Acceso por consola remota (SSH y el peligroso Telnet).
    *   **Puerto `3389`:** Escritorio remoto de Windows (RDP), uno de los objetivos favoritos para ataques de ransomware.
    *   **Puerto `554`:** Transmisión de vídeo en directo (RTSP) de cámaras de seguridad.

### Opción B: Consulta pasiva en buscadores de dispositivos (Shodan)

Existen motores de búsqueda como **Shodan** (`shodan.io`) que recorren todo Internet de forma automática anotando qué puertas encuentra abiertas cada día.

*   Entra en `shodan.io` y escribe tu dirección IP pública en el buscador superior.
*   **Resultado ideal:** Si aparece el mensaje *"No results found"*, significa que tu router mantiene sus escudos cerrados y pasa totalmente desapercibido.
*   **Señal de alerta:** Si aparece una ficha con puertos abiertos, banners de bienvenida o capturas de una pantalla de inicio de sesión, tu red está expuesta públicamente.

| Estado del puerto | Qué significa realmente | ¿Es peligroso? |
| :--- | :--- | :--- |
| **Cerrado / Filtrado (*Stealth*)** | El router ignora la petición y no responde nada hacia fuera. | **No.** Es la configuración segura recomendada. |
| **Abierto (*Open*)** | El router acepta la llamada y la envía a un aparato de tu casa. | **Sí**, salvo que sea un puerto cifrado de VPN bien configurado. |

## Paso 3: Qué hacer si descubres un puerto abierto

Si alguna de las pruebas anteriores te devuelve un puerto abierto que no recuerdas haber configurado o que apunta a un dispositivo doméstico, ciérralo siguiendo estos tres pasos dentro de tu router (habitualmente entrando desde el navegador en `192.168.1.1` o `192.168.0.1`):

1.  **Apaga el UPnP (*Universal Plug and Play*):** Esta función permite que consolas, televisores o cámaras abran puertos por su cuenta sin avisarte. Desactivarla corta de raíz las aperturas automáticas.
2.  **Borra las reglas de *Port Forwarding* / NAT:** Busca el apartado de reenvío de puertos o servidores virtuales y elimina cualquier regla que dirija tráfico hacia una IP local de tu casa (como `192.168.1.50`).
3.  **Desactiva la administración remota por WAN:** Asegúrate de que nadie pueda entrar a la página de configuración de tu router desde Internet; solo debe ser accesible estando conectado dentro de casa.

> Realiza estas comprobaciones **únicamente sobre tu propia conexión a Internet** o en redes donde tengas autorización expresa del titular. Escanear direcciones IP ajenas sin permiso puede vulnerar la normativa vigente. Si detectas actividad sospechosa en tu red y necesitas orientación gratuita, puedes llamar al **017 (Línea de Ayuda en Ciberseguridad de INCIBE)**.
{: .prompt-warning }

## Próximo paso: acceder a tu casa sin abrir ni un solo puerto

Cerrar todos los puertos de entrada deja tu vivienda blindada frente a rastreos automáticos, pero plantea una duda habitual: *¿cómo veo entonces mis cámaras o entro a mi ordenador de casa cuando estoy de viaje?*

En la **tercera y última entrega** de esta serie montaremos paso a paso una **pasarela de acceso seguro en una Raspberry Pi o un ordenador antiguo** usando software gratuito (Tailscale y cortafuegos local) para conectarte a tu red doméstica desde cualquier lugar del mundo con total seguridad y cero puertos abiertos.
