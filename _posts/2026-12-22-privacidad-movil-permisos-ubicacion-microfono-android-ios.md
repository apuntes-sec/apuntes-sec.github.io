---
title: "Privacidad en el móvil: cómo recortar permisos de ubicación, micrófono y rastreo en Android e iOS"
date: 2026-12-22 15:20:00 +0100
categories: [Divulgación y Guías, Privacidad y Móvil]
tags: [privacidad, android, ios, iphone, permisos, ubicacion, rastreo, incibe]
download_file: auditor-privacidad-movil.zip
download_sha256: 5ba45f1c32062e9347dfe0f95a7c2f644760277b2dcb63113647047421ac8573
image:
  path: /assets/img/portada-auditor-privacidad-movil.jpg
  alt: Teléfono móvil sobre escritorio de madera con iconos de privacidad y escudo digital azul flotante
---

Llevamos el teléfono móvil en el bolsillo las veinticuatro horas del día y, sin darnos cuenta, muchas aplicaciones gratuitas recopilan de forma continua dónde estamos, a qué redes Wi-Fi nos conectamos o qué fotos guardamos en la galería. Aunque tanto **Android** como **iOS** incorporan controles muy potentes para frenar esta fuga silenciosa de datos, la mayoría vienen configurados de forma permisiva o se aceptan con prisas al instalar una aplicación nueva.

Revisar **seis ajustes clave en menos de cinco minutos** reduce de forma drástica el perfilado publicitario y evita que aplicaciones innecesarias accedan a sensores críticos de tu dispositivo.

> **Indicadores físicos de cámara y micrófono:** Tanto en Android como en iPhone, cuando una aplicación activa el micrófono o la cámara aparece un **punto verde o naranja** en la esquina superior de la pantalla. Si ves ese indicador encendido sin estar grabando un audio ni haciendo una videollamada, cierra la aplicación y revoca su permiso de inmediato.
{: .prompt-warning }

---

## 1. Los cuatro permisos que más datos exponen

### A. Ubicación exacta "Permitir todo el tiempo"
El historial de ubicaciones revela dónde vives, dónde trabajas, a qué médico acudes y con quién coincides. Salvo aplicaciones muy concretas (como *Encontrar mi dispositivo*, *Buscar* o navegadores GPS en ruta), ninguna red social, tienda o juego necesita saber tu posición cuando la app está cerrada.

### B. Acceso total a la fototeca / galería
Conceder acceso completo a todas tus fotos permite a una aplicación leer no solo las imágenes, sino también sus **metadatos EXIF** (fecha, hora y coordenadas GPS exactas donde se tomó cada fotografía). Utiliza siempre el selector de **acceso limitado** para compartir únicamente las imágenes concretas que elijas.

### C. Identificador de publicidad del dispositivo
Tanto Google (ID de publicidad de Android) como Apple (solicitudes de rastreo entre apps) asignan identificadores que permiten a los intermediarios publicitarios cruzar lo que buscas en una aplicación con lo que compras en otra.

### D. Acceso a la red local y dispositivos cercanos
Muchas aplicaciones piden permiso para buscar dispositivos en tu red local o por Bluetooth. En entornos domésticos, esto permite mapear qué televisores, altavoces inteligentes u ordenadores tienes conectados en casa.

---

## 2. Guía rápida: rutas exactas en Android e iOS

| Ajuste de Privacidad | Ruta en Android (13 / 14 / 15) | Ruta en iPhone / iPad (iOS 17 / 18) |
| :--- | :--- | :--- |
| **Ubicación en segundo plano** | `Ajustes > Ubicación > Permisos de aplicaciones` | `Ajustes > Privacidad y seguridad > Localización` |
| **Precisión GPS** | Desactivar *Usar ubicación precisa* en apps no críticas | Desactivar *Ubicación exacta* dentro de cada app |
| **Cámara y Micrófono** | `Ajustes > Seguridad y privacidad > Panel de privacidad` | `Ajustes > Privacidad y seguridad > Micrófono / Cámara` |
| **Fotos seleccionadas** | Elegir *Permitir acceso limitado* al conceder permiso | `Ajustes > Privacidad y seguridad > Fotos > Acceso limitado` |
| **Rastreo publicitario** | `Ajustes > Google > Anuncios > Eliminar ID de publicidad` | `Ajustes > Privacidad y seguridad > Rastreo` (desactivar) |

---

## 3. Buenas prácticas al instalar aplicaciones nuevas

1. **Descarga siempre desde tiendas oficiales:** Utiliza exclusivamente **Google Play Store** o **Apple App Store** y revisa el desarrollador y la fecha de última actualización antes de instalar.
2. **Aplica el principio de mínimo privilegio:** Cuando una aplicación pida un permiso por primera vez, selecciona siempre **Solo mientras se usa la aplicación** o **Preguntar cada vez**.
3. **Haz limpieza trimestral de aplicaciones:** Desinstala las aplicaciones que ya no utilices; muchas siguen ejecutando tareas en segundo plano aunque no las abras.

> Si detectas un consumo anormal de batería, sobrecalentamiento repentino o aplicaciones desconocidas que no recuerdas haber instalado, puedes consultar las guías de limpieza y prevención de la Oficina de Seguridad del Internauta (**INCIBE** — [https://www.incibe.es](https://www.incibe.es)) o llamar gratis al **017**.
{: .prompt-tip }

---

## 4. Herramienta offline: Auditor de Privacidad Móvil

Para revisar tu teléfono paso a paso sin dejarte ningún menú atrás, tienes disponible nuestra utilidad gratuita **100 % offline (*zero-knowledge*)**:

* **Selector Android / iOS:** Cambia entre ambos sistemas operativos para ver las rutas exactas de configuración.
* **Contador de progreso:** Marca cada ajuste a medida que lo aplicas en tu dispositivo.
* **Exportación de informe (`.txt`):** Descarga un listado con las comprobaciones realizadas y pendientes para revisar otros móviles de la familia.

[Descargar Auditor de Privacidad Móvil (.zip)](/assets/downloads/auditor-privacidad-movil.zip)

---

## Verificación de integridad del archivo (SHA-256)

Antes de abrir el paquete descargado, puedes comprobar que su huella criptográfica coincide exactamente con la original publicada:

* **Archivo:** `auditor-privacidad-movil.zip`
* **SHA-256:** `5ba45f1c32062e9347dfe0f95a7c2f644760277b2dcb63113647047421ac8573`

**En Linux o macOS (Terminal):**

```bash
sha256sum auditor-privacidad-movil.zip
```

**En Windows (PowerShell):**

```powershell
Get-FileHash .\auditor-privacidad-movil.zip -Algorithm SHA256
```
