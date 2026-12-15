---
title: "Monta tu propia pasarela segura en una Raspberry Pi o PC viejo: entra a tu casa sin abrir puertos"
date: 2026-12-15 18:45:00 +0100
categories: [Seguridad en el Router, Hogar Conectado]
tags: [raspberry pi, tailscale, vpn, router, cortafuegos, privacidad]
image:
  path: /assets/img/portada-pasarela-raspberry-tailscale.jpg
  alt: Pequeño ordenador Raspberry Pi conectado junto a un router doméstico con un escudo digital azul de acceso seguro
---

En las dos primeras entregas de esta serie vimos por qué abrir puertos en el router es el fallo detrás de graves ciberataques y cómo comprobar desde el móvil si tu conexión tiene puertas expuestas a Internet. Pero si mantienes todos los puertos cerrados a cal y canto, surge la pregunta lógica: **¿cómo accedo entonces a mis cámaras, mi disco duro en red (NAS) o mi servidor doméstico cuando estoy fuera de casa?**

La solución profesional que hoy utilizan tanto expertos en ciberseguridad como empresas es montar una **pasarela VPN privada inversa** con herramientas gratuitas como **Tailscale**. En esta guía te enseñamos a crear la tuya paso a paso reciclando una **Raspberry Pi** o cualquier **ordenador portátil viejo** con Linux, sin tocar una sola regla de puertos en tu router.

## ¿Por qué Tailscale en lugar de abrir puertos?

A diferencia de las conexiones tradicionales donde tu router "escucha" llamadas desde Internet, una red *mesh* moderna como Tailscale (basada en el protocolo cifrado WireGuard) funciona al revés: **es tu equipo interno el que inicia una conexión saliente cifrada**.

| Método tradicional (*Port Forwarding*) | Pasarela moderna con Tailscale |
| :--- | :--- |
| Obliga a abrir puertos públicos en el router. | **Cero puertos abiertos** al tráfico entrante. |
| Falla si tu operadora usa **CG-NAT** (IP compartida). | Funciona perfectamente **incluso detrás de CG-NAT**. |
| Expone el panel de tus dispositivos a rastreos como Shodan. | Tu red es **100 % invisible** desde fuera. |
| Requiere configurar certificados y contraseñas manuales. | Cifrado extremo a extremo con **autenticación en dos pasos (2FA)**. |

## Qué necesitas para empezar

*   Una **Raspberry Pi** (vale cualquier modelo con conexión por cable Ethernet) o un **portátil/mini-PC antiguo** que ya no uses con un sistema ligero como Raspberry Pi OS, Debian o Ubuntu Server.
*   Conexión preferiblemente por **cable de red (Ethernet)** directo al router para garantizar estabilidad.
*   Una cuenta gratuita de **Tailscale** (`tailscale.com`, su plan personal gratuito permite conectar hasta 100 dispositivos).

## Paso 1: Prepara el sistema y activa el enrutamiento

Conéctate por terminal (o mediante SSH) a tu Raspberry Pi o PC Linux. Para que este pequeño equipo actúe como puente (*Subnet Router*) y te permita alcanzar otros aparatos de tu vivienda (como una cámara IP o un NAS donde no puedes instalar aplicaciones), debemos activar el reenvío de paquetes en el sistema:

```bash
echo 'net.ipv4.ip_forward = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
echo 'net.ipv6.conf.all.forwarding = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
```

## Paso 2: Instala Tailscale y anuncia tu red doméstica

1.  Ejecuta el instalador oficial en la terminal de tu equipo Linux:

```bash
curl -fsSL https://tailscale.com | sh
```

2.  Arranca el servicio indicando el rango de direcciones IP de tu red local (en la mayoría de routers domésticos en España es `192.168.1.0/24` o `192.168.0.0/24`):

```bash
sudo tailscale up --advertise-routes=192.168.1.0/24 --accept-dns=false
```

3.  El comando mostrará un enlace en pantalla. Ábrelo desde tu navegador, inicia sesión en tu cuenta de Tailscale (asegúrate de tener activado el **segundo factor 2FA**) y autoriza el dispositivo.

## Paso 3: Activa la ruta en el panel de control

Para que el puente empiece a funcionar de forma definitiva:

1.  Entra en el panel web de administración de Tailscale (**Machines**).
2.  Pulsa en los tres puntos situados junto a tu Raspberry Pi o PC viejo y selecciona **Edit route settings**.
3.  Activa el interruptor de la subred local (`192.168.1.0/24`) y guarda los cambios.

> **El resultado práctico:** Instala la aplicación oficial de Tailscale en tu teléfono móvil o portátil de viaje. Cuando estés fuera de casa y quieras ver tu cámara o entrar a tu NAS, simplemente activa el interruptor de Tailscale en el móvil y escribe la IP interna de siempre (por ejemplo, `192.168.1.50`) en tu navegador, exactamente igual que si estuvieras sentado en el sofá de tu salón.
{: .prompt-tip }

## Paso 4: Endurecimiento básico (*Hardening*) de tu pasarela

Como esta pequeña máquina será la llave maestra de entrada a tu red doméstica, conviene aplicar tres medidas de higiene digital para que funcione sola y sin riesgos durante años:

1.  **Activa las actualizaciones automáticas de seguridad:** Así el sistema instalará los parches críticos sin que tengas que acordarte de entrar a actualizarlo.

```bash
sudo apt update && sudo apt install unattended-upgrades -y
sudo dpkg-reconfigure -plow unattended-upgrades
```

2.  **Enciende el cortafuegos local (`ufw`):** Bloquea cualquier conexión entrante que no venga expresamente de tu túnel privado de Tailscale o de tu red local.

```bash
sudo apt install ufw -y
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow in on tailscale0
sudo ufw allow from 192.168.1.0/24 to any port 22
sudo ufw enable
```

3.  **Cuida el almacenamiento:** Si usas una Raspberry Pi encendida las 24 horas, utiliza una tarjeta microSD de alta resistencia (*High Endurance*) o un pequeño disco SSD por USB para evitar que la memoria se desgaste con el paso de los meses.

> Si quieres dar un paso más en la seguridad de tu cuenta de Tailscale, puedes configurar reglas de control de acceso (**Access Controls / ACLs**) en su panel web para limitar qué dispositivos o familiares pueden ver qué IP exacta dentro de casa. Ante cualquier duda sobre la seguridad de tu red doméstica, recuerda que tienes disponible el teléfono gratuito **017 de INCIBE**.
{: .prompt-info }

Con esta tercera entrega completamos el círculo: tu router mantiene todos sus puertos cerrados frente a rastreos masivos, sabes auditar tu red desde fuera para verificar que no hay fugas y cuentas con un túnel cifrado de nivel profesional para entrar en tu hogar desde cualquier rincón del mundo.
