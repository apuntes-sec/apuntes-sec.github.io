---
title: "Passkeys, llaves YubiKey, Certificado Digital y Cl@ve Móvil: cómo funciona la autenticación inmune al phishing"
date: 2026-12-22 17:25:00 +0100
categories: [Divulgación y Guías, Identidad Digital y Criptografía]
tags: [passkeys, yubikey, fido2, webauthn, clave movil, certificado digital, 2fa, mfa, biometria]
download_file: selector-autenticacion-fuerte-passkeys.zip
download_sha256: f2fa07d27287fa867ba37a00e8b14bad428427dbac4c3b504e92b1e9220dd441
image:
  path: /assets/img/portada-selector-autenticacion-fuerte-passkeys.jpg
  alt: Llave física de seguridad USB junto a un teléfono móvil moderno sobre escritorio de madera con escudo digital azul
---

Después de analizar en los dos artículos anteriores cómo las administraciones públicas contienen intrusiones internas y blindan sus redes bajo el Esquema Nacional de Seguridad, queda la pieza que protege directamente a cada usuario y empleado: **la autenticación fuerte resistente al *phishing***.

Hoy sabemos que una contraseña —por larga que sea— no basta, pero **no todos los segundos factores ofrecen la misma seguridad**. Entender por qué los códigos por SMS están desaconsejados y cómo funcionan las **Passkeys**, las llaves físicas **YubiKey**, **Cl@ve Móvil** y el **Certificado Digital** permite blindar tus cuentas bancarias y trámites oficiales.

---

## 1. Ranking de seguridad en 2FA: por qué fallan los SMS y qué papel juega tu huella

* **Nivel Bajo — Códigos por SMS (Desaconsejado):** Viajan sin cifrar por la red telefónica y son vulnerables al *SIM Swapping* (duplicado fraudulento de tarjeta SIM) y a webs falsas en tiempo real.
* **Nivel Medio — Aplicaciones autenticadoras (TOTP):** Generan códigos de 6 dígitos cada 30 segundos sin depender de la red móvil. Protegen bien frente a contraseñas robadas, pero si un usuario introduce el código en una página clonada, un atacante puede reenviarlo al instante.
* **Nivel Máximo — *Passkeys* y llaves físicas FIDO2 (*YubiKey*):** Utilizan criptografía asimétrica vinculada matemáticamente al dominio real. Si entras por error en una web falsa que imita a tu banco o a una sede electrónica, **el chip se niega a firmar el acceso**.

> **¿Es inseguro usar la huella o el rostro?** Enviar tu foto o huella a un servidor externo sí supone un riesgo porque no puedes cambiar de huella si se filtra. Sin embargo, en los móviles modernos con coprocesador seguro (*Titan M2*, *Secure Enclave* o entornos TEE), **tu biometría jamás sale del teléfono**: solo desbloquea localmente el chip criptográfico para firmar una *Passkey* o confirmar un acceso en **Cl@ve Móvil**.
{: .prompt-info }

---

## 2. Comparativa rápida: YubiKey (llave física) vs. Passkey en el móvil

| Característica | Llave física YubiKey (USB / NFC) | Passkey (Llave de acceso integrada) |
| :--- | :--- | :--- |
| **Qué es** | Un dispositivo físico externo (USB o NFC) dedicado exclusivamente a firmar accesos. | Una credencial digital almacenada dentro del chip seguro de tu móvil u ordenador. |
| **Tecnología interna** | Estándar abierto **FIDO2 / WebAuthn**. | Exactamente el mismo estándar **FIDO2 / WebAuthn**. |
| **Aislamiento** | Máximo: carece de sistema operativo, Wi-Fi o aplicaciones que puedan infectarse. | Muy alto: aislada en hardware seguro, aunque dentro de un dispositivo conectado. |
| **Si pierdes el dispositivo** | Necesitas tener registrada una segunda llave física de respaldo. | Se sincroniza cifrada en tu cuenta (Google / iCloud) para recuperarla en otro equipo. |
| **Uso recomendado** | Administradores de sistemas, servidores críticos y entornos corporativos sensibles. | Ciudadanos y uso cotidiano en banca, correo electrónico y redes sociales. |

---

## 3. Cómo funcionan el Certificado Digital y Cl@ve en España

España cuenta con dos pilares muy robustos para interactuar con las sedes electrónicas de ayuntamientos, diputaciones y ministerios:

1. **Certificado Digital (FNMT o DNI electrónico):** Funciona mediante criptografía asimétrica emitida por una autoridad oficial (Fábrica Nacional de Moneda y Timbre o Policía Nacional en el chip del DNIe). Permite demostrar tu identidad y firmar documentos con plena validez legal. Conviene proteger siempre su copia de respaldo con una contraseña robusta o almacenarlo en el entorno seguro del móvil.
2. **Sistema Cl@ve (Cl@ve Móvil):** Actúa como un doble factor moderno con verificación visual. Al introducir tu DNI en una sede electrónica, recibes una notificación cifrada en la aplicación oficial **Cl@ve**, compruebas que el código numérico coincide en ambas pantallas y autorizas el acceso con tu huella o PIN local.

> Si tienes dudas al configurar **Cl@ve Móvil**, tu **Certificado Digital** o la verificación en dos pasos en tus cuentas personales, recuerda que en España puedes consultar de forma gratuita y confidencial en el teléfono **017** de **INCIBE** ([https://www.incibe.es](https://www.incibe.es)).
{: .prompt-tip }

---

## 4. Herramienta offline: Selector de Autenticación Fuerte y Simulador Anti-Phishing

Para comparar de forma práctica cómo responde cada método frente a una página falsa y elegir la combinación adecuada para tus cuentas, tienes disponible nuestra utilidad gratuita **100 % offline (*zero-knowledge*)**:

* **Simulador interactivo anti-phishing:** Comprueba qué ocurre al intentar iniciar sesión en un dominio clonado con SMS, TOTP, *Passkeys*, YubiKey, Certificado Digital o Cl@ve Móvil.
* **Recomendador por perfil y tabla FIDO2:** Comparativa técnica entre llaves físicas externas y credenciales integradas en el móvil.

[Descargar Selector de Autenticación Fuerte (.zip)](/assets/downloads/selector-autenticacion-fuerte-passkeys.zip)

---

## Verificación de integridad del archivo (SHA-256)

Antes de abrir el paquete descargado, puedes comprobar que su huella criptográfica coincide exactamente con la original publicada:

* **Archivo:** `selector-autenticacion-fuerte-passkeys.zip`
* **SHA-256:** `f2fa07d27287fa867ba37a00e8b14bad428427dbac4c3b504e92b1e9220dd441`

**En Linux o macOS (Terminal):**

```bash
sha256sum selector-autenticacion-fuerte-passkeys.zip
```

**En Windows (PowerShell):**

```powershell
Get-FileHash .\selector-autenticacion-fuerte-passkeys.zip -Algorithm SHA256
```
