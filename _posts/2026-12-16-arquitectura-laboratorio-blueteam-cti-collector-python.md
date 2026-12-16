---
title: "Arquitectura de Laboratorio Blue Team (Parte 3): recolector automatizado de Inteligencia de Amenazas (CTI) en Python"
date: 2026-12-16 13:00:00 +0100
categories: [Laboratorio Técnico, Automatización y CTI]
tags: [python, cti, osint, incibe, cisa, blueteam, automatizacion]
image:
  path: /assets/img/portada-cti-collector-python.jpg
  alt: Terminal ejecutando un script en Python para recolectar alertas oficiales de ciberseguridad bajo un escudo digital
---

En las dos entregas anteriores diseñamos la topología de red aislada y blindamos el sistema de archivos. Para cerrar esta arquitectura de defensa en profundidad, necesitamos que el servidor sea capaz de mantenerse al día sobre vulnerabilidades críticas y campañas activas sin consumir recursos de forma permanente ni exponer servicios innecesarios.

> **Serie: Laboratorio Blue Team Hardened**
> * **Parte 1:** [Arquitectura de red, segmentación VLAN, Docker Rootless e Inteligencia de Amenazas](/posts/arquitectura-laboratorio-blueteam-debian-vlans-docker/).
> * **Parte 2:** [Hardening en Linux: cómo blindar puntos de montaje en `/etc/fstab` con `noexec`, `nosuid`, `nodev` y `ro`](/posts/hardening-linux-puntos-montaje-fstab-noexec-ro/).
> * **Parte 3:** Recolector automatizado de Inteligencia de Amenazas (CTI) en Python *(este artículo)*.
{: .prompt-info }

---

## 1. Diseño del módulo `CTI-Collector`

El objetivo de este componente es sincronizar diariamente alertas oficiales de organismos de referencia (como INCIBE, CCN-CERT o CISA) siguiendo tres reglas estrictas de seguridad:

1. **Ejecución efímera:** El script corre durante unos segundos mediante `cron` o un contenedor temporal y libera toda la memoria al terminar.
2. **Validación y saneamiento:** Solo procesa formatos estructurados (RSS/XML y JSON) de fuentes oficiales verificadas, descartando cualquier contenido binario o HTML no deseado.
3. **Almacenamiento seguro:** Guarda los informes normalizados en el directorio `/mnt/osint`, que previamente montamos con las directivas `noexec,nosuid,nodev`.

---

## 2. Código fuente: `cti_collector.py`

El siguiente script en Python utiliza únicamente librerías estándar (`urllib`, `xml.etree.ElementTree`, `json`, `hashlib`), evitando dependencias externas pesadas para funcionar con fluidez en hardware modesto:

```python
#!/usr/bin/env python3
"""
CTI-Collector v2.0 - Recolector ligero de fuentes oficiales de Inteligencia de Amenazas
Almacena boletines normalizados en JSON verificando integridad SHA-256.
"""
import hashlib
import json
import os
import urllib.request
import xml.etree.ElementTree as ET
from datetime import datetime, timezone

# Fuentes oficiales verificadas (RSS / XML)
FEEDS = {
    "INCIBE_Avisos": "https://www.incibe.es/incibe-cert/alerta-temprana/avisos/feed",
    "CISA_Alerts": "https://www.cisa.gov/cybersecurity-advisories/all.xml",
}

OUTPUT_DIR = "/mnt/osint/feeds"
USER_AGENT = "CTI-Collector-Lab/2.0 (Security Research)"


def fetch_rss(name: str, url: str) -> list[dict]:
    """Descarga y parsea un feed RSS oficial devolviendo una lista normalizada."""
    req = urllib.request.Request(url, headers={"User-Agent": USER_AGENT})
    items = []
    try:
        with urllib.request.urlopen(req, timeout=15) as response:
            xml_data = response.read()
            root = ET.fromstring(xml_data)
            for item in root.findall(".//item")[:10]:
                title = item.findtext("title", default="Sin título").strip()
                link = item.findtext("link", default="").strip()
                pub_date = item.findtext("pubDate", default="").strip()
                # Generamos un identificador único basado en el enlace
                item_hash = hashlib.sha256(link.encode("utf-8")).hexdigest()[:16]
                items.append({
                    "id": item_hash,
                    "fuente": name,
                    "titulo": title,
                    "enlace": link,
                    "fecha_publicacion": pub_date,
                })
    except Exception as exc:
        print(f"[ERROR] No se pudo procesar {name}: {exc}")
    return items


def main() -> None:
    os.makedirs(OUTPUT_DIR, exist_ok=True)
    fecha_hoy = datetime.now(timezone.utc).strftime("%Y-%m-%d")
    reporte = {
        "generado_utc": datetime.now(timezone.utc).isoformat(),
        "total_alertas": 0,
        "alertas": [],
    }

    for nombre, url in FEEDS.items():
        print(f"[*] Sincronizando fuente oficial: {nombre}...")
        alertas = fetch_rss(nombre, url)
        reporte["alertas"].extend(alertas)

    reporte["total_alertas"] = len(reporte["alertas"])
    archivo_salida = os.path.join(OUTPUT_DIR, f"cti_report_{fecha_hoy}.json")
    contenido_json = json.dumps(reporte, indent=2, ensure_ascii=False)

    with open(archivo_salida, "w", encoding="utf-8") as f:
        f.write(contenido_json)

    # Calculamos SHA-256 del reporte final para auditoría de integridad
    sha256_reporte = hashlib.sha256(contenido_json.encode("utf-8")).hexdigest()
    with open(f"{archivo_salida}.sha256", "w", encoding="utf-8") as f:
        f.write(f"{sha256_reporte}  {os.path.basename(archivo_salida)}\n")

    print(f"[OK] Reporte guardado en {archivo_salida} ({reporte['total_alertas']} alertas).")


if __name__ == "__main__":
    main()
```

---

## 3. Despliegue seguro y automatización (`cron`)

Para mantener el principio de mínimo privilegio, ejecutaremos el script con un usuario sin permisos de administración (`cti_user`) y escribiremos únicamente en la carpeta previamente blindada:

```bash
# 1. Crear directorio de scripts y asignar permisos restrictivos
sudo mkdir -p /opt/cti-collector /mnt/osint/feeds
sudo useradd -r -s /usr/sbin/nologin cti_user
sudo chown -R cti_user:cti_user /opt/cti-collector /mnt/osint/feeds

# 2. Guardar el script y otorgar permiso de ejecución solo al propietario
sudo chmod 700 /opt/cti-collector/cti_collector.py

# 3. Programar ejecución diaria a las 04:00 AM
echo "0 4 * * * cti_user /usr/bin/python3 /opt/cti-collector/cti_collector.py >> /var/log/cti_collector.log 2>&1" | sudo tee /etc/cron.d/cti-collector
```

---

## 4. Verificación de integridad y auditoría

Una vez ejecutado el proceso, podemos comprobar que el reporte JSON se ha generado correctamente y que su firma SHA-256 coincide:

```bash
cd /mnt/osint/feeds
sha256sum -c cti_report_$(date -u +%Y-%m-%d).json.sha256
```

* **Resultado esperado:** `cti_report_2026-12-16.json: OK`

Con esta pieza completamos un ciclo de seguridad integral: aislamiento de red (**Parte 1**), protección a nivel de kernel en disco (**Parte 2**) y automatización defensiva con verificación criptográfica (**Parte 3**).
