# integrador-caso-01
# Automatización de Validación de Facturas XML (CFDI) con Power Automate Cloud

Flujo automatizado 100% en la nube con **Power Automate Cloud**, **Office 365 Outlook** y **Excel Online (OneDrive for Business)** para recibir correos con comprobantes fiscales en formato XML, validar su estructura y valores clave, registrar las facturas válidas en una tabla de Excel y notificar por correo cuando un comprobante requiera cancelación.

---

## Objetivo del proyecto

Reducir la captura manual y los errores en el control de facturas electrónicas recibidas por correo mediante una pipeline automatizada que:

1. Detecta correos entrantes con archivos adjuntos en Outlook.
2. Recorre los adjuntos (`Datos adjuntos`) y filtra únicamente los archivos con extensión `.xml`.
3. Convierte el contenido Base64 del XML a texto plano y extrae los campos principales con expresiones `xpath()`.
4. Evalúa las reglas de validación contable y fiscal.
5. Inserta los comprobantes válidos en la tabla `FacturasXML` del archivo `/Despacho contable.xlsx`.
6. Envía una solicitud breve de cancelación al contador incluyendo el **Folio Fiscal (UUID)** cuando la factura no pasa la validación.

---

## Arquitectura y funcionamiento paso a paso

1. **Disparador (`Cuando llega un nuevo correo electrónico (V3)`)**: Se activa automáticamente cuando llega un correo nuevo con datos adjuntos a la bandeja o carpeta configurada.
2. **Iteración de adjuntos (`For each` sobre `Datos adjuntos`)**: Recorre cada archivo adjunto del mensaje evitando referencias nulas o campos ajenos a los adjuntos.
3. **Filtro de formato XML**: Verifica que el archivo adjunto corresponda a un comprobante `.xml` antes de procesarlo.
4. **Decodificación y extracción (`XML_Texto` y `xpath()`)**:
   - Convierte el contenido del adjunto de Base64 a texto (`base64ToString(...)`).
   - Extrae los datos del comprobante mediante expresiones `xpath()`, incluyendo:
     - Nombre y RFC del emisor
     - Nombre, RFC, Código Postal y Régimen Fiscal del receptor
     - Folio Fiscal (UUID)
     - Montos de `SubTotal`, `IVA` y `Total`
5. **Validación (`Condición 1`)**: Verifica que se cumplan las reglas definidas:
   - El **RFC del receptor** coincide con `GOMA8503201H2`.
   - Los montos son positivos (mayores a cero).
   - La suma de `SubTotal + IVA` cuadra con el `Total` dentro de una tolerancia de **$1.00**.
6. **Rama `True` (Factura válida)**: Ejecuta `Agregar una fila a una tabla` sobre la tabla `FacturasXML` en `/Despacho contable.xlsx` (OneDrive for Business).
7. **Rama `False` (Factura con incidencias)**: Ejecuta `Enviar correo electrónico (V2)` al contador con el asunto y un mensaje breve indicando la solicitud de cancelación junto con el **Folio Fiscal (UUID)**.

---

## Estructura sugerida del repositorio

```text
power-automate-xml-cfdi/
├── README.md
├── flujo/
│   └── Disparador_Outlook.zip
└── ejemplos/
    ├── factura_ejemplo_valida.xml
    └── factura_ejemplo_invalida.xml
```

---

## Notas de seguridad y despliegue

- No se incluyen credenciales, correos reales de terceros, contraseñas ni información fiscal sensible de clientes en el repositorio.
- Para importar o revisar el paquete `.zip` en otro entorno de Power Automate, se deben reconfigurar las conexiones de **Office 365 Outlook** y **Excel Online (OneDrive for Business)** así como la ruta del archivo `/Despacho contable.xlsx`.
