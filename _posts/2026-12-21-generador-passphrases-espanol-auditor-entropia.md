---
title: "Cómo crear contraseñas largas y fáciles de recordar (Passphrases) y medir su entropía real"
date: 2026-12-21 18:15:00 +0100
categories: [Divulgación y Guías, Contraseñas y Cuentas]
tags: [contrasenas, passphrase, diceware, entropia, seguridad, gestores, incibe]
download_file: generador-passphrases-entropia.zip
download_sha256: 3dfc2043c4d725a4a55ade7b474662bbfaee1e6ce63ea096f61427517538b21b
image:
  path: /assets/img/portada-generador-passphrases-entropia.jpg
  alt: Escenario editorial con cuaderno, teclado y ordenador portátil mostrando el cálculo de entropía de una frase de paso protegido por un escudo digital azul
---

Durante años nos han repetido que una buena contraseña debe parecer un jeroglífico ilegible lleno de símbolos, mayúsculas intercaladas y números (como `P@ssw0rd2026!`). El resultado práctico de ese consejo ha sido el opuesto al buscado: **las personas reutilizan la misma clave en decenas de servicios o anotan variaciones predecibles porque son imposibles de memorizar**.

En ciberseguridad moderna, tanto el Instituto Nacional de Estándares y Tecnología (NIST) como **INCIBE** coinciden en un cambio de paradigma claro: **la longitud gana siempre a la complejidad artificial**. Aquí es donde entran en juego las **frases de paso (*passphrases*)**.

> **Descarga la utilidad gratuita 100 % offline:** Junto a esta guía tienes disponible el paquete [generador-passphrases-entropia.zip](/assets/downloads/generador-passphrases-entropia.zip). Incluye un generador criptográfico de *passphrases* en español (estilo *Diceware*) y un auditor de entropía que funciona **100 % en local en tu navegador** sin enviar ni un carácter a Internet.
{: .prompt-tip }

---

## 1. Qué es una *passphrase* y por qué supera a una clave tradicional

Una *passphrase* sustituye una contraseña corta y enrevesada por **una secuencia de 4 a 7 palabras comunes elegidas completamente al azar** y separadas por un guion o punto, por ejemplo: `Farola-Bosque-Ancla-Reloj-Bruma`.

A diferencia de una frase con sentido gramatical (como un refrán o la letra de una canción, que un diccionario de ataque adivina en segundos), **las palabras aleatorias multiplican exponencialmente las combinaciones posibles**:

| Tipo de clave | Ejemplo | Longitud | Combinaciones / Entropía | Tiempo estimado de descifrado (GPU) |
| :--- | :--- | :--- | :--- | :--- |
| **Clave corta compleja** | `M4dr1d!26` | 9 caracteres | ~54 bits | Pocas horas o días |
| **Frase con sentido común** | `En un lugar de la Mancha` | 24 caracteres | Muy baja (predecible) | Minutos (ataque de diccionario) |
| **Passphrase aleatoria (5 palabras)** | `Farola-Bosque-Ancla-Reloj-Bruma` | 31 caracteres | ~55 a 65+ bits | Miles a millones de años |
| **Passphrase + número/símbolo** | `Farola-Bosque-Ancla-Reloj-Bruma-48!` | 35 caracteres | ~70+ bits | Miles de millones de años |

---

## 2. Qué es la entropía en contraseñas y cómo se mide

La **entropía** (medida en **bits**) indica el grado real de imprevisibilidad de una contraseña frente a un atacante que intenta adivinarla por fuerza bruta:

* **Por debajo de 50 bits:** Contraseña débil. Los equipos actuales con tarjetas gráficas (GPU) pueden romperla en cuestión de horas o días.
* **Entre 55 y 70 bits:** Fortaleza sólida para cuentas cotidianas protegidas además con autenticación en dos pasos (2FA).
* **Más de 75 bits:** Nivel recomendado para tu **contraseña maestra** del gestor de contraseñas, el cifrado de disco completo (BitLocker/LUKS) o tu correo principal de recuperación.

> **Cuidado con los generadores web conectados a Internet:** Nunca generes tu contraseña maestra en páginas web desconocidas que envían el resultado desde un servidor remoto. Utiliza siempre herramientas locales que empleen la interfaz criptográfica nativa de tu sistema (`window.crypto.getRandomValues`), como la utilidad descargable de este artículo o el generador integrado de Bitwarden o KeePassXC.
{: .prompt-warning }

---

## 3. Dónde usar una *passphrase* frente a una contraseña aleatoria

No necesitas memorizar cien frases de paso distintas. La estrategia óptima combina ambos métodos:

1. **Usa una *passphrase* de 5 o 6 palabras** para aquellas llaves que **sí tienes que teclear de memoria**:
   * La contraseña maestra de tu gestor de contraseñas.
   * La clave de inicio de sesión de tu ordenador (Windows, macOS o Linux).
   * La contraseña de tu correo electrónico principal de recuperación.
2. **Usa contraseñas aleatorias de 20 caracteres** (generadas y rellenadas automáticamente por tu gestor) para el resto de webs, tiendas y redes sociales.

---

## 4. Cómo usar el Generador y Auditor Offline incluido

1. **Descarga y descomprime** el archivo [generador-passphrases-entropia.zip](/assets/downloads/generador-passphrases-entropia.zip).
2. Haz doble clic sobre **`generador-passphrases-entropia.html`** para abrirlo en tu navegador (funciona sin conexión a Internet).
3. Elige el número de palabras (5 o 6 recomendadas), el separador y si deseas añadir un número y un símbolo al final para cumplir requisitos estrictos de formularios web.
4. Pulsa **Generar nueva frase** y comprueba al instante sus **bits de entropía** y el tiempo estimado de resistencia frente a fuerza bruta.

---

## Verificación de integridad del archivo (`SHA-256`)

Puedes comprobar la integridad del paquete descargado antes de abrirlo ejecutando el siguiente comando en tu terminal:

```bash
# En Linux / macOS:
sha256sum generador-passphrases-entropia.zip

# En Windows (PowerShell):
Get-FileHash generador-passphrases-entropia.zip -Algorithm SHA256
```

El resultado debe coincidir exactamente con esta huella digital:

```text
3dfc2043c4d725a4a55ade7b474662bbfaee1e6ce63ea096f61427517538b21b
```
