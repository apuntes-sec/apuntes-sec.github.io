---
title: "Auditoría y endurecimiento de contenedores Docker en producción: guía práctica de Docker Compose"
date: 2026-12-22 00:20:00 +0100
categories: [Sistemas y Seguridad, Contenedores y Linux]
tags: [docker, docker-compose, hardening, linux, seguridad-servidores, contenedores]
download_file: auditor-hardening-docker-compose.zip
download_sha256: bcf1cf986e966dcbfeea55acb752d661d8db91250cf8c28069d6dd2def8a3a0c
image:
  path: /assets/img/portada-auditor-hardening-docker-compose.jpg
  alt: "Portátil mostrando auditoría de seguridad y endurecimiento de contenedores Docker en servidor Linux"
---

Desplegar un servicio con Docker suele llevar apenas dos minutos, pero hacerlo con la configuración por defecto deja abiertas vías de compromiso muy graves. Un contenedor no es una máquina virtual completa: comparte el *kernel* del sistema anfitrión, por lo que una mala configuración de permisos o de red permite a un atacante escapar del contenedor y tomar el control total del servidor.

En esta guía repasamos los fallos más habituales en archivos `docker-compose.yml` de producción y cómo aplicar controles de endurecimiento (*hardening*) sin romper el funcionamiento de tus aplicaciones.

> **Descarga la utilidad interactiva 100 % *offline*:** Puedes revisar tus propios archivos `docker-compose.yml` y generar plantillas seguras directamente en tu navegador (sin enviar tu configuración a ningún servidor) descargando el paquete desde el botón superior o en la pestaña [Herramientas y Descargas](/herramientas/).
{: .prompt-tip }

## 1. Los 5 errores críticos en despliegues Docker

Antes de añadir capas complejas, conviene eliminar las configuraciones que anulan el aislamiento nativo de los contenedores:

1. **Usar `privileged: true`:** Esta directiva desactiva casi todas las barreras de aislamiento del *kernel* y entrega al contenedor acceso directo a los dispositivos del anfitrión. Si una aplicación necesita realizar una operación concreta (por ejemplo, gestionar interfaces de red para una VPN), debe usarse `cap_add` con la capacidad exacta en lugar de abrir todo el sistema.
2. **Montar `/var/run/docker.sock` en servicios expuestos:** Conceder acceso al *socket* del demonio de Docker equivale a otorgar permisos de `root` sobre todo el servidor físico o VPS. Cualquier vulnerabilidad en la aplicación web permitiría levantar un nuevo contenedor privilegiado con el disco del anfitrión montado.
3. **Publicar puertos en `0.0.0.0` detrás de un proxy inverso:** Cuando escribes `ports: ["8080:8080"]`, Docker manipula directamente las reglas de `iptables`/`nftables` y expone el puerto al exterior saltándose políticas restrictivas de cortafuegos como UFW. Si el tráfico entra por Nginx, Caddy o Traefik en la misma máquina, vincula siempre el puerto a `127.0.0.1:8080:8080`.
4. **Ejecutar procesos como `root` dentro del contenedor:** Si no se especifica la directiva `user:`, el proceso principal suele arrancar con UID `0`. Aunque exista aislamiento de espacios de nombres, ejecutar servicios con un usuario sin privilegios (como `10001:10001`) reduce drásticamente el impacto de una ejecución remota de código.
5. **Depender de etiquetas mutables como `:latest`:** Desplegar `image: postgres:latest` o `node:latest` impide controlar qué código entra en producción tras un reinicio o actualización automática, rompiendo la trazabilidad y la estabilidad.

> **Cuidado con las credenciales incrustadas en el YAML:** Nunca escribas contraseñas de bases de datos o tokens API directamente en la sección `environment:` de un archivo versionado. Utiliza Docker Secrets o ficheros `.env` excluidos del repositorio y protegidos con permisos `chmod 600`.
{: .prompt-danger }

## 2. Controles esenciales de endurecimiento en `docker-compose.yml`

Una configuración sólida en producción aplica el principio de mínimo privilegio en cuatro frentes:

| Control YAML | Qué bloquea o mitiga | Impacto operativo |
| :--- | :--- | :--- |
| `security_opt: [no-new-privileges:true]` | Impide que un binario con bit *setuid* o *setgid* escale privilegios dentro del contenedor. | Compatible con la inmensa mayoría de servicios web y bases de datos. |
| `cap_drop: [ALL]` | Retira todas las capacidades privilegiadas del *kernel* Linux asignadas por defecto. | Muy alto; solo requiere añadir `cap_add` específicos en servicios de red. |
| `read_only: true` + `tmpfs` | Convierte el sistema de archivos del contenedor en solo lectura, impidiendo escribir *webshells* o binarios maliciosos. | Requiere declarar rutas temporales en memoria (`tmpfs: [/tmp]`) y volúmenes explícitos para datos persistentes. |
| `pids_limit` y límites de memoria | Evita ataques de denegación de servicio internos (*fork bombs* o fugas de RAM) que tumben el host completo. | Recomendable ajustar según el consumo real observado en carga normal. |

### Ejemplo de servicio endurecido listo para producción

```yaml
services:
  webapp:
    image: nginx:1.27.3-alpine
    restart: unless-stopped
    user: "10001:10001"
    read_only: true
    tmpfs:
      - /tmp:noexec,nosuid,size=64m
      - /var/cache/nginx:noexec,nosuid,size=64m
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    ports:
      - "127.0.0.1:8080:8080"
    pids_limit: 100
    deploy:
      resources:
        limits:
          cpus: "0.50"
          memory: 256M
    networks:
      - backend_aislada

networks:
  backend_aislada:
    driver: bridge
    internal: true
```

## 3. Cómo usar el Auditor Offline de Docker Compose

La utilidad incluida en este artículo (`auditor-hardening-docker-compose.html`) funciona íntegramente en local dentro de tu navegador para que puedas revisar configuraciones reales de infraestructura sin filtrar nombres de servicios, rutas internas ni puertos a terceros:

1. **Audita tu archivo actual:** Pega el contenido de tu `docker-compose.yml` en el panel izquierdo y pulsa **Auditar configuración** para obtener una puntuación sobre 100 y un desglose por gravedad (*Crítico* o *Mejora*).
2. **Genera una plantilla base limpia:** Utiliza el bloque inferior para marcar las medidas de endurecimiento que necesitas (`no-new-privileges`, `cap_drop`, `read_only`, límites de recursos o red `internal: true`) y descarga el fichero `docker-compose.hardened.yml` listo para adaptar a tu proyecto.
3. **Valida antes de desplegar:** Antes de aplicar cambios en producción, comprueba la sintaxis y la resolución final del manifiesto ejecutando `docker compose -f docker-compose.hardened.yml config` en tu servidor.

> Si gestionas servidores expuestos a Internet, complementa el aislamiento de tus contenedores con una política de cortafuegos perimetral y protección frente a fuerza bruta como explicamos en la guía de [Hardening en Linux con UFW, SSH y Fail2ban](/posts/generador-hardening-linux-ufw-ssh-fail2ban/).
{: .prompt-info }

## Verificación de integridad del archivo (`SHA-256`)

Para comprobar que el paquete descargado (`auditor-hardening-docker-compose.zip`) no ha sido alterado, verifica su firma criptográfica antes de abrirlo:

* **En Linux / macOS:**
  ```bash
  sha256sum auditor-hardening-docker-compose.zip
  ```
* **En Windows (PowerShell):**
  ```powershell
  Get-FileHash .uditor-hardening-docker-compose.zip -Algorithm SHA256
  ```

**Huella SHA-256 oficial:**
```text
bcf1cf986e966dcbfeea55acb752d661d8db91250cf8c28069d6dd2def8a3a0c
```
