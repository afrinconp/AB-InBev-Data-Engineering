# Facturación SAP | De la extracción a la venta neta en USD

**Andrés Felipe Rincón Prieto** · Prueba técnica de Data Engineer · AB InBev, Grupo Modelo

[Ver el notebook ejecutado](Examen_Data_Engineer.ipynb) · [Preguntas de negocio](#resultados) · [Verificación](#control) · [Modelo](#modelo)

## 1. Descripción

Construí un flujo en Python que transforma siete archivos de SAP en dos dimensiones y una tabla de hechos. La unidad mínima de análisis es una posición de factura. El proceso conserva su importe original, registra cómo contribuye al neto y permite reconstruir la conversión a dólares.

El corte contiene **1.073 posiciones aceptadas en 350 documentos**. Tras descontar las notas de crédito y excluir las anulaciones, el neto asciende a **33.396.229,94 USD**. La organización 2000 aporta el **78,72 %**.

## 2. Contexto y objetivos

El área comercial necesita comparar organizaciones que facturan en BRL, MXN y USD. Para responder cuánto vendió cada una y qué clientes o materiales explican las ventas, resolví tres problemas.

1. Conservar las líneas de ventas históricas aunque el catálogo vigente haya cambiado.
2. Evitar que una traducción o un canal adicional multipliquen el importe de una posición.
3. Aplicar los signos y el tipo de cambio una sola vez y conciliar los importes en moneda original antes de consolidarlos.

### Guía de lectura del notebook

| Sección original | Desarrollo |
|---|---|
| 0. Entorno | Parámetros, carga de los archivos y preservación de Bronze |
| 1. Exploración | Diccionario en inglés, perfiles, ausencias y duplicados |
| 2. Capa Silver | Reglas, auditoría y conciliación |
| 3. Capa Gold | Dimensiones y hecho por posición |
| 4. Enriquecimiento | Consulta HTTP directa, Silver FX y neto en USD |
| 5. Preguntas de negocio | Cinco consultas con sus resultados |
| 6. Exporta y entrega | Once CSV y verificación contra la referencia |
| 7. Reto adicional | Propuesta de Azure Data Factory y diagrama |

## 3. Arquitectura Medallion

| Etapa | Entrada | Resultado | Control principal |
|---|---|---|---|
| Bronze | CSV de SAP y series de Frankfurter | Datos de origen en memoria | Volver a leer los CSV y comparar cada tabla |
| Silver | Copias de trabajo | Siete tablas SAP y una tabla de tasas | Reglas por campo, unicidad, referencias y balance |
| Gold | Silver y calendario de tasas | Dos dimensiones y un hecho enriquecido | Conservar las posiciones y conciliar cada documento |
| Análisis | Tablas Gold | Cinco respuestas en el notebook | Validar conteos, netos y cobertura |

La exposición del código sigue el orden del examen. Primero construyo el hecho en moneda original. Después determino qué tasas necesita y enriquezco el mismo hecho. Los diagnósticos permanecen en memoria.

## 4. Tecnologías

| Herramienta | Uso |
|---|---|
| Python 3.12, Pandas 2.2.3 | Perfilamiento, cruces, fechas, agregaciones y pruebas de igualdad |
| decimal.Decimal | Pesos, cantidades, importes, cotizaciones y redondeo |
| requests, urllib3 | Consultas HTTP, tiempos de espera y reintentos |
| pathlib, zipfile | Rutas y extracción del ZIP de entrada |
| hashlib | Huellas SHA-256 de los CSV exportados |
| IPython | Ejecución secuencial y presentación de resultados |

La propuesta de Azure Data Factory y Databricks está en la sección 7 del notebook. Para ejecutar la solución basta con Python, el extracto SAP y acceso a Frankfurter.

## 5. Estructura del repositorio

| Ruta | Procedencia |
|---|---|
| `README.md` | Guía técnica, resultados y limitaciones |
| `Examen_Data_Engineer.ipynb` | Solución ejecutada con la plantilla del candidato, el diagrama original y consultas HTTP directas |
| `datasets_examen.zip` | Entrada proporcionada por el evaluador |
| `sap_data/` | Siete CSV extraídos o preparados previamente |
| `salida/silver/` | Ocho CSV generados |
| `salida/gold/` | Tres CSV generados |

Antes de publicar el repositorio, revisa los permisos sobre los datos y las salidas visibles del notebook, especialmente identificadores fiscales y nombres de clientes.

## 6. Instalación y ejecución

### Google Colab

1. Abre `Examen_Data_Engineer.ipynb` y utiliza una sesión nueva. Mantén `MONTAR_DRIVE = False` salvo que necesites Drive.
2. Comprueba que el entorno tenga acceso a internet. La sección 4 contacta con Frankfurter en cada ejecución. No necesitas una clave de API ni archivos locales de tasas.
3. Ejecuta todas las celdas. Si falta la entrada, selecciona `datasets_examen.zip` en el cuadro de carga. El ZIP debe contener los siete CSV en la raíz.
4. Comprueba los controles de la sección 6.1 y descarga los archivos individuales de `salida/` antes de cerrar el entorno temporal.

### Jupyter local

Desde una carpeta nueva, coloca el notebook junto al ZIP del examen. Con Python 3.12 puedes crear un entorno aislado e instalar las versiones de referencia.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab "pandas==2.2.3" "numpy==2.3.5" "requests==2.34.2" "ipython==9.19.1"
python -m jupyter lab
```

En PowerShell activa el entorno con `.venv\Scripts\Activate.ps1`. Reinicia el kernel y ejecuta de principio a fin. Si el ZIP está presente se extrae de nuevo. Si falta, se admite un directorio `sap_data` completo. Usa una carpeta independiente por corte para evitar mezclar entradas o conservar exportaciones antiguas.

## 7. Las siete tablas de origen

| Table | Row grain | Source rows |
|---|---|---:|
| MARA | General material record | 124 |
| MAKT | Material description in one language | 191 |
| MARM | Conversion for one material and unit | 253 |
| KNA1 | General customer record | 80 |
| KNVV | Customer, sales organization and distribution channel | 105 |
| VBRK | Billing document header | 350 |
| VBRP | Billing document item | 1,078 |

## 8. Diccionario, claves y relaciones

Definí las claves a partir de los campos disponibles, suponiendo un solo mandante. En KNVV la extracción no incluye la división comercial. Los siguientes campos describen la estructura concreta de esta prueba.

#### MARA | General material data shared across the client.

**Primary Key**  MATNR  
**Foreign Keys**  None within this extract.

| Column | Description |
|---|---|
| `MATNR` | Material identifier, including leading zeros. |
| `MTART` | Material type. |
| `MATKL` | Material group used for classification. |
| `MEINS` | Base unit of measure for inventory. |
| `BRGEW` | Gross weight including packaging. |
| `NTGEW` | Net weight excluding packaging. |
| `GEWEI` | Weight unit for both weight fields. |
| `ERSDA` | Material creation date. |
| `LVORM` | Client-level deletion flag. X marks the material for deletion. |

#### MAKT | Material descriptions by language.

**Primary Key**  MATNR + SPRAS  
**Foreign Keys**  MATNR → MARA.MATNR

| Column | Description |
|---|---|
| `MATNR` | Material whose description is recorded. |
| `SPRAS` | Language code used in the extract. |
| `MAKTX` | Short material description in the specified language. |

#### MARM | Conversion factors from alternative units to the base unit.

**Primary Key**  MATNR + MEINH  
**Foreign Keys**  MATNR → MARA.MATNR

| Column | Description |
|---|---|
| `MATNR` | Material to which the conversion applies. |
| `MEINH` | Alternative unit of measure. |
| `UMREZ` | Numerator of the conversion factor. |
| `UMREN` | Denominator of the conversion factor. Base quantity equals alternative quantity times UMREZ divided by UMREN. |

#### KNA1 | General customer data shared by sales organizations.

**Primary Key**  KUNNR  
**Foreign Keys**  None within this extract.

| Column | Description |
|---|---|
| `KUNNR` | Customer identifier, including leading zeros. |
| `NAME1` | First line of the customer name. |
| `LAND1` | Country code. |
| `ORT01` | City in the customer address. |
| `PSTLZ` | Postal code, retained as text. |
| `STCD1` | First tax identification number. |
| `ERDAT` | Customer master creation date. |
| `LOEVM` | Central deletion flag for the customer. |

#### KNVV | Commercial terms for a customer in a sales organization and distribution channel.

**Primary Key**  KUNNR + VKORG + VTWEG  
**Foreign Keys**  KUNNR → KNA1.KUNNR

| Column | Description |
|---|---|
| `KUNNR` | Customer identifier. |
| `VKORG` | Sales organization code. |
| `VTWEG` | Distribution channel code. |
| `WAERS` | Currency assigned to the customer in this sales area. |
| `KDGRP` | Customer group for commercial classification. |
| `ZTERM` | Payment terms key. |
| `LOEVM` | Deletion flag for this sales area. |

#### VBRK | Billing document headers. Each row represents one document.

**Primary Key**  VBELN  
**Foreign Keys**  KUNAG → KNA1.KUNNR. The pair (KUNAG, VKORG) links to dim_cliente (KUNNR, VKORG) in Gold. It does not identify a KNVV channel.

| Column | Description |
|---|---|
| `VBELN` | Billing document identifier. |
| `FKDAT` | Billing date used for monthly reporting and currency conversion. |
| `KUNAG` | Sold-to customer. |
| `VKORG` | Sales organization responsible for the document. |
| `WAERK` | Document currency. |
| `NETWR` | Net value of the whole document in its original currency. |
| `FKART` | Billing type. F2 identifies an invoice and G2 a credit memo in this extract. |
| `FKSTO` | Cancellation flag. X indicates a cancelled document. |

#### VBRP | Billing items. Each row represents a position within one document.

**Primary Key**  VBELN + POSNR  
**Foreign Keys**  VBELN → VBRK.VBELN. MATNR → MARA.MATNR. Optional lookup (MATNR, VRKME) → MARM (MATNR, MEINH).

| Column | Description |
|---|---|
| `VBELN` | Identifier of the parent billing document. |
| `POSNR` | Item number within the billing document. |
| `MATNR` | Material billed on this line. |
| `FKIMG` | Invoiced quantity in the sales unit. |
| `VRKME` | Sales unit of measure. |
| `NETWR` | Net amount of this line in document currency. |
| `WAERK` | Item currency, checked against the header. |
| `VKORG` | Item sales organization, checked against the header. |

## 9. Exploración y perfilamiento

Reviso muestras, dimensiones, tipos, distribución de categorías, claves y ausencias. `Null` cuenta valores nulos y `Blank` cuenta cadenas vacías o con espacios. `Total Missing` aplica la unión de ambas máscaras. `Non-Null` incluye cadenas vacías. La frecuencia de un código se interpreta según su campo.

Las siete tablas entran sin nulos nativos porque la lectura preserva las cadenas vacías. En Bronze hay 117 vacíos en LVORM, 76 y 105 en LOEVM de KNA1 y KNVV, y 335 en FKSTO. Significan ausencia de marca. Ninguna clave primaria quedó incompleta.

Para duplicados distingo filas involucradas de copias sobrantes. En MARA, ocho registros pertenecen a grupos repetidos y sobran cuatro. En MARM, 50 filas comparten 25 claves con factores incompatibles. Dos filas que comparten una clave pueden tener contenido distinto.

## 10. Problemas de calidad por tabla

| Tabla | Hallazgo | Tratamiento |
|---|---|---|
| MARA | Cuatro copias adicionales y siete materiales con baja | Separar copias y conservar el estado |
| MAKT | 115 materiales con textos y cinco sin traducción | Conservar los cinco en la dimensión activa |
| MARM | 25 conversiones de CS a CS con factor 6, 12 o 24 | Separar las contradictorias y conservar las de factor 1 |
| KNA1 | Cuatro códigos de país en minúsculas y cuatro bajas generales | Convertir el país a mayúsculas y marcar las bajas |
| KNVV | 104 pares facturados ausentes del maestro | Mantenerlos con atributos comerciales desconocidos |
| VBRK | 15 anulaciones y 43 notas de crédito, dos también anuladas | Aplicar primero la prioridad de la anulación en el resultado |
| VBRP | Diez importes con coma decimal y cinco líneas sin cabecera | Normalizar la coma válida y aislar las líneas huérfanas |

## 11. Construcción de Bronze

Uso `leer_sap()` para cargar los CSV UTF-8 con separador de punto y coma. El tipo texto mantiene los ceros de MATNR, KUNNR y POSNR. Preservo el índice para reconstruir cada decisión y vuelvo a leer los CSV durante la auditoría.

```python
for tabla in TABLAS:
    pd.testing.assert_frame_equal(bronze[tabla], leer_sap(tabla))
```

El diccionario `bronze` queda intacto. Las máscaras de perfilamiento trabajan sobre vistas auxiliares.

## 12. Construcción de Silver

`construir_silver()` recorre los maestros antes que sus dependientes. Aplico cuatro pasos en cada tabla.

1. Aparto las copias idénticas posteriores a la primera. Comparo filas crudas antes de normalizar.
2. En `preparar()` recorto espacios exteriores, normalizo los códigos definidos en CODIGOS y acepto en VBRP una coma decimal con una o dos cifras finales. Conservo la escritura interior de nombres y textos.
3. En `evaluar()` combino reglas de campo y referencias. Valido los factores positivos de MARM, la existencia del cliente en KNA1 para KNVV y la cabecera, organización y moneda de cada posición. Compruebo la unicidad entre las candidatas restantes.
4. En `tipar()` convierto ERSDA, ERDAT y FKDAT desde AAAAMMDD a fechas. Uso Int64 anulable para UMREZ y UMREN, y Decimal para BRGEW, NTGEW, FKIMG y NETWR. Los pesos opcionales ausentes quedan como pd.NA. Los identificadores siguen siendo texto.

Las cuatro banderas derivadas se calculan sobre las filas válidas.

| Campo | Cálculo | Uso |
|---|---|---|
| BAJA_MATERIAL | LVORM igual a X | Selección del catálogo activo |
| BAJA_CLIENTE | LOEVM igual a X en KNA1 o KNVV | Distinguir la baja según el nivel de origen |
| ANULADA | FKSTO igual a X | Neutralizar el documento |
| NOTA_CREDITO | FKART igual a G2 | Identificar importes que reducen ventas |

## 13. Duplicados, bajas y cuarentena

Si quedan varias versiones válidas para una misma clave, las envío a cuarentena. El CSV carece de una fecha de actualización que permita determinar la versión más reciente. Las bajas mantienen la información necesaria para explicar operaciones pasadas.

| Objeto | Contenido |
|---|---|
| `redundantes` | Copias exactas con su índice de Bronze |
| `quarantine` | Filas originales rechazadas y columna MOTIVO con todas las reglas incumplidas |
| `advertencias` | Máscaras de avisos por índice. Un aviso por sí solo permite continuar |
| `cambios` | Tabla, índice, campo, valor original y valor normalizado |

Compruebo que los índices de Silver, las copias y la cuarentena sean disjuntos y cubran Bronze. Las normalizaciones cuentan celdas y no se restan del volumen de entrada.

## 14. Construcción de Gold

### Producto

Excluyo siete materiales con baja y selecciono una descripción por material con prioridad ES, EN y PT. Para otros idiomas desempato por código. `SIN_DESCRIPCION` refleja la ausencia de MAKTX después del cruce. Hay 113 materiales activos, cinco sin descripción.

### Cliente

Tomo la unión de los pares de KNVV y los registrados en VBRK. De los 181 pares facturados, 77 están en KNVV y 104 solo en facturas. Hay otros 28 exclusivos de KNVV. La unión produce 209 pares únicos.

| Campo | Regla y propósito |
|---|---|
| BAJA_AREA | Renombro la marca de KNVV para distinguirla de BAJA_CLIENTE de KNA1 |
| SIN_KNVV | El par falta en el maestro comercial. WAERS, ZTERM y BAJA_AREA quedan ausentes |
| SIN_KNA1 | El cliente no aparece en el maestro general. Ningún par de este corte presenta esa brecha |

### Hecho de facturación

Conservo cada posición de VBRP aceptada y renombro KUNAG como KUNNR. La cabecera aporta la fecha y el estado. Su importe solo interviene en controles.

| Campo | Regla y propósito |
|---|---|
| IMPORTE_ORIGINAL | NETWR de la posición antes de aplicar el signo |
| SIGNO | F2 suma, G2 resta y cualquier anulación vale cero |
| IMPORTE_NETO | IMPORTE_ORIGINAL multiplicado por SIGNO |
| SIN_PRODUCTO_ACTIVO | MATNR ausente en la dimensión vigente. Preserva 58 líneas históricas |
| SIN_KNVV y SIN_KNA1 | Indicadores comerciales trasladados desde la dimensión sin duplicar posiciones |

## 15. Grano y cardinalidad

| Objeto | Una fila representa | Clave | Filas |
|---|---|---|---:|
| dim_producto | Material activo | MATNR | 113 |
| dim_cliente | Cliente en una organización | KUNNR + VKORG | 209 |
| fact_facturacion | Posición de documento | VBELN + POSNR | 1.073 |

Una posición puede no tener material activo. La dimensión de clientes cubre todos los pares del hecho, incluso los que carecen de información en KNVV. La correspondencia lógica con una dimensión no exige copiar todos sus atributos al hecho.

## 16. Por qué utilicé estos cruces

| Cruce | Estrategia | Riesgo controlado |
|---|---|---|
| MARA con MAKT | Izquierdo 1:1 después de elegir idioma | Repetir productos o perderlos por falta de descripción |
| Pares con KNVV | Izquierdo 1:1 tras comparar canales | Asignar condiciones comerciales contradictorias |
| Pares con KNA1 | Izquierdo m:1 | Multiplicar al cliente por sus distintas organizaciones |
| VBRP con VBRK | Izquierdo m:1 por VBELN, WAERK y VKORG | Facturar líneas sin respaldo o asociar otra moneda |
| Hecho con clientes | Izquierdo m:1 por KUNNR y VKORG | Multiplicar ventas si solo se usa KUNNR |
| Cabeceras con detalle agregado | Externo completo 1:1 | Ocultar documentos presentes en un solo origen |
| Posiciones con tasas resueltas | Izquierdo m:1 por fecha y moneda | Duplicar una línea con varias fechas de cotización |

`validate` controla la unicidad. Para verificar que la contraparte existe, utilizo el indicador del cruce o diferencias de conjuntos. Si dos canales difieren en moneda, condición de pago o estado, el proceso se detiene antes de elegir una versión arbitraria.

## 17. Integración con Frankfurter

El proveedor de referencia es el Banco Central Europeo, seleccionado mediante `providers=ECB`. La consulta usa la fecha de factura y la moneda del documento. No sustituyo WAERK por la moneda del maestro comercial.

| Configuración | Valor |
|---|---|
| Recurso | `https://api.frankfurter.dev/v2/rates` |
| Base y cotizaciones | USD frente a BRL y MXN |
| Periodos inclusivos | 29/12/2022 a 28/12/2023 y 29/12/2023 a 01/12/2024 |
| Control de volumen | Intervalos consecutivos de hasta 365 días y selección de monedas |
| Tiempo de conexión y lectura | 8 y 30 segundos |
| Reintentos | Hasta tres, con espera progresiva para 429, 500, 502, 503 y 504 |

En cada ejecución escribo las fechas de facturación en los parámetros de la petición y solicito las tasas publicadas para esos días. Consultar la API hoy no significa usar la cotización de hoy. Solo transmito los límites del periodo, los códigos de moneda y el proveedor.

```python
respuesta = sesion.get(URL_FX, params=params, timeout=(8, 30))
respuesta.raise_for_status()
bloque = respuesta.json(parse_float=Decimal)
```

En la ejecución entregada recibí 512 y 474 registros respectivamente. Las 986 observaciones proceden de la API. Las otras 105 filas de Silver FX representan la identidad USD. El CSV de tasas es una salida del proceso y nunca se usa como entrada.

Compruebo que la respuesta sea una lista no vacía con date, base, quote y rate. Valido moneda base, cobertura, fechas, tasas positivas y unicidad de fecha y moneda. Si falla la conexión después de los reintentos o llega una respuesta inválida, detengo el cálculo para evitar publicar un neto parcial.

## 18. Conversión, fines de semana y festivos

Construyo un calendario con los pares FKDAT y WAERK realmente facturados. Para cada uno uso `merge_asof` hacia atrás, agrupado por moneda, con siete días de tolerancia. Amplío el inicio de la consulta siete días para cubrir la primera factura. El periodo de tolerancia es una decisión del ejercicio.

| Campo | Construcción |
|---|---|
| FECHA_TASA | Última fecha de cotización menor o igual a FKDAT |
| TASA_POR_USD | Unidades de moneda de origen por dólar. Para USD vale uno |
| FUENTE | Frankfurter / ECB o Identidad USD según procedencia |
| DIAS_TASA | Días naturales entre FKDAT y FECHA_TASA |
| IMPORTE_NETO_USD | IMPORTE_NETO dividido por TASA_POR_USD |

Silver FX contiene 493 tasas BRL, 493 MXN y 105 fechas de identidad USD. Las 1.073 posiciones obtuvieron tasa y 209 utilizaron una fecha anterior. Sin tasa válida, el cálculo se detiene. Redondeo los importes agregados con `Decimal.quantize` a centavos.

<a id="resultados"></a>

## 19. Preguntas de negocio

### 19.1 ¿Cuánto se facturó por organización y mes?

Excluí las 38 posiciones anuladas. Las 1.035 posiciones restantes corresponden a 335 documentos. MES combina año y mes de FKDAT, DOCUMENTOS cuenta identificadores únicos y POSICIONES cuenta filas. El DataFrame `local` conserva el detalle por moneda. La tabla siguiente presenta `mensual` en USD.

| Mes | 1000 | 2000 | 3000 |
| --- | --- | --- | --- |
| 2023-01 | 55.536,78 | 721.658,05 | 190.560,56 |
| 2023-02 | 24.394,11 | 121.718,63 | 206.757,28 |
| 2023-03 | 94.619,43 | 496.736,07 | 160.060,35 |
| 2023-04 | -17.544,49 | 291.393,71 | 877.290,68 |
| 2023-05 | 99.801,20 | 697.376,85 | 159.746,12 |
| 2023-06 | 152.631,07 | 1.165.228,98 | 398.971,80 |
| 2023-07 | 88.479,67 | 2.474.226,72 | 248.081,34 |
| 2023-08 | 32.240,86 | 1.716.192,04 | 417.093,50 |
| 2023-09 | 76.769,49 | 902.719,27 | 161.709,41 |
| 2023-10 | 42.855,10 | 3.891.674,89 | 114.985,71 |
| 2023-11 | 22.239,79 | 917.028,80 | 342.374,50 |
| 2023-12 | 135.857,61 | 728.867,87 | 148.907,81 |
| 2024-01 | 45.422,98 | 1.133.804,78 | 589.862,59 |
| 2024-02 | 106.243,77 | 679.511,04 | 169.433,39 |
| 2024-03 | 36.998,79 | 518.427,24 | 107.368,90 |
| 2024-04 | 33.347,91 | 322.480,71 | 69.219,74 |
| 2024-05 | 98.973,42 | -57.432,04 | 13.133,53 |
| 2024-06 | 37.784,28 | 1.085.283,04 | 59.465,79 |
| 2024-07 | 28.915,50 | 2.800.292,26 | 240.352,41 |
| 2024-08 | 37.090,18 | 842.880,21 | 156.710,40 |
| 2024-09 | 108.170,90 | 2.878.924,50 | 259.076,61 |
| 2024-10 | 51.498,10 | 317.568,49 | 201.625,58 |
| 2024-11 | 27.833,22 | 1.643.928,90 | 391.539,71 |
| 2024-12 | 1.251,56 | Sin movimientos | Sin movimientos |

El mayor neto mensual corresponde a la organización 2000 en octubre de 2023. En mayo de 2024 su neto fue negativo porque las notas de crédito superaron las facturas vigentes. El corte termina el 1 de diciembre de 2024 y ese mes es parcial. «Sin movimientos» indica ausencia de posiciones vigentes.

### 19.2 ¿Qué productos y clientes lideran por importe neto?

Agrupé 120 identificadores de material y 78 de cliente con movimientos vigentes. Ordené el neto sin redondear en orden descendente, resolví empates por identificador ascendente y asigné PUESTO al seleccionar diez. Un nombre repetido puede corresponder a identificadores distintos.

#### Productos

| Puesto | MATNR | Descripción | Baja | USD |
| --- | --- | --- | --- | --- |
| 1 | `000000000000100036` | Levadura Cultivo | Sí | 1.071.074,61 |
| 2 | `000000000000100067` | Botella Vidrio 355ml | No | 930.336,67 |
| 3 | `000000000000100061` | Etiqueta Frontal | No | 927.204,78 |
| 4 | `000000000000100024` | Caja 24 Botellas | No | 914.813,40 |
| 5 | `000000000000100108` | Cerveza Clara 355ml | No | 838.106,67 |
| 6 | `000000000000100006` | Cerveza Sin Alcohol | No | 763.148,73 |
| 7 | `000000000000100065` | Levadura Cultivo | No | 671.725,34 |
| 8 | `000000000000100095` | Lúpulo Importado | Sí | 645.770,64 |
| 9 | `000000000000100099` | Six Pack Lata | No | 634.618,99 |
| 10 | `000000000000100096` | Tapa Corona | No | 634.092,62 |

El material 100036 lidera el histórico pese a su baja. Para mostrar el nombre de los productos ausentes del catálogo activo consulté el texto español de MAKT después de sumar los importes. La baja afecta la oferta vigente, por lo que conviene revisar disponibilidad antes de planear una promoción.

#### Clientes

| Puesto | KUNNR | Cliente | País | USD |
| --- | --- | --- | --- | --- |
| 1 | `0000050040` | `Super del Norte` | MX | 1.882.672,80 |
| 2 | `0000050010` | `Super  del  Norte` | BR | 1.771.125,76 |
| 3 | `0000050071` | `Tienda del Valle` | MX | 1.236.427,21 |
| 4 | `0000050057` | `Mayoreo y Asociados` | MX | 1.200.897,05 |
| 5 | `0000050002` | `Distribuidora Internacional` | US | 1.122.885,47 |
| 6 | `0000050001` | `Distribuidora Premium` | MX | 1.099.992,56 |
| 7 | `0000050026` | `Comercializadora SA de CV` | US | 1.003.475,96 |
| 8 | `0000050059` | `Abarrotes Global` | MX | 978.836,97 |
| 9 | `0000050045` | `Abarrotes del Norte` | MX | 920.717,74 |
| 10 | `0000050050` | `Central Express` | MX | 860.581,70 |

Consolidé las organizaciones por KUNNR y comprobé la unicidad de nombre y país antes de añadirlos. Los dos primeros clientes tienen nombres muy similares y países distintos. El análisis por nombre habría introducido un riesgo de identificación.

### 19.3 ¿Qué facturas presentan inconsistencias?

Comparé el importe de cabecera con la suma de posiciones por VBELN y WAERK antes de modificar signos. El cruce externo sobre Bronze incluye todos los documentos, también los descartados posteriormente.

| Documento | Moneda | Posiciones | Suma de líneas | Cabecera | Estado |
|---|---|---:|---:|---|---|
| 9999999 | MXN | 5 | 500,00 | Ausente | Sin cabecera |

De 351 claves de documento y moneda en origen, 350 concilian. Hay **cero diferencias de importe entre documentos con ambas partes** y un documento sin cabecera. La diferencia en este último caso es indeterminada. Las cinco líneas permanecen en cuarentena. Silver tiene 350 documentos y cero inconsistencias pendientes.

### 19.4 ¿Cuántas filas entraron y cuáles se excluyeron?

| Tabla | Bronze | Copias | Cuarentena | Silver | Excluidas | Motivo | Ajustes de texto |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MARA | 124 | 4 | 0 | 120 | 4 | Copia exacta | 0 |
| MAKT | 191 | 0 | 0 | 191 | 0 | Sin exclusiones | 0 |
| MARM | 253 | 0 | 25 | 228 | 25 | Conversión de la unidad base distinta de 1 | 0 |
| KNA1 | 80 | 0 | 0 | 80 | 0 | Sin exclusiones | 4 |
| KNVV | 105 | 0 | 0 | 105 | 0 | Sin exclusiones | 0 |
| VBRK | 350 | 0 | 0 | 350 | 0 | Sin exclusiones | 0 |
| VBRP | 1078 | 0 | 5 | 1073 | 5 | Documento sin cabecera VBRK | 10 |

La ecuación de control es **2.181 = 2.147 + 4 + 30**. Las cuatro copias se excluyen por redundancia. Los demás rechazos requieren revisión del maestro de conversiones o recuperación de la cabecera. Las 14 correcciones de texto afectan cuatro países y diez importes.

### 19.5 ¿Qué participación tiene cada organización en el neto en USD?

Dividí la facturación neta convertida de cada organización entre la suma de todas las posiciones vigentes en USD y multipliqué por cien. El denominador es **33.396.229,94 USD** al presentar el resultado con dos decimales.

| Organización | Neto en USD | Participación |
| --- | --- | --- |
| 2000 | 26.290.491,01 | 78,72 % |
| 3000 | 5.684.327,71 | 17,02 % |
| 1000 | 1.421.411,22 | 4,26 % |

La organización 2000 concentra más de tres cuartas partes del neto. Priorizaría allí una revisión de exposición a los principales clientes. El resultado mide facturación, sin información de costos o rentabilidad.

<a id="control"></a>

## 20. Validación de calidad y equivalencia

Ejecuté todas las celdas en orden en un proceso nuevo de IPython y una carpeta vacía con el ZIP de entrada. Las dos consultas HTTP se realizaron directamente contra Frankfurter. Contrasté los resultados con los de la solución anterior usando el mismo extracto SAP. Las tasas, las fechas aplicadas y los importes coincidieron, sin ajustes manuales.

Comparé los DataFrames y Series accesibles desde las variables del original, incluidos diccionarios de reportes, usando igualdad exacta. Algunas variables son alias del mismo objeto. Los 155 objetos comparados incluyen resultados intermedios y finales.

```python
pd.testing.assert_frame_equal(original, refactorizado, check_exact=True, check_dtype=True)
pd.testing.assert_series_equal(serie_original, serie_nueva, check_exact=True)
```

| Prueba | Referencia | Consulta directa |
|---|---:|---:|
| Filas SAP de entrada | 2.181 | 2.181 |
| Filas SAP aceptadas | 2.147 | 2.147 |
| Copias / cuarentena / ajustes | 4 / 30 / 14 | 4 / 30 / 14 |
| Reglas del EDA aplicadas a Silver | 133 | 133 |
| Filas con errores / avisos en la reevaluación | 0 / 0 | 0 / 0 |
| Productos / pares cliente y organización | 113 / 209 | 113 / 209 |
| Filas de tasas | 1.091 | 1.091 |
| Posiciones del hecho / vigentes | 1.073 / 1.035 | 1.073 / 1.035 |
| Combinaciones de mes y organización | 70 | 70 |
| Puestos de productos / clientes | 10 / 10 | 10 / 10 |
| Facturación neta USD | 33.396.229,94 | 33.396.229,94 |

Los 11 CSV finales coincidieron byte por byte. La sección 6.1 vuelve a comparar sus huellas SHA-256 con las obtenidas sobre la referencia. Los cambios en codificación, versiones o finales de línea pueden alterar una huella. Las comparaciones de DataFrames se hicieron durante la refactorización y no requieren distribuir una segunda copia del código original.

**Dos empates en la vista descriptiva.** La primera solución mostraba 20230816 en VBRK.FKDAT y 9000129 en VBRP.VBELN. En la prueba local Pandas eligió 20240114 y 9000200. Hay ocho fechas con frecuencia tres y 65 documentos con frecuencia cinco. El notebook verifica que ambos valores originales son modas válidas y muestra las dos selecciones. Los cálculos posteriores no usan la fila top. El orden de presentación de un conjunto también puede variar.

**Cobertura referencial.** Cinco materiales carecen de texto, 186 cabeceras corresponden a 104 pares ausentes de KNVV y 485 posiciones no tienen conversión en MARM. Ninguna cabecera carece de cliente ni hay posiciones Silver sin material en MARA. Las brechas se cuentan por separado de las reglas individuales.

## 21. Conciliación financiera

El primer control compara los totales originales sin aplicar el signo comercial. El segundo contrasta el neto por documento con una reconstrucción independiente a partir de la cabecera. Los 350 documentos incluyen 307 F2 y 43 G2. Entre los anulados hay 13 F2 y dos G2.

| Moneda | Documentos | Cabeceras originales | Suma de posiciones | Neto firmado en moneda original |
|---|---:|---:|---:|---:|
| BRL | 128 | 38.788.198,30 | 38.788.198,30 | 29.109.215,15 |
| MXN | 109 | 32.771.236,08 | 32.771.236,08 | 25.312.768,04 |
| USD | 113 | 34.529.558,81 | 34.529.558,81 | 26.290.491,01 |

Para consolidar empleo las tasas de cada fecha. Convertir un total del periodo con una sola tasa produciría un resultado distinto. Las sumas mensuales se concilian antes de redondear cada grupo.

## 22. Orquestación propuesta en Azure Data Factory

Programaría el pipeline a las 06:00 de Bogotá para el corte anterior. Parametrizaría fecha, rutas, entorno, lista de tablas y moneda objetivo. Azure Data Lake Storage Gen2 mantendría las entradas inmutables y carpetas de trabajo por fecha e identificador de ejecución.

1. Con Validation, ForEach y Copy Data comprobaría la llegada de los siete CSV y los copiaría a Bronze.
2. Desde ADF ejecutaría notebooks de Azure Databricks en paralelo para materiales, clientes y facturación. Dentro de cada rama respetaría las dependencias MARA antes de MAKT y MARM, KNA1 antes de KNVV y VBRK antes de VBRP.
3. Después de validar Silver ejecutaría en paralelo las dos dimensiones y la extracción de tasas. Cada tarea intercambiaría rutas del lote, evitando depender de variables en memoria de otro notebook.
4. Construiría el hecho y comprobaría claves, conciliación, cobertura de tasas y archivos esperados. Solo tras aprobar el lote actualizaría la referencia al corte publicado. Un reintento debe reemplazar el mismo corte y evitar anexar duplicados.
5. Guardaría secretos en Key Vault y enviaría fallos de ejecución a Azure Monitor. Ante un error crítico mantendría disponible el último lote correcto. Power BI leería exclusivamente los datos publicados.

<a id="modelo"></a>

## 23. Diagramas

### Flujo propuesto en Azure

```mermaid
flowchart TD
    A["ADF · carga diaria"] --> B["ADLS · Bronze"]
    B --> C["Databricks · materiales"]
    B --> D["Databricks · clientes"]
    B --> E["Databricks · facturación"]
    C --> F["Control de Silver"]
    D --> F
    E --> F
    F --> G["Dimensiones"]
    F --> H["Frankfurter · Silver FX"]
    F --> I["Posiciones y cabeceras"]
    G --> J["Hecho en USD"]
    H --> J
    I --> J
    J --> K{"¿Lote válido?"}
    K -->|Sí| L["Publicar en ADLS"]
    K -->|No| M["Azure Monitor"]
    L --> N["Power BI"]
```

### Modelo dimensional

```mermaid
erDiagram
    dim_producto |o..o{ fact_facturacion : "MATNR"
    dim_cliente ||..o{ fact_facturacion : "KUNNR y VKORG"
    dim_producto {
        string MATNR PK
        string MAKTX
        string MEINS
        boolean SIN_DESCRIPCION
    }
    dim_cliente {
        string KUNNR PK
        string VKORG PK
        string LAND1
        string WAERS
        string ZTERM
    }
    fact_facturacion {
        string VBELN PK
        string POSNR PK
        string KUNNR FK
        string VKORG FK
        string MATNR
        date FKDAT
        string WAERK
        decimal IMPORTE_NETO
        decimal IMPORTE_NETO_USD
    }
```

La relación con producto es opcional desde la posición. MATNR se conserva incluso si el material está dado de baja. La unión con cliente requiere las dos columnas de la clave.

## 24. Exportaciones

Los archivos se escriben con encabezado, coma, UTF-8 y sin índice. No se generan archivos ZIP, JSON, reportes adicionales ni copias de los resultados en la raíz de salida.

| Ruta | Filas | Columnas | Contenido |
| --- | --- | --- | --- |
| `silver/silver_MARA.csv` | 120 | 10 | Materiales |
| `silver/silver_MAKT.csv` | 191 | 3 | Traducciones |
| `silver/silver_MARM.csv` | 228 | 4 | Unidades y factores |
| `silver/silver_KNA1.csv` | 80 | 9 | Clientes generales |
| `silver/silver_KNVV.csv` | 105 | 8 | Áreas por canal |
| `silver/silver_VBRK.csv` | 350 | 10 | Cabeceras originales |
| `silver/silver_VBRP.csv` | 1073 | 8 | Posiciones válidas |
| `silver/silver_fx.csv` | 1091 | 4 | Cotizaciones e identidad USD |
| `gold/gold_dim_producto.csv` | 113 | 13 | Catálogo activo |
| `gold/gold_dim_cliente.csv` | 209 | 11 | Pares comerciales |
| `gold/gold_fact_facturacion.csv` | 1073 | 22 | Facturación enriquecida |

Para comprobar las claves al volver a abrir un CSV, comienza con `pd.read_csv(ruta, dtype="string", keep_default_na=False)`. Los CSV no conservan tipos de Pandas. Antes de calcular, convierte fechas y números de acuerdo con las reglas de la sección 12. El identificador de posición 000010 debe conservar sus seis dígitos.

## 25. Supuestos, límites y mejoras

- El proveedor puede revisar sus series históricas. Si en otro corte cambian los resultados, compara primero las filas de Silver FX por fecha y moneda, después las fechas utilizadas por las posiciones y finalmente el importe en USD. Una diferencia de huella por sí sola no identifica la causa.
- La prueba se ejecutó en un proceso limpio de IPython. La interfaz de carga de Google Colab y el montaje opcional de Drive requieren una sesión de ese servicio y no se probaron en esa plataforma.
- El perfil usa los códigos y longitudes de este extracto. Antes de ampliar a otros mandantes revisaría sus catálogos, reglas de clase documental y divisiones comerciales.
- Las conversiones MARM ausentes impiden expresar todas las cantidades en una unidad común. La métrica monetaria no requiere esa conversión. Mantengo separados NT30 y 0030 mientras no exista un catálogo que confirme su equivalencia.
- El notebook detiene la construcción de Gold si Silver no concilia. Si en otro corte hay descuadres, el informe posterior de la sección 5 podría no ejecutarse. Como mejora propondría persistir ese diagnóstico antes de detener el flujo. La lógica original se conserva.
- Los controles con assert requieren Python sin optimización. Para producción convendría formalizar las reglas críticas como excepciones explícitas y registrar el lote. La publicación por corte es una propuesta de Azure. La exportación local escribe en rutas fijas.

## 26. Conclusiones

El corte permite analizar la facturación de 335 documentos vigentes y comparar organizaciones en USD. Los controles separan los 500 MXN sin cabecera y conservan las operaciones de materiales dados de baja. Priorizaría recuperar la cabecera 9999999 y revisar las áreas comerciales que faltan en KNVV antes de segmentar por condiciones de pago.

## 27. Referencias

- Diego Ramírez. *Examen práctico Data Engineer, AB InBev · Grupo Modelo*. Enunciado, glosario y siete archivos del examen.
- Diccionario SAP consultado en la solución original. [MARA](https://leanx.eu/sap/table/mara/), [MAKT](https://leanx.eu/sap/table/makt/), [MARM](https://leanx.eu/sap/table/marm/), [KNA1](https://leanx.eu/sap/table/kna1/), [KNVV](https://leanx.eu/sap/table/knvv/), [VBRK](https://leanx.eu/sap/table/vbrk/) y [VBRP](https://leanx.eu/sap/table/vbrp/).
- [Frankfurter v2](https://frankfurter.dev/) y [series del proveedor ECB](https://api.frankfurter.dev/v2/providers/ecb/rates).
- Pandas. [Cruce temporal](https://pandas.pydata.org/docs/reference/api/pandas.merge_asof.html), [validación de cruces](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.merge.html) e [igualdad de tablas](https://pandas.pydata.org/docs/reference/api/pandas.testing.assert_frame_equal.html).
- Microsoft Learn. [Actividad de notebooks en Databricks](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-databricks-notebook) y [validación de archivos en Data Factory](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-validation-activity).
