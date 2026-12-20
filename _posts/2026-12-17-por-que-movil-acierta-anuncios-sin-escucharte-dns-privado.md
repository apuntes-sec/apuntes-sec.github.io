---
title: "¿Nos escucha el micrófono del móvil? Cómo aciertan los anuncios y cómo frenarlo con DNS privado"
date: 2026-12-17 00:25:00 +0100
categories: [Divulgación y Guías, Privacidad e Identidad]
tags: [privacidad, rastreo, dns, adguard, nextdns, android, iphone, telemetria]
download_file: ficha-recuperacion-2fa.zip
download_sha256: 3a9ba1af29808d348b223f1bc0040577983e2440da62196e265c0ad5ca7a39e6

image: /assets/img/portada-movil-escucha-rastreo-dns.jpg
pin: false
---

Es una escena cotidiana: comentas en voz alta con un familiar que necesitas comprar pañales o planificar un viaje y, a los pocos minutos, tu teléfono empieza a mostrarte anuncios exactos de ese producto. Aunque la sensación de vigilancia es muy real, **las plataformas tecnológicas no necesitan activar el micrófono a escondidas para acertar con esa precisión**.

De hecho, grabar y procesar el audio continuo de millones de dispositivos agotaría la batería en pocas horas, dispararía el consumo de datos móviles y supondría un riesgo legal multimillonario bajo normativas como el RGPD europeo. Además, tanto iOS como Android muestran hoy un indicador visual (un punto verde o naranja) en pantalla cada vez que una aplicación accede al micrófono. 

La realidad es mucho más eficiente y barata para la industria publicitaria: **entregamos esos datos de forma pasiva y constante mediante telemetría y rastreo digital**.

---

## 1. Cómo saben lo que buscas sin escucharte

Las redes publicitarias construyen un expediente dinámico sobre cada usuario combinando cinco mecanismos principales:

* **Grafos sociales y proximidad física (el efecto «contagio»):** Mediante el GPS, las antenas de telefonía y el escaneo de redes Wi-Fi cercanas (incluso sin conectarte a ellas), el sistema detecta que dos teléfonos han compartido espacio físico o red doméstica. Si tu familiar buscó pañales antes o después de verte, el algoritmo cruza vuestros perfiles y te asigna esa misma etiqueta de interés por probabilidad estadística.
* **Telemetría y micro-comportamientos:** No hace falta dar *«me gusta»* ni hacer clic. Las aplicaciones miden los milisegundos que detienes el dedo sobre una foto (*dwell time*), si haces zoom en una imagen, si subes el volumen o si empiezas a escribir un comentario y lo borras sin enviarlo.
* **Píxeles invisibles, SDKs y *Fingerprinting*:** Millones de webs incrustan imágenes invisibles de 1x1 píxeles y miles de apps gratuitas integran bloques de código (SDKs) de redes publicitarias que envían tu actividad en segundo plano. Además, mediante la **huella digital del dispositivo (*fingerprinting*)**, las webs leen la configuración única de tu teléfono (modelo, resolución, nivel de batería, idioma, fuentes e IP) para reconocerte aunque borres las *cookies* o uses modo incógnito.
* **Intermediarios de datos (*Data Brokers*):** Empresas especializadas recopilan historiales de compra de tarjetas de fidelización de supermercados, sorteos o suscripciones, los cruzan con tu correo o teléfono y los subastan en tiempo real (RTB) en menos de 100 milisegundos cada vez que abres una página con publicidad.
* **Seguimiento entre dispositivos (*Cross-device tracking*):** Si alguien busca un producto en el ordenador o la tablet compartida de casa bajo la misma red Wi-Fi o cuenta vinculada, el sistema traslada esa campaña de *remarketing* directamente a tu móvil durante semanas.

> **El papel del sesgo de confirmación:** Vemos cientos de anuncios diarios que nuestro cerebro descarta automáticamente. Justo después de hablar de un tema concreto, prestamos atención consciente al siguiente anuncio relacionado, creando la ilusión de que apareció por arte de magia.
{: .prompt-info }

---

## 2. Primer escudo: ajustes clave en el teléfono

Para cortar gran parte de esta recopilación de datos sin instalar nada, aplica estos ajustes básicos según tu sistema operativo:

### En Android
1. **Elimina tu ID de publicidad:** Ve a *Ajustes > Google > Todos los servicios > Anuncios* (o *Privacidad > Anuncios*) y pulsa en **Eliminar ID de publicidad**.
2. **Desactiva la personalización de Google:** Entra en *Gestionar tu cuenta de Google > Datos y privacidad*, baja hasta *Anuncios personalizados* y desactívalo.
3. **Corta el escaneo de redes cercanas:** Ve a *Ajustes > Ubicación > Servicios de ubicación* y desactiva **Búsqueda de redes Wi-Fi** y **Búsqueda de dispositivos Bluetooth** para evitar el rastreo de proximidad aunque tengas el Wi-Fi apagado.

### En iPhone (iOS)
1. **Bloquea el rastreo entre apps:** Ve a *Ajustes > Privacidad y seguridad > Rastreo* y desactiva **Permitir que las apps soliciten rastrearte**.
2. **Limita los anuncios de Apple:** Entra en *Ajustes > Privacidad y seguridad > Publicidad de Apple* y desactiva **Anuncios personalizados**.
3. **Recorta la ubicación precisa:** En *Ajustes > Privacidad y seguridad > Localización*, revisa tus redes sociales y tiendas para dejar el permiso en **Al usarse la app** y desactivar **Ubicación precisa**.

### Recomendación adicional para ambos sistemas
* **En redes sociales (Meta):** Entra en el *Centro de cuentas > Tu información y permisos > Tu actividad fuera de las tecnologías de Meta* y pulsa **Desconectar actividad futura**.
* **En el navegador:** Utiliza navegadores enfocados en privacidad como **Brave** o **Firefox** (acompañado de la extensión *uBlock Origin*) para frenar píxeles ocultos y *fingerprinting* por defecto.

---

## 3. Segundo escudo: bloqueo a nivel de red con DNS privado

![Filtro de bloqueo de rastreadores mediante DNS privado](/assets/img/diagrama-bloqueo-dns-privado.jpg)
_El DNS privado actúa como un cortafuegos en la puerta de salida, bloqueando peticiones de telemetría antes de que abandonen el dispositivo._

La medida más eficaz y gratuita para frenar los rastreadores ocultos dentro de aplicaciones y juegos es configurar un **DNS privado con filtro de bloqueo**. Funciona como un cortafuegos en la puerta de salida: cuando una app intenta enviar telemetría a un servidor publicitario, el DNS bloquea la petición antes de que abandone tu teléfono.

### Opción A: Configuración rápida sin registro (AdGuard DNS)
* **En Android:** Ve a *Ajustes > Redes e Internet > DNS privado*, selecciona **Nombre de host del proveedor de DNS privado**, escribe `https://adguard-dns.com` y pulsa **Guardar**. *(Nota: Si alguna red Wi-Fi pública de hotel o aeropuerto no carga su portal de inicio de sesión, cámbialo temporalmente a «Automático» y vuelve a activarlo después).*
* **En iPhone (iOS):** Abre Safari, entra en la web oficial de [AdGuard DNS](https://adguard-dns.io), descarga el perfil de configuración predeterminado para iOS e instálalo desde *Ajustes > General > VPN y gestión de dispositivos*.

### Opción B: Control avanzado y registros en tiempo real (NextDNS)
Si prefieres ver qué rastreadores intenta contactar cada aplicación de tu móvil y personalizar las listas de bloqueo, [NextDNS](https://nextdns.io) ofrece un plan gratuito de hasta 300.000 consultas mensuales (más que suficiente para un teléfono):

1. **Crea tu perfil y activa listas:** Regístrate en [NextDNS](https://nextdns.io), entra en la pestaña *Privacidad* y añade listas equilibradas como **HaGeZi - Multi PRO** o **OISD**. En la sección *Protección contra el rastreo nativo*, añade la marca de tu teléfono (Apple, Samsung, Xiaomi, Google) para frenar también la telemetría del fabricante.
2. **Vincula tu dispositivo:** En la pestaña *Configuración (Setup)* copia tu dirección personalizada (con el formato `tu-id.dns.nextdns.io`) y pégala en el apartado **DNS privado** de Android (o descarga su perfil de configuración en iOS).
3. **Supervisa y ajusta:** Desde la pestaña *Registros (Logs)* verás en tiempo real todas las peticiones bloqueadas en rojo. Si alguna aplicación o web legítima deja de cargar correctamente, basta con copiar el dominio bloqueado y añadirlo a tu **Lista blanca (*Allowlist*)**.

> **Importante:** Al configurar un DNS privado con listas de bloqueo, mantén activadas en la pestaña *Seguridad* las opciones contra dominios maliciosos y *phishing* para añadir una capa extra de protección frente a enlaces fraudulentos.
{: .prompt-tip }
