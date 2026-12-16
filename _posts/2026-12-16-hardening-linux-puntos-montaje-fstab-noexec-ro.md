---
title: "Hardening en Linux: cómo blindar puntos de montaje en /etc/fstab con noexec, nosuid, nodev y ro"
date: 2026-12-16 12:00:00 +0100
categories: [Laboratorio Técnico, Linux Hardening]
tags: [linux, hardening, debian, blueteam, sistemas, fstab]
image:
  path: /assets/img/portada-hardening-puntos-montaje.jpg
  alt: Discos SSD y HDD protegidos mediante directivas de seguridad en el kernel de Linux
---

En la administración de sistemas Linux, una de las medidas de defensa en profundidad más eficaces —y con coste cero de CPU o memoria RAM— consiste en restringir qué puede ocurrir dentro de cada partición o directorio del sistema.

Al configurar correctamente las opciones de montaje en `/etc/fstab`, es posible impedir que un atacante ejecute binarios maliciosos, escale privilegios o cifre archivos estáticos incluso si logra comprometer un servicio expuesto.

> **Serie: Laboratorio Blue Team Hardened**
> * **Parte 1:** [Arquitectura de red, segmentación VLAN, Docker Rootless e Inteligencia de Amenazas](/posts/arquitectura-laboratorio-blueteam-debian-vlans-docker/).
> * **Parte 2:** Hardening en Linux: cómo blindar puntos de montaje en `/etc/fstab` con `noexec`, `nosuid`, `nodev` y `ro` *(este artículo)*.
> * **Parte 3:** Recolector automatizado de Inteligencia de Amenazas (CTI) en Python.
{: .prompt-info }

---

## 1. Las cuatro directivas esenciales de montaje

Cuando montamos un sistema de archivos en Linux, el kernel permite aplicar banderas (*flags*) que bloquean vectores de ataque habituales:

| Directiva | Qué hace | Qué vector de ataque detiene |
| :--- | :--- | :--- |
| `noexec` | Prohíbe la ejecución directa de binarios y scripts. | Si un atacante logra subir un script o ejecutable a una carpeta de datos, el kernel bloqueará su ejecución aunque tenga permisos `+x`. |
| `nosuid` | Ignora los bits especiales `SUID` y `SGID`. | Evita la escalada de privilegios mediante binarios manipulados en particiones secundarias. |
| `nodev` | Impide interpretar archivos especiales de bloque o carácter. | Evita que se creen dispositivos falsos (tipo `/dev/sda`) fuera de `/dev` para intentar acceder al hardware en bruto. |
| `ro` | Monta el sistema de archivos en modo Solo Lectura (*Read-Only*). | Impide que ningún proceso (incluido `root`) modifique, borre o cifre (*ransomware*) el contenido de esa ruta. |

---

## 2. Arquitectura de almacenamiento en laboratorio

En un entorno de servidor doméstico o laboratorio Blue Team (por ejemplo, sobre Debian 13 con contenedores aislados), conviene separar el sistema operativo del almacenamiento de datos:

* **Disco Principal (SSD · Sistema y Contenedores):** Aloja la raíz (`/`). Aquí no se puede aplicar `noexec` de forma global porque el sistema necesita ejecutar binarios en `/usr` y `/bin`. Sin embargo, sí es recomendable montar `/tmp` y `/var/tmp` con `noexec,nosuid,nodev` y configurar la raíz con `errors=remount-ro`.
* **Disco Secundario (HDD · Datos, Cuarentena y Backups):** Aloja directorios de análisis, inteligencia de amenazas (OSINT/CTI), copias de seguridad y archivos multimedia estáticos. Ningún proceso necesita ejecutar programas desde aquí.

Para aplicar restricciones granulares sobre carpetas concretas de un mismo disco, utilizamos **Bind Mounts** (montajes enlazados).

---

## 3. Configuración paso a paso en `/etc/fstab`

Antes de editar `/etc/fstab`, obtén siempre el identificador único (**UUID**) de tus particiones mediante `sudo blkid`. Nunca utilices rutas dinámicas como `/dev/sdb1`, ya que pueden variar al conectar otro dispositivo.

### Paso A: Montaje base del disco de datos

Montamos la partición principal en `/mnt/datos` aplicando `nosuid` y `nodev` de partida:

```text
# /etc/fstab
# <file system>      <mount point>   <type>   <options>                 <dump>  <pass>
UUID=aaaa-bbbb-cccc  /mnt/datos      ext4     defaults,nosuid,nodev     0       2
```

### Paso B: Bind Mounts restrictivos (Cuarentena, OSINT y Backups)

Creamos los directorios destino (`sudo mkdir -p /mnt/cuarentena /mnt/osint /mnt/backups`) y enlazamos las carpetas de origen añadiendo `noexec`:

```text
# Cuarentena de análisis (máxima restricción)
/mnt/datos/cuarentena_segura  /mnt/cuarentena  none  bind,noexec,nosuid,nodev  0  0

# Repositorio de recolección OSINT / CTI
/mnt/datos/osint              /mnt/osint       none  bind,noexec,nosuid,nodev  0  0

# Copias de seguridad (BorgBackup)
/mnt/datos/backups            /mnt/backups     none  bind,noexec,nosuid,nodev  0  0
```

### Paso C: Archivos estáticos / Multimedia en Solo Lectura (`ro`)

Si un servicio solo necesita leer archivos (como un servidor multimedia o un repositorio documental), montarlo con `ro` protege el contenido frente a borrados accidentales o ataques de cifrado:

```text
# Directorio estático en modo Solo Lectura
/mnt/datos/multimedia         /mnt/media       none  bind,noexec,nosuid,nodev,ro  0  0
```

> **Nota técnica sobre Bind Mounts en kernels modernos:** En distribuciones actuales con `systemd`, el kernel puede requerir un remontaje explícito para aplicar banderas como `ro` o `noexec` únicamente sobre el punto destino sin afectar al origen. Tras ejecutar `sudo mount -a`, verifica siempre con `findmnt /mnt/media` que las opciones `ro,noexec,nosuid,nodev` aparecen activas en la columna `OPTIONS`.
{: .prompt-info }

---

## 4. Pruebas de verificación (*Trust but Verify*)

Una configuración de seguridad no está terminada hasta que se comprueba su funcionamiento real desde la terminal:

### Prueba 1: Bloqueo de ejecución (`noexec`)

```bash
echo '#!/bin/bash' > /mnt/cuarentena/test.sh
echo 'echo "Ejecución permitida"' >> /mnt/cuarentena/test.sh
chmod +x /mnt/cuarentena/test.sh
/mnt/cuarentena/test.sh
```

* **Resultado esperado:** `bash: /mnt/cuarentena/test.sh: Permission denied`

### Prueba 2: Bloqueo de dispositivos especiales (`nodev`)

```bash
sudo mknod /mnt/datos/fake_disk b 8 0
```

* **Resultado esperado:** `mknod: /mnt/datos/fake_disk: Operation not permitted`

### Prueba 3: Protección contra escritura (`ro`)

```bash
touch /mnt/media/archivo_prueba.txt
```

* **Resultado esperado:** `touch: cannot touch '/mnt/media/archivo_prueba.txt': Read-only file system`

---

## 5. Checklist de seguridad antes de reiniciar

* [ ] He verificado los UUIDs reales con `sudo blkid` y no he usado rutas `/dev/sdX`.
* [ ] He probado la sintaxis ejecutando `sudo mount -a` sin errores antes de reiniciar el servidor.
* [ ] He comprobado con `findmnt` que las banderas `noexec`, `nosuid`, `nodev` y `ro` están activas en cada ruta.
* [ ] Tengo a mano un Live USB de rescate por si fuera necesario revertir cambios en `/etc/fstab`.

---

## 6. Siguiente paso: Automatización de Inteligencia de Amenazas

Con la red segmentada y el sistema de archivos blindado a nivel de kernel, el último paso de nuestro laboratorio consiste en programar un recolector ligero que descargue y verifique diariamente boletines oficiales de seguridad.

👉 **Continúa leyendo la Parte 3:** *Arquitectura de Laboratorio Blue Team (Parte 3): recolector automatizado de Inteligencia de Amenazas (CTI) en Python*.
