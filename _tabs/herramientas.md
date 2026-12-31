---
title: Herramientas y Descargas
icon: fas fa-download
order: 7
---

En esta sección se indexan automáticamente todas las utilidades interactivas y plantillas descargables del repositorio, diseñadas bajo filosofía **100 % offline** (*Zero-Knowledge local*).

> **Verificación de integridad:** Cada archivo incluye su suma de verificación **SHA-256** para comprobar en local que no ha sido alterado antes de ejecutarlo o abrirlo.
{: .prompt-info }

## Recursos disponibles en el repositorio

<input type="text" id="filtro-herramientas" placeholder="Filtrar herramientas por palabra clave (ej. google, wifi, phishing, debian)..." style="width:100%; padding:10px 14px; margin-bottom:18px; border:1px solid #cbd5e1; border-radius:8px; font-size:0.95rem;">
<script>
document.getElementById('filtro-herramientas').addEventListener('input', function(e) {
  const q = e.target.value.toLowerCase();
  document.querySelectorAll('ol li').forEach(function(item) {
    item.style.display = item.textContent.toLowerCase().includes(q) ? '' : 'none';
  });
});
</script>



{% assign descargas = site.static_files | where_exp: "file", "file.path contains '/assets/downloads/'" %}
{% for archivo in descargas %}
{% unless archivo.name == '.gitkeep' %}
{% assign post_vinculado = site.posts | where: "download_file", archivo.name | first %}

1. **Archivo:** 📦 **[{{ archivo.name }}]({{ archivo.path | relative_url }})** *(Actualizado: {{ archivo.modified_time | date: "%d/%m/%Y" }})*  
   **Guía asociada:** {% if post_vinculado %}[{{ post_vinculado.title }}]({{ post_vinculado.url | relative_url }}){% else %}Disponible en el repositorio{% endif %}  
   **SHA-256:** {% if post_vinculado.download_sha256 %}`{{ post_vinculado.download_sha256 }}`{% else %}Consultar en su guía{% endif %}

{% endunless %}
{% endfor %}

