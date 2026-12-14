---
title: "Cómo protegerse del phishing tras una filtración de datos: guía práctica para no caer en la trampa"
date: 2026-12-14 02:00:00 +0100
categories: [Protección Personal, Phishing y Estafas]
tags: [phishing, filtraciones, contraseñas, 2fa, privacidad, incibe]
image:
  path: /assets/img/portada-phishing-filtracion.jpg
  alt: Teléfono móvil sobre un escritorio con un escudo digital bloqueando un mensaje sospechoso
---

Cuando ocurre un ciberataque contra un organismo público (como el sufrido recientemente por el fisco y el Tesoro de Francia) o contra una gran empresa de telefonía, transporte o comercio, millones de usuarios se hacen la misma pregunta: ***"Si han robado mi correo electrónico, mi teléfono o mi DNI, ¿qué puedo hacer ahora?"***.

Aunque no podamos borrar nuestros datos una vez que han salido de una base de datos externa, sí podemos **cerrar todas las puertas** para que los delincuentes no puedan aprovecharlos. En este apunte explicamos qué hacen exactamente con esa información y cómo blindarte en cuatro pasos sencillos.

---

## Qué ocurre después de una filtración masiva

Los ciberdelincuentes rara vez usan tus datos al día siguiente del robo. Lo habitual es que crucen varias bases de datos filtradas para crear un perfil completo tuyo y lanzar ataques semanas o meses después:

* **Phishing y Smishing a medida (*Spear Phishing*):** Ya no es el típico correo lleno de faltas de ortografía. Si saben tu nombre completo, tu compañía eléctrica, tu banco o que hiciste un pedido reciente, te enviarán un SMS o correo muy creíble diciendo que *"tienes una devolución pendiente de Hacienda"*, *"un cargo no autorizado en tu cuenta"* o *"un paquete retenido en aduanas"*.
* **Relleno de credenciales (*Credential Stuffing*):** Si en la web filtrada usabas la misma contraseña que en tu correo electrónico o en tu tienda habitual, programas automáticos probarán esa combinación en cientos de servicios hasta encontrar dónde funciona.
* **Suplantación telefónica (*Vishing*):** Con tus datos reales en pantalla, un estafador puede llamarte haciéndose pasar por el departamento de fraude de tu banco para pedirte que le dictes el código SMS de confirmación.

> **Señal de alerta infalible:** Cualquier mensaje que te meta **prisa o miedo** (amenaza de embargo, bloqueo inmediato de cuenta en 24 horas o pérdida de un reembolso) y te pida pulsar un enlace para introducir tus claves es un intento de estafa.
{: .prompt-warning }

---

## 1. Comprueba si tu correo ha aparecido en alguna brecha

Antes de nada, puedes verificar gratis si tu dirección de correo electrónico figura en alguna filtración pública conocida:

1. Entra en la web **[Have I Been Pwned](https://haveibeenpwned.com)** (un servicio gratuito de referencia creado por expertos en ciberseguridad).
2. Escribe tu dirección de correo electrónico y pulsa el botón **pwned?**.
3. Si aparece en rojo indicando en qué webs estuvo expuesta tu cuenta, **cambia inmediatamente la contraseña** de ese servicio y de cualquier otro sitio donde hubieras usado esa misma clave.

---

## 2. Cuatro barreras prácticas para blindar tus cuentas

### 1. Nunca reutilices contraseñas (usa un gestor gratuito)
Es la regla de oro tras cualquier filtración: si cae una web, **el daño debe quedarse aislado en esa única cuenta**. Para no tener que memorizar decenas de claves distintas, utiliza un gestor de contraseñas fiable como **Bitwarden** (gratuito y de código abierto) o el gestor integrado de tu navegador/móvil. Así cada servicio tendrá una contraseña larga y diferente.

### 2. Activa la verificación en dos pasos (2FA) en tus cuentas críticas
Aunque un atacante consiga tu contraseña tras una brecha, **no podrá entrar si necesita un segundo código** que solo tú tienes. Activa siempre el 2FA en:
* Tu **correo electrónico principal** (es la llave maestra con la que se recuperan todas las demás cuentas).
* Tu **banca online** y aplicaciones de pago.
* Tus **redes sociales** y almacenamiento en la nube (Google, Apple, Microsoft).

*(Consejo: siempre que la aplicación te lo permita, elige una app de autenticación como Google Authenticator, Microsoft Authenticator o Ente Auth, o llaves de acceso **Passkeys**, que son mucho más seguras que recibir el código por SMS).*

### 3. Usa alias de correo para registros y compras
Tanto **Apple** (*Ocultar mi correo electrónico*), como **Proton**, **DuckDuckGo** o **Firefox Relay** permiten crear direcciones de correo "pantalla" gratuitas que reenvían los mensajes a tu buzón real. Si te registras en una tienda o servicio usando un alias y esa empresa sufre una brecha, sabrás exactamente quién filtró tus datos y podrás desactivar ese alias con un clic sin afectar a tu correo principal.

### 4. Verifica siempre por un canal alternativo
Si recibes un correo o SMS supuesto de tu banco, de la Agencia Tributaria o de una empresa de mensajería:
* **Nunca pulses el enlace del mensaje.**
* Abre tú mismo la aplicación oficial del banco en el móvil o escribe la dirección web directamente en el navegador para comprobar si tienes alguna notificación real.

> **¿Has picado en un enlace o dado tus datos por error?** No entres en pánico, pero actúa rápido: **1)** llama inmediatamente al teléfono de emergencias de tu banco para bloquear tarjetas y banca digital, **2)** cambia la contraseña de tu correo y de los servicios afectados, y **3)** si necesitas ayuda gratuita en España, llama al **017** (la Línea de Ayuda en Ciberseguridad de **INCIBE**) y guarda capturas para denunciar ante la Policía Nacional o la Guardia Civil.
{: .prompt-tip }
