---
title: "Cómo preservar pruebas digitales en el móvil tras una estafa: permisos espía, triaje y peritaje forense"
date: 2026-12-17 01:05:00 +0100
categories: [Laboratorio Técnico, Forense y Análisis]
tags: [forense, cadena de custodia, android, ios, malware, peritaje, pruebas digitales]
image: /assets/img/portada-cadena-custodia-peritaje-movil.jpg
pin: false
---

Cuando sufres una estafa bancaria a través del teléfono móvil —ya sea por un enlace fraudulento (*smishing*) o por un troyano bancario instalado mediante una aplicación falsa—, el impulso habitual es reiniciar el dispositivo, borrar los mensajes sospechosos o formatearlo por miedo. **Hacer cualquiera de esas acciones destruye las pruebas técnicas que necesitas para demostrar ante el banco o un juez que fuiste víctima de un ataque.**

En España, para que una evidencia digital tenga validez legal y no sea impugnada por manipulación, debe preservarse intacta su **cadena de custodia**. Aquí tienes el protocolo técnico de actuación inmediata.

---

## 1. Qué NO debes hacer nunca (errores que destruyen la evidencia)

* **No restablezcas el teléfono a valores de fábrica:** Elimina por completo los rastros del *malware*, los registros de conexión y las marcas temporales de instalación.
* **No borres los SMS, correos ni mensajes de WhatsApp:** Aunque contengan enlaces maliciosos, son la prueba directa del vector de entrada (por ejemplo, si el mensaje falso se inyectó dentro del hilo legítimo de tu banco mediante *spoofing*).
* **No desinstales la aplicación sospechosa ni limpies la caché:** La carpeta de descargas, el historial del navegador y los permisos otorgados demuestran cómo y cuándo se produjo la intrusión.
* **No reinicies el dispositivo si puedes evitarlo:** Muchos implantes maliciosos modernos residen únicamente en la memoria volátil (RAM) y desaparecen al apagar o reiniciar el terminal.

---

## 2. Primeros 10 minutos: protocolo de preservación inmediata

![Presentación de denuncia policial y exhibición de evidencias digitales en comisaría](/assets/img/denuncia-policial-pruebas-digitales.jpg)
_Documentar en vídeo la hora del sistema, los mensajes recibidos y el historial antes de acudir a comisaría ayuda a sostener la reclamación._

1. **Aísla el terminal de la red sin apagarlo:** Activa el **Modo Avión** y desactiva manualmente el Wi-Fi y el Bluetooth para cortar la comunicación con el servidor de mando y control (*C2*) del atacante sin perder el estado de la memoria.
2. **Graba en vídeo con otro dispositivo:** Antes de alterar nada, usa otro teléfono o cámara para grabar en un plano secuencia continuo la pantalla del móvil afectado mostrando:
   * La fecha y hora exactas del sistema.
   * Los SMS o mensajes recibidos (mostrando el remitente completo).
   * El historial reciente del navegador y el listado de aplicaciones instaladas.
   * Los movimientos reflejados en la aplicación bancaria si ya los tenías abiertos antes de cortar la red.
3. **Opera siempre desde un equipo limpio:** Nunca cambies contraseñas ni accedas a tu banca online desde el teléfono sospechoso. Utiliza un ordenador o dispositivo de confianza aislado.

---

## 3. Auditoría rápida de permisos críticos (Triaje visual)

Si deseas comprobar de forma preventiva si una aplicación tiene capacidad para leer códigos de un solo uso (OTP) o controlar la pantalla, revisa estas rutas del sistema:

### En Android
* **Servicios de Accesibilidad:** *Ajustes > Accesibilidad > Aplicaciones instaladas / descargadas*. Es el permiso más abusado por troyanos bancarios (*FluBot*, *TeaBot*, *SharkBot*) para leer la pantalla en tiempo real y pulsar «Aceptar» en notificaciones bancarias sin intervención del usuario.
* **Acceso a notificaciones y lectura de SMS:** *Ajustes > Aplicaciones > Acceso especial de aplicaciones > Acceso a notificaciones* (y revisar también *Permisos > SMS*). Ninguna aplicación ajena a tu mensajería oficial debería leer tus códigos OTP.
* **Administradores del dispositivo:** *Ajustes > Seguridad y privacidad > Más ajustes de seguridad > Aplicaciones de administración del dispositivo*. Los troyanos activan esta opción para bloquear su desinstalación.
* **Superposición sobre otras apps (*Mostrar encima*):** *Ajustes > Aplicaciones > Acceso especial de aplicaciones > Mostrar encima de otras aplicaciones*. Permite dibujar pantallas falsas idénticas a la de tu banco encima de la aplicación legítima.

### En iPhone (iOS)
* **Perfiles de gestión (MDM / VPN):** *Ajustes > General > VPN y gestión de dispositivos*. En un teléfono personal no debería existir ningún perfil de configuración desconocido capaz de redirigir el tráfico o instalar certificados raíz.
* **Comprobación de seguridad:** *Ajustes > Privacidad y seguridad > Comprobación de seguridad > Gestionar el acceso compartido* para revocar al instante cualquier acceso no reconocido.

> **Advertencia forense:** Si el importe estafado es elevado y prevés acudir a juicio contra la entidad bancaria, **no instales antivirus ni herramientas de limpieza en el teléfono**. Cualquier escritura en la memoria interna altera los metadatos del sistema de archivos; deja el terminal en Modo Avión y entrégalo directamente a un perito.
{: .prompt-warning }

---

## 4. Herramientas de extracción y cuándo contratar un Perito Informático

Para un análisis preliminar de solo lectura sin alterar la evidencia (por ejemplo, extrayendo copias de seguridad locales en un ordenador), existen utilidades de referencia como **MVT (*Mobile Verification Toolkit*)** de Amnistía Internacional (compatible con copias de iOS y diagnósticos de Android), la herramienta oficial **ADB** (`adb bugreport` y listado de paquetes) o **iMazing** en entornos Apple.

Sin embargo, una captura o exportación doméstica puede ser impugnada por los abogados del banco alegando posible manipulación. Cuando la vía amistosa fracasa, existen dos niveles de blindaje probatorio en España:

1. **Certificación digital de terceros de confianza (10 € – 30 €):** Plataformas como **eGarante**, **Testigo Online** o **Lleida.net** actúan como testigos digitales y generan un PDF firmado electrónicamente con sello de tiempo cualificado que certifica el contenido exacto de una web fraudulenta o correo electrónico.
2. **Informe de un Perito Informático Colegiado (450 € – 1.200 € + IVA):** El perito realiza una adquisición forense bit a bit, calcula el **código hash SHA-256** de la extracción para garantizar su integridad matemática y ratifica el dictamen en el juzgado demostrando la existencia de *spoofing* o *malware*.

| Importe defraudado | ¿Compensa contratar perito? | Estrategia recomendada en España |
| :--- | :--- | :--- |
| **Menos de 800 €** | No suele compensar por coste directo. | Reclamación escrita citando el Art. 45 RDL 19/2018, expediente ante el Banco de España o juicio verbal (hasta 2.000 € no requiere abogado ni procurador) aportando denuncia y certificación digital. |
| **Entre 800 € y 2.000 €** | Depende de tu cobertura aseguradora. | Revisa las condiciones de tu **seguro de hogar o tarjeta**: muchas pólizas incluyen defensa jurídica o cobertura por ciberataques (1.500 € – 3.000 €) que cubren abogado y perito. |
| **Más de 2.000 €** | **Sí, muy recomendable.** | Es preceptivo acudir con abogado y procurador. En demandas ganadas por *phishing* o *malware* acreditado, los tribunales suelen imponer **condena en costas al banco**, recuperando tanto el capital como los honorarios. |
