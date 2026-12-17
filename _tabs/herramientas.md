---
title: Herramientas y Descargas
icon: fas fa-download
order: 7
---

En esta sección se indexan automáticamente todas las utilidades interactivas y plantillas descargables del repositorio, diseñadas bajo filosofía **100 % offline (*Zero-Knowledge* local)**.

> **Verificación de integridad:** Cada archivo incluye su suma de verificación **SHA-256** dentro de su artículo correspondiente para comprobar que no ha sido alterado antes de ejecutarlo en local.
{: .prompt-info }

---

## Recursos disponibles en el repositorio

{% assign descargas = site.static_files | where_exp: "file", "file.path contains '/assets/downloads/'" %}
{% for archivo in descargas %}
  {% unless archivo.name == '.gitkeep' %}
* 📦 **[{{ archivo.name }}]({{ archivo.path | relative_url }})** *(Actualizado: {{ archivo.modified_time | date: "%d/%m/%Y" }})*
  {% endunless %}
{% endfor %}
