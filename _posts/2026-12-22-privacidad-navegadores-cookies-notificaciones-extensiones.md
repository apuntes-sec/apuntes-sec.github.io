---
title: "Privacidad y seguridad en el navegador: cookies, notificaciones push falsas y extensiones peligrosas"
date: 2026-12-22 14:45:00 +0100
categories: [Divulgación y Guías, Privacidad y Navegación]
tags: [privacidad, navegadores, firefox, chrome, edge, cookies, extensiones, incibe]
download_file: auditor-privacidad-navegadores.zip
download_sha256: c4acfa7ec159bf3d60803e316afaf92abe3ca70ab69df328bb4108be7ba9f7ae
image:
  path: /assets/img/portada-auditor-privacidad-navegadores.jpg
  alt: Ordenador portátil en escritorio cálido mostrando un navegador web limpio con escudo digital azul flotante
---

El navegador web es hoy nuestra principal puerta de entrada a Internet: desde él accedemos al banco, al correo electrónico, a la carpeta ciudadana y a nuestras compras diarias. Sin embargo, con su configuración de fábrica permite que decenas de redes publicitarias rastreen cada página que visitamos, que webs maliciosas nos bombardeen con falsas alertas de virus o que una extensión poco fiable lea lo que escribimos.

Dedicar **cinco minutos a ajustar Firefox, Chrome, Edge o Brave** cierra de golpe las tres puertas de entrada más habituales en el ordenador doméstico.

> **Cuidado con el botón "Permitir" en las páginas web:** Muchas páginas de descargas o noticias falsas muestran un aviso pidiendo permiso para *"Mostrar notificaciones"*. Si pulsas **Permitir**, recibirás mensajes en la esquina de tu pantalla imitando alertas de Windows o de tu antivirus con enlaces fraudulentos.
{: .prompt-danger }

---

## 1. Los tres riesgos silenciosos en tu navegador

### A. Cookies de terceros y huella digital (*fingerprinting*)
Las **cookies propias** son útiles: sirven para mantener tu sesión iniciada en tu correo o guardar el carrito de una tienda. El problema está en las **cookies de terceros** y los rastreadores ocultos, que pertenecen a empresas de publicidad y analítica incrustadas en miles de webs distintas para reconstruir tus hábitos, horarios e intereses.

### B. Notificaciones *push* falsas (el falso antivirus)
Cuando aceptas por error las notificaciones de un sitio web sospechoso, ese sitio puede enviarte avisos al escritorio incluso cuando tienes la pestaña cerrada. Es uno de los trucos más usados para mostrar falsas alarmas de *"Su PC está infectado con 5 virus"* y llevar al usuario a descargar programas maliciosos o llamar a falsos teléfonos de soporte técnico.

### C. Extensiones maliciosas o vendidas a terceros
Las extensiones tienen permisos muy amplios: muchas pueden **leer y modificar todos los datos de las páginas que visitas** (incluidas contraseñas o formularios bancarios). Además, es frecuente que extensiones gratuitas populares sean compradas por empresas opacas que introducen código de rastreo o publicidad en una actualización automática.

---

## 2. Tabla comparativa: ajustes recomendados por navegador

| Ajuste de Privacidad | Mozilla Firefox | Google Chrome | Microsoft Edge | Brave |
| :--- | :--- | :--- | :--- | :--- |
| **Antirrastreo y cookies** | Protección estricta | Bloquear cookies de terceros | Prevención estricta | Escudos en modo agresivo |
| **Notificaciones web** | Bloquear nuevas solicitudes | No permitir notificaciones | Desactivar "Preguntar antes" | No permitir notificaciones |
| **DNS cifrado (DoH)** | Protección máxima (Quad9) | DNS seguro (Quad9) | DNS seguro (Quad9) | DNS seguro activado |
| **Cifrado de conexión** | Modo Solo-HTTPS | Usar siempre conexiones seguras | Actualización automática HTTPS | Actualizar a HTTPS (Estricto) |

---

## 3. Cómo blindar tu navegador paso a paso

1. **Activa el bloqueo estricto de rastreadores y cookies de terceros:** En Firefox selecciona *Protección mejorada contra el rastreo: Estricta*; en Chrome y Edge bloquea las cookies de terceros y sube la prevención de seguimiento.
2. **Corta de raíz las notificaciones emergentes:** Entra en *Privacidad y seguridad > Permisos / Configuración de sitios > Notificaciones*, elimina cualquier dominio extraño que tenga permiso concedido y desactiva la opción de que los sitios puedan volver a preguntarte.
3. **Configura un DNS cifrado con filtrado de malware:** Activa **DNS sobre HTTPS (DoH)** dentro de los ajustes de seguridad de tu navegador y elige un proveedor con bloqueo de dominios maliciosos como **Quad9** (`9.9.9.9`) o **Cloudflare** (`1.1.1.2`).
4. **Haz limpieza de extensiones cada trimestre:** Abre el gestor de extensiones (`about:addons` en Firefox, `chrome://extensions` en Chrome o `edge://extensions` en Edge) y borra todo lo que no utilices. Quédate únicamente con herramientas auditadas y de código abierto como **uBlock Origin** y tu gestor de contraseñas.
5. **No guardes contraseñas críticas sin contraseña maestra:** Si usas el gestor integrado del navegador, asegúrate de activar una **contraseña principal** (en Firefox) o el cifrado con la contraseña de tu cuenta y biometría del sistema para que nadie que se siente frente a tu ordenador pueda ver tus claves en texto plano.

> Si has instalado una extensión sospechosa o notas que tu navegador abre pestañas publicitarias solo, restablece la configuración del navegador a sus valores predeterminados y realiza un análisis con tu antivirus actualizado. En España puedes consultar guías paso a paso para cada navegador en la Oficina de Seguridad del Internauta (**INCIBE** — [https://www.incibe.es](https://www.incibe.es)) o llamar gratis al **017**.
{: .prompt-tip }

---

## 4. Herramienta offline: Auditor de Privacidad de Navegadores

Para guiarte paso a paso según el navegador que utilices en cada equipo, tienes disponible nuestra utilidad gratuita **100 % offline (*zero-knowledge*)**:

* **Listas interactivas por navegador:** Rutas exactas de menú para **Firefox**, **Chrome**, **Edge** y **Brave** con contador de progreso.
* **Diagnóstico local inmediato:** Comprueba en tu propio navegador el estado de cookies, permisos de notificación y cabecera *Do Not Track* sin enviar datos fuera de tu equipo.
* **Exportación de informe (`.txt`):** Descarga un resumen con los ajustes aplicados y pendientes para revisar otros ordenadores de casa.

[Descargar Auditor de Privacidad de Navegadores (.zip)](/assets/downloads/auditor-privacidad-navegadores.zip)

---

## Verificación de integridad del archivo (SHA-256)

Antes de abrir el paquete descargado, puedes comprobar que su huella criptográfica coincide exactamente con la original publicada:

* **Archivo:** `auditor-privacidad-navegadores.zip`
* **SHA-256:** `c4acfa7ec159bf3d60803e316afaf92abe3ca70ab69df328bb4108be7ba9f7ae`

**En Linux o macOS (Terminal):**

```bash
sha256sum auditor-privacidad-navegadores.zip
```

**En Windows (PowerShell):**

```powershell
Get-FileHash .\auditor-privacidad-navegadores.zip -Algorithm SHA256
```
