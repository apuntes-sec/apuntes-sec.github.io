---
title: "Auditoría de seguridad en casa: checklist interactivo y calculadora de riesgo para redes domésticas e IoT"
date: 2026-12-20 00:01:00 +0100
categories: [Divulgación y Guías, Redes y Hogar]
tags: [hogar-conectado, iot, router, red-invitados, checklist, utilidad-offline]
image:
  path: /assets/img/portada-auditoria-hogar-conectado-iot.jpg
  alt: Escritorio moderno junto a un router doméstico, una Smart TV y dispositivos conectados protegidos por un escudo digital azul translúcido
download_file: /assets/downloads/checklist-riesgo-hogar-conectado-iot.zip
download_sha256: b04b1fadd8ee56d5efa2e5687b79ddf5c27350a1ada620990bcd0d2b316d3a9c
---

Mantener segura la red Wi-Fi de casa ya no depende únicamente de tener una buena contraseña en el ordenador. Hoy conviven en el mismo salón televisores inteligentes, decodificadores multimedia, cámaras IP, enchufes conectados, altavoces y teléfonos móviles. Basta con que **un solo dispositivo sin parches o mal configurado** quede comprometido para que actúe como puente hacia el resto de equipos de la vivienda.

Para ayudarte a revisar tu red doméstica sin conocimientos técnicos avanzados y sin compartir ningún dato con servidores externos, he preparado esta guía práctica acompañada de una **utilidad web interactiva 100 % *offline*** lista para descargar y ejecutar en tu propio navegador.

> **[Descargar utilidad offline: Checklist y Calculadora de Riesgo Hogar Conectado (.zip)](/assets/downloads/checklist-riesgo-hogar-conectado-iot.zip)** · Archivo autónomo sin conexión ni envío de datos (`SHA-256` verificable más abajo).
{: .prompt-tip }

---

## Los 3 pilares de una red doméstica blindada

Antes de pasar la auditoría, conviene tener claros los tres frentes donde se concentran la mayoría de incidentes domésticos en España:

### 1. El perímetro: tu router
Es la puerta de entrada y salida de toda la vivienda. Mantener la contraseña de administración de fábrica, dejar activo el protocolo **WPS** o permitir que cualquier aparato abra puertos automáticamente mediante **UPnP** facilita que un atacante tome el control del tráfico o modifique los servidores DNS.

### 2. La segmentación: aislar el ocio y el IoT
Las Smart TV, los *TV Box* y los dispositivos de domótica reciben actualizaciones durante mucho menos tiempo que un ordenador o un teléfono. Encerrarlos en la **Red de Invitados (*Guest Wi-Fi*)** activa el aislamiento de clientes (*Client Isolation*), impidiendo que puedan ver o comunicarse con tus ordenadores personales aunque sufran un fallo de seguridad.

### 3. La higiene de cuentas y equipos
Un gestor de contraseñas con claves únicas y la **autenticación en dos pasos (2FA)** en el correo principal y la banca online actúan como última línea de defensa incluso si un dispositivo de la red llega a verse comprometido.

> Si tras revisar tu red detectas actividad anómala o sospechas que algún equipo forma parte de una red zombi, recuerda que puedes analizar tu conexión gratuitamente desde el [Servicio AntiBotnet de INCIBE](https://www.incibe.es/ciudadania/herramientas/servicio-antibotnet) o llamar al teléfono gratuito **017**.
{: .prompt-info }

---

## Qué incluye la utilidad descargable (*100 % local*)

El paquete descargable asociado a este artículo contiene un único archivo HTML autónomo (`checklist-riesgo-hogar-iot.html`) que funciona sin conexión a Internet, sin rastreadores y sin enviar información fuera de tu equipo:

| Módulo de evaluación | Qué comprueba en tu hogar | Peso en la puntuación |
| :--- | :--- | :--- |
| **1. Router y perímetro** | Contraseña de administración, cifrado WPA2/WPA3, desactivación de WPS y UPnP, y verificación de DNS. | **48 %** |
| **2. Smart TV e IoT** | Aislamiento en Red de Invitados, ausencia de paquetes `.apk` externos, control de ACR y *firmware* al día. | **36 %** |
| **3. Cuentas y dispositivos** | Uso de gestor de contraseñas con claves únicas y activación de 2FA en servicios críticos. | **16 %** |

* **Cálculo dinámico en tiempo real:** A medida que marcas las medidas que ya tienes aplicadas, la herramienta calcula tu porcentaje de protección y clasifica el estado en **Riesgo Alto**, **Riesgo Moderado** o **Riesgo Bajo**.
* **Plan de acción priorizado:** Genera automáticamente una lista ordenada por impacto con los pasos exactos que te faltan por aplicar, lista para copiar al portapapeles o imprimir en PDF.

> **Cómo usar la herramienta:** Descarga el paquete desde el enlace de [checklist-riesgo-hogar-conectado-iot.zip](/assets/downloads/checklist-riesgo-hogar-conectado-iot.zip), descomprímelo en cualquier carpeta de tu ordenador y haz doble clic sobre `checklist-riesgo-hogar-iot.html` para abrirlo en Firefox, Chrome o Edge.
{: .prompt-tip }

---

## Verificación de integridad del archivo (`SHA-256`)

Para comprobar que el paquete descargado no ha sufrido alteraciones, puedes verificar su huella criptográfica en tu terminal:

```bash
# En Linux o macOS
sha256sum checklist-riesgo-hogar-conectado-iot.zip

# En Windows (PowerShell)
Get-FileHash .\checklist-riesgo-hogar-conectado-iot.zip -Algorithm SHA256
```

La huella exacta debe coincidir con la indicada en la ficha técnica de este artículo:

```text
b04b1fadd8ee56d5efa2e5687b79ddf5c27350a1ada620990bcd0d2b316d3a9c
```
