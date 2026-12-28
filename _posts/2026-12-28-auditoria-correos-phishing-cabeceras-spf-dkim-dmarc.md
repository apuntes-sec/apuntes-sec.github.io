---
title: "Auditoría de correos electrónicos: cómo detectar phishing avanzado, cabeceras SPF/DKIM/DMARC y enlaces ocultos"
date: 2026-12-28 19:00:00 +0100
categories: [Divulgación y Guías, Prevención de Fraudes]
tags: [phishing, correo-electronico, spf, dkim, dmarc, punycode, ingenieria-social]
image:
  path: /assets/img/portada-analizador-cabeceras-correo-enlaces-phishing.jpg
  alt: Pantalla de correo electrónico con lupa digital sobre escritorio de madera y un escudo digital azul translúcido representando la auditoría anti-phishing
download_file: analizador-cabeceras-correo-enlaces-phishing.zip
download_sha256: e726fcac45f8588697de1a8999f30438bee3faf2d27a17671c4d05532df92bbc
---

El correo electrónico sigue siendo la puerta de entrada principal para el robo de credenciales corporativas y bancarias. Aunque los filtros antispam bloquean millones de envíos masivos cada día, las campañas de ***phishing* dirigido** logran colarse en la bandeja de entrada imitando logotipos oficiales, creando urgencia falsa o aprovechando subdominios legítimos comprometidos.

En esta guía explicamos cómo inspeccionar un mensaje sospechoso sin hacer clic en ningún enlace y qué significan las cabeceras técnicas que delatan una suplantación.

> Nunca hagas clic directamente en el botón o enlace de un correo que te pida verificar tu cuenta, actualizar tu método de pago o descargar una factura urgente. Si tienes dudas, abre una pestaña nueva en tu navegador y escribe tú mismo la dirección oficial del servicio.
{: .prompt-danger }

---

## 1. Tres señales rápidas antes de mirar el código técnico

Antes incluso de abrir las cabeceras internas del mensaje, revisa estos tres indicadores:

1. **Discrepancia entre el nombre mostrado y la dirección real:** Muchos clientes móviles muestran solo el nombre comercial (por ejemplo, *"Soporte Banco"*), ocultando que la dirección real pertenece a un dominio gratuito o extranjero (`soporte@aviso-cliente-2026.xyz`).
2. **El truco de los subdominios encadenados:** En una dirección web como `https://seguridad.tu-banco.es.verificacion-acceso.com/login`, el dominio real que controla la página se lee siempre justo antes de la primera barra inclinada (`/`): en ese caso es `verificacion-acceso.com`, no el banco.
3. **Dominios homógrafos (Punycode):** Los atacantes registran dominios usando letras de otros alfabetos (como una `а` cirílica en lugar de la `a` latina) que visualmente parecen idénticos, pero que internamente empiezan por `xn--`.

---

## 2. Qué son SPF, DKIM y DMARC en las cabeceras de un correo

Todo correo electrónico viaja acompañado de un bloque de metadatos técnicos llamado **cabeceras** (*headers*). En Gmail puedes verlas pulsando *Mostrar original* y en Thunderbird con `Ctrl + U`. Dentro de la sección `Authentication-Results` encontrarás tres mecanismos clave:

* **SPF (*Sender Policy Framework*):** Comprueba si la dirección IP del servidor que envió el mensaje está autorizada por el dueño del dominio. Si aparece `spf=fail` o `spf=softfail`, el correo salió de un servidor no autorizado.
* **DKIM (*DomainKeys Identified Mail*):** Verifica la firma criptográfica del mensaje para garantizar que el remitente es auténtico y que el contenido no fue alterado en tránsito (`dkim=pass`).
* **DMARC:** Une SPF y DKIM y exige que el dominio visible en la cabecera `From:` coincida con el dominio autenticado (`dmarc=pass`). También conviene revisar que la cabecera `Reply-To:` no apunte a una dirección distinta a la del remitente.

Si quieres complementar esta protección frente a mensajes fraudulentos en el teléfono móvil y el navegador, consulta nuestras guías sobre [smishing y spoofing de SMS bancarios](/posts/estafas-smishing-sms-suplantacion-marca/) y [privacidad en navegadores, cookies y extensiones peligrosas](/posts/privacidad-navegadores-cookies-notificaciones-extensiones/).

> Si recibes un archivo adjunto comprimido (`.zip`, `.rar`, `.iso`) o un documento ofimático con macros habilitadas de un remitente inesperado, no lo abras ni lo ejecutes: bórralo directamente.
{: .prompt-warning }

---

## 3. Utilidad Offline #49: Analizador de Cabeceras de Correo y Enlaces

Para inspeccionar cabeceras técnicas (`SPF`, `DKIM`, `DMARC`, `From` vs `Reply-To`) y descomponer enlaces sospechosos sin realizar ninguna petición de red, he preparado la **Utilidad Offline #49**. Funciona 100 % en local en tu navegador (*zero-knowledge*), sin conexión a Internet ni envío de datos.

* [Descargar Utilidad Offline #49 — analizador-cabeceras-correo-enlaces-phishing.zip](/assets/downloads/analizador-cabeceras-correo-enlaces-phishing.zip)

<details>
<summary>Verificación criptográfica (SHA-256)</summary>

Comprueba la integridad del paquete descargado verificando su huella SHA-256 antes de abrir el archivo HTML en tu navegador:

```text
Archivo: analizador-cabeceras-correo-enlaces-phishing.zip
SHA-256: e726fcac45f8588697de1a8999f30438bee3faf2d27a17671c4d05532df92bbc
```

En Linux o macOS ejecuta `sha256sum analizador-cabeceras-correo-enlaces-phishing.zip` y en Windows PowerShell utiliza `Get-FileHash analizador-cabeceras-correo-enlaces-phishing.zip -Algorithm SHA256`.

</details>
