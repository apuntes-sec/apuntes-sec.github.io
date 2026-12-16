---
title: Sistemas y Seguridad
icon: fas fa-server
order: 2
---

Esta sección recoge mis proyectos personales de **administración de sistemas Linux, endurecimiento (*Hardening*) y arquitectura defensiva (*Blue Team*)**.

El objetivo de este espacio es documentar procedimientos reproducibles sobre hardware real, aplicando principios de mínimo privilegio, aislamiento de red y automatización defensiva.

> **Enfoque técnico:** Todas las configuraciones publicadas aquí han sido desplegadas y verificadas en laboratorio sobre **Debian 13 (*Trixie*)** siguiendo guías de referencia de **INCIBE**, **CCN-CERT** y **CIS Benchmarks**.
{: .prompt-info }

## Proyecto destacado: Laboratorio Blue Team Hardened

Serie técnica en tres entregas dedicada al diseño, blindaje y automatización de un servidor doméstico seguro:

1. **Parte 1 · Arquitectura y Red:** [Defensa en profundidad con Debian 13, segmentación VLAN, Docker Rootless y cortafuegos UFW](/posts/arquitectura-laboratorio-blueteam-debian-vlans-docker/).
2. **Parte 2 · Blindaje de Almacenamiento:** [Hardening en Linux: cómo asegurar puntos de montaje en `/etc/fstab` con `noexec`, `nosuid`, `nodev` y `ro`](/posts/hardening-linux-puntos-montaje-fstab-noexec-ro/).
3. **Parte 3 · Inteligencia de Amenazas (CTI):** [Recolector automatizado de alertas oficiales en Python con verificación de integridad SHA-256](/posts/arquitectura-laboratorio-blueteam-cti-collector-python/).

---

👉 También puedes consultar todas las entradas técnicas agrupadas bajo la categoría **[Laboratorio Técnico](/categories/laboratorio-tecnico/)**.
