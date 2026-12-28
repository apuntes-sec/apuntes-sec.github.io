---
title: "Borrado seguro de móviles, ordenadores y discos antes de vender o donar: cómo evitar que recuperen tus datos"
date: 2026-12-28 18:40:00 +0100
categories: [Divulgación y Guías, Dispositivos y Hogar]
tags: [borrado-seguro, privacidad, ssd, nvme, android, ios, crypto-shredding, reciclaje]
image:
  path: /assets/img/portada-asistente-borrado-seguro-moviles-discos.jpg
  alt: Teléfono inteligente y unidad de estado sólido sobre escritorio de madera con un escudo digital azul translúcido representando el borrado seguro de datos
download_file: asistente-borrado-seguro-moviles-discos.zip
download_sha256: 4c37f04f62f164fcb54dee286e58e82050063e2cfd7d7620cdf5a192479ccee4
---

Vender un teléfono antiguo en plataformas de segunda mano, regalar un portátil familiar o llevar un disco duro averiado a un punto limpio sin aplicar un **borrado seguro** es una de las fuentes más habituales de exposición de datos personales. Borrar archivos manualmente y vaciar la papelera —o aplicar un formateo rápido— **no elimina la información**: simplemente marca el espacio como disponible mientras tus fotos, documentos y sesiones siguen intactos en los sectores del disco.

En esta guía explicamos cómo sanitizar correctamente teléfonos Android, iPhone, ordenadores Windows y unidades SSD/HDD en Linux antes de que salgan de tus manos.

> Antes de restablecer cualquier teléfono o portátil de fábrica, **cierra sesión manualmente en tu cuenta de Apple ID (iCloud), Google o Microsoft** y migra tus aplicaciones de autenticación en dos pasos (2FA). De lo contrario, el dispositivo quedará bloqueado por antirrobo para el siguiente usuario y tú podrías perder el acceso a tus códigos de verificación.
{: .prompt-danger }

---

## 1. Cómo funciona el borrado seguro en móviles (Crypto-Shredding)

Tanto los iPhone como los teléfonos Android modernos cifran toda su memoria interna por hardware desde el primer encendido.

* **Por qué es rápido y seguro:** Al ejecutar *Borrar todo el contenido y ajustes* (iOS) o *Restablecer datos de fábrica* (Android), el sistema destruye la clave criptográfica maestra almacenada en el enclave seguro del procesador. Sin esa clave, los bloques de memoria quedan convertidos en ruido matemático irrecuperable.
* **Qué no debes olvidar:** Extrae siempre la tarjeta **SIM física** (o elimina el perfil **eSIM** durante el asistente de borrado) y retira cualquier tarjeta **microSD**, ya que las tarjetas externas no siempre se cifran ni se borran al restablecer el teléfono.

---

## 2. Ordenadores Windows y Mac: evita el "formato rápido"

En un ordenador portátil o de sobremesa, eliminar tu usuario o hacer un formateo rápido deja los archivos expuestos a herramientas gratuitas de recuperación forense.

1. **Windows 10 / 11:** Ve a *Configuración → Sistema → Recuperación → Restablecer este equipo*, elige **Quitar todo** y pulsa en *Cambiar configuración* para activar la opción **Limpiar datos** (*Clean data*), que realiza una sobrescritura completa de la unidad antes de reinstalar el sistema.
2. **macOS (Apple Silicon / T2):** Utiliza el *Asistente de Borrado* (*Ajustes del Sistema → General → Transferir o restablecer → Borrar contenidos y ajustes*), que ejecuta el borrado criptográfico instantáneo y desvincula *Buscar mi Mac*.

---

## 3. Unidades SSD/NVMe frente a discos mecánicos (HDD) en Linux

Las unidades de estado sólido (SSD y NVMe) gestionan el desgaste de celdas (*wear leveling*), por lo que sobrescribir archivos concretos no garantiza limpiar todas las celdas físicas.

* **En unidades NVMe / SSD:** Utiliza el comando nativo de sanitización o descarte de bloques (`blkdiscard` o `nvme format --ses=1`), que ordena al controlador de la unidad vaciar todas las celdas de memoria flash.
* **En discos mecánicos (HDD):** Una pasada completa de sobrescritura con datos aleatorios (`dd if=/dev/urandom of=/dev/sdX bs=4M status=progress`) impide cualquier recuperación posterior por software.

Si estás preparando un dispositivo para venderlo en plataformas de segunda mano, revisa también nuestra guía sobre [estafas en compraventa y Bizum inverso](/posts/estafas-compraventa-segunda-mano-bizum-inverso/) y cómo [blindar tu router doméstico y red Wi-Fi](/posts/blindaje-router-domestico-wifi-invitados-iot/).

> Si un disco duro o teléfono está físicamente dañado y no enciende, impidiendo ejecutar un borrado por software, no lo tires entero a un contenedor sin destruir previamente los platos magnéticos o los chips de memoria flash.
{: .prompt-warning }

---

## 4. Utilidad Offline #47: Asistente de Borrado Seguro de Móviles y Discos

Para guiarte paso a paso antes de entregar un dispositivo y generar una constancia local de sanitización, he preparado la **Utilidad Offline #47**. Funciona 100 % en local en tu navegador (*zero-knowledge*), sin conexión a Internet ni envío de datos.

* [Descargar Utilidad Offline #47 — asistente-borrado-seguro-moviles-discos.zip](/assets/downloads/asistente-borrado-seguro-moviles-discos.zip)

<details>
<summary>Verificación criptográfica (SHA-256)</summary>

Comprueba la integridad del paquete descargado verificando su huella SHA-256 antes de abrir el archivo HTML en tu navegador:

```text
Archivo: asistente-borrado-seguro-moviles-discos.zip
SHA-256: 4c37f04f62f164fcb54dee286e58e82050063e2cfd7d7620cdf5a192479ccee4
```

En Linux o macOS ejecuta `sha256sum asistente-borrado-seguro-moviles-discos.zip` y en Windows PowerShell utiliza `Get-FileHash asistente-borrado-seguro-moviles-discos.zip -Algorithm SHA256`.

</details>
