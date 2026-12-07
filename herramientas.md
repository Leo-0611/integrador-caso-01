# Selección de Herramientas y Stack Tecnológico — Caso 01: Despacho Contable

## 1. Matriz de Decisión Ponderada (Escala 1 a 5)

Antes de construir la solución, se compararon tres alternativas del catálogo oficial de herramientas en la nube:

* **Opción A:** Microsoft Power Automate Cloud (con cuenta institucional Microsoft 365)
* **Opción B:** Python + GitHub Actions
* **Opción C:** Zapier (Plan gratuito)

| Criterio | Peso | Opción A: Power Automate | Opción B: Python + GitHub Actions | Opción C: Zapier Free |
| :--- | :---: | :---: | :---: | :---: |
| Cumple la restricción del caso (manejo de errores y XML dañado) | 3 | 5 (15) | 5 (15) | 2 (6) |
| Corre en la nube, sin mi computadora encendida | 3 | 5 (15) | 5 (15) | 5 (15) |
| Tiene el disparador que necesito (correo nuevo en tiempo real) | 3 | 5 (15) | 3 (9) | 4 (12) |
| La sabemos usar o aprender en el tiempo del proyecto | 2 | 5 (10) | 4 (8) | 4 (8) |
| Es gratis o su versión de prueba alcanza | 1 | 5 (5) | 5 (5) | 1 (1) |
| Se puede exportar y guardar en el repositorio | 1 | 5 (5) | 5 (5) | 1 (1) |
| **Integración nativa con Outlook y Excel Online sin servidores externos** | 2 | 5 (10) | 3 (6) | 3 (6) |
| **Total ponderado** | **15** | **75 / 75** | **63 / 75** | **49 / 75** |

**Elección:** Se seleccionó **Microsoft Power Automate Cloud** (`75/75`) porque dispara el proceso de manera instantánea al recibir un correo en Outlook, incluye conectores estándar sin costo adicional con la cuenta institucional para OneDrive y Excel Online, soporta expresiones nativas `xpath()` y permite exportar el flujo como paquete `.zip` para versionarlo en GitHub.

---

## 2. Ficha del Stack Tecnológico

*(Nota: En cada fila se especifica qué es cada pieza usando las categorías de la rúbrica, su versión verificada en la herramienta/exportación y la razón por la que se eligió frente a otra alternativa)*[cite: 7].

| Pieza | Tipo | Versión exacta | Qué hace en mi proyecto | Qué otra opción descarté y por qué |
| :--- | :--- | :--- | :--- | :--- |
| **Microsoft Power Automate Cloud** | Herramienta sin código | Cloud Designer v2 (Schema `2016-06-01`) | Orquesta de forma autónoma en la nube la recepción del correo, el bucle de adjuntos, las validaciones y las ramas de decisión. | **Zapier Free:** solo permite 100 tareas al mes y flujos lineales de 2 pasos, insuficiente para bucles y manejo de errores[cite: 7]. |
| **Office 365 Outlook Connector** | Servicio o API | Conector Estándar (`When a new email arrives V3` / `Send an email V2`) | Detecta en tiempo real los correos entrantes con adjuntos y envía la solicitud de cancelación al contador. | **Python + IMAP en GitHub Actions:** funciona por horario programado (mínimo cada 5 min) con posibles retrasos en horas pico[cite: 7]. |
| **Excel Online (Business) Connector** | Servicio o API | Conector Estándar (`Add a row into a table`) | Inserta cada factura XML válida como una nueva fila en la tabla `FacturasXML` dentro de `/Despacho contable.xlsx`. | **CSV en GitHub:** obligaría a realizar commits automáticos en cada ejecución para no perder registros al cerrarse el runner[cite: 7]. |
| **Workflow Definition Language (`xpath`, `base64ToString`)** | Lenguaje de programación | Azure Logic Apps / WDL Expression Engine v1.0 | Decodifica los bytes Base64 del adjunto XML a texto UTF-8, extrae nodos fiscales mediante `xpath()` y evalúa la tolerancia de `$1.00`. | **Librería `lxml` en servidor externo:** requeriría desplegar una API propia y usar conectores HTTP Premium de paga[cite: 7]. |
| **CFDI XML (SAT)** | Formato de datos | CFDI 4.0 (XML 1.0 / UTF-8) | Estructura estándar de las facturas electrónicas que llegan por correo para validar RFC receptor, montos y UUID. | **Archivos PDF:** carecen de etiquetas estructuradas confiables para validación fiscal automatizada. |
| **GitHub** | Servicio o API | Web / Git 2.x | Aloja la documentación del proyecto, el tablero Kanban de sprints y el paquete exportado del flujo en `/flujo`. | **Google Drive:** no ofrece control de versiones por commits ni gestión de issues e hitos de ingeniería de software. |

---

## 3. Decisiones de Diseño

| Decisión | Opciones | Elegimos | Consecuencia |
| :--- | :--- | :--- | :--- |
| **1. Dónde almacenar las facturas válidas** | Tabla `FacturasXML` en Excel Online (OneDrive), archivo CSV en repositorio, base de datos SQL | **Excel Online en OneDrive for Business** | El despacho contable puede consultar y filtrar los registros en tiempo real desde cualquier navegador sin instalar software; requiere mantener intactos los nombres de las columnas de la tabla `FacturasXML`. |
| **2. Cómo leer y extraer atributos del CFDI** | Expresiones nativas `xpath()` sobre `base64ToString()`, servicio externo de terceros, script en la nube | **Expresiones nativas `xpath()` dentro de acciones `Redactar`** | Se mantiene la solución 100% dentro de los conectores estándar gratuitos de Power Automate sin dependencias externas, exigiendo manejo de errores (`Configurar ejecución posterior`) ante XMLs dañados. |
| **3. Qué hacer con facturas inválidas o dañadas** | Eliminar el correo, guardar en una hoja secundaria de errores, enviar correo breve al contador con el Folio Fiscal (UUID) | **Enviar correo automático al contador solicitando la cancelación con el UUID** | El contador recibe alerta inmediata para gestionar la cancelación con el emisor sin contaminar la tabla contable `FacturasXML` con comprobantes rechazados. |
