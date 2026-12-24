---
title: "Envenenamiento ARP (MitM) en redes locales: cómo funciona y cómo detectarlo en segundos"
date: 2026-12-24 12:00:00 +0100
categories: [Sistemas y Seguridad, Redes]
tags: [arp, mitm, red local, sniffing, ens, wireshark]
image:
  path: /assets/img/portada-detector-arp-mitm.jpg
  alt: Escritorio moderno de madera con portátil mostrando topología de red local y escudo digital azul translúcido
pin: false
---

> **Serie: Seguridad Práctica de Red y Dispositivo (Parte 1 de 3)**  
> En esta entrega analizamos cómo se intercepta el tráfico dentro de una red local mediante suplantación ARP y cómo detectar un ataque activo al instante.
{: .prompt-info }

**El envenenamiento ARP (ARP Spoofing) permite a un atacante dentro de tu misma red Wi-Fi o cableada interceptar todo tu tráfico haciéndose pasar por el router.** Aunque el cifrado HTTPS moderno protege el contenido de tus mensajes y contraseñas, este ataque sigue permitiendo capturar metadatos de navegación, redirigir tráfico antiguo sin cifrar y pivotar hacia otros equipos o hacia el propio panel del router.

---

## Herramienta offline: Detector rápido de ARP Spoofing

Descarga esta utilidad ligera en HTML/JavaScript para analizar en local la salida del comando `arp -a` (Windows, Linux o macOS) y comprobar si dos direcciones IP distintas comparten la misma dirección física (MAC), señal inequívoca de un ataque Man-in-the-Middle activo.

* **Descarga directa:** [herramienta-detector-arp-jekyll.zip](/assets/downloads/herramienta-detector-arp-jekyll.zip)
* **Verificación SHA-256:** `0c98089f93df9b5a69939e14163be4f86b2a6668018c2e2f7f03ebba47634e1b`

> **Privacidad 100 % offline:** La herramienta se ejecuta localmente en tu navegador sin conexión a Internet. Ninguna dirección IP ni MAC sale de tu equipo.
{: .prompt-tip }

---

## 1. ¿Cómo funciona el secuestro de tráfico en la red local?

Dentro de una red local (LAN), los dispositivos no se entregan los paquetes usando direcciones IP, sino utilizando la **dirección física (MAC)** de cada tarjeta de red. Para averiguar qué dirección MAC corresponde a la IP del router (habitualmente `192.168.1.1`), los equipos utilizan el protocolo **ARP (*Address Resolution Protocol*)**.

### La doble suplantación (Puente invisible)

El protocolo ARP fue diseñado en 1982 sin mecanismos de autenticación: los sistemas operativos modernos (Windows 11, macOS, Linux, Android e iOS) aceptan respuestas ARP automáticamente sin verificar quién las envía. 

Un malware ejecutándose dentro de un equipo de la red local realiza una **doble suplantación** enviando paquetes ARP falsos cada pocos segundos:

1. **De cara al móvil o PC víctima:** El malware anuncia: *«Hola, soy la IP del router (`192.168.1.1`) y mi tarjeta física (MAC) es `CC:CC:CC:CC:CC:CC` (la del equipo infectado)»*.
2. **De cara al router real:** El malware anuncia: *«Hola, soy la IP del móvil de la víctima (`192.168.1.50`) y mi tarjeta física (MAC) es `CC:CC:CC:CC:CC:CC`»*.
3. **El puente invisible (*IP Forwarding*):** Al usar su propia dirección MAC en ambos engaños, el equipo infectado recibe todo el tráfico de ida y vuelta, lo inspecciona y lo reenvía al destino real para que la víctima no pierda conexión ni note cortes.

    [ VÍCTIMA (Móvil / PC) ]                [ ROUTER REAL ]
      IP:  192.168.1.50                       IP:  192.168.1.1
      MAC: BB:BB:BB:BB:BB:BB                  MAC: AA:AA:AA:AA:AA:AA
             |                                       ^

             | 1. Envía paquete a IP 192.168.1.1     | 3. Reenvía paquete
             |    con destino físico MAC CC:CC:CC    |    hacia MAC AA:AA:AA
             v                                       |
             +----------> [ EQUIPO INFECTADO ] ------+
                            IP:  192.168.1.99
                            MAC: CC:CC:CC:CC:CC:CC (IP Forwarding activo)

---

## 2. Dudas habituales sobre ARP y la seguridad del router

### ¿Se modifica la tabla ARP del router sin tener su contraseña?
**Sí.** El router actualiza su tabla ARP en memoria RAM al recibir mensajes de red estándar (*Gratuitous ARP*). No hace falta entrar en su panel de administración web ni conocer su contraseña para envenenar su caché de direcciones físicas.

### ¿Por qué no se corrige el protocolo ARP?
Porque exigir claves o certificados previos rompería la compatibilidad inmediata («enchufar y funcionar») con miles de millones de dispositivos, impresoras antiguas y aparatos IoT. La industria prefirió blindar las capas superiores mediante **HTTPS/TLS**, **WPA3** y controles en switches gestionados.

### ¿Cómo entra el malware si el router tiene los puertos cerrados?
Los puertos cerrados bloquean ataques directos iniciados desde Internet (WAN), pero permiten que un usuario desde dentro descargue un archivo malicioso (*phishing*, programas piratas, falsas actualizaciones) o conecte un USB infectado. Una vez ejecutado dentro, el malware abre una conexión saliente (*reverse shell*) hacia el servidor del atacante.

---

## 3. Detección y defensa en redes domésticas y profesionales

| Entorno | Método de detección o defensa | Cómo funciona |
| :--- | :--- | :--- |
| **Doméstico / Terminal** | Comando `arp -a` | Permite listar la tabla local. Si la IP del router (`192.168.1.1`) y otro equipo de la red comparten exactamente la misma dirección MAC, existe un ataque MitM activo. |
| **Doméstico / Auditoría** | Wireshark / Arpwatch | Monitorizan el tráfico en busca de ráfagas anómalas de paquetes *ARP Reply* duplicados o cambios repentinos de MAC para una misma IP. |
| **Empresas / ENS** | **DHCP Snooping + DAI** | El switch crea una tabla segura (`IP + MAC + puerto físico`) y **Dynamic ARP Inspection (DAI)** descarta al instante cualquier paquete ARP falso en los puertos de usuario. |

> **Cuidado con el pivotaje al router desde la LAN:** Aunque un router bloquee peticiones desde Internet, un atacante que ya está dentro de tu red local puede intentar acceder al panel `192.168.1.1` (por ejemplo, robando la clave mediante un portal cautivo falso) para cambiar los servidores DNS de toda la casa o abrir puertos hacia el exterior.
{: .prompt-warning }

---

## Verificación de integridad de la descarga

Antes de descomprimir o abrir la herramienta, comprueba que la suma criptográfica coincide con el paquete original:

| Archivo | Algoritmo | Suma de verificación (Hash) |
| :--- | :--- | :--- |
| `herramienta-detector-arp-jekyll.zip` | **SHA-256** | `0c98089f93df9b5a69939e14163be4f86b2a6668018c2e2f7f03ebba47634e1b` |

Comprobación rápida en Linux / macOS:

    sha256sum herramienta-detector-arp-jekyll.zip

Comprobación rápida en Windows (PowerShell):

    Get-FileHash herramienta-detector-arp-jekyll.zip -Algorithm SHA256

---

## Próxima entrega
En la **Parte 2 de esta serie** veremos cómo el cifrado **HTTPS (puerto 443)** frena la lectura directa de contraseñas en la red local y qué técnicas modernas (*infostealers*, modificación del archivo `hosts` y proxies inversos) utilizan los atacantes para esquivar el candado del navegador.
