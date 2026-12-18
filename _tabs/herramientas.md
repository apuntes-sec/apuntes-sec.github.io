---
title: Herramientas y Descargas
icon: fas fa-download
order: 7
---

En esta sección se indexan automáticamente todas las utilidades interactivas y plantillas descargables del repositorio, diseñadas bajo filosofía **100 % offline** (*Zero-Knowledge local*).

> **Verificación de integridad:** Cada archivo incluye su suma de verificación **SHA-256** para comprobar en local que no ha sido alterado antes de ejecutarlo o abrirlo.
{: .prompt-info }

## Recursos disponibles en el repositorio

| Archivo descargable | Guía asociada | Verificación SHA-256 |
| :--- | :--- | :--- |
{% assign descargas = site.static_files | where_exp: "file", "file.path contains '/assets/downloads/'" %}{% for archivo in descargas %}{% unless archivo.name == '.gitkeep' %}{% assign post_vinculado = site.posts | where: "download_file", archivo.name | first %}| 📦 **[{{ archivo.name }}]({{ archivo.path | relative_url }})** *(Actualizado: {{ archivo.modified_time | date: "%d/%m/%Y" }})* | {% if post_vinculado %}[{{ post_vinculado.title }}]({{ post_vinculado.url | relative_url }}){% else %}*Disponible en el repositorio*{% endif %} | {% if post_vinculado.download_sha256 %}`{{ post_vinculado.download_sha256 }}`{% else %}*Consultar en su guía*{% endif %} |
{% endunless %}{% endfor %}
