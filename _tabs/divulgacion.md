---
layout: page
title: Divulgación y Guías
icon: fas fa-book-open
order: 5
---

Bienvenido a la sección **divulgativa** de *Apuntes de Ciberseguridad*. Aquí encontrarás guías prácticas, claras y sin tecnicismos pensadas para cualquier persona que quiera proteger su móvil, su ordenador, sus cuentas personales y a su familia frente a estafas digitales.

> **¿Por dónde empezar?** Si buscas una guía rápida para compartir con familiares o personas mayores, te recomiendo comenzar por nuestra [Guía de ciberseguridad para personas mayores](/posts/ciberseguridad-personas-mayores-movil-navegador-correo/).
{: .prompt-tip }

## Áreas temáticas principales

* **Privacidad y Mensajería:** [Configuración de seguridad en WhatsApp y Telegram](/posts/privacidad-whatsapp-telegram-ajustes-robo-cuenta/) y protección frente al robo de cuentas.
* **Protección Familiar:** [Ciberseguridad práctica para personas mayores](/posts/ciberseguridad-personas-mayores-movil-navegador-correo/) (uso seguro del móvil, navegador y correo electrónico).
* **Auditoría Personal:** [Cómo comprobar si tus datos se han filtrado en Internet](/posts/auditoria-huella-digital-filtraciones-have-i-been-pwned/) con *Have I Been Pwned*.
* **Prevención de Fraudes:** Identificación de campañas de *phishing*, *smishing*, estafas con Inteligencia Artificial y protección de cuentas bancarias y correo principal.

---

## Índice completo de guías prácticas (Actualización automática)

{% assign posts_divulgacion = site.categories["Divulgación y Guías"] %}
{% for post in posts_divulgacion %}
* **{{ post.date | date: "%d/%m/%Y" }}** · [{{ post.title }}]({{ post.url | relative_url }})
{% endfor %}
