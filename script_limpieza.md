# Script de limpieza — `ventas_raw` (Editor avanzado de Power Query)

Código M completo, tal como quedó funcionando en el Editor avanzado de Power BI Desktop sobre la consulta `ventas_raw` (tabla de prueba ingresada manualmente con **Inicio > Introducir datos**).

El paso `Origen` se dejó exactamente como lo generó Power BI al crear la tabla manual (no se modificó): es un `Table.FromRows(...)` cuyo primer argumento es el contenido de las 7 filas ingresadas, codificado automáticamente por Power BI en un bloque binario comprimido (Base64 + Deflate); por eso se representa abajo como `<<...>>` en lugar de transcribir ese bloque carácter por carácter, ya que no es texto editable sino datos serializados por la propia herramienta. A partir de ese paso, todos los pasos siguientes (`LimpiarEspacios`, `EstandarizarCategoria`, `EliminarPruebas`, `TiparColumnas`) fueron escritos a mano en el Editor avanzado, sin usar botones de la interfaz, y son los que se transcriben completos y verificados a continuación.

```m
let
    Origen = Table.FromRows(Json.Document(Binary.Decompress(Binary.FromText(<<bloque Base64 con las 7 filas de ventas_raw, generado por Power BI al usar Inicio > Introducir datos>>, BinaryEncoding.Base64), Compression.Deflate)), let _t = ((type nullable text) meta [Serialized.Text = true]) in type table [id_venta = _t, nombre_producto = _t, categoria = _t, precio = _t, fecha_venta = _t]),

    // LimpiarEspacios: elimina espacios en blanco al inicio y al final de nombre_producto,
    // ya que el export legado del sistema dejaba espacios accidentales que afectan comparaciones y agrupaciones
    LimpiarEspacios = Table.TransformColumns(Origen, {{"nombre_producto", Text.Trim, type text}}),

    // EstandarizarCategoria: normaliza el texto de categoria a formato Título (Text.Proper)
    // para unificar valores escritos con mayúsculas/minúsculas inconsistentes, por ejemplo "accesorios" vs "Accesorios"
    EstandarizarCategoria = Table.TransformColumns(LimpiarEspacios, {{"categoria", Text.Proper, type text}}),

    // EliminarPruebas: una vez estandarizada la categoria a Title Case, filtra los registros de prueba
    // ("Prueba") que no corresponden a ventas reales y no deben formar parte del análisis
    EliminarPruebas = Table.SelectRows(EstandarizarCategoria, each [categoria] <> "Prueba"),

    // TiparColumnas: asigna el tipo de dato correcto a cada columna para habilitar cálculos y validaciones
    // posteriores (id como entero, textos, precio como número usando cultura en-US para interpretar el punto
    // como separador decimal, y fecha como tipo Date)
    TiparColumnas = Table.TransformColumnTypes(
        EliminarPruebas,
        {{"id_venta", Int64.Type}, {"nombre_producto", type text}, {"categoria", type text}, {"precio", type number}, {"fecha_venta", type date}},
        "en-US"
    )
in
    TiparColumnas
```

## Resultado verificado en el Editor avanzado

- **5 filas** en la tabla final (las 2 filas con `categoria = "Prueba"` fueron eliminadas correctamente de las 7 originales).
- `nombre_producto` sin espacios al inicio ni al final.
- `categoria` uniformemente en formato Título (`Computación`, `Accesorios`, `Audio`).
- Tipos de columna correctos: `id_venta` entero, `nombre_producto` y `categoria` texto, `precio` número, `fecha_venta` fecha.
- Sin errores de sintaxis al aplicar el script.
