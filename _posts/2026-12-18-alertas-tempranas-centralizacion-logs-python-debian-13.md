---
title: "Alertas tempranas en Debian 13 (Parte 3/3): centralización ligera de logs con Python"
date: 2026-12-18 18:55:00 +0100
categories: [Laboratorio Técnico, Hardening y Defensa]
tags: [linux, debian, python, systemd, blueteam, monitorizacion]
download_file: blueteam_log_alerter.zip
download_sha256: ef933a6178406c868d45efe452aecdfe01e265785e6199f48866a01cc0387c00
image:
  path: /assets/img/portada-alertas-tempranas-logs-python-debian-13.jpg
  alt: Mini servidor Linux y portátil mostrando telemetría protegidos por un escudo digital azul
---

En las dos entregas anteriores hemos construido una defensa en profundidad sobre Debian 13: primero bloqueando ataques perimetrales con [Fail2ban y nftables](/posts/defensa-activa-fail2ban-nftables-debian-13/), y después vigilando llamadas críticas al núcleo mediante [auditoría con auditd](/posts/auditoria-kernel-linux-auditd-debian-13/).

Sin embargo, de poco sirve registrar eventos de alta gravedad si quedan enterrados en el disco esperando a que alguien los revise días después. En esta **tercera y última entrega** cerramos el ciclo implementando un **recolector y alertador ligero en Python** que escucha directamente a `systemd-journald` en tiempo real, consume menos de 15 MB de memoria RAM y genera alertas estructuradas en formato `JSONL` compatibles con nuestro flujo de inteligencia (*CTI-Collector*).

## Por qué evitar stacks pesados en servidores ligeros

Soluciones tradicionales como ELK (*Elasticsearch, Logstash, Kibana*) o Wazuh completo son excelentes en infraestructuras corporativas, pero en un servidor VPS o laboratorio doméstico con 2 GB o 4 GB de RAM devoran recursos innecesarios.

Aprovechando que Debian 13 centraliza tanto los mensajes del kernel como los servicios del sistema en `systemd-journald`, podemos leer ese flujo continuo sin instalar agentes pesados:

| Enfoque | Stack SIEM pesado (ELK / similares) | Vigilante nativo (`journald` + Python) |
| :--- | :--- | :--- |
| **Consumo de RAM** | Entre 1,5 GB y 4 GB en reposo. | Menos de 15 MB constantes. |
| **Dependencias** | Java, contenedores adicionales y bases de datos indexadas. | Python 3 estándar incluido en Debian 13 (cero librerías externas). |
| **Formato de salida** | Índices propietarios complejos. | Texto estructurado `JSONL` listo para reenviar por Telegram, webhook o SIEM. |

## 1. Preparación del entorno y permisos de lectura

Para respetar el principio de mínimo privilegio, ejecutaremos el script bajo un usuario dedicado (`blueteam`) perteneciente al grupo `systemd-journal`, lo que le permite leer los registros del sistema sin necesidad de correr como `root`:

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin blueteam
sudo usermod -aG systemd-journal blueteam
sudo mkdir -p /opt/blueteam
sudo touch /var/log/blueteam-alerts.jsonl
sudo chown blueteam:blueteam /var/log/blueteam-alerts.jsonl
```

## 2. Script vigilante en tiempo real (`blueteam_log_alerter.py`)

El siguiente script abre una tubería sobre `journalctl -f -o json` filtrando exclusivamente las unidades críticas (`ssh.service`, `fail2ban.service` y `auditd.service`). Cuando detecta una palabra clave o etiqueta de auditoría (`Ban `, `acceso_hashes_shadow`, `cambios_sudoers`, `persistencia_ssh_root`), normaliza el evento en formato JSON y lo registra al instante:

```python
#!/usr/bin/env python3
import json
import subprocess
import time
from datetime import datetime, timezone

ALERT_FILE = "/var/log/blueteam-alerts.jsonl"

KEYWORDS = (
    "Ban ",
    "acceso_hashes_shadow",
    "cambios_sudoers",
    "persistencia_ssh_root",
    "ejecucion_privilegiada",
    "Failed password",
)

def emit_alert(source_unit: str, message: str) -> None:
    record = {
        "timestamp": datetime.now(timezone.utc).isoformat(),
        "unit": source_unit,
        "severity": "high",
        "event": message.strip(),
    }
    line = json.dumps(record, ensure_ascii=False)
    print(line, flush=True)
    with open(ALERT_FILE, "a", encoding="utf-8") as fh:
        fh.write(line + "\n")

def follow_journal() -> None:
    cmd = [
        "journalctl",
        "-f",
        "-n",
        "0",
        "-o",
        "json",
        "-u",
        "ssh.service",
        "-u",
        "fail2ban.service",
        "-u",
        "auditd.service",
    ]
    proc = subprocess.Popen(
        cmd, stdout=subprocess.PIPE, stderr=subprocess.DEVNULL, text=True
    )
    if not proc.stdout:
        return

    for raw_line in proc.stdout:
        try:
            entry = json.loads(raw_line)
            msg = str(entry.get("MESSAGE", ""))
            unit = str(entry.get("_SYSTEMD_UNIT", "kernel/audit"))
            if any(kw in msg for kw in KEYWORDS):
                emit_alert(unit, msg)
        except json.JSONDecodeError:
            continue

if __name__ == "__main__":
    while True:
        try:
            follow_journal()
        except Exception:
            time.sleep(5)
```

### Descarga directa del script (`blueteam_log_alerter.zip`)

Puedes descargar el script empaquetado listo para desplegar en `/opt/blueteam/`:

* 📦 **[Descargar script vigilante de logs para Debian 13 (.zip)](/assets/downloads/blueteam_log_alerter.zip)**

<details>
  <summary>Ver suma de verificación SHA-256 del paquete</summary>
  <pre><code>ef933a6178406c868d45efe452aecdfe01e265785e6199f48866a01cc0387c00  blueteam_log_alerter.zip</code></pre>
</details>

## 3. Despliegue como servicio persistente de `systemd`

Para que el monitor arranque automáticamente con el sistema y se reinicie ante cualquier interrupción, creamos la unidad `/etc/systemd/system/blueteam-alerter.service`:

```ini
[Unit]
Description=Monitor ligero de alertas de seguridad (journald/auditd/fail2ban)
After=network.target auditd.service fail2ban.service

[Service]
Type=simple
User=blueteam
Group=systemd-journal
ExecStart=/usr/bin/python3 /opt/blueteam/blueteam_log_alerter.py
Restart=always
RestartSec=5
NoNewPrivileges=yes
ProtectSystem=strict
ReadWritePaths=/var/log/blueteam-alerts.jsonl

[Install]
WantedBy=multi-user.target
```

Observa las directivas de endurecimiento (`NoNewPrivileges=yes`, `ProtectSystem=strict` y `ReadWritePaths`): incluso si alguien lograra comprometer el script, el sistema operativo le impide escribir fuera de `/var/log/blueteam-alerts.jsonl` o escalar privilegios.

Activamos el servicio y verificamos su estado:

```bash
sudo chmod 750 /opt/blueteam/blueteam_log_alerter.py
sudo chown -R blueteam:blueteam /opt/blueteam
sudo systemctl daemon-reload
sudo systemctl enable --now blueteam-alerter.service
sudo systemctl status blueteam-alerter.service
```

> Puedes conectar la salida `/var/log/blueteam-alerts.jsonl` con tu flujo **CTI-Collector** o con un bot de notificaciones en Telegram/ntfy leyendo cada línea nueva mediante `tail -F /var/log/blueteam-alerts.jsonl` para recibir avisos en el móvil segundos después de que `auditd` o `Fail2ban` detecten actividad sospechosa.
{: .prompt-tip }

## Resumen de la Serie Técnica II en Debian 13

Con esta tercera entrega completamos una arquitectura de defensa activa y detección temprana pensada para entornos reales con recursos contenidos:

1. **Perímetro dinámico:** Bloqueo inmediato en kernel con `Fail2ban` + `nftables`.
2. **Visibilidad interna:** Trazabilidad forense de archivos sensibles con `auditd`.
3. **Reacción temprana:** Correlación ligera en Python con aislamiento `systemd` y salida `JSONL`.
