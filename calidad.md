# Medición de Calidad y Pruebas — Caso 01: Despacho Contable

## 1. Indicadores de Calidad (Medición con Cronómetro)

Se midió con cronómetro la ejecución de **5 facturas XML** de forma manual y posteriormente mediante el flujo automatizado en **Power Automate Cloud**.

| Indicador | Antes (a mano) | Después (automatizado) | Cómo se midió |
| :--- | :--- | :--- | :--- |
| **Tiempo promedio por factura** | `4 min 18 seg` (`258 s` promedio; `21 min 30 seg` en total para 5 facturas) | `0 min 05 seg` (`5 s` promedio; `25 s` en total para 5 facturas) | Cronómetro digital desde abrir el correo con el adjunto XML hasta guardar la fila en `FacturasXML` (o enviar la solicitud de cancelación) en 5 facturas. |
| **Errores de validación / captura** | `2 de 5` (`40%`: 1 error de dedo en el UUID y 1 cálculo de `SubTotal + IVA` mal revisado) | `0 de 5` (`0%`) | Conteo de registros con error de transcripción, cálculo de IVA/total o RFC mal verificado en el lote de 5 facturas. |
| **Tiempo de respuesta ante factura inválida (Indicador propio)** | `18 min 40 seg` promedio hasta notificar al contador | `0 min 06 seg` desde la llegada del correo | Cronómetro desde la recepción del correo con CFDI inválido hasta la entrega del correo de solicitud de cancelación con el Folio Fiscal (UUID). |

---

## 2. Pruebas por Requisito («Se cumple si…»)

| Prueba | Requisito | Datos de entrada | Esperado | Obtenido | Pasa |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **P1** | **RF1** (Detección automática de correos con adjuntos) | Correo nuevo con archivos adjuntos enviado a la bandeja monitoreada. | El flujo inicia solo en la nube en menos de 60 segundos sin tocar la computadora. | El flujo arrancó automáticamente en 4 segundos tras llegar el correo. | Sí |
| **P2** | **RF2** (Filtrado exclusivo de archivos XML) | Correo con 1 adjunto `.pdf` y 1 adjunto `.xml`. | Ignora el `.pdf` y procesa únicamente el `.xml`. | El bucle omitió el `.pdf` y procesó solo el archivo `.xml`. | Sí |
| **P3** | **RF3** (Decodificación y extracción de datos CFDI) | 5 XML de prueba bien formados. | Decodifica Base64 a texto y extrae emisor, receptor, RFC, UUID, `SubTotal`, `IVA` y `Total` sin alteraciones. | Todos los campos extraídos coincidieron con los nodos de los 5 XML. | Sí |
| **P4** | **RF4** (Validación RFC, montos positivos y tolerancia `$1.00`) | XML válido con RFC `GOMA8503201H2`, montos `> 0` y diferencia `<= $1.00`; y XML con otro RFC o descuadre `> $1.00`. | Aprueba los válidos dentro de `$1.00` y rechaza los inválidos. | Aprobó comprobantes dentro de la tolerancia de `$1.00` y rechazó RFC/totales inválidos. | Sí |
| **P5** | **RF5** (Registro en hoja de cálculo) | 5 facturas XML válidas. | Agrega 5 filas nuevas en la tabla `FacturasXML` de `/Despacho contable.xlsx`. | Se insertaron 5 filas nuevas en `FacturasXML` con sus datos completos. | Sí |
| **P6** | **RF6** (Solicitud de cancelación al contador) | XML que no cumple las reglas de validación. | No registra en Excel y envía correo breve al contador con el Folio Fiscal (UUID). | No se agregó fila en Excel y el contador recibió el correo con el UUID. | Sí |
| **P7** | **RF7** (Continuidad ante XML dañados) | XML corrupto/mal formado acompañado o seguido de un XML válido. | El flujo no se detiene ni bloquea la ejecución y procesa el XML válido. | El flujo no se detuvo y procesó correctamente el XML válido. | Sí |
| **P8** | **RNF1** (Funcionamiento autónomo en la nube) | Correo de prueba enviado con las laptops cerradas/apagadas. | El flujo corre en la nube y termina solo. | La ejecución completó su ciclo en la nube sin intervención local. | Sí |
| **P9** | **RNF2** (Seguridad de credenciales y datos) | Revisión del repositorio en GitHub y conexiones del flujo. | Sin contraseñas, tokens ni datos fiscales reales de terceros en el repositorio. | Verificado: sin secretos en texto plano y solo datos de prueba. | Sí |
| **P10** | **RNF3** (Tiempo de ejecución ágil) | Correo con XML procesado en flujo en la nube. | Completa el ciclo en menos de 60 segundos. | Cada correo se procesó en ~5 segundos. | Sí |

---

## 3. Revisión de Código y Configuración

| Revisión | Sí / No | Dónde (archivo y línea / acción) | Commit de la corrección |
| :--- | :---: | :--- | :--- |
| Hay lógica repetida en dos o más lugares | No | Toda la extracción y validación reside dentro del bucle `For each` sobre `Datos adjuntos`. | `N/A` |
| Hay archivos o código que no se usan | No | Se corrigió el bucle `For each` que apuntaba a `body/sensitivityLabelInfo` por `Datos adjuntos`. | `[Pegar hash del commit]` |
| Las versiones del archivo coinciden con la ficha del stack | Sí | Paquete exportado en `/flujo` coincide con Power Automate Cloud y conectores V2/V3. | `[Pegar hash del commit]` |
| Hay páginas web, HTML o archivos de interfaz que el proyecto no pide | No | Solo archivos Markdown, exportación del flujo en `/flujo` y ejemplos de prueba. | `N/A` |
| Hay contraseñas o datos fijos escritos dentro del código | No | Credenciales gestionadas por conexiones de Power Automate; sin claves en GitHub. | `N/A` |
