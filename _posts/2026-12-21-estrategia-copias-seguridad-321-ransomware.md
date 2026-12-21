---
title: "Estrategia de copias de seguridad 3-2-1 y protocolo de actuación ante ransomware"
date: 2026-12-21 18:55:00 +0100
categories: [Divulgación y Guías, Copias de Seguridad]
tags: [backups, copias-seguridad, 3-2-1, ransomware, recuperacion, incibe, cifrado]
download_file: planificador-copias-321-ransomware.zip
download_sha256: 3ac089749af1ba8b6185d267dabcf1f81f441f4a84f2a71b68ae995551588774
image:
  path: /assets/img/portada-planificador-copias-321-ransomware.jpg
  alt: Escenario editorial con ordenador portátil, disco duro externo y cuaderno de planificación protegidos por un escudo digital azul
---

Ningún antivirus ni cortafuegos ofrece inmunidad absoluta frente a un fallo físico de disco, un robo o un ataque de *ransomware* que cifre tus archivos personales. **La única garantía real de que no perderás tus documentos, fotografías o proyectos es contar con copias de seguridad aisladas y verificadas**.

En esta guía aplicamos la regla estándar de la industria (**3-2-1-1-0**) y te entregamos un planificador *offline* para calcular tu capacidad necesaria e imprimir tu hoja de respuesta rápida ante emergencias.

> **Descarga la utilidad gratuita 100 % offline:** Junto a esta guía tienes disponible el paquete [planificador-copias-321-ransomware.zip](/assets/downloads/planificador-copias-321-ransomware.zip). Permite calcular el espacio total con margen para historial de versiones y generar una ficha imprimible con el **protocolo de actuación de los primeros 60 segundos ante un *ransomware***.
{: .prompt-tip }

---

## 1. Qué significa exactamente la regla 3-2-1-1-0

Para que una copia de seguridad sobreviva tanto a una avería técnica como a un ciberataque, debe cumplir cinco condiciones sencillas:

* **3 copias de tus datos:** El archivo original en tu equipo más **dos copias independientes**.
* **2 soportes distintos:** No guardes todas las copias en el mismo disco ni en particiones del mismo ordenador. Combina, por ejemplo, un **disco externo SSD/HDD** y almacenamiento en la **nube cifrada** (o un NAS).
* **1 copia fuera de casa (*off-site*):** Si ocurre un incendio, inundación o robo en tu domicilio, una copia física en el mismo escritorio desaparecerá junto al ordenador.
* **1 copia desconectada o inmutable (*air-gapped*):** Un disco externo que permanece enchufado todo el día al PC **no es una copia segura frente a *ransomware***, porque el malware cifrará también esa unidad al instante. Desconéctalo físicamente tras terminar la copia.
* **0 errores tras verificar la restauración:** Una copia que nunca has probado a abrir puede estar corrupta. Haz una prueba de lectura periódica.

---

## 2. Qué hacer (y qué no hacer) si sospechas de un ataque de *ransomware*

Si notas que tus archivos cambian de extensión, aparecen notas de rescate en las carpetas o el disco trabaja al 100 % sin motivo aparente, actúa con rapidez:

| Acción | Por qué es crítica |
| :--- | :--- |
| **1. Desconecta Internet y la red local al instante** | Quita el cable de red o apaga el Wi-Fi para evitar que el cifrado salte a otros ordenadores o carpetas compartidas. |
| **2. Mantén desconectados tus discos externos** | Nunca enchufes tu disco de copias de seguridad a un ordenador infectado para «salvar cosas»: se cifrará al momento. |
| **3. No pagues el rescate** | Pagar no garantiza recibir la clave de descifrado. Consulta primero si existe herramienta gratuita en [No More Ransom](https://www.nomoreransom.org/es/index.html) y pide ayuda gratuita en el **017 de INCIBE**. |
| **4. Reinstala el sistema desde cero antes de restaurar** | Formatea el equipo limpio antes de volver a conectar tu copia offline. |

> **Cifra siempre tus copias en la nube antes de subirlas:** Si utilizas servicios comerciales en la nube para tu copia externa, protege tus carpetas sensibles con herramientas de cifrado local gratuito como **Cryptomator** o contenedores **VeraCrypt** para que nadie pueda leer su contenido aunque accedan a tu cuenta.
{: .prompt-info }

---

## 3. Cómo usar el Planificador Offline incluido

1. **Descarga y descomprime** el archivo [planificador-copias-321-ransomware.zip](/assets/downloads/planificador-copias-321-ransomware.zip).
2. Abre **`planificador-copias-321-ransomware.html`** en tu navegador (funciona sin conexión a Internet).
3. Introduce los gigabytes aproximados de tus documentos, fotos y proyectos para obtener la capacidad recomendada con margen histórico (+35 %).
4. Pulsa **Imprimir / Guardar Ficha PDF** y guarda una copia impresa junto a tu disco externo de respaldo.

---

## Verificación de integridad del archivo (`SHA-256`)

Puedes comprobar la integridad del paquete descargado antes de abrirlo ejecutando el siguiente comando en tu terminal:

```bash
# En Linux / macOS:
sha256sum planificador-copias-321-ransomware.zip

# En Windows (PowerShell):
Get-FileHash planificador-copias-321-ransomware.zip -Algorithm SHA256
```

El resultado debe coincidir exactamente con esta huella digital:

```text
3ac089749af1ba8b6185d267dabcf1f81f441f4a84f2a71b68ae995551588774
```
