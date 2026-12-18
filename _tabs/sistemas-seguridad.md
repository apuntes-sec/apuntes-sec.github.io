---
layout: page
title: Sistemas y Seguridad
icon: fas fa-server
order: 6
---

Esta sección recoge mis proyectos personales de **administración de sistemas Linux, endurecimiento (*Hardening*) y arquitectura defensiva (*Blue Team*)**.

El objetivo de este espacio es documentar procedimientos reproducibles sobre hardware real, aplicando principios de mínimo privilegio, aislamiento de red y automatización defensiva.

> **Enfoque técnico:** Todas las configuraciones publicadas aquí han sido desplegadas y verificadas en laboratorio sobre **Debian 13 (*Trixie*)** siguiendo guías de referencia de **INCIBE**, **CCN-CERT** y **CIS Benchmarks**.
{: .prompt-info }

## Proyecto destacado I: Laboratorio Blue Team Hardened

Serie técnica en tres entregas dedicada al diseño, blindaje y automatización de un servidor doméstico seguro:

1. **Parte 1 · Arquitectura y Red:** [Defensa en profundidad con Debian 13, segmentación VLAN, Docker Rootless y cortafuegos UFW](/posts/arquitectura-laboratorio-blueteam-debian-vlans-docker/).
2. **Parte 2 · Blindaje de Almacenamiento:** [Hardening en Linux: cómo asegurar puntos de montaje en `/etc/fstab` con `noexec`, `nosuid`, `nodev` y `ro`](/posts/hardening-linux-puntos-montaje-fstab-noexec-ro/).
3. **Parte 3 · Inteligencia de Amenazas (CTI):** [Recolector automatizado de alertas oficiales en Python con verificación de integridad SHA-256](/posts/arquitectura-laboratorio-blueteam-cti-collector-python/).

## Proyecto destacado II: Monitorización y Detección en Debian 13

Serie técnica en tres entregas enfocada en defensa activa en kernel, auditoría de archivos críticos y correlación ligera de eventos:

1. **Parte 1 · Defensa Perimetral Activa:** [Fail2ban y nftables frente a ataques de fuerza bruta en Debian 13](/posts/defensa-activa-fail2ban-nftables-debian-13/).
2. **Parte 2 · Auditoría del Núcleo:** [Vigilancia de archivos críticos y trazabilidad con auditd](/posts/auditoria-kernel-linux-auditd-debian-13/).
3. **Parte 3 · Alertas Tempranas:** [Centralización ligera de logs con systemd-journald y Python](/posts/alertas-tempranas-centralizacion-logs-python-debian-13/).

---

## Índice completo de guías técnicas (Actualización automática)

{% assign posts_tecnicos = site.categories["Laboratorio Técnico"] %}
{% for post in posts_tecnicos %}
* **{{ post.date | date: "%d/%m/%Y" }}** · [{{ post.title }}]({{ post.url | relative_url }})
{% endfor %}
