# Reglas de Validacion

## 1. Proposito

Este documento define la primera version del catalogo funcional de reglas para el motor de validacion AFP-SUCC.

Cada regla debe tener un identificador estable para que el equipo tecnico pueda implementarla, probarla y reportarla sin reinterpretar el requerimiento.

Fuente principal:

1. `docs/02-requerimientos.md`
2. `docs/03-diccionario-datos.md`
3. Excel originales ubicados en `schemas/originales/`

## 2. Convenciones

| Campo | Descripcion |
| --- | --- |
| ID | Identificador unico de la regla. |
| Tipo | Categoria funcional de validacion. |
| Archivo | Archivo o grupo de archivos al que aplica. |
| Regla | Descripcion funcional verificable. |
| Severidad | Critica, Error, Advertencia o Informativa. |
| Estado | Vigente, Pendiente de confirmacion o Futuro. |
| Fuente | Documento o evidencia de origen. |

## 3. Severidades

| Severidad | Definicion |
| --- | --- |
| Critica | Rechaza el archivo completo o impide clasificarlo. |
| Error | Invalida un registro, campo o relacion. |
| Advertencia | Requiere revision funcional, pero no necesariamente bloquea. |
| Informativa | Registra contexto o resultado de apoyo. |

## 4. Tipos de reglas

| Tipo | Descripcion |
| --- | --- |
| Nomenclatura | Valida nombre, codigo, fecha, periodo, extension o contenedor. |
| Estructural | Valida cantidad, orden, largo, posiciones y existencia de campos. |
| Formato | Valida tipo de dato, largo, fecha, periodo, monto y rellenos. |
| Campo | Valida obligatoriedad o contenido de un campo especifico. |
| Catalogo | Valida pertenencia a listas de valores permitidos. |
| Consistencia | Valida relaciones dentro del archivo o entre archivos del lote. |
| Trazabilidad | Valida registro de ejecucion, resultado y evidencia. |

## 5. Reglas generales

| ID | Tipo | Archivo | Regla | Severidad | Estado | Fuente |
| --- | --- | --- | --- | --- | --- | --- |
| REGLA-001 | Nomenclatura | Todos | El archivo recibido debe coincidir con un patron de nombre conocido. | Critica | Vigente | RF-NOM-001 |
| REGLA-002 | Nomenclatura | Todos | La fecha incluida en el nombre debe tener formato `AAAAMMDD` cuando el patron la exija. | Critica | Vigente | RF-NOM-003 |
| REGLA-003 | Nomenclatura | Todos | El codigo de AFP/institucion presente en el nombre debe validarse contra catalogo cuando exista equivalencia clara. | Error | Pendiente de confirmacion | RF-NOM-002 |
| REGLA-004 | Estructural | Todos | El archivo debe contener la cantidad de campos esperada por su esquema. | Critica | Vigente | RF-EST-001 |
| REGLA-005 | Estructural | Todos | El orden de los campos debe coincidir con el orden definido por el esquema. | Critica | Vigente | RF-EST-002 |
| REGLA-006 | Estructural | Todos | Si el archivo contiene encabezados, los nombres de campos deben coincidir con el esquema esperado. | Error | Pendiente de confirmacion | RF-EST-003 |
| REGLA-007 | Formato | Todos | Los campos numericos definidos como `9(...)` o `Numerico` deben contener solo digitos. | Error | Vigente | RF-FOR-001 |
| REGLA-008 | Formato | Todos | Los campos texto definidos como `X(...)`, `Char` o `Texto` deben respetar el largo definido. | Error | Vigente | RF-FOR-002 |
| REGLA-009 | Formato | Todos | Los campos fecha deben respetar el formato indicado por el esquema. | Error | Vigente | RF-FOR-004 |
| REGLA-010 | Formato | Todos | Los campos periodo deben respetar formato `AAAAMM` cuando el esquema lo indique. | Error | Vigente | RF-FOR-005 |
| REGLA-011 | Campo | Todos | Todo campo obligatorio debe venir informado. | Error | Vigente | RF-OBL-001 |
| REGLA-012 | Campo | Todos | Todo campo obligatorio condicional debe evaluarse segun su condicion documentada. | Error | Pendiente de confirmacion | RF-OBL-002 |
| REGLA-013 | Catalogo | Todos | Los codigos definidos por catalogos deben existir en el catalogo correspondiente. | Error | Vigente | RF-CAT-001, RF-CAT-002, RF-CAT-003 |
| REGLA-014 | Trazabilidad | Todos | Toda ejecucion debe registrar archivo, tipo detectado, reglas aplicadas y resultado. | Error | Vigente | RF-TRZ-001 a RF-TRZ-006 |
| REGLA-015 | Trazabilidad | Todos | Las reglas no evaluadas por ambiguedad deben reportarse como pendientes. | Advertencia | Vigente | RF-013, RF-REP-004 |

## 6. Reglas de nomenclatura por archivo

| ID | Tipo | Archivo | Regla | Severidad | Estado | Fuente |
| --- | --- | --- | --- | --- | --- | --- |
| REGLA-016 | Nomenclatura | REME | El nombre debe coincidir con `REME_(CODAFP)_AAAAMMDD`. | Critica | Vigente | Diccionario, RF-REME-001 |
| REGLA-017 | Nomenclatura | REMED | El nombre debe coincidir con `REMED_(CODAFP)_AAAAMMDD`. | Critica | Vigente | Diccionario, RF-REMED-001 |
| REGLA-018 | Nomenclatura | PAGO | El nombre debe coincidir con `PAGO_AFP_AAAAMMDD`. | Critica | Vigente | Diccionario, RF-PAGO-001 |
| REGLA-019 | Nomenclatura | PAGODET | El nombre debe coincidir con `PAGODET_AFP_AAAAMMDD`. | Critica | Vigente | Diccionario, RF-PAGO-002 |
| REGLA-020 | Nomenclatura | REBAJA | El nombre debe coincidir con `REBAJA_AFP_AAAAMMDD`. | Critica | Vigente | Diccionario, RF-REB-001 |
| REGLA-021 | Nomenclatura | REBAJADET | El nombre debe coincidir con `REBAJADET_AFP_AAAAMMDD`. | Critica | Vigente | Diccionario, RF-REB-002 |
| REGLA-022 | Nomenclatura | DEMO | El nombre debe coincidir con `DEMO_AFP(cod_afp)_AAAAMMDD`. | Critica | Vigente | Diccionario, RF-DEMO-001 |
| REGLA-023 | Nomenclatura | ACLARADOSMP | El nombre debe coincidir con `ACLARADOSMP_CODIGOAFP-IPS_AAAAMMDD`. | Critica | Vigente | Diccionario, RF-MP-001 |
| REGLA-024 | Nomenclatura | REGULARIZADOSMP | El nombre debe coincidir con `REGULARIZADOSMP_CODIGOAFP-IPS_AAAAMMDD`. | Critica | Vigente | Diccionario, RF-MP-002 |
| REGLA-025 | Nomenclatura | MDF | La nomenclatura debe cumplir las reglas de la hoja `Val-Esctruc`. | Critica | Pendiente de confirmacion | RF-MDF-001 |

## 7. Reglas REME - Deudas Empleador

| ID | Tipo | Archivo | Regla | Severidad | Estado | Fuente |
| --- | --- | --- | --- | --- | --- | --- |
| REGLA-026 | Campo | REME | `Folio unico de la Planilla de Deuda de la Institucion (ID_DEUDA)` debe ser obligatorio. | Error | Vigente | Diccionario |
| REGLA-027 | Campo | REME | `Tipo de Registro de Deudas` debe ser obligatorio y numerico de largo 2. | Error | Vigente | Diccionario |
| REGLA-028 | Catalogo | REME | `Tipo de Registro de Deudas` debe existir en catalogo de tipos de deuda. | Error | Vigente | Diccionario |
| REGLA-029 | Campo | REME | `Codigo Institucion` debe ser obligatorio y numerico de largo 4. | Error | Vigente | Diccionario |
| REGLA-030 | Catalogo | REME | `Codigo Institucion` debe existir en catalogo AFP-IPS-AFC cuando exista equivalencia confirmada. | Error | Pendiente de confirmacion | Diccionario |
| REGLA-031 | Campo | REME | `RUT Empleador` debe ser obligatorio y numerico de largo 8. | Error | Vigente | Diccionario |
| REGLA-032 | Campo | REME | `Digito Verificador RUT Empleador` debe ser obligatorio. | Error | Vigente | Diccionario |
| REGLA-033 | Campo | REME | RUT y digito verificador del empleador deben cumplir Modulo 11. | Error | Vigente | Diccionario |
| REGLA-034 | Campo | REME | `Nombre o Razon Social del Empleador` debe ser obligatorio. | Error | Vigente | Diccionario |
| REGLA-035 | Campo | REME | `Periodo Devengado` debe ser obligatorio y formato `AAAAMM`. | Error | Vigente | Diccionario |
| REGLA-036 | Campo | REME | `Total Monto nominal de la cotizacion adeudada` debe ser obligatorio, numerico y mayor o igual a cero. | Error | Pendiente de confirmacion | Diccionario |
| REGLA-037 | Campo | REME | `Numero de Trabajadores Informados en el detalle de deudas` debe ser obligatorio y numerico. | Error | Vigente | Diccionario |
| REGLA-038 | Formato | REME | Filler numerico debe completarse con ceros. | Error | Vigente | Diccionario |
| REGLA-039 | Formato | REME | Filler texto debe completarse con espacios. | Error | Vigente | Diccionario |

## 8. Reglas REMED - Deudas Detalle

| ID | Tipo | Archivo | Regla | Severidad | Estado | Fuente |
| --- | --- | --- | --- | --- | --- | --- |
| REGLA-040 | Campo | REMED | `Folio unico de la Planilla de Deuda de la Institucion (ID_DEUDA)` debe ser obligatorio. | Error | Vigente | Diccionario |
| REGLA-041 | Campo | REMED | `Codigo Institucion` debe ser obligatorio y numerico de largo 4. | Error | Vigente | Diccionario |
| REGLA-042 | Campo | REMED | `RUT Afiliado` debe ser obligatorio y numerico de largo 8. | Error | Vigente | Diccionario |
| REGLA-043 | Campo | REMED | `Digito Verificador RUT Afiliado` debe ser obligatorio. | Error | Vigente | Diccionario |
| REGLA-044 | Campo | REMED | RUT y digito verificador del afiliado deben cumplir Modulo 11. | Error | Vigente | Diccionario |
| REGLA-045 | Campo | REMED | `Apellido Paterno Afiliado` y `Nombres Afiliado` deben ser obligatorios. | Error | Vigente | Diccionario |
| REGLA-046 | Catalogo | REMED | `Tipo Producto (codigo Rubro)` debe existir en catalogo de rubro. | Error | Vigente | Diccionario |
| REGLA-047 | Campo | REMED | `Monto Nominal Adeudado` debe ser obligatorio y numerico. | Error | Vigente | Diccionario |
| REGLA-048 | Campo | REMED | `Indicador de Afiliado Fallecido` debe ser obligatorio y corresponder a valores documentados. | Error | Vigente | Diccionario |
| REGLA-049 | Formato | REMED | Filler numerico debe completarse con ceros y filler texto con espacios. | Error | Vigente | Diccionario |

## 9. Reglas PAGO / PAGODET

| ID | Tipo | Archivo | Regla | Severidad | Estado | Fuente |
| --- | --- | --- | --- | --- | --- | --- |
| REGLA-050 | Campo | PAGO | `Tipo Registro` debe ser obligatorio y valor `1` para registro empleador. | Error | Vigente | Diccionario |
| REGLA-051 | Campo | PAGO | `Numero ID_DEUDA (AFP)` debe ser obligatorio y numerico de largo 12. | Error | Vigente | Diccionario |
| REGLA-052 | Campo | PAGO | `Codigo de identificacion de AFP` debe ser obligatorio y numerico de largo 4. | Error | Vigente | Diccionario |
| REGLA-053 | Catalogo | PAGO | `Codigo de identificacion de AFP` debe existir en catalogo AFP-IPS-AFC cuando exista equivalencia confirmada. | Error | Pendiente de confirmacion | Diccionario |
| REGLA-054 | Campo | PAGO | `Tipo Rebaja` debe ser obligatorio y corresponder a valores documentados. | Error | Vigente | Diccionario |
| REGLA-055 | Campo | PAGO | `Numero de Folio Pago PreviRed o manual` es obligatorio cuando `TIPO_REBAJA` sea `01` o `03`. | Error | Vigente | Diccionario |
| REGLA-056 | Campo | PAGO | `PER_COTIZA` debe ser obligatorio y formato `AAAAMM`. | Error | Vigente | Diccionario |
| REGLA-057 | Campo | PAGO | `Fecha de la operacion` y `Fecha de la Acreditacion` son obligatorias cuando `TIPO_REBAJA` sea `01` o `03`. | Error | Vigente | Diccionario |
| REGLA-058 | Campo | PAGO | `Tipo de deuda` debe ser obligatorio. | Error | Vigente | Diccionario |
| REGLA-059 | Catalogo | PAGO | `Tipo de deuda` debe existir en catalogo de tipos de deuda. | Error | Vigente | Diccionario |
| REGLA-060 | Campo | PAGO | `Numero trabajadores Empresa` debe ser obligatorio y numerico. | Error | Vigente | Diccionario |
| REGLA-061 | Campo | PAGO | `Monto Nominal Pagado` debe ser obligatorio y numerico mayor o igual a cero. | Error | Vigente | Diccionario |
| REGLA-062 | Campo | PAGODET | `Tipo Registro` debe ser obligatorio y valor `3` para registro detalle trabajador. | Error | Vigente | Diccionario |
| REGLA-063 | Campo | PAGODET | `Numero ID_DEUDA (AFP)`, RUT/DV trabajador y nombres del trabajador deben ser obligatorios. | Error | Vigente | Diccionario |
| REGLA-064 | Catalogo | PAGODET | `Rubro` debe existir en catalogo de rubro. | Error | Vigente | Diccionario |
| REGLA-065 | Campo | PAGODET | `Monto Nominal Pagado` y `Monto por reajuste, Intereses y Recargo por trabajador` deben ser numericos mayor o igual a cero. | Error | Vigente | Diccionario |
| REGLA-066 | Campo | PAGODET | `Tipo de Pago` debe ser obligatorio y corresponder a valores documentados. | Error | Vigente | Diccionario |

## 10. Reglas REBAJA / REBAJADET

| ID | Tipo | Archivo | Regla | Severidad | Estado | Fuente |
| --- | --- | --- | --- | --- | --- | --- |
| REGLA-067 | Campo | REBAJA | La cabecera REBAJA debe aplicar la misma estructura base documentada para registro empleador de pago/rebaja. | Error | Pendiente de confirmacion | Diccionario |
| REGLA-068 | Campo | REBAJA | Campos condicionados por `Tipo Rebaja` deben evaluarse segun valores `01`, `02` y `03`. | Error | Pendiente de confirmacion | Diccionario |
| REGLA-069 | Campo | REBAJADET | El detalle REBAJADET debe aplicar la misma estructura base documentada para registro detalle trabajador de pago/rebaja. | Error | Pendiente de confirmacion | Diccionario |
| REGLA-070 | Consistencia | REBAJA/REBAJADET | Todo registro detalle debe referenciar una cabecera por `Numero ID_DEUDA (AFP)` dentro del lote. | Error | Vigente | RF-REL-004 |

## 11. Reglas DEMO - Datos Demograficos

| ID | Tipo | Archivo | Regla | Severidad | Estado | Fuente |
| --- | --- | --- | --- | --- | --- | --- |
| REGLA-071 | Campo | DEMO | `RUT Empleador`, DV y razon social deben ser obligatorios. | Error | Vigente | Diccionario |
| REGLA-072 | Campo | DEMO | RUT y DV del empleador deben cumplir Modulo 11. | Error | Vigente | Diccionario |
| REGLA-073 | Campo | DEMO | Correo, domicilio, comuna, region y fecha de contacto principal deben ser obligatorios. | Error | Vigente | Diccionario |
| REGLA-074 | Campo | DEMO | Telefono fijo principal es obligatorio si no se informa telefono celular principal. | Error | Vigente | Diccionario |
| REGLA-075 | Campo | DEMO | Telefono celular principal es obligatorio si no se informa telefono fijo principal. | Error | Vigente | Diccionario |
| REGLA-076 | Formato | DEMO | Fechas de generacion de contacto deben respetar formato `YYYYMMDD` o el equivalente confirmado. | Error | Pendiente de confirmacion | Diccionario |

## 12. Reglas MDF - Maestro de Fondos

| ID | Tipo | Archivo | Regla | Severidad | Estado | Fuente |
| --- | --- | --- | --- | --- | --- | --- |
| REGLA-077 | Nomenclatura | MDF | El archivo MDF debe cumplir estructura de nombre, periodo, codigo AFP, extension y correlativo definidos en `Val-Esctruc`. | Critica | Pendiente de confirmacion | Diccionario |
| REGLA-078 | Campo | MDF | `Rut Afiliado` debe ser obligatorio, numerico y mayor que cero. | Error | Vigente | Diccionario |
| REGLA-079 | Campo | MDF | `Digito Verificador Rut Afiliado` debe ser obligatorio y validar Modulo 11. | Error | Vigente | Diccionario |
| REGLA-080 | Catalogo | MDF | Indicadores de cuentas personales deben corresponder a valores definidos en el esquema MDF. | Error | Vigente | Diccionario |
| REGLA-081 | Formato | MDF | Deben aplicarse las validaciones de formato documentadas en hoja `Val-Format`. | Error | Vigente | Diccionario |

## 13. Reglas MP - Aclarados, Regularizados y Rebajas

| ID | Tipo | Archivo | Regla | Severidad | Estado | Fuente |
| --- | --- | --- | --- | --- | --- | --- |
| REGLA-082 | Campo | ACLARADOSMP | `Tipo Registro` debe ser `A`. | Error | Vigente | Diccionario |
| REGLA-083 | Campo | REGULARIZADOSMP | `Tipo Registro` debe ser `R`. | Error | Vigente | Diccionario |
| REGLA-084 | Campo | MP Rebajas | `Tipo Registro` debe ser `B`. | Error | Pendiente de confirmacion | Diccionario |
| REGLA-085 | Estructural | MP | Cada campo debe respetar largo `L` y posiciones `Ini`/`Fin`. | Critica | Vigente | RF-MP-004 |
| REGLA-086 | Campo | MP | Codigo institucion/IIPP debe ser numerico de largo 4. | Error | Vigente | Diccionario |
| REGLA-087 | Campo | MP | RUT/DV empleador y RUT/DV afiliado deben validar Modulo 11 cuando esten presentes. | Error | Vigente | Diccionario |
| REGLA-088 | Catalogo | MP | `Tipo Producto` debe validarse contra catalogo de rubro/tipo producto cuando exista equivalencia confirmada. | Error | Pendiente de confirmacion | Diccionario |
| REGLA-089 | Formato | MP | `Periodo Devengado`, `Fecha de Pago`, `Fecha Inicio` y `Fecha Termino` deben respetar formato `AAAAMMDD` o permitir `00000000` solo cuando el esquema lo indique. | Error | Vigente | Diccionario |
| REGLA-090 | Campo | MP | Montos y remuneracion imponible deben ser numericos sin decimales. | Error | Vigente | Diccionario |
| REGLA-091 | Campo | MP | Causal de aclaracion, regularizacion o rebaja debe ser numerica de largo 2. | Error | Vigente | Diccionario |

## 14. Reglas de consistencia entre archivos

| ID | Tipo | Archivo | Regla | Severidad | Estado | Fuente |
| --- | --- | --- | --- | --- | --- | --- |
| REGLA-092 | Consistencia | REME/REMED | Todo registro REMED debe poder asociarse a un registro REME por `ID_DEUDA` y codigo institucion cuando ambos archivos esten en el lote. | Error | Vigente | RF-REL-001 |
| REGLA-093 | Consistencia | REME/REMED | El numero de trabajadores informado en REME debe coincidir con la cantidad de trabajadores del detalle REMED asociado. | Error | Pendiente de confirmacion | RF-REL-002 |
| REGLA-094 | Consistencia | REME/REMED | La suma de monto nominal adeudado del detalle REMED debe coincidir con el total informado en REME. | Error | Pendiente de confirmacion | RF-REME-005, RF-REMED-005 |
| REGLA-095 | Consistencia | PAGO/PAGODET | Todo registro PAGODET debe asociarse a una cabecera PAGO por `Numero ID_DEUDA (AFP)` cuando ambos archivos esten en el lote. | Error | Vigente | RF-REL-003 |
| REGLA-096 | Consistencia | PAGO/PAGODET | La suma de montos del detalle PAGODET debe coincidir con montos informados en PAGO cuando la regla sea confirmada. | Error | Pendiente de confirmacion | RF-PAGO-006 |
| REGLA-097 | Consistencia | REBAJA/REBAJADET | Todo registro REBAJADET debe asociarse a una cabecera REBAJA por `Numero ID_DEUDA (AFP)` cuando ambos archivos esten en el lote. | Error | Vigente | RF-REL-004 |
| REGLA-098 | Consistencia | REBAJA/REBAJADET | La suma de montos del detalle REBAJADET debe coincidir con montos informados en REBAJA cuando la regla sea confirmada. | Error | Pendiente de confirmacion | RF-REB-004 |

## 15. Reglas de reportes

| ID | Tipo | Archivo | Regla | Severidad | Estado | Fuente |
| --- | --- | --- | --- | --- | --- | --- |
| REGLA-099 | Trazabilidad | Todos | El reporte debe incluir resumen por ejecucion: archivos procesados, errores, advertencias y resultado general. | Error | Vigente | RF-REP-001 |
| REGLA-100 | Trazabilidad | Todos | El detalle de errores debe incluir archivo, tipo, regla incumplida, severidad y descripcion. | Error | Vigente | RF-REP-002 |
| REGLA-101 | Trazabilidad | Todos | Cuando aplique, el detalle debe incluir numero de registro, campo, valor recibido y valor esperado. | Error | Vigente | RF-REP-003 |
| REGLA-102 | Trazabilidad | Todos | Las reglas no evaluadas deben informarse con motivo y accion requerida. | Advertencia | Vigente | RF-REP-004 |

## 16. Reglas pendientes de definicion funcional

| ID | Tema | Motivo |
| --- | --- | --- |
| PEND-001 | Version vigente MP | Existen esquemas MP separados y esquema consolidado. |
| PEND-002 | Esquema Pago/Rebajas | El archivo fuente indica propuesta; falta confirmar si es definitivo. |
| PEND-003 | Formato real de entrada | Falta confirmar si cada archivo real sera TXT, CSV, XLSX, comprimido u otro. |
| PEND-004 | Codigo institucion / AFP / IIPP / COD_ADM | Falta normalizar equivalencias funcionales. |
| PEND-005 | Rechazo por registro o archivo | Falta definir si determinados errores invalidan archivo completo o solo registro. |
| PEND-006 | Sumas cabecera-detalle | Falta confirmar obligatoriedad y tolerancias. |

## 17. Criterios para pasar una regla a implementacion

1. Debe tener ID estable.
2. Debe indicar archivo o grupo de archivos.
3. Debe indicar severidad.
4. Debe tener fuente documental.
5. Debe tener estado `Vigente`.
6. Debe poder expresarse como condicion verificable.
7. Debe tener al menos un caso de prueba esperado.
