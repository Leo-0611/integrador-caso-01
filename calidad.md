# Medición de Calidad y Pruebas — Caso 01: Despacho Contable

## 1. Indicadores de Calidad (Medición con Cronómetro)

Se midió con cronómetro la ejecución de **5 facturas XML** de forma manual y posteriormente mediante el flujo automatizado en **Power Automate Cloud**.

| Indicador | Antes (a mano) | Después (automatizado) | Cómo se midió |
| :--- | :--- | :--- | :--- |
| **Tiempo promedio por factura** | `[Ej. 4 min 15 seg (255 s)]` | `[Ej. 0 min 04 seg (4 s)]` | Cronómetro desde abrir el correo con el XML hasta registrar en `FacturasXML` (o enviar solicitud de cancelación) en 5 facturas. |
| **Errores de validación / captura** | `[Ej. 2 de 5 (40%)]` | `0 de 5 (0%)` | Conteo de registros con error de transcripción, cálculo de IVA/total o RFC mal revisado en el lote de 5 facturas. |
| **Tiempo de respuesta ante factura inválida (Indicador propio)** | `[Ej. 20 min 00 seg]` | `[Ej. 0 min 06 seg]` | Cronómetro desde que llega un CFDI inválido hasta que el contador recibe el correo con el Folio Fiscal (UUID). |

---

## 2. Pruebas por Requisito («Se cumple si…»)

| Prueba | Requisito | Datos de entrada | Esperado | Obtenido | Pasa |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **P1** | **RF1** (Detección automática de correos con adjuntos) | Correo nuevo con archivos adjuntos enviado a la bandeja monitoreada. | El flujo inicia solo en la nube en menos de 60 segundos sin tocar la computadora. | `[Ej. El flujo arrancó en 5 s automáticamente]` | Sí |
| **P2** | **RF2** (Filtrado exclusivo de archivos XML) | Correo con 1 adjunto `.pdf` y 1 adjunto `.xml`. | Ignora el `.pdf` y procesa únicamente el `.xml`. | `[Ej. Solo procesó el archivo .xml]` | Sí |
| **P3** | **RF3** (Decodificación y extracción de datos CFDI) | 5 XML de prueba bien formados. | Decodifica Base64 a texto y extrae emisor, receptor, RFC, UUID, `SubTotal`, `IVA` y `Total` sin alteraciones. | `[Ej. Los 7 campos coincidieron en los 5 XML]` | Sí |
| **P4** | **RF4** (Validación RFC, montos positivos y tolerancia `$1.00`) | XML válido con RFC `GOMA8503201H2`, montos `> 0` y diferencia `<= $1.00`; y XML con otro RFC o descuadre `> $1.00`. | Aprueba los válidos dentro de `$1.00` y rechaza los inválidos. | `[Ej. Aprobó válidos y rechazó inválidos]` | Sí |
| **P5** | **RF5** (Registro en hoja de cálculo) | 5 facturas XML válidas. | Agrega 5 filas nuevas en la tabla `FacturasXML` de `/Despacho contable.xlsx`. | `[Ej. Se agregaron 5 filas en FacturasXML]` | Sí |
| **P6** | **RF6** (Solicitud de cancelación al contador) | XML que no cumple las reglas de validación. | No registra en Excel y envía correo breve al contador con el Folio Fiscal (UUID). | `[Ej. Llegó correo con el UUID y sin fila en Excel]` | Sí |
| **P7** | **RF7** (Continuidad ante XML dañados) | XML corrupto/mal formado acompañado o seguido de un XML válido. | El flujo no se detiene ni bloquea la ejecución y procesa el XML válido. | `[Ej. Continuó sin detenerse y registró el XML válido]` | Sí |
| **P8** | **RNF1** (Funcionamiento autónomo en la nube) | Correo de prueba enviado con las laptops cerradas/apagadas. | El flujo corre en la nube y termina solo. | `[Ej. Ejecución completada con equipos cerrados]` | Sí |
| **P9** | **RNF2** (Seguridad de credenciales y datos) | Revisión del repositorio en GitHub y conexiones del flujo. | Sin contraseñas, tokens ni datos fiscales reales de terceros en el repositorio. | `[Ej. Sin secretos ni datos reales en el repo]` | Sí |
| **P10** | **RNF3** (Tiempo de ejecución ágil) | Correo con XML procesado en flujo en la nube. | Completa el ciclo en menos de 60 segundos. | `[Ej. Terminó en ~5 segundos]` | Sí |

---

## 3. Revisión de Código y Configuración

| Revisión | Sí / No | Dónde (archivo y línea / acción) | Commit de la corrección |
| :--- | :---: | :--- | :--- |
| Hay lógica repetida en dos o más lugares | No | Toda la extracción y validación reside dentro del bucle `For each` sobre `Datos adjuntos`. | `N/A` |
| Hay archivos o código que no se usan | No | Se corrigió el bucle `For each` que apuntaba a `body/sensitivityLabelInfo` por `Datos adjuntos`. | `[Pegar hash del commit]` |
| Las versiones del archivo coinciden con la ficha del stack | Sí | Paquete exportado en `/flujo` coincide con Power Automate Cloud y conectores V2/V3. | `[Pegar hash del commit]` |
| Hay páginas web, HTML o archivos de interfaz que el proyecto no pide | No | Solo archivos Markdown, exportación del flujo en `/flujo` y ejemplos de prueba. | `N/A` |
| Hay contraseñas o datos fijos escritos dentro del código | No | Credenciales gestionadas por conexiones de Power Automate; sin claves en GitHub. | `N/A` |
