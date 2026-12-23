---
title: "Detección activa en equipo y red: cómo operan CLAUDIA y CARMEN en el CCN-CERT"
date: 2026-12-23 00:15:00 +0100
categories: [Sistemas y Seguridad, Arquitectura y Normativa]
tags: [ccn-cert, claudia, carmen, edr, ndr, blue-team, ens]
download_file: simulador-triaje-claudia-carmen.zip
download_sha256: c01f9f7cf2841f83de16181c09a1d2c9fb70fcf2b76b3c619e614becf4e5a18a
image:
  path: /assets/img/portada-simulador-triaje-claudia-carmen.jpg
  alt: Escritorio moderno con portátil mostrando telemetría de red y escudo digital azul translúcido sobre la escena
---

Cuando una amenaza persistente avanzada (APT) o un ataque de *ransomware* consigue superar las barreras perimetrales de una organización, la velocidad de detección determina si el incidente queda en un susto controlado o se convierte en una crisis operativa. En el ecosistema de defensa del Centro Criptológico Nacional ([CCN-CERT](https://www.ccn-cert.cni.es/)), esa visibilidad integral se articula mediante la combinación de dos capacidades complementarias: **CLAUDIA** (detección y respuesta en el puesto de trabajo) y **CARMEN** (análisis de amenazas avanzadas en el tráfico de red).

Este primer artículo de la trilogía sobre el ecosistema de ciberdefensa del CCN-CERT desglosa cómo trabajan ambas soluciones de forma coordinada y qué principios técnicos puedes aplicar en cualquier entorno corporativo o de administración pública.

> Esta guía tiene un enfoque técnico y arquitectónico orientado a administradores de sistemas, equipos *Blue Team* y responsables de seguridad bajo el Esquema Nacional de Seguridad (ENS).
{: .prompt-info }

---

## 1. El punto ciego tradicional: mirar solo la red o solo el equipo

Durante años, muchas organizaciones fiaron su seguridad a un cortafuegos perimetral y a un antivirus tradicional basado en firmas. Ese enfoque presenta dos grietas evidentes frente a intrusiones modernas:

* **Si solo vigilas la red:** El tráfico cifrado (HTTPS, TLS 1.3, DNS sobre HTTPS) oculta gran parte de la carga útil. Además, cuando un atacante utiliza herramientas legítimas del propio sistema (*Living off the Land* o LOLBins), las conexiones pueden parecer tráfico administrativo normal.
* **Si solo vigilas el equipo:** Un atacante que compromete un dispositivo sin agente (por ejemplo, una impresora de red, un equipo legado o un sistema IoT) puede desplazarse lateralmente sin activar alertas locales hasta que alcanza un servidor crítico.

La arquitectura del CCN-CERT resuelve este dilema cruzando la telemetría interna del sistema operativo con el análisis profundo de los flujos de comunicación.

---

## 2. CLAUDIA y microCLAUDIA: visibilidad y vacunación en el puesto (*Endpoint*)

[CLAUDIA](https://www.ccn-cert.cni.es/es/soluciones-seguridad/claudia.html) es la solución de detección y respuesta en *endpoint* (EDR) diseñada para identificar código dañino complejo y movimientos laterales en equipos corporativos. Su arquitectura se apoya en sensores ligeros desplegados en los puestos de trabajo que reportan a una consola centralizada.

### Capacidades clave de inspección en el sistema
* **Recogida avanzada de eventos:** Captura registros nativos de Windows y telemetría detallada de Sysmon (creación de procesos, conexiones de red por proceso, cambios en el Registro y carga de DLL).
* **Sensores bajo demanda:** Permite a los analistas consultar claves de registro, verificar la existencia de ficheros sospechosos o lanzar reglas **YARA** en toda la red de forma simultánea para localizar indicadores de compromiso (IoC).
* **Triaje y memoria en remoto:** Ante una alerta crítica, el equipo de respuesta puede ejecutar herramientas de triaje o realizar volcados de memoria RAM en remoto sin necesidad de desplazarse físicamente ni apagar el equipo comprometido.

### El papel preventivo de microCLAUDIA
Como extensión ligera centrada en la contención temprana de *ransomware*, [microCLAUDIA](https://www.ccn-cert.cni.es/es/soluciones-seguridad/microclaudia.html) aplica el concepto de **vacunación digital**. El agente despliega señuelos específicos (entradas de registro, mutex o estructuras de archivos) que simulan que el equipo ya ha sido infectado por una familia concreta de malware. Cuando el código dañino comprueba esos marcadores antes de actuar, aborta su propia ejecución antes de cifrar un solo archivo, incluso si el equipo pierde conectividad con la nube.

> Nunca apagues de golpe un equipo sospechoso de sufrir una intrusión activa si necesitas investigar el origen del ataque: al cortar la corriente se pierde la memoria volátil (procesos inyectados, claves de cifrado en curso y conexiones activas). Aíslalo primero de la red.
{: .prompt-warning }

---

## 3. CARMEN: detección de amenazas avanzadas en red (*NDR*)

Mientras CLAUDIA observa lo que ocurre dentro de cada ordenador, **CARMEN** actúa como un sistema de detección y respuesta en red (NDR) orientado a descubrir amenazas persistentes avanzadas y campañas de exfiltración de datos.

Su motor analiza los flujos que atraviesan los puntos críticos de interconexión buscando patrones que escapan a las reglas estáticas de un IDS convencional:

* **Detección de *beaconing* (balizas de mando y control):** Identifica comunicaciones periódicas y silenciosas hacia servidores externos (C2) que intentan camuflarse entre el tráfico web habitual.
* **Anomalías de protocolo y túneles encubiertos:** Detecta usos atípicos de DNS, ICMP o certificados TLS auto-firmados utilizados para extraer información o mantener persistencia.
* **Correlación de movimiento lateral:** Rastrea intentos de autenticación anómalos entre subredes internas mediante SMB (`445`), WinRM (`5985`) o RDP (`3389`) fuera del horario o perfil habitual de cada cuenta.

---

## 4. Sinergia operativa: cómo se investiga un incidente real

La verdadera potencia del modelo reside en la correlación entre ambas capas. Un flujo habitual de respuesta ante incidentes sigue esta secuencia:

| Fase | Capa de Red (CARMEN) | Capa de Puesto (CLAUDIA) | Resultado operativo |
| :--- | :--- | :--- | :--- |
| **1. Detección** | Detecta conexiones periódicas cada 60 segundos hacia una IP externa sin reputación. | Identifica qué proceso exacto (`rundll32.exe` o `powershell.exe`) originó ese socket. | Se descarta falso positivo y se confirma el binario responsable. |
| **2. Alcance** | Revisa qué otras subredes se han comunicado con esa misma IP en los últimos 30 días. | Lanza una regla YARA con el hash y cadenas del binario en todo el parque de equipos. | Se acota el número exacto de equipos comprometidos. |
| **3. Contención** | Bloquea el destino en el perímetro y registra intentos residuales de conexión. | Aísla los equipos afectados y revoca credenciales cacheadas en memoria. | Se frena el movimiento lateral y la exfiltración. |

> Si gestionas entornos Linux o servidores propios y quieres reforzar la defensa activa complementaria en el host, puedes revisar nuestras guías sobre [hardening SSH con llaves Ed25519 y 2FA](/posts/hardening-ssh-linux-llaves-ed25519-2fa/) y [cortafuegos con UFW y Fail2ban](/posts/cortafuegos-linux-ufw-fail2ban-bloqueo-fuerza-bruta/).
{: .prompt-tip }

---

## 5. Utilidad Offline #32: Simulador de Triaje Endpoint y Red

Para ayudarte a estructurar el análisis inicial ante una alerta sospechosa en puesto o red, hemos desarrollado el **Simulador de Triaje Endpoint y Red (CLAUDIA / CARMEN)**. Es una utilidad 100 % *offline* y *zero-knowledge* (un único fichero HTML autocontenido sin dependencias externas ni envío de datos) que permite ponderar indicadores técnicos y generar al instante una ficha de actuación.

* **Descargar herramienta:** [simulador-triaje-claudia-carmen.zip](/assets/downloads/simulador-triaje-claudia-carmen.zip)

<details>
<summary><strong>Verificación de integridad del archivo (SHA-256)</strong></summary>

Antes de descomprimir y abrir la utilidad en tu navegador, comprueba que su huella criptográfica coincide exactamente con la siguiente firma:

```text
c01f9f7cf2841f83de16181c09a1d2c9fb70fcf2b76b3c619e614becf4e5a18a
```

**En Linux o macOS:**
```bash
sha256sum simulador-triaje-claudia-carmen.zip
```

**En Windows (PowerShell):**
```powershell
Get-FileHash .\simulador-triaje-claudia-carmen.zip -Algorithm SHA256
```
</details>
