---
title: "Cómo redactar una política de contraseñas moderna para pymes y despachos (criterio NIST e INCIBE)"
date: 2026-12-21 19:22:00 +0100
categories: [Divulgación y Guías, Contraseñas y Cuentas]
tags: [contrasenas, politicas-seguridad, pymes, nist, incibe, rgpd, 2fa]
download_file: generador-politica-contrasenas-pyme.zip
download_sha256: cb1b1b48cf60d3568be393e487bba677d2f37ddb8799dc8624658ade4a0f65e5
image:
  path: /assets/img/portada-generador-politica-contrasenas-pyme.jpg
  alt: Escenario editorial con ordenador portátil, documento normativo impreso y bolígrafo protegidos por un escudo digital azul
---

Obligar a los empleados a cambiar su contraseña cada 60 días mezclando mayúsculas, símbolos y números en 8 caracteres **es una práctica obsoleta que empeora la seguridad de la empresa**. Cuando se impone esa regla, los usuarios acaban escribiendo `Verano2026!` en un *post-it* pegado al monitor o cambiando solo el último número cada dos meses.

Tanto las guías actuales de **INCIBE** como el estándar internacional **NIST SP 800-63B** recomiendan exactamente lo contrario: **contraseñas largas, uso obligatorio de 2FA y cero caducidades arbitrarias salvo incidente**.

> **Descarga la utilidad gratuita 100 % offline:** Junto a esta guía tienes disponible el paquete [generador-politica-contrasenas-pyme.zip](/assets/downloads/generador-politica-contrasenas-pyme.zip). Permite configurar los parámetros de tu empresa o despacho y generar al instante un **documento normativo limpio listo para imprimir o firmar** por el equipo.
{: .prompt-tip }

---

## 1. Qué ha cambiado en las reglas de contraseñas corporativas

| Regla antigua (Contraproducente) | Criterio moderno (NIST / INCIBE) | Por qué protege mejor a la empresa |
| :--- | :--- | :--- |
| **8 caracteres con símbolos obligatorios** | **Mínimo 12 a 14 caracteres (frases de paso)** | La longitud multiplica exponencialmente el tiempo de descifrado frente a tarjetas gráficas modernas. |
| **Caducidad obligatoria cada 30 o 90 días** | **Sin caducidad periódica salvo sospecha o baja** | Evita contraseñas predecibles secuenciales (`Empresa1`, `Empresa2`) y anotaciones en papel. |
| **Confiar solo en usuario y contraseña** | **2FA obligatorio en correo, nube, banca y VPN** | Bloquea el 99 % de ataques automatizados incluso si una clave se filtra en Internet. |
| **Compartir claves por WhatsApp o correo** | **Gestor de contraseñas con bóvedas compartidas** | Permite revocar el acceso de un empleado al instante sin dejar claves sueltas en chats. |

---

## 2. Cuatro medidas mínimas para cumplir el deber de diligencia (RGPD)

1. **Bloqueo automático de puesto:** Configura todos los equipos de oficina para que bloqueen la sesión tras 5 minutos de inactividad y forma al equipo para pulsar `Win + L` cada vez que se levanten.
2. **Protocolo de bajas en el mismo día:** Cuando un empleado o colaborador externo termina su relación con la empresa, sus cuentas de correo, VPN y acceso a carpetas compartidas deben desactivarse el mismo día.
3. **Prohibición de reutilizar claves personales:** Si un trabajador usa la misma contraseña en una web externa que sufre una brecha de datos, los atacantes probarán esa misma clave en el correo corporativo (*credential stuffing*).
4. **Canal claro de aviso ante *phishing*:** Penalizar al empleado que hace clic en un enlace falso solo logra que oculte el error; establece un protocolo rápido para avisar a soporte IT y cambiar credenciales en minutos.

> **Apoyo gratuito para empresas y autónomos en España:** Si tu pyme sufre un incidente de acceso no autorizado o necesitas revisar tus protocolos básicos de ciberseguridad, puedes contactar con la línea de ayuda gratuita **017 de INCIBE** o consultar sus [políticas de seguridad para la pyme](https://www.incibe.es/empresas/herramientas/politicas-seguridad-pyme).
{: .prompt-info }

---

## 3. Cómo usar el Generador Offline incluido

1. **Descarga y descomprime** el archivo [generador-politica-contrasenas-pyme.zip](/assets/downloads/generador-politica-contrasenas-pyme.zip).
2. Abre **`generador-politica-contrasenas-pyme.html`** en tu navegador (funciona 100 % en local sin conexión a Internet).
3. Rellena el nombre de la empresa, el responsable de supervisión y selecciona la longitud mínima y criterios de 2FA.
4. Pulsa **Imprimir / Guardar Normativa PDF** para entregar o archivar la política firmada.

---

## Verificación de integridad del archivo (`SHA-256`)

Puedes comprobar la integridad del paquete descargado antes de abrirlo ejecutando el siguiente comando en tu terminal:

```bash
# En Linux / macOS:
sha256sum generador-politica-contrasenas-pyme.zip

# En Windows (PowerShell):
Get-FileHash generador-politica-contrasenas-pyme.zip -Algorithm SHA256
```

El resultado debe coincidir exactamente con esta huella digital:

```text
cb1b1b48cf60d3568be393e487bba677d2f37ddb8799dc8624658ade4a0f65e5
```
