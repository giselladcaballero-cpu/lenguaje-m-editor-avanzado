# Práctica 2 — Lenguaje M: tu propio script de limpieza en el Editor avanzado

## Contexto

Como analista de datos de "TechStore", recibí un export legado de ventas con tres problemas típicos: espacios accidentales en `nombre_producto`, inconsistencia de mayúsculas/minúsculas en `categoria`, y registros de prueba (`"PRUEBA"`) que nunca deberían formar parte del análisis real. Para simular ese escenario, ingresé manualmente en Power BI Desktop (**Inicio > Introducir datos**) una tabla de 7 filas llamada `ventas_raw`, entré a Power Query con **Transformar datos**, abrí el **Editor avanzado** (**Vista > Editor avanzado**) y, dejando intacto el paso `Origen`, escribí a mano el resto del script.

El código completo y comentado está en [`script_limpieza.md`](./script_limpieza.md).

## Resultado

La tabla final tiene **5 filas** (las 2 filas de `"PRUEBA"` fueron eliminadas), `nombre_producto` sin espacios sobrantes, `categoria` uniformemente en formato Título, y los tipos de columna correctos (`id_venta` entero, `precio` número, `fecha_venta` fecha).

## Preguntas

### 1. Si se hubiera usado `Text.Upper` en lugar de `Text.Proper` para estandarizar `categoria`, ¿qué habría que cambiar en el paso de filtrado de "prueba" y por qué?

Si `EstandarizarCategoria` aplicara `Text.Upper` en vez de `Text.Proper`, todos los valores de `categoria` quedarían en mayúsculas (`"COMPUTACIÓN"`, `"ACCESORIOS"`, `"PRUEBA"`, etc.) en lugar de en formato Título (`"Computación"`, `"Prueba"`). El paso `EliminarPruebas` depende directamente del resultado de ese paso anterior, porque M es case sensitive: la condición `each [categoria] <> "Prueba"` compara el valor exacto, y `"PRUEBA" <> "Prueba"` da `true` (son distintos para M), por lo que ningún registro de prueba se filtraría y las dos filas de prueba quedarían incluidas en el resultado final. Habría que cambiar el literal de comparación de `"Prueba"` a `"PRUEBA"` en `Table.SelectRows` para que coincida con la salida real de `Text.Upper`. Esto muestra la dependencia directa que hay entre un paso de estandarización y cualquier paso posterior que compare contra un valor de texto literal: el filtro siempre tiene que "hablar el mismo idioma" (mismas mayúsculas/minúsculas) que el paso que lo alimenta.

### 2. Si llega un futuro registro con categoría `"prueba "` (con espacio al final), ¿el script actual lo elimina? Si no, ¿qué paso habría que agregar y en qué lugar del script?

No, el script actual no lo eliminaría. `Text.Proper("prueba ")` no quita espacios: solo cambia la capitalización letra por letra, por lo que el resultado sería `"Prueba "` (con el espacio final intacto). Como `Table.SelectRows` compara con `each [categoria] <> "Prueba"` (sin espacio), la comparación `"Prueba " <> "Prueba"` da `true`, y esa fila "prueba" con espacio se consideraría distinta de `"Prueba"` y pasaría el filtro sin ser eliminada. Para cubrir este caso habría que agregar un paso de limpieza de espacios sobre `categoria` (análogo a `LimpiarEspacios`, usando `Text.Trim`) **antes** de `EstandarizarCategoria` (o integrado en el mismo paso, aplicando `Text.Trim` y `Text.Proper` en conjunto sobre la columna), de modo que la columna llegue ya sin espacios sobrantes al paso `EliminarPruebas`. En otras palabras, el orden correcto sería: recortar espacios → estandarizar mayúsculas/minúsculas → filtrar "Prueba".

### 3. ¿Cuál es la diferencia entre `Text.Trim` y `Text.Clean` en M?

`Text.Trim` elimina espacios en blanco (y, opcionalmente, otros caracteres indicados) únicamente al **inicio y al final** de un texto; no toca espacios ni caracteres que estén en el medio de la cadena. `Text.Clean`, en cambio, no se ocupa de espacios: elimina los **caracteres de control no imprimibles** (como saltos de línea, tabulaciones u otros caracteres ASCII de control que a veces quedan incrustados en exports de sistemas legados) en cualquier posición del texto, sin afectar los espacios en blanco normales. Son complementarios: en un dataset realmente "sucio" (como el de este ejercicio, que simula un export legado) puede ser necesario aplicar ambas funciones combinadas —por ejemplo `Text.Trim(Text.Clean([columna]))`— para primero quitar caracteres invisibles de control y después recortar los espacios sobrantes en los extremos.

### 4. ¿Por qué el filtrado de "PRUEBA" se hizo después de estandarizar `categoria`, y no antes?

Porque M es case sensitive y los datos de origen tienen la categoría de prueba escrita de forma inconsistente (en este caso aparece como `"PRUEBA"` en mayúsculas, pero en un escenario real podría venir como `"prueba"`, `"Prueba"` o cualquier combinación). Si el filtro `Table.SelectRows` se aplicara **antes** de `EstandarizarCategoria`, tendría que comparar contra cada una de esas variantes posibles (o usar una comparación insensible a mayúsculas) para no dejar pasar accidentalmente registros de prueba con una capitalización distinta a la que se usó como literal de comparación. Al estandarizar primero con `Text.Proper`, todos los valores de prueba quedan normalizados a una única forma conocida (`"Prueba"`), y el filtro puede escribirse de forma simple y confiable comparando contra ese único valor. En resumen: estandarizar antes de filtrar reduce el filtro a una sola condición segura, en vez de tener que anticipar y cubrir todas las variantes de escritura que podrían aparecer en los datos.
