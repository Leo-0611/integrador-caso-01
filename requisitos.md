# Requisitos del Sistema — Caso 01: Despacho Contable

## Requisitos Funcionales

| ID | Requisito | Se cumple si… | Prioridad |
| :--- | :--- | :--- | :--- |
| **RF1** | Detección automática de correos con adjuntos | Al enviar un correo nuevo con archivos adjuntos a la bandeja monitoreada, el flujo se dispara solo en la nube en menos de 60 segundos sin intervención manual. | Debe |
| **RF2** | Filtrado exclusivo de archivos XML | Al enviar un correo con un archivo `.pdf` y un archivo `.xml`, el sistema ignora el PDF y procesa únicamente los adjuntos con extensión `.xml`. | Debe |
| **RF3** | Decodificación y extracción de datos del CFDI | Con 5 comprobantes XML válidos de prueba, el flujo convierte el contenido de Base64 a texto y extrae exactamente emisor, receptor, RFC, folio fiscal (UUID), `SubTotal`, `IVA` y `Total`. | Debe |
| **RF4** | Validación de RFC, montos positivos y cuadre con tolerancia | El flujo aprueba comprobantes con RFC receptor `GOMA8503201H2`, montos mayores a cero y diferencia `|SubTotal + IVA - Total| <= $1.00`, rechazando aquellos con otro RFC, montos negativos o descuadre mayor a `$1.00`. | Debe |
| **RF5** | Registro en hoja de cálculo | Tras procesar 5 facturas XML válidas, se agregan 5 filas nuevas en la tabla `FacturasXML` del archivo `/Despacho contable.xlsx` en OneDrive con todos sus campos. | Debe |
| **RF6** | Solicitud de cancelación al contador | Cuando un XML no pasa la validación, no se registra en `FacturasXML` y el contador recibe un correo breve solicitando la cancelación con el Folio Fiscal (UUID) correspondiente. | Debe |
| **RF7** | Continuidad ante XML dañados | Al llegar un archivo `.xml` dañado, corrupto o mal formado (incluso acompañado o seguido de un XML válido), el flujo no se detiene ni bloquea la ejecución y sigue operando correctamente[cite: 7]. | Debe |

---

## Requisitos No Funcionales

| ID | Requisito | Se cumple si… | Prioridad |
| :--- | :--- | :--- | :--- |
| **RNF1** | Funcionamiento autónomo en la nube | Con las computadoras apagadas o cerradas durante la prueba, el flujo recibe el correo y completa toda la ejecución en la nube por sí solo[cite: 7]. | Debe |
| **RNF2** | Seguridad de credenciales y datos sensibles | Las credenciales de Outlook y OneDrive permanecen protegidas en Power Automate y en el repositorio no existen contraseñas, tokens ni datos fiscales reales de terceros[cite: 7]. | Debe |
| **RNF3** | Tiempo de ejecución ágil | Cada correo con archivos XML se procesa y concluye (registro en Excel o envío de aviso) en menos de 60 segundos desde su recepción. | Debe |
