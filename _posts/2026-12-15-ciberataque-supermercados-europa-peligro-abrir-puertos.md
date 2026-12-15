---
title: "Actualidad: El ciberataque a supermercados europeos y por qué nunca debes abrir puertos en tu router"
date: 2026-12-15 17:30:00 +0100
categories: [Actualidad, Seguridad en el Router]
tags: [actualidad, router, puertos, cortafuegos, iot, incibe]
image:
  path: /assets/img/portada-ciberataque-supermercados-puertos.jpg
  alt: Pasillo refrigerado de un supermercado moderno con indicadores digitales de temperatura protegidos por un escudo de ciberseguridad
---

Esta semana la Unión Europea ha aprobado sanciones contra una unidad cibernética vinculada a la Guardia Revolucionaria de Irán tras un sabotaje informático que afectó a **más de 700 supermercados en Francia** y a instalaciones en una decena de países europeos. Los atacantes lograron manipular de forma remota los sistemas de refrigeración industrial, subiendo la temperatura de cámaras frigoríficas y congeladores hasta los 50 grados, lo que provocó pérdidas masivas de alimentos e incluso una quincena de incendios.

Lo más llamativo de este caso no es el uso de técnicas de película, sino un error de configuración muy habitual que también ocurre cada día en miles de hogares españoles: **dejar puertos abiertos en el router hacia dispositivos internos**.

## ¿Qué ocurrió realmente? El fallo de "abrir una puerta" directa a Internet

En un supermercado, los equipos que controlan el frío industrial suelen ser gestionados por empresas externas de mantenimiento. Para evitar desplazarse físicamente cada vez que salta una alarma de temperatura, muchos instaladores piden abrir un puerto en el router de la tienda (una técnica conocida como *port forwarding* o reenvío de puertos).

De este modo, cuando el técnico escribe la dirección IP pública del comercio desde su móvil o portátil, el router redirige esa conexión directamente al panel de control del equipo de frío.

> Abrir un puerto en el router equivale a hacer un agujero en la muralla de tu red y poner una puerta que da directamente a un dispositivo interno. Si alguien en Internet encuentra esa puerta, podrá llamar a ella sin que el cortafuegos del router lo detenga.
{: .prompt-warning }

Los atacantes utilizaron buscadores especializados que escanean continuamente todo Internet en busca de equipos industriales conectados sin protección. Al localizar estos controladores expuestos y sin actualizar, aprovecharon un fallo de seguridad en su sistema de inicio de sesión para entrar como administradores y alterar las temperaturas.

## ¿Por qué esto te afecta directamente en tu casa?

Aunque no gestiones una cadena de supermercados, el mecanismo técnico es exactamente el mismo que se utiliza en muchos hogares cuando queremos ver algo desde fuera de casa:

*   **Cámaras de vigilancia domésticas:** Abrir puertos para ver la cámara del salón desde el móvil cuando estás de vacaciones.
*   **Discos duros en red (NAS) o servidores caseros:** Exponer su panel web a Internet para descargar archivos desde fuera.
*   **Domótica o termostatos antiguos:** Equipos que llevan años instalados sin recibir actualizaciones de seguridad.

| Práctica insegura (Lo que pasó) | Alternativa segura (Lo que debes hacer) |
| :--- | :--- |
| **Abrir puertos (*Port Forwarding*)** en el router hacia una IP local como `192.168.1.50`. | **Mantener todos los puertos cerrados** al tráfico entrante desde Internet. |
| **Dejar equipos sin actualizar** durante años con contraseñas débiles o de fábrica. | **Actualizar el firmware** periódicamente y aislar los dispositivos en una **Red de Invitados**. |
| **Conectarse directamente** a la IP pública de casa sin cifrado adicional. | **Usar una VPN** (como WireGuard o Tailscale) para entrar en tu red como si estuvieras en el salón. |

## Cómo proteger tu red doméstica hoy mismo

No necesitas conocimientos avanzados de ingeniería para evitar este riesgo en tu vivienda:

1.  **Desactiva el UPnP en tu router:** Esta función permite que los aparatos de tu casa abran puertos automáticamente sin pedirte permiso. Apagarla evita exposiciones accidentales.
2.  **Revisa la sección de "Reenvío de puertos" (*Port Forwarding / NAT*):** Si ves reglas creadas que no reconoces o que ya no necesitas, elimínalas.
3.  **No expongas paneles de administración a Internet:** Si necesitas acceder a tu servidor doméstico, cámara o sistema domótico desde fuera, hazlo siempre a través de un túnel cifrado VPN que no requiera abrir puertos de entrada en el router.

> Si tienes dudas sobre cómo revisar la configuración de tu router o sospechas que algún dispositivo de tu hogar ha sido manipulado, puedes contactar de forma gratuita y confidencial con la **Línea de Ayuda en Ciberseguridad de INCIBE llamando al 017**.
{: .prompt-tip }

En las próximas entregas de esta serie veremos cómo puedes **comprobar por ti mismo si tu router tiene algún puerto abierto a Internet** y cómo montar paso a paso una **pasarela segura en una Raspberry Pi o un ordenador viejo** para conectarte a tu casa desde cualquier lugar sin abrir ni una sola puerta al exterior.
