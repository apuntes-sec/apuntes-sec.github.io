---
title: "Auditoría del núcleo en Debian 13 (Parte 2/3): vigilancia de archivos críticos con auditd"
date: 2026-12-18 18:25:00 +0100
categories: [Laboratorio Técnico, Hardening y Defensa]
tags: [linux, debian, auditd, forense, hardening, blueteam]
download_file: 99-blueteam.rules.zip
download_sha256: c58e706dc8e0e8d0e427f14e20ea81869506de09064777d627f31849864ad44a
image:
  path: /assets/img/portada-auditoria-kernel-auditd-debian-13.jpg
  alt: Servidor Linux compacto y lupa metálica sobre un escritorio protegidos por un escudo digital azul
---

En la primera entrega desplegamos una barrera perimetral activa mediante [Fail2ban y nftables frente a ataques de fuerza bruta](/posts/defensa-activa-fail2ban-nftables-debian-13/). Sin embargo, un enfoque *Blue Team* completo asume que un atacante podría llegar a comprometer un servicio expuesto o elevar privilegios de forma silenciosa.

En esta segunda entrega (*Monitorización y Detección en Debian 13*) vamos a activar **auditd**, el subsistema nativo de auditoría del kernel Linux. A diferencia de los registros tradicionales de aplicaciones, `auditd` intercepta llamadas al sistema (*syscalls*) directamente en el núcleo, permitiéndonos saber **qué usuario, qué proceso y a qué hora exacta** leyó o modificó un archivo crítico del sistema.

## Qué aporta auditd frente a los logs convencionales

Cuando un intruso logra acceso a una sesión de consola, suele intentar modificar cuentas de usuario, alterar puntos de montaje o inyectar su propia clave pública SSH para mantener persistencia. `auditd` registra estas acciones de forma inmutable antes incluso de que el comando termine de ejecutarse:

| Capacidad | Registros estándar (`syslog` / `journald`) | Auditoría de núcleo (`auditd`) |
| :--- | :--- | :--- |
| **Nivel de captura** | Espacio de usuario (depende de lo que cada programa decida registrar). | Espacio de kernel (intercepta llamadas al sistema `open`, `write`, `execve`). |
| **Trazabilidad de identidad** | Muestra el usuario efectivo (`root` tras `sudo`), perdiendo el origen. | Conserva el `auid` (*Audit UID*) original con el que se inició la sesión. |
| **Vigilancia de archivos** | No alerta si alguien lee `/etc/shadow` o modifica `/etc/fstab`. | Dispara eventos etiquetados al instante ante lecturas, escrituras o cambios de permisos. |

## 1. Instalación y dimensionado del búfer en Debian 13

Instalamos el demonio de auditoría y sus utilidades de consulta (`ausearch` y `aureport`) desde los repositorios oficiales de Debian 13:

```bash
sudo apt update
sudo apt install -y auditd audispd-plugins
sudo systemctl enable --now auditd
```

Antes de cargar reglas intensivas, conviene ampliar ligeramente el tamaño del búfer en memoria dentro de `/etc/audit/rules.d/00-base.rules` para evitar pérdida de eventos ante ráfagas de actividad:

```text
# Eliminar reglas previas al recargar
-D

# Aumentar búfer de eventos en kernel (8192 slots)
-b 8192

# Modo de fallo: 1 = registrar en syslog si se llena el búfer (sin congelar el sistema)
-f 1
```

> Evita utilizar el modo de fallo `-f 2` (*kernel panic*) en servidores de laboratorio o administración remota, ya que un pico puntual de eventos provocaría el bloqueo inmediato de la máquina.
{: .prompt-warning }

## 2. Reglas de vigilancia sobre archivos críticos (`99-blueteam.rules`)

En Debian 13, las reglas persistentes se organizan en archivos numerados dentro de `/etc/audit/rules.d/`. Creamos el archivo `/etc/audit/rules.d/99-blueteam.rules` para monitorizar escrituras y cambios de atributos (`-p wa`) en rutas sensibles, asignando a cada regla una clave identificativa (`-k`) que facilitará las búsquedas posteriores:

```text
# 1. Vigilancia de identidad, contraseñas y privilegios sudo
-w /etc/passwd -p wa -k identidad_usuarios
-w /etc/shadow -p rwa -k acceso_hashes_shadow
-w /etc/group -p wa -k identidad_grupos
-w /etc/sudoers -p wa -k cambios_sudoers
-w /etc/sudoers.d/ -p wa -k cambios_sudoers

# 2. Integridad de puntos de montaje y configuración de red/firewall
-w /etc/fstab -p wa -k integridad_fstab
-w /etc/nftables.conf -p wa -k cambios_firewall
-w /etc/ssh/sshd_config -p wa -k configuracion_ssh

# 3. Persistencia mediante claves SSH autorizadas y tareas programadas
-w /root/.ssh/authorized_keys -p wa -k persistencia_ssh_root
-w /etc/crontab -p wa -k persistencia_cron
-w /etc/cron.d/ -p wa -k persistencia_cron

# 4. Auditoría de ejecución de comandos con privilegios elevados
-a always,exit -F arch=b64 -S execve -C uid!=euid -F euid=0 -k ejecucion_privilegiada
```

Fíjate en la regla sobre `/etc/shadow`: incluye la bandera `r` (*read*), de modo que cualquier lectura no habitual del archivo de contraseñas cifradas quedará registrada con la clave `acceso_hashes_shadow`.

Compilamos y cargamos el nuevo conjunto de reglas en el núcleo mediante `augenrules`:

```bash
sudo augenrules --load
sudo auditctl -l
```

### Descarga directa de la plantilla de reglas (`99-blueteam.rules`)

Si quieres desplegar este perfil directamente en tu laboratorio sin errores de formato, puedes descargar el archivo empaquetado listo para copiar en `/etc/audit/rules.d/`:

* 📦 **[Descargar perfil de reglas auditd para Debian 13 (.zip)](/assets/downloads/99-blueteam.rules.zip)**

<details>
  <summary>Ver suma de verificación SHA-256 del paquete</summary>
  <pre><code>c58e706dc8e0e8d0e427f14e20ea81869506de09064777d627f31849864ad44a  99-blueteam.rules.zip</code></pre>
</details>

## 3. Consulta forense y triaje rápido con `ausearch` y `aureport`

Una vez activas las reglas, revisar el archivo bruto `/var/log/audit/audit.log` resulta poco práctico por su formato técnico. Para investigar incidentes en segundos utilizamos `ausearch` filtrando por las claves (`-k`) que definimos anteriormente:

```bash
# Buscar cualquier lectura o modificación sobre /etc/shadow en las últimas 24 horas
sudo ausearch -k acceso_hashes_shadow -ts today -i

# Revisar cambios en la configuración de SSH o claves autorizadas
sudo ausearch -k configuracion_ssh -k persistencia_ssh_root -i

# Auditar comandos ejecutados mediante escalada de privilegios
sudo ausearch -k ejecucion_privilegiada -ts recent -i
```

El parámetro `-i` (*interpret*) resulta imprescindible: traduce automáticamente los identificadores numéricos de usuario (`uid=1000`), marcas de tiempo *epoch* y códigos de llamadas al sistema a texto legible.

> Para obtener una radiografía general diaria de autenticaciones, fallos de acceso y alertas disparadas por tus reglas, ejecuta `sudo aureport --summary` o `sudo aureport -k --summary`.
{: .prompt-tip }

## 4. Inmutabilidad de reglas en entornos de producción

Si deseas impedir que incluso un atacante con permisos de `root` pueda descargar o alterar las reglas de `auditd` sin reiniciar el servidor, añade la directiva `-e 2` al final del último archivo en `/etc/audit/rules.d/`. Una vez cargada esta bandera, el kernel bloqueará cualquier modificación en la política de auditoría hasta el siguiente reinicio controlado del sistema.

En la **tercera y última entrega** de esta serie conectaremos los eventos críticos de `systemd-journald`, `Fail2ban` y `auditd` mediante un script ligero en Python integrado con nuestro flujo de inteligencia para recibir alertas tempranas sin comprometer la memoria RAM del servidor.
