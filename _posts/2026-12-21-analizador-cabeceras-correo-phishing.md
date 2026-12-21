---
title: "Cómo analizar las cabeceras de un correo sospechoso para detectar phishing"
date: 2026-12-21 17:30:00 +0100
categories: [Divulgación y Guías, Correo y Estafas]
tags: [phishing, correo, cabeceras, spf, dkim, dmarc, estafas, incibe]
download_file: analizador-cabeceras-correo-phishing.zip
download_sha256: 8fdaaeeb5b34e330fc6286d6770df4d5d9039edd2fbf0af444f00ca1bbe19d07
image:
  path: /assets/img/portada-analizador-cabeceras-phishing.jpg
  alt: Escenario editorial con ordenador portátil mostrando el análisis de cabeceras de un correo electrónico protegido por un escudo digital azul
---

Los ciberdelincuentes han perfeccionado el diseño visual de los correos fraudulentos (*phishing*). Hoy copian logotipos bancarios, tipografías oficiales y avisos de empresas de paquetería con una precisión casi idéntica a la original. Sin embargo, **hay una parte del mensaje que no pueden maquillar tan fácilmente: las cabeceras técnicas del correo electrónico**.

Cada mensaje que llega a tu bandeja de entrada incluye un registro invisible por defecto que detalla por qué servidores ha viajado, quién lo envió realmente y si superó los controles criptográficos del dominio al que dice representar.

> **Descarga la utilidad gratuita 100 % offline:** Junto a esta guía tienes disponible el paquete [analizador-cabeceras-correo-phishing.zip](/assets/downloads/analizador-cabeceras-correo-phishing.zip). Contiene una herramienta web autónoma que funciona **en local en tu navegador** (sin enviar ni un solo dato a servidores externos) para inspeccionar remitentes, saltos de red y registros `SPF`, `DKIM` y `DMARC` en segundos.
{: .prompt-tip }

---

## 1. Qué son las cabeceras de un correo y por qué delatan el fraude

Cuando recibes un correo, tu gestor muestra únicamente cuatro datos básicos: el nombre del remitente, tu dirección, la fecha y el asunto. Debajo de esa interfaz amable viaja el **código fuente completo del mensaje** (*Internet Message Headers*), que actúa como el pasaporte sellado de una carta internacional.

En esas líneas técnicas quedan registradas tres pistas fundamentales:

* **La identidad real frente a la visible:** El campo `From` puede mostrar un nombre comercial cualquiera, mientras que `Return-Path` y `Reply-To` revelan el servidor real desde donde salió el envío y adónde irá tu respuesta si contestas.
* **La ruta de servidores (`Received`):** Cada servidor de correo que toca el mensaje estampa su dirección IP, su nombre de dominio y la hora exacta en la que lo recibió.
* **El veredicto de autenticidad (`Authentication-Results`):** El servidor de destino comprueba si el remitente tenía permiso oficial para usar ese dominio mediante tres estándares: **SPF**, **DKIM** y **DMARC**.

---

## 2. Cómo obtener las cabeceras completas en tu gestor de correo

Para analizar un mensaje sospechoso sin hacer clic en ningún enlace ni descargar adjuntos, extrae su código fuente siguiendo estos pasos según tu plataforma:

| Servicio / Cliente de correo | Pasos exactos para ver el código fuente |
| :--- | :--- |
| **Gmail (Web)** | Abre el correo > pulsa los **tres puntos verticales** (arriba a la derecha, junto al botón *Responder*) > selecciona **Mostrar original**. |
| **Outlook.com / Microsoft 365** | Abre el mensaje > pulsa los **tres puntos horizontales** (`...`) en la esquina superior derecha del correo > elige **Ver** > **Ver origen del mensaje**. |
| **Proton Mail (Web)** | Abre el correo > haz clic en la flecha desplegable junto a *Responder* (o en `...`) > selecciona **Ver cabeceras**. |
| **Mozilla Thunderbird** | Selecciona el correo en la lista y pulsa el atajo de teclado **`Ctrl + U`** (o menú *Ver > Código fuente del mensaje*). |
| **Apple Mail (macOS)** | Selecciona el mensaje y pulsa **`Opción + Comando + U`** (o menú *Visualización > Mensaje > Contenido sin formato*). |

> **Consejo práctico:** En la ventana de *Mostrar original* de Gmail, pulsa directamente el botón **Copiar al portapapeles** para llevarte todas las cabeceras limpias sin dejarte ninguna línea atrás.
{: .prompt-info }

---

## 3. Las cinco señales clave que debes revisar

Cuando pegues las cabeceras en el **Analizador de Cabeceras de Correo** (o las revises manualmente), fíjate en estos cinco indicadores por orden de prioridad:

### 1. Discrepancia entre `From` y `Reply-To`
Es una de las técnicas más habituales en estafas de falsas facturas o suplantación de directivos (*BEC*). El atacante configura el campo `From` con un dominio parecido al legítimo (por ejemplo, `` `notificaciones@banca-ejemplo.es` ``), pero añade un campo `Reply-To` apuntando a una cuenta gratuita o a un dominio recién registrado (`` `soporte@verificacion-clientes.xyz` ``) para capturar tus datos si respondes.

### 2. El dominio de rebote (`Return-Path`)
Indica la dirección técnica real que gestiona los rebotes del envío. Aunque las plataformas legítimas de boletines (*newsletters*) suelen usar subdominios propios de envío, en un aviso urgente de un banco o de la Agencia Tributaria un `Return-Path` terminado en extensiones extrañas o servidores ajenos es una alerta roja inmediata.

### 3. Los registros `SPF`, `DKIM` y `DMARC`
Busca la línea `Authentication-Results:` y comprueba el estado de estas tres siglas:

* **`SPF` (*Sender Policy Framework*):** Verifica si la dirección IP desde la que salió el correo figura en la lista blanca publicada en el DNS del dominio. Si aparece `spf=fail` o `spf=softfail`, el servidor remitente no está autorizado.
* **`DKIM` (*DomainKeys Identified Mail*):** Comprueba la firma criptográfica del mensaje. Un resultado `dkim=fail` indica que el contenido o las cabeceras fueron manipulados o que el atacante no posee la clave privada del dominio.
* **`DMARC`:** Combina SPF y DKIM y exige que el dominio autenticado coincida con el que ve el usuario en `From`. Si marca `dmarc=fail`, estás ante un intento claro de suplantación.

### 4. Engaño en el nombre visible (*Display Name Spoofing*)
Muchos atacantes escriben una dirección de correo legítima dentro del nombre para mostrar, por ejemplo: `` `"soporte@paypal.es" <cuenta-falsa@dominio-externo.com>` ``. En la pantalla del móvil suele verse únicamente la primera parte entre comillas, ocultando la dirección real entre ángulos (`<...>`).

### 5. Orden cronológico de los saltos `Received`
Las líneas `Received:` se apilan **de abajo hacia arriba**: el primer servidor que tocó el correo es el que está más abajo, y el último (tu proveedor) es el que aparece arriba del todo. Si el salto más antiguo proviene de una IP residencial o de un país sin relación alguna con la entidad que supuestamente te escribe, desconfía de inmediato.

> **Nunca interactúes con correos sospechosos:** Si detectas un intento de *phishing*, no pulses enlaces, no descargues archivos adjuntos ni respondas al remitente. Si tienes dudas sobre un aviso bancario o de un organismo público, abre una pestaña nueva en tu navegador, escribe tú mismo la dirección oficial o llama al teléfono gratuito de ayuda en ciberseguridad de **INCIBE (`017`)**.
{: .prompt-danger }

---

## 4. Cómo usar el Analizador Offline incluido en esta guía

Para evitar que tengas que subir correos privados o corporativos a páginas web de terceros, hemos diseñado esta utilidad para que funcione **100 % en local**:

1. **Descarga y descomprime** el archivo [analizador-cabeceras-correo-phishing.zip](/assets/downloads/analizador-cabeceras-correo-phishing.zip).
2. Haz doble clic sobre **`analizador-cabeceras-correo-phishing.html`** para abrirlo en tu navegador habitual (funciona sin conexión a Internet).
3. Pega el texto copiado desde *Mostrar original* y pulsa **Analizar cabeceras** (también incluye un botón de **Cargar ejemplo de Phishing** para ver cómo detecta una suplantación paso a paso).
4. Si necesitas conservar una evidencia de un intento de fraude para reportarlo a tu empresa o a las autoridades, pulsa **Imprimir / Guardar Informe PDF**.

---

## Verificación de integridad del archivo (`SHA-256`)

Puedes comprobar la integridad del paquete descargado antes de abrirlo ejecutando el siguiente comando en tu terminal:

```bash
# En Linux / macOS:
sha256sum analizador-cabeceras-correo-phishing.zip

# En Windows (PowerShell):
Get-FileHash analizador-cabeceras-correo-phishing.zip -Algorithm SHA256
```

El resultado debe coincidir exactamente con esta huella digital:

```text
8fdaaeeb5b34e330fc6286d6770df4d5d9039edd2fbf0af444f00ca1bbe19d07
```
