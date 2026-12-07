# Modelo de Análisis — Caso 01: Despacho Contable

## 1. Diagrama de Casos de Uso

```mermaid
flowchart LR
    Proveedor(["Proveedor / Emisor"])
    Contador(["Contador del Despacho"])
    Outlook[["Microsoft 365 Outlook"]]
    Excel[["Excel Online (OneDrive)"]]

    subgraph Sistema["Automatización CFDI (Power Automate Cloud)"]
        CU1(["CU1: Detectar correo con adjuntos"])
        CU2(["CU2: Filtrar y decodificar archivos XML"])
        CU3(["CU3: Extraer y validar datos del CFDI"])
        CU4(["CU4: Registrar factura válida en tabla FacturasXML"])
        CU5(["CU5: Enviar solicitud de cancelación con UUID"])
        CU6(["CU6: Manejar XML dañado sin detener el flujo"])
    end

    Proveedor -->|Envía correo con CFDI| Outlook
    Outlook -->|Dispara evento| CU1
    CU1 --> CU2
    CU2 --> CU3
    CU3 -->|Cumple reglas| CU4
    CU3 -->|No cumple reglas| CU5
    CU2 -->|XML corrupto / error| CU6
    CU4 -->|Agrega fila| Excel
    CU5 -->|Envía correo| Outlook
    CU6 -->|Notifica / continúa| Outlook
    Outlook -->|Recibe aviso de cancelación| Contador
```

---

## 2. Diagrama de Clases

```mermaid
classDiagram
    class CorreoCFDI {
        +String idMensaje
        +String remitente
        +String asunto
        +DateTime fechaRecepcion
        +Boolean tieneAdjuntos
        +obtenerAdjuntos() List~AdjuntoCFDI~
    }

    class AdjuntoCFDI {
        +String nombreArchivo
        +String contenidoBase64
        +String xmlTexto
        +esArchivoXML() Boolean
        +decodificarBase64() String
    }

    class FacturaXML {
        +String uuid
        +String nombreEmisor
        +String rfcEmisor
        +String nombreReceptor
        +String rfcReceptor
        +String cpReceptor
        +String regimenReceptor
        +Float subTotal
        +Float iva
        +Float total
        +extraerCamposXPath() Boolean
        +esValida(rfcEsperado, tolerancia) Boolean
    }

    class TablaFacturasExcel {
        +String rutaLibro
        +String nombreTabla
        +insertarFila(FacturaXML factura) Boolean
    }

    class NotificacionCancelacion {
        +String destinatarioContador
        +String asunto
        +String uuidFactura
        +String mensajeBreve
        +enviarSolicitud() Boolean
    }

    CorreoCFDI "1" *-- "1..*" AdjuntoCFDI : contiene
    AdjuntoCFDI "1" --> "0..1" FacturaXML : origina
    FacturaXML "1" --> "0..1" TablaFacturasExcel : se registra si es válida
    FacturaXML "1" --> "0..1" NotificacionCancelacion : dispara si es inválida
```

---

## 3. Tabla de Trazabilidad

| Requisito | Caso de uso | Clase | Paso del flujo |
| :--- | :--- | :--- | :--- |
| **RF1** | CU1: Detectar correo con adjuntos | `CorreoCFDI` | 1. Disparador `Cuando llega un nuevo correo electrónico (V3)` |
| **RF2** | CU2: Filtrar y decodificar archivos XML | `AdjuntoCFDI` | 2. Bucle `For each` (`Datos adjuntos`) y condición de extensión `.xml` |
| **RF3** | CU3: Extraer y validar datos del CFDI | `FacturaXML` | 3. Acción `XML_Texto` (`base64ToString`) y acciones `Redactar` con `xpath()` |
| **RF4** | CU3: Extraer y validar datos del CFDI | `FacturaXML` | 4. `Condición 1` (RFC receptor `GOMA8503201H2`, montos positivos y tolerancia de `$1.00`) |
| **RF5** | CU4: Registrar factura válida en tabla FacturasXML | `TablaFacturasExcel` | 5. Rama `True` -> `Agregar una fila a una tabla` (`FacturasXML` en `/Despacho contable.xlsx`) |
| **RF6** | CU5: Enviar solicitud de cancelación con UUID | `NotificacionCancelacion` | 6. Rama `False` -> `Enviar correo electrónico (V2)` al contador con el Folio Fiscal |
| **RF7** | CU6: Manejar XML dañado sin detener el flujo | `AdjuntoCFDI` / `NotificacionCancelacion` | 7. Manejo de error (`Configurar ejecución posterior`) ante XML mal formado |
| **RNF1** | CU1: Detectar correo con adjuntos | `CorreoCFDI` | 1. Ejecución autónoma del disparador en la nube de Power Automate |
| **RNF2** | CU4: Registrar factura válida en tabla FacturasXML | `TablaFacturasExcel` | 5. Conexiones autenticadas en Power Automate sin secretos en el repositorio |
| **RNF3** | CU3: Extraer y validar datos del CFDI | `FacturaXML` | 3–6. Procesamiento continuo en la nube en menos de 60 segundos por correo |
