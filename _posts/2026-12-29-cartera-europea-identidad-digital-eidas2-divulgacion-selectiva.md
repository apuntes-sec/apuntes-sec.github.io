---
title: "Cartera Europea de Identidad Digital (eIDAS 2.0): divulgación selectiva, credenciales verificables y privacidad"
date: 2026-12-29 18:20:00 +0100
categories: [Divulgación y Guías, Identidad Digital y Criptografía]
tags: [eidas2, identidad-digital, privacidad, credenciales-verificables, dnie, clave]
image:
  path: /assets/img/portada-simulador-divulgacion-selectiva-eidas2.jpg
  alt: Teléfono inteligente con credenciales digitales criptográficas sobre escritorio de madera con un escudo digital azul translúcido representando eIDAS 2.0
download_file: simulador-divulgacion-selectiva-eidas2.zip
download_sha256: de3a78277042eb1aa210824117c7f3bced892673c071e51b4a89cad419f17dff
---

Cada vez que envías una foto o fotocopia de tu DNI para reservar un hotel, alquilar un coche o verificar tu edad en Internet, estás entregando en bandeja tu firma, tu domicilio, el nombre de tus padres y un documento listo para ser usado en suplantaciones de identidad. El **Reglamento Europeo de Identidad Digital — eIDAS 2.0 (Reglamento (UE) 2024/1183)** nace precisamente para acabar con esa sobreexposición mediante la **Cartera Europea de Identidad Digital (*EUDI Wallet*)**.

En esta guía explicamos cómo funciona la divulgación selectiva de atributos, qué garantías de privacidad incorpora y cómo convivirá en España con el **DNIe**, los certificados de la **FNMT** y **Cl@ve**.

> El uso de la Cartera Europea de Identidad Digital será **completamente voluntario y gratuito** para todos los ciudadanos de la Unión Europea. Ningún servicio podrá discriminarte si prefieres seguir utilizando los medios de identificación tradicionales.
{: .prompt-info }

---

## 1. Qué es la divulgación selectiva de atributos (SD-JWT y mDOC)

Hasta ahora, demostrar un dato concreto exigía mostrar el documento completo. La arquitectura técnica de **eIDAS 2.0** (basada en estándares abiertos como **SD-JWT** —*Selective Disclosure JSON Web Tokens*— e **ISO/IEC 18013-5 mDL** para permisos de conducir móviles) permite firmar criptográficamente cada dato por separado:

* **Demostrar mayoría de edad (`age_over_18: true`):** Puedes acreditar ante una web o comercio que tienes más de 18 años sin revelar tu nombre, tu número de DNI ni siquiera tu fecha exacta de nacimiento.
* **Acreditar titulaciones o colegiación (QEAA):** Universidades, colegios profesionales o entidades bancarias pueden emitir **Atestaciones Electrónicas de Atributos Cualificadas** verificables al instante sin enviar PDFs fáciles de manipular.
* **Desvinculabilidad (*Unlinkability*):** La cartera está diseñada para impedir que los proveedores de servicios rastreen tu actividad cruzando identificadores entre distintas plataformas.

---

## 2. Garantías clave y convivencia con el DNIe en España

El nuevo marco europeo refuerza la soberanía del usuario sobre sus datos personales frente a los sistemas de inicio de sesión de grandes plataformas comerciales:

| Característica | Inicio de sesión con redes/plataformas | Cartera Europea (EUDI Wallet / eIDAS 2.0) |
| :--- | :--- | :--- |
| **Control de los datos** | La plataforma central conoce dónde y cuándo te identificas | Almacenamiento local en el elemento seguro del móvil del usuario |
| **Minimización de datos** | Suele compartir perfil completo y correo vinculado | Divulgación selectiva atributo por atributo |
| **Validez jurídica** | Limitada a entornos comerciales privados | Plena validez legal en toda la UE (administraciones y banca) |
| **Firma electrónica** | No incluye firma cualificada | Incluye **Firma Electrónica Cualificada (QES)** gratuita para particulares |

En España, la EUDI Wallet se integrará con los sistemas oficiales de identificación (**DNIe** y **Cl@ve**), permitiendo operar tanto con administraciones públicas españolas como con entidades de cualquier otro país de la Unión Europea desde una única cartera auditada.

> Mientras se completa el despliegue generalizado de las carteras europeas en todos los Estados miembros, nunca envíes fotografías sin proteger de tu DNI por mensajería o correo electrónico. Si necesitas reforzar tu protección actual, revisa nuestras guías sobre [Passkeys, YubiKey, Certificado Digital y Cl@ve Móvil](/posts/passkeys-yubikey-certificado-digital-clave-movil-fido2/) y [cómo proteger tu DNI antes de enviarlo por WhatsApp o correo](/posts/proteger-dni-antes-enviar-whatsapp-correo-copisteria/).
{: .prompt-tip }

---

## 3. Utilidad Offline #53: Simulador de Divulgación Selectiva eIDAS 2.0

Para visualizar paso a paso qué datos entregas en cada trámite cotidiano frente a la fotocopia tradicional del DNI y auditar solicitudes abusivas de identidad, he preparado la **Utilidad Offline #53**. Funciona 100 % en local en tu navegador (*zero-knowledge*), sin dependencias externas ni envío de datos.

* [Descargar Utilidad Offline #53 — simulador-divulgacion-selectiva-eidas2.zip](/assets/downloads/simulador-divulgacion-selectiva-eidas2.zip)

<details>
<summary>Verificación criptográfica (SHA-256)</summary>

Comprueba la integridad del paquete descargado verificando su huella SHA-256 antes de abrir el archivo HTML en tu navegador:

```text
Archivo: simulador-divulgacion-selectiva-eidas2.zip
SHA-256: de3a78277042eb1aa210824117c7f3bced892673c071e51b4a89cad419f17dff
```

En Linux o macOS ejecuta `sha256sum simulador-divulgacion-selectiva-eidas2.zip` y en Windows PowerShell utiliza `Get-FileHash simulador-divulgacion-selectiva-eidas2.zip -Algorithm SHA256`.

</details>
