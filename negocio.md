# Modelo de Negocio — Caso 01: Despacho Contable

## 1. Lienzo del Modelo de Negocio (Business Model Canvas)

| Bloque | Descripción |
| :--- | :--- |
| **Segmentos de clientes** | Personas físicas con actividad empresarial, profesionistas independientes y PyMEs que delegan su contabilidad mensual, declaración de impuestos y control de CFDI al despacho contable. |
| **Propuesta de valor** | Recepción, validación inmediata (RFC receptor `GOMA8503201H2`, cuadre de impuestos con tolerancia de `$1.00` y estructura XML) y registro contable sin errores de captura ni retrasos en solicitudes de cancelación. |
| **Canales** | Correo electrónico institucional (Outlook) para recepción de comprobantes, almacenamiento en la nube (OneDrive / Excel Online) para consulta contable y notificaciones automatizadas por correo. |
| **Relación con clientes** | Atención preventiva y oportuna: se detectan errores fiscales en el momento en que llega el comprobante para solicitar su cancelación o refacturación antes del cierre mensual. |
| **Fuentes de ingreso** | Igualas mensuales por servicios contables y fiscales, auditorías preventivas de CFDI y gestión de declaraciones periódicas. |
| **Recursos clave** | Equipo de contadores, cuentas institucionales de Microsoft 365 (Outlook, OneDrive, Excel Online), flujo automatizado en Power Automate Cloud y repositorio de control en GitHub. |
| **Actividades clave** | Recepción de XML de ingresos/gastos, verificación de requisitos fiscales (RFC, montos y UUID), alimentación de libros auxiliares en Excel (`FacturasXML`) y gestión de cancelaciones. |
| **Socios clave** | Proveedores de los clientes (emisores de CFDI), Proveedores Autorizados de Certificación (PACs), SAT y Microsoft 365 como infraestructura en la nube. |
| **Estructura de costos** | Licenciamiento de Microsoft 365, horas-hombre del personal contable y mantenimiento de infraestructura operativa. |

---

## 2. Estimación de Ahorro por Automatización

* **Operación manual anterior:** Abrir correo, descargar el `.xml`, revisar manualmente el RFC del receptor (`GOMA8503201H2`), comprobar que `SubTotal + IVA` cuadre con `Total` dentro de `$1.00`, transcribir 7 campos a la tabla `FacturasXML` en Excel o redactar correo al contador cuando hay error.
* **Tiempo promedio por operación manual:** `4 min 18 seg` (`4.3 minutos` por factura).
* **Volumen de operaciones por semana:** `120 facturas` semanales (~24 facturas diarias).
* **Tiempo invertido antes (manual):** $4.3\text{ min} \times 120\text{ facturas} = 516\text{ minutos/semana}$ (**8.6 horas semanales** / **34.4 horas al mes**).
* **Tiempo invertido después (automatizado):** `0 minutos` de intervención humana (ejecución automática en la nube en ~5 segundos por factura).
* **Ahorro estimado:** **8.6 horas semanales** (~34.4 horas mensuales) liberadas para tareas contables de mayor valor y reducción de errores de captura manual a `0%`.
