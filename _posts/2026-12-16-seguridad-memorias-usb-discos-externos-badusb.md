---
title: "Seguridad en memorias USB y discos externos: por qué nunca conectar un pendrive desconocido"
date: 2026-12-16 18:30:00 +0100
categories: [Divulgación y Guías, Seguridad Física]
tags: [usb, badusb, privacidad, hardware, prevencion]
image:
  path: /assets/img/portada-seguridad-memorias-usb.jpg
  alt: Memoria USB y disco duro externo sobre un escritorio protegidos por un escudo digital azul
---

Encontrar una memoria USB en el aparcamiento de la oficina, en una cafetería o junto a un aula y conectarla al ordenador «solo para ver de quién es» sigue siendo uno de los vectores de ataque físico más efectivos que existen. Aunque solemos asociar los ciberataques con correos electrónicos o enlaces web, el mundo físico es una puerta de entrada igual de peligrosa.

En esta primera entrega de nuestra **Trilogía de Seguridad Física y Conexiones** analizamos qué ocurre realmente al enchufar un dispositivo externo desconocido y cómo proteger tus propias memorias.

## El peligro real: no es solo un archivo con virus

Mucha gente piensa que si conecta un pendrive y no abre ningún archivo de su interior, su ordenador está a salvo. Sin embargo, existen dos riesgos muy distintos:

1. **Malware oculto y ejecución automática:** Archivos disfrazados con iconos de carpetas, facturas o fotos (`curriculum.pdf.exe`) que infectan el equipo en cuanto haces doble clic, o vulnerabilidades que aprovechan la vista previa del explorador de archivos.
2. **Ataques *BadUSB* (dispositivos que fingen ser un teclado):** Un pendrive aparentemente normal puede llevar modificado su chip interno para que, nada más conectarlo, el ordenador lo reconozca como un **teclado USB**. En menos de tres segundos y sin que toques nada, el dispositivo escribe comandos invisibles a toda velocidad para descargar código malicioso o robar contraseñas guardadas.

| Tipo de amenaza | Cómo actúa | ¿Basta con no abrir archivos? |
| :--- | :--- | :--- |
| **Pendrive con malware tradicional** | Contiene ejecutables camuflados como documentos o fotos. | Sí, si tienes desactivada la reproducción automática y no abres nada. |
| **Dispositivo *BadUSB*** | Emula un teclado e introduce comandos automáticamente al conectarse. | **No.** El ataque comienza en el mismo segundo en que toca el puerto USB. |
| **USB Killer** | Descarga una sobrecarga eléctrica por el puerto USB para quemar la placa base. | **No.** Provoca daños físicos irreversibles en el hardware al instante. |

> **Regla de oro ante un pendrive encontrado:** Si encuentras una memoria USB en la calle, en un transporte público o en el suelo de un edificio, **nunca la conectes a tu ordenador personal ni al del trabajo**. Si estás en una empresa o centro educativo, entrégala directamente al departamento de seguridad o informática.
{: .prompt-danger }

## Cómo proteger tus propias memorias USB y discos externos

Si utilizas pendrives o discos duros portátiles para llevar copias de seguridad o documentos personales, aplica estas cuatro medidas básicas:

* **Cifra siempre los dispositivos que salen de casa:** Si pierdes una memoria USB con tu declaración de la renta, fotos familiares o contratos sin cifrar, cualquiera que la encuentre podrá leerlo todo. Usa herramientas integradas como **BitLocker** (en Windows Pro), **FileVault / Utilidad de Discos** (en macOS) o **VeraCrypt** (gratuito y multiplataforma) para protegerla con contraseña.
* **Desactiva la reproducción automática:** En Windows, entra en *Configuración > Bluetooth y dispositivos > Reproducción automática* y desactívala para evitar que el sistema ejecute acciones por su cuenta al conectar unidades extraíbles.
* **Analiza con el antivirus antes de abrir:** Cuando alguien te preste un pendrive de confianza, haz clic derecho sobre la unidad en el explorador de archivos y selecciona **Examinar con Microsoft Defender** (o tu antivirus habitual) antes de abrir ninguna carpeta.
* **Haz copias de seguridad periódicas:** Las memorias flash tienen una vida útil limitada y pueden fallar sin previo aviso. No guardes nunca documentos únicos exclusivamente en un pendrive.

> **Consejo práctico:** Si necesitas llevar un archivo puntual para imprimirlo en una copistería o tienda, utiliza una memoria USB dedicada únicamente a ese fin, vacía de datos personales, y formatéala al volver a casa.
{: .prompt-tip }

## ¿Qué hacer si ya conectaste un USB sospechoso?

Si has conectado una memoria desconocida o notas que el cursor y las ventanas se abren solos tras enchufarla, sigue el protocolo de emergencia recomendado por [INCIBE](https://www.incibe.es/ciudadania):

1. **Desconecta el dispositivo USB de inmediato.**
2. **Corta la conexión a Internet** (activa el modo avión, apaga el Wi-Fi o desconecta el cable de red) para impedir que envíe datos hacia el exterior.
3. **Ejecuta un análisis completo sin conexión** con tu antivirus actualizado.
4. **Cambia tus contraseñas principales** desde otro dispositivo limpio si sospechas que pudo ejecutarse algún comando malicioso.
5. Ante cualquier duda, llama gratis al **017** (Línea de Ayuda en Ciberseguridad de INCIBE).
