# Reto Power BI - Medidas DAX sobre Producción

## Descripción del proyecto

Este proyecto corresponde a un reto práctico de Power BI centrado en la carga, transformación, modelado y creación de medidas DAX sobre un conjunto de datos de producción.

El objetivo principal es construir un modelo de datos que permita analizar la producción de distintas líneas, plantas, productos y actividades, aplicando medidas básicas, condicionales, porcentuales y comparativas.

El proyecto se ha desarrollado en Power BI Desktop utilizando Power Query para la transformación de datos y DAX para la creación de medidas analíticas.

---

## Objetivos del reto

Los objetivos principales del reto son:

- Cargar los ficheros de producción desde una carpeta.
- Cargar los ficheros maestros de líneas y actividades.
- Cargar el fichero de objetivos.
- Transformar y limpiar los datos desde Power Query.
- Crear claves limpias para relacionar las tablas.
- Construir un modelo de datos con relaciones entre tablas.
- Crear una tabla calendario.
- Crear una tabla específica de medidas.
- Crear medidas DAX básicas.
- Crear campos condicionales.
- Crear medidas porcentuales.
- Crear medidas comparativas temporales.
- Validar las medidas filtrando una planta, varias líneas y varios productos.

---

## Herramientas utilizadas

- Power BI Desktop
- Power Query
- DAX
- Excel
- CSV
- GitHub
- Visual Studio Code

---

## Ficheros utilizados

Los ficheros utilizados en el proyecto son:

```text
202301.csv
202302.csv
202303.csv
202304.csv
202305.csv
Maestro Actividad.csv
Maestro Linea.csv
Objetivos.xlsx
```

Los ficheros mensuales de producción se han cargado desde carpeta para unificarlos en una única tabla de hechos.

---

## Estructura del repositorio

```text
reto-powerbi-medidas-produccion/
│
├── README.md
│
├── powerbi/
│   └── reto-powerbi-medidas-produccion.pbix
│
└── data/
    ├── Producción/
    │   ├── 202301.csv
    │   ├── 202302.csv
    │   ├── 202303.csv
    │   ├── 202304.csv
    │   └── 202305.csv
    │
    ├── Maestros/
    │   ├── Maestro Actividad.csv
    │   └── Maestro Linea.csv
    │
    └── Objetivos/
        └── Objetivos.xlsx
```

---

## Tablas generadas

En Power BI se han generado las siguientes tablas:

| Tabla | Tipo | Descripción |
|---|---|---|
| Producción | Tabla de hechos | Contiene los registros de producción, duración, cantidades, velocidades, productos, líneas y actividades |
| Maestro Linea | Dimensión | Contiene la relación entre líneas de producción y plantas |
| Maestro Actividad | Dimensión | Contiene la clasificación de actividades por categoría y visibilidad |
| Objetivos | Tabla de objetivos | Contiene los objetivos de producción por línea |
| Calendario | Dimensión temporal | Tabla calendario creada para trabajar con análisis temporales |
| Medidas | Tabla auxiliar | Tabla creada para organizar las medidas DAX |

---

## Transformación de datos

### Tabla Producción

La tabla `Producción` se ha generado combinando los ficheros mensuales:

```text
202301.csv
202302.csv
202303.csv
202304.csv
202305.csv
```

Estos ficheros se han cargado mediante el conector de carpeta de Power BI.

Transformaciones realizadas:

- Carga de todos los CSV desde carpeta.
- Combinación de los archivos en una única tabla.
- Eliminación de columnas vacías o sin utilidad.
- Asignación de tipos de datos adecuados.
- Conversión de campos numéricos usando configuración regional española.
- Creación de una columna de fecha a partir de `shiftdate`.
- Creación de una clave limpia para línea de producción.
- Creación de una clave limpia para actividad.
- Revisión de valores nulos.
- Mantenimiento de nulos reales en campos como cantidad, velocidad o actividad para no alterar los cálculos.

Columnas principales de la tabla `Producción`:

| Columna | Descripción |
|---|---|
| Source.Name | Nombre del fichero de origen |
| weeknr | Número de semana |
| shiftdate | Fecha y hora del turno |
| Fecha | Fecha extraída de shiftdate |
| shifttype | Tipo de turno |
| lengthofshift | Duración planificada del turno |
| duration | Tiempo de duración registrado |
| frequency | Frecuencia |
| plannedlabor | Personal planificado |
| actuallabor | Personal real |
| timeid | Identificador temporal |
| productnr | Identificador del producto |
| quantity | Cantidad producida |
| actualspeed | Velocidad real |
| normspeed | Velocidad normal |
| cycleid | Identificador de ciclo |
| Línea | Línea de producción |
| LineaKey | Clave limpia de línea |
| Activity | Actividad registrada |
| ActividadKey | Clave limpia de actividad |

---

### Tratamiento de valores nulos

Durante la revisión de datos se detectaron columnas con valores nulos.

No se sustituyeron todos los nulos por cero, ya que en este caso `null` y `0` no representan lo mismo.

Por ejemplo:

- `quantity = null` indica que no hay cantidad registrada.
- `quantity = 0` indicaría que se registraron cero unidades.
- `actualspeed = null` indica ausencia de dato de velocidad.
- `actualspeed = 0` indicaría velocidad real igual a cero.

Por este motivo, los nulos se han mantenido en campos como:

```text
quantity
actualspeed
normspeed
Activity
```

Esto permite que funciones como `SUM` y `AVERAGE` trabajen correctamente, ya que Power BI ignora los valores nulos en este tipo de cálculos.

Las columnas completamente vacías sí se eliminaron del modelo.

---

## Tabla Maestro Linea

La tabla `Maestro Linea` contiene la relación entre las líneas de producción y las plantas.

Columnas principales:

| Columna | Descripción |
|---|---|
| Línea | Línea de producción |
| Planta | Planta asociada a la línea |
| LineaKey | Clave limpia para relacionar con Producción y Objetivos |

Transformaciones realizadas:

- Carga del fichero `Maestro Linea.csv`.
- Renombrado de columnas.
- Limpieza de textos.
- Creación de la columna `LineaKey`.
- Eliminación de duplicados en la clave de línea.

---

## Tabla Maestro Actividad

La tabla `Maestro Actividad` contiene la clasificación de actividades.

Columnas principales:

| Columna | Descripción |
|---|---|
| Actividad | Nombre o identificador de la actividad |
| Categoria | Categoría de la actividad |
| Visibility | Campo de visibilidad |
| ActividadKey | Clave limpia para relacionar con Producción |

Transformaciones realizadas:

- Carga del fichero `Maestro Actividad.csv`.
- Limpieza de textos.
- Creación de la columna `ActividadKey`.
- Eliminación de duplicados en la clave de actividad.

Esta tabla no contiene información de línea de producción, por lo que no se ha creado ninguna clave relacionada con líneas.

---

## Tabla Objetivos

La tabla `Objetivos` se ha cargado desde el fichero:

```text
Objetivos.xlsx
```

Transformaciones realizadas:

- Carga del archivo Excel.
- Eliminación de filas vacías.
- Eliminación de columnas vacías.
- Renombrado de columnas.
- Asignación de tipos de datos.
- Creación de la columna `LineaKey`.

Columnas finales:

| Columna | Descripción |
|---|---|
| Línea | Línea de producción |
| LineaKey | Clave limpia de línea |
| Objetivo Turno LV | Objetivo por turno de lunes a viernes |
| Objetivo Turno FS | Objetivo por turno de fin de semana |
| Objetivo Semana | Objetivo semanal |
| Objetivo Dia LV | Objetivo diario de lunes a viernes |
| Objetivo Dia FS | Objetivo diario de fin de semana |

---

## Claves creadas para el modelo

Para evitar problemas por diferencias de escritura, tildes o espacios, se crearon claves limpias.

### LineaKey

Creada en:

```text
Producción
Maestro Linea
Objetivos
```

Lógica aplicada en Power Query:

```powerquery
Text.Upper(
    Text.Replace(
        Text.Replace(
            Text.Trim([Línea]),
            "í",
            "i"
        ),
        "Í",
        "I"
    )
)
```

Esto permite unificar valores como:

```text
Línea C
Linea C
línea c
```

en:

```text
LINEA C
```

---

### ActividadKey

Creada en:

```text
Producción
Maestro Actividad
```

Lógica aplicada en Power Query:

```powerquery
Text.Upper(Text.Trim([Activity]))
```

En el caso de la tabla `Maestro Actividad`, la fórmula se aplicó sobre el campo `Actividad`.

---

## Tabla Calendario

Se creó una tabla calendario para poder trabajar con análisis temporales y medidas comparativas.

La tabla calendario se creó mediante DAX a partir de la fecha mínima y máxima de la tabla `Producción`.

```DAX
Calendario =
ADDCOLUMNS(
    CALENDAR(
        MIN('Producción'[Fecha]),
        MAX('Producción'[Fecha])
    ),
    "Año", YEAR([Date]),
    "Mes Número", MONTH([Date]),
    "Mes", FORMAT([Date], "mmmm"),
    "Mes Corto", FORMAT([Date], "mmm"),
    "Año Mes", FORMAT([Date], "YYYY-MM"),
    "Trimestre", "T" & FORMAT([Date], "Q"),
    "Día", DAY([Date]),
    "Día Semana Número", WEEKDAY([Date], 2),
    "Día Semana", FORMAT([Date], "dddd"),
    "Semana Año", WEEKNUM([Date], 2)
)
```

Posteriormente se marcó como tabla de fechas desde Power BI.

Formato aplicado a los campos fecha:

```text
DD/MM/YYYY
```

---

## Modelo de datos

El modelo se ha construido relacionando la tabla de hechos `Producción` con sus tablas de dimensión.

Relaciones principales:

```text
Calendario[Fecha] 1 ─── * Producción[Fecha]

Maestro Linea[LineaKey] 1 ─── * Producción[LineaKey]

Maestro Linea[LineaKey] 1 ─── * Objetivos[LineaKey]

Maestro Actividad[ActividadKey] 1 ─── * Producción[ActividadKey]
```

La dirección de filtro se ha dejado en dirección única desde las dimensiones hacia las tablas de hechos.

Modelo conceptual:

```text
Calendario
    │
    └── Producción
            ▲
            │
Maestro Actividad

Maestro Linea
    │
    ├── Producción
    │
    └── Objetivos
```

---

## Pasos previos antes de crear medidas

Antes de crear las medidas DAX, se realizaron las siguientes acciones:

- Quitar modo resumen de los campos numéricos que no deben agregarse automáticamente.
- Dar formato `DD/MM/YYYY` a los campos de fecha.
- Crear una tabla específica para almacenar medidas.
- Crear una página de validación.
- Filtrar una planta, varias líneas de producción y varios productos para validar las medidas.

Filtros utilizados para validar:

```text
Planta 2
Línea C
Línea D
Producto 209523
Producto 225347
```

---

## Medidas básicas

Se crearon las siguientes medidas básicas:

- Número de productos distintos.
- Número de plantas de producción.
- Número de líneas de producción.
- Unidades totales.
- Velocidad media de funcionamiento.
- Tiempo de ejecución formateado a HH:mm.
- Número de averías.

---

### Número de productos distintos

```DAX
Nº Productos Distintos =
DISTINCTCOUNT('Producción'[productnr])
```

---

### Número de plantas de producción

```DAX
Nº Plantas Producción =
DISTINCTCOUNT('Maestro Linea'[Planta])
```

---

### Número de líneas de producción

```DAX
Nº Líneas Producción =
DISTINCTCOUNT('Maestro Linea'[Línea])
```

---

### Unidades totales

```DAX
Unidades Totales =
COALESCE(
    SUM('Producción'[quantity]),
    0
)
```

---

### Velocidad media de funcionamiento

```DAX
Velocidad Media Funcionamiento =
AVERAGE('Producción'[actualspeed])
```

---

### Tiempo de ejecución en segundos

```DAX
Tiempo Ejecución Segundos =
SUM('Producción'[duration])
```

---

### Tiempo de ejecución formateado a HH:mm

```DAX
Tiempo Ejecución HH:mm =
VAR TotalSegundos = [Tiempo Ejecución Segundos]
VAR Horas = INT(TotalSegundos / 3600)
VAR Minutos = INT(MOD(TotalSegundos, 3600) / 60)
RETURN
FORMAT(Horas, "00") & ":" & FORMAT(Minutos, "00")
```

---

### Número de averías

```DAX
Nº Averías =
CALCULATE(
    COUNTROWS('Producción'),
    'Maestro Actividad'[Categoria] = "Averia"
)
```

En caso de que la categoría aparezca escrita con tilde en el modelo, se puede utilizar:

```DAX
Nº Averías =
CALCULATE(
    COUNTROWS('Producción'),
    'Maestro Actividad'[Categoria] = "Avería"
)
```

---

## Medidas condicionales

Se crearon campos calculados para clasificar registros según condiciones de producción.

### Estado Rendimiento

Este campo indica si la producción se realizó a pleno rendimiento.

Se considera pleno rendimiento cuando:

```text
actualspeed = normspeed
```

Columna calculada:

```DAX
Estado Rendimiento =
VAR VelocidadReal = 'Producción'[actualspeed]
VAR VelocidadNorma = 'Producción'[normspeed]
RETURN
IF(
    ISBLANK(VelocidadReal) || ISBLANK(VelocidadNorma),
    "Sin dato",
    IF(
        VelocidadReal = VelocidadNorma,
        "Pleno rendimiento",
        "No pleno rendimiento"
    )
)
```

Clasificación:

| Condición | Resultado |
|---|---|
| actualspeed = normspeed | Pleno rendimiento |
| actualspeed <> normspeed | No pleno rendimiento |
| actualspeed o normspeed vacío | Sin dato |

---

### Estado Frecuencia

Este campo indica el estado de la frecuencia.

La lógica aplicada es:

```text
frequency < 5 → Normal
frequency >= 5 → Alta
```

Columna calculada:

```DAX
Estado Frecuencia =
VAR Frecuencia = 'Producción'[frequency]
RETURN
IF(
    ISBLANK(Frecuencia),
    "Sin dato",
    IF(
        Frecuencia < 5,
        "Normal",
        "Alta"
    )
)
```

Clasificación:

| Condición | Resultado |
|---|---|
| frequency < 5 | Normal |
| frequency >= 5 | Alta |
| frequency vacío | Sin dato |

---

## Medidas porcentuales

Se crearon medidas porcentuales para analizar el peso del tiempo en diferentes situaciones productivas.

- Calcular el porcentaje de tiempo que se produce a pleno rendimiento.
- Calcular el porcentaje de tiempo que se trabaja en frecuencia alta.
- Calcular el porcentaje de tiempo que están averiadas las líneas de producción.

Para evitar que los registros sin dato alteren los porcentajes, se excluyen del denominador los registros clasificados como `Sin dato` cuando corresponde.

---

### % Tiempo Pleno Rendimiento

```DAX
% Tiempo Pleno Rendimiento =
VAR TiempoPleno =
    CALCULATE(
        [Tiempo Ejecución Segundos],
        'Producción'[Estado Rendimiento] = "Pleno rendimiento"
    )
VAR TiempoValido =
    CALCULATE(
        [Tiempo Ejecución Segundos],
        'Producción'[Estado Rendimiento] <> "Sin dato",
        REMOVEFILTERS('Producción'[Estado Rendimiento])
    )
RETURN
DIVIDE(TiempoPleno, TiempoValido)
```

Esta medida calcula:

```text
Tiempo a pleno rendimiento / Tiempo con dato válido de rendimiento
```

---

### % Tiempo Frecuencia Alta

```DAX
% Tiempo Frecuencia Alta =
VAR TiempoFrecuenciaAlta =
    CALCULATE(
        [Tiempo Ejecución Segundos],
        'Producción'[Estado Frecuencia] = "Alta"
    )
VAR TiempoValido =
    CALCULATE(
        [Tiempo Ejecución Segundos],
        'Producción'[Estado Frecuencia] <> "Sin dato",
        REMOVEFILTERS('Producción'[Estado Frecuencia])
    )
RETURN
DIVIDE(TiempoFrecuenciaAlta, TiempoValido)
```

Esta medida calcula:

```text
Tiempo en frecuencia alta / Tiempo con dato válido de frecuencia
```

---

### % Tiempo Averías

```DAX
% Tiempo Averías =
VAR TiempoAverias =
    CALCULATE(
        [Tiempo Ejecución Segundos],
        'Maestro Actividad'[Categoria] = "Averia"
    )
VAR TiempoTotal =
    CALCULATE(
        [Tiempo Ejecución Segundos],
        REMOVEFILTERS('Maestro Actividad'[Categoria])
    )
RETURN
DIVIDE(TiempoAverias, TiempoTotal)
```

En caso de que la categoría esté escrita con tilde:

```DAX
% Tiempo Averías =
VAR TiempoAverias =
    CALCULATE(
        [Tiempo Ejecución Segundos],
        'Maestro Actividad'[Categoria] = "Avería"
    )
VAR TiempoTotal =
    CALCULATE(
        [Tiempo Ejecución Segundos],
        REMOVEFILTERS('Maestro Actividad'[Categoria])
    )
RETURN
DIVIDE(TiempoAverias, TiempoTotal)
```

Esta medida calcula:

```text
Tiempo en averías / Tiempo total registrado
```

---

## Medidas comparativas

Se crearon medidas para comparar el mes actual frente al mes anterior.

- Calcular las unidades totales del mes anterior.
- Calcular el porcentaje de crecimiento del mes actual frente al mes anterior.

---

### Unidades Totales Mes Anterior

```DAX
Unidades Totales Mes Anterior =
CALCULATE(
    [Unidades Totales],
    DATEADD('Calendario'[Fecha], -1, MONTH)
)
```

---

### % Crecimiento Mes Actual vs Mes Anterior

```DAX
% Crecimiento Mes Actual vs Mes Anterior =
VAR UnidadesMesActual = [Unidades Totales]
VAR UnidadesMesAnterior = [Unidades Totales Mes Anterior]
RETURN
DIVIDE(
    UnidadesMesActual - UnidadesMesAnterior,
    UnidadesMesAnterior
)
```

Esta medida calcula:

```text
(Unidades del mes actual - Unidades del mes anterior) / Unidades del mes anterior
```

---

## Validación de medidas

Para comprobar que las medidas funcionan correctamente, se creó una página de validación en Power BI.

Filtros aplicados:

```text
Planta 2
Línea C
Línea D
Producto 209523
Producto 225347
```

Visuales utilizados para validar:

- Tarjetas con medidas principales.
- Tabla con planta, línea, producto y fecha.
- Tabla con estados de rendimiento y frecuencia.
- Comparativa de unidades actuales frente a mes anterior.
- Porcentajes de tiempo por estado.

Campos utilizados en la validación:

```text
Maestro Linea[Planta]
Maestro Linea[Línea]
Producción[productnr]
Calendario[Fecha]
Producción[Estado Rendimiento]
Producción[Estado Frecuencia]
Maestro Actividad[Categoria]
```

Medidas validadas:

```text
Nº Productos Distintos
Nº Plantas Producción
Nº Líneas Producción
Unidades Totales
Velocidad Media Funcionamiento
Tiempo Ejecución HH:mm
Nº Averías
% Tiempo Pleno Rendimiento
% Tiempo Frecuencia Alta
% Tiempo Averías
Unidades Totales Mes Anterior
% Crecimiento Mes Actual vs Mes Anterior
```

---

## Buenas prácticas aplicadas

Durante el desarrollo del proyecto se han aplicado las siguientes buenas prácticas:

- Separación entre tabla de hechos y tablas de dimensiones.
- Carga de ficheros mensuales desde carpeta.
- Limpieza de columnas innecesarias.
- Asignación correcta de tipos de datos.
- Uso de configuración regional para interpretar decimales correctamente.
- Creación de claves limpias para evitar errores en relaciones.
- Creación de tabla calendario.
- Marcado de tabla calendario como tabla de fechas.
- Creación de una tabla específica para medidas.
- Uso de `DIVIDE` para evitar errores por división entre cero.
- Uso de `VAR` para mejorar la legibilidad de las medidas.
- Conservación de valores nulos cuando representan ausencia real de dato.
- Validación de medidas mediante filtros concretos.
- Organización del proyecto en carpetas.

---

## Resultado final

El resultado final es un modelo de Power BI preparado para analizar datos de producción desde diferentes perspectivas:

- Producción por planta.
- Producción por línea.
- Producción por producto.
- Producción por actividad.
- Producción por fecha.
- Tiempo de ejecución.
- Velocidad media.
- Averías.
- Rendimiento.
- Frecuencia.
- Evolución mensual.

El archivo `.pbix` contiene:

- Datos cargados desde CSV y Excel.
- Transformaciones aplicadas en Power Query.
- Modelo relacional.
- Tabla calendario.
- Tabla de medidas.
- Medidas DAX básicas, condicionales, porcentuales y comparativas.
- Página de validación.

---

## Conclusión

Este reto ha permitido practicar el proceso completo de trabajo en Power BI:

1. Obtención de datos.
2. Transformación y limpieza en Power Query.
3. Modelado de datos.
4. Creación de relaciones.
5. Creación de tabla calendario.
6. Desarrollo de medidas DAX.
7. Validación de resultados.
8. Documentación del proyecto.

El modelo resultante permite analizar el comportamiento productivo de las líneas de producción y sirve como base para construir informes más avanzados en Power BI.

---

## Entrega

La entrega del proyecto se realiza mediante este repositorio de GitHub.

El repositorio incluye:

- Archivo Power BI `.pbix`.
- Ficheros de datos utilizados.
- README con la explicación del proyecto.
- Estructura organizada por carpetas.
