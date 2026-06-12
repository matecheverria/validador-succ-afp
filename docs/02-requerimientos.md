# Requerimientos Funcionales AFP-SUCC

## 1. Objetivo

Definir los requerimientos funcionales iniciales para una plataforma de validacion de archivos intercambiados entre AFP/IPS/AFC y SUCC.

El sistema debe recibir archivos, identificar su tipo, validar su estructura y contenido segun los esquemas disponibles, detectar inconsistencias entre archivos relacionados y generar reportes de errores trazables.

Fuente principal: `docs/03-diccionario-datos.md`, generado a partir de los Excel ubicados en `schemas/originales/`.

## 2. Alcance funcional inicial

El alcance inicial considera los siguientes tipos de archivos detectados en los esquemas:

| Codigo / tipo | Nombre esperado o patron | Descripcion funcional |
| --- | --- | --- |
| REME | `REME_(CODAFP)_AAAAMMDD` | Deudas a nivel empleador. |
| REMED | `REMED_(CODAFP)_AAAAMMDD` | Detalle de trabajadores asociados a deudas. |
| PAGO | `PAGO_AFP_AAAAMMDD` | Registro cabecera de pagos. |
| PAGODET | `PAGODET_AFP_AAAAMMDD` | Detalle trabajador de pagos. |
| REBAJA | `REBAJA_AFP_AAAAMMDD` | Registro cabecera de rebajas. |
| REBAJADET | `REBAJADET_AFP_AAAAMMDD` | Detalle trabajador de rebajas. |
| DEMO | `DEMO_AFP(cod_afp)_AAAAMMDD` | Datos demograficos/contactabilidad de empleadores. |
| MDF | MDF, segun reglas de nomenclatura del Excel MDF | Maestro de fondos por afiliado y cuentas personales. |
| ACLARADOSMP | `ACLARADOSMP_CODIGOAFP-IPS_AAAAMMDD` | Movimientos previsionales aclarados. |
| REGULARIZADOSMP | `REGULARIZADOSMP_CODIGOAFP-IPS_AAAAMMDD` | Movimientos previsionales regularizados. |
| MP Rebajas | Pendiente de confirmar | Rebajas MP desde SUCC a instituciones AFP/IPS. |

## 3. Fuera de alcance inicial

1. Desarrollo de interfaz grafica definitiva.
2. Integraciones SFTP, correo o APIs externas.
3. Persistencia productiva en base de datos.
4. Correccion automatica de archivos enviados por AFP/IPS/AFC.
5. Reglas legales o normativas no presentes en los esquemas originales.
6. Validaciones que dependan de catalogos externos no incluidos en los Excel.

## 4. Actores

| Actor | Rol esperado |
| --- | --- |
| Usuario validador | Carga archivos, ejecuta validaciones y revisa reportes. |
| Administrador funcional | Mantiene catalogos, confirma reglas ambiguas y versiona esquemas. |
| AFP / IPS / AFC | Entidad origen de archivos de deuda, pagos, rebajas, MDF y MP segun corresponda. |
| SUCC | Entidad receptora o emisora segun el flujo definido por cada archivo. |
| Equipo tecnico | Implementa, mantiene y monitorea el validador. |

## 5. Flujo funcional general

1. El usuario incorpora uno o mas archivos al proceso de validacion.
2. El sistema registra la solicitud de validacion.
3. El sistema identifica el tipo de archivo por nombre/patron.
4. El sistema selecciona el esquema esperado.
5. El sistema valida estructura del archivo.
6. El sistema valida formato, obligatoriedad y reglas de contenido.
7. El sistema valida relaciones entre archivos cuando el lote incluya archivos dependientes.
8. El sistema genera un resultado de validacion.
9. El sistema entrega un reporte de errores, advertencias y resumen.
10. El sistema deja trazabilidad de la ejecucion.

## 6. Requerimientos funcionales generales

| ID | Requerimiento | Prioridad |
| --- | --- | --- |
| RF-001 | El sistema debe permitir validar uno o mas archivos en una misma ejecucion. | Alta |
| RF-002 | El sistema debe identificar automaticamente el tipo de archivo segun su nombre. | Alta |
| RF-003 | El sistema debe rechazar archivos cuyo nombre no coincida con ningun patron conocido. | Alta |
| RF-004 | El sistema debe asociar cada archivo reconocido con su esquema correspondiente. | Alta |
| RF-005 | El sistema debe validar estructura de columnas/campos segun el esquema detectado. | Alta |
| RF-006 | El sistema debe validar tipos, largos y formatos de los campos. | Alta |
| RF-007 | El sistema debe validar campos obligatorios y obligatorios condicionales. | Alta |
| RF-008 | El sistema debe validar codigos contra catalogos detectados en los esquemas. | Alta |
| RF-009 | El sistema debe generar reporte de errores por archivo, registro y campo cuando aplique. | Alta |
| RF-010 | El sistema debe distinguir errores bloqueantes de advertencias. | Media |
| RF-011 | El sistema debe registrar fecha/hora, archivo, resultado y version de esquema usada. | Alta |
| RF-012 | El sistema debe permitir consultar el resumen de una validacion ejecutada. | Media |
| RF-013 | El sistema debe conservar evidencia de reglas no evaluadas por falta de definicion. | Media |

## 7. Requerimientos por identificacion de archivo

| ID | Requerimiento | Criterio de aceptacion |
| --- | --- | --- |
| RF-NOM-001 | Validar que el nombre del archivo corresponda a un patron conocido. | Un archivo `REME_(CODAFP)_AAAAMMDD` se clasifica como REME; un nombre desconocido se informa como error. |
| RF-NOM-002 | Validar codigo de AFP/institucion cuando el patron lo incluya. | El codigo extraido debe poder contrastarse con los catalogos AFP-IPS-AFC disponibles cuando exista equivalencia clara. |
| RF-NOM-003 | Validar fecha incluida en el nombre. | La fecha debe tener formato `AAAAMMDD` cuando el patron lo indique. |
| RF-NOM-004 | Validar periodo/correlativo de MDF segun reglas explicitas del esquema MDF. | El archivo MDF debe cumplir la estructura de nombre indicada en `Val-Esctruc`. |

## 8. Requerimientos por estructura

| ID | Requerimiento | Archivos aplicables |
| --- | --- | --- |
| RF-EST-001 | Validar cantidad de campos esperados. | REME, REMED, PAGO, PAGODET, REBAJA, REBAJADET, DEMO, MDF, MP. |
| RF-EST-002 | Validar orden de campos segun posicion definida. | REME, REMED, DEMO, MDF, MP. |
| RF-EST-003 | Validar nombres de campos cuando el formato de entrada permita encabezados. | Todos los archivos con encabezados o plantillas tabulares. |
| RF-EST-004 | Validar largo total de registro cuando el esquema lo indique. | REME, REMED y archivos de largo fijo MP. |
| RF-EST-005 | Validar posiciones `Ini` y `Fin` para archivos MP de largo fijo. | ACLARADOSMP, REGULARIZADOSMP, MP Rebajas. |
| RF-EST-006 | Validar extension o contenedor indicado por el esquema. | MDF, especialmente reglas `.rar`, `.txt` y equivalencia entre nombres. |

## 9. Requerimientos por tipo de dato y formato

| ID | Requerimiento | Ejemplos detectados |
| --- | --- | --- |
| RF-FOR-001 | Validar campos numericos definidos como `9(...)`, `Numerico` o equivalente. | RUT, codigos, montos, periodos, fechas numericas. |
| RF-FOR-002 | Validar campos texto definidos como `X(...)`, `Char` o `Texto`. | DV, nombres, razon social, direcciones, correos. |
| RF-FOR-003 | Validar largos maximos o exactos segun el esquema. | `9(08)`, `X(100)`, largo MP `L`. |
| RF-FOR-004 | Validar fechas en formato `AAAAMMDD` o `YYYYMMDD` segun el campo. | Fecha de generacion, fecha de pago, fecha inicio/termino. |
| RF-FOR-005 | Validar periodos en formato `AAAAMM`. | `PER_COTIZA`, periodo devengado REME cuando aplique. |
| RF-FOR-006 | Validar montos sin decimales cuando el esquema lo indique. | Montos nominales, remuneracion imponible, reajustes, intereses, recargos. |

## 10. Requerimientos por obligatoriedad

| ID | Requerimiento | Criterio de aceptacion |
| --- | --- | --- |
| RF-OBL-001 | Validar que todo campo marcado como obligatorio tenga valor. | Si un campo obligatorio esta vacio, se registra error de campo obligatorio. |
| RF-OBL-002 | Validar obligatoriedad condicional segun reglas detectadas. | Si se cumple la condicion y el campo esta vacio, se registra error condicional. |
| RF-OBL-003 | Permitir que campos opcionales vengan vacios. | Un campo opcional vacio no debe generar error bloqueante. |
| RF-OBL-004 | Informar reglas condicionales ambiguas como pendientes de definicion si no pueden evaluarse. | La ejecucion debe indicar regla no evaluada o advertencia funcional. |

## 11. Requerimientos por catalogos

| ID | Catalogo | Uso funcional |
| --- | --- | --- |
| RF-CAT-001 | Codigos AFP-IPS-AFC | Validar codigos de institucion, AFP, IPS, AFC, SUCC o FAPP cuando correspondan. |
| RF-CAT-002 | Tipos de deuda | Validar tipo de registro de deuda y clasificacion del proceso de cobranza. |
| RF-CAT-003 | Rubro / tipo producto | Validar productos previsionales asociados a deuda, pago, rebaja o MP. |
| RF-CAT-004 | Indicadores de cuentas personales MDF | Validar indicadores declarados en el Maestro de Fondos. |
| RF-CAT-005 | Catalogos embebidos en valores de campos | Validar valores cerrados definidos dentro de campos, como tipo registro, tipo pago, tipo planilla o tipo pagador. |

## 12. Requerimientos por archivo

### REME - Deudas Empleador

| ID | Requerimiento |
| --- | --- |
| RF-REME-001 | Validar nombre `REME_(CODAFP)_AAAAMMDD`. |
| RF-REME-002 | Validar campos de deuda a nivel empleador segun posiciones del esquema. |
| RF-REME-003 | Validar `ID_DEUDA`, codigo institucion, RUT/DV empleador y periodo devengado como datos centrales. |
| RF-REME-004 | Validar datos de representante legal y contacto segun obligatoriedad condicional indicada. |
| RF-REME-005 | Validar total de monto nominal adeudado y numero de trabajadores informados. |
| RF-REME-006 | Validar fillers numericos/texto segun lo indicado por el esquema. |

### REMED - Deudas Detalle

| ID | Requerimiento |
| --- | --- |
| RF-REMED-001 | Validar nombre `REMED_(CODAFP)_AAAAMMDD`. |
| RF-REMED-002 | Validar detalle de trabajadores asociado a deuda. |
| RF-REMED-003 | Validar `ID_DEUDA`, codigo institucion, RUT/DV afiliado y datos identificatorios del afiliado. |
| RF-REMED-004 | Validar tipo producto contra catalogo de rubro cuando aplique. |
| RF-REMED-005 | Validar monto nominal adeudado y remuneracion imponible segun reglas del esquema. |
| RF-REMED-006 | Validar consistencia de REMED con REME cuando ambos archivos se encuentren en el lote. |

### PAGO y PAGODET

| ID | Requerimiento |
| --- | --- |
| RF-PAGO-001 | Validar nombre de archivo `PAGO_AFP_AAAAMMDD`. |
| RF-PAGO-002 | Validar nombre de archivo `PAGODET_AFP_AAAAMMDD`. |
| RF-PAGO-003 | Validar registro empleador como cabecera de pago. |
| RF-PAGO-004 | Validar detalle trabajador asociado a la cabecera por `Numero ID_DEUDA (AFP)`. |
| RF-PAGO-005 | Validar tipo rebaja/tipo pago/tipo planilla segun valores definidos en el esquema. |
| RF-PAGO-006 | Validar montos de cabecera contra sumas del detalle cuando la regla este confirmada. |

### REBAJA y REBAJADET

| ID | Requerimiento |
| --- | --- |
| RF-REB-001 | Validar nombre de archivo `REBAJA_AFP_AAAAMMDD`. |
| RF-REB-002 | Validar nombre de archivo `REBAJADET_AFP_AAAAMMDD`. |
| RF-REB-003 | Validar cabecera de rebaja con los mismos campos base definidos para pagos/rebajas. |
| RF-REB-004 | Validar detalle trabajador asociado por `Numero ID_DEUDA (AFP)`. |
| RF-REB-005 | Validar condiciones especiales segun `Tipo Rebaja`. |
| RF-REB-006 | Validar que los campos no aplicables a rebaja administrativa sean tratados segun definicion funcional pendiente. |

### DEMO - Datos Demograficos

| ID | Requerimiento |
| --- | --- |
| RF-DEMO-001 | Validar nombre `DEMO_AFP(cod_afp)_AAAAMMDD`. |
| RF-DEMO-002 | Validar RUT/DV empleador, razon social y datos de contacto principal. |
| RF-DEMO-003 | Validar pares telefono fijo/celular segun regla condicional indicada. |
| RF-DEMO-004 | Validar fechas de generacion de contacto en formato `YYYYMMDD` o equivalente definido. |
| RF-DEMO-005 | Permitir contactos adicionales cuando esten definidos como opcionales. |

### MDF - Maestro de Fondos

| ID | Requerimiento |
| --- | --- |
| RF-MDF-001 | Validar nomenclatura del archivo MDF segun hoja `Val-Esctruc`. |
| RF-MDF-002 | Validar estructura de campos `Rut Afiliado`, `Digito Verificador Rut Afiliado` e indicadores de cuentas personales. |
| RF-MDF-003 | Validar indicadores de cuentas personales contra los valores definidos en el esquema. |
| RF-MDF-004 | Validar reglas de formato explicitas en hoja `Val-Format`. |
| RF-MDF-005 | Validar extension/contenedor y consistencia de nombre de archivo comprimido/texto cuando aplique. |

### MP - Aclarados, Regularizados y Rebajas

| ID | Requerimiento |
| --- | --- |
| RF-MP-001 | Validar nombre `ACLARADOSMP_CODIGOAFP-IPS_AAAAMMDD` para aclarados. |
| RF-MP-002 | Validar nombre `REGULARIZADOSMP_CODIGOAFP-IPS_AAAAMMDD` para regularizados. |
| RF-MP-003 | Validar tipo de registro esperado: `A` para aclaracion, `R` para regularizacion y `B` para rebajas MP cuando corresponda. |
| RF-MP-004 | Validar largo fijo usando columnas `L`, `Ini` y `Fin`. |
| RF-MP-005 | Validar datos de empleador y afiliado presentes en estructuras MP. |
| RF-MP-006 | Validar tipo producto, periodo devengado, montos y causales segun la estructura aplicable. |
| RF-MP-007 | Confirmar version vigente entre esquemas MP separados y esquema consolidado antes de implementar reglas definitivas. |

## 13. Requerimientos de relacion entre archivos

| ID | Requerimiento | Relacion |
| --- | --- | --- |
| RF-REL-001 | Validar que los registros REMED referencien deudas REME existentes cuando ambos archivos esten presentes. | REME -> REMED por `ID_DEUDA` y codigo institucion. |
| RF-REL-002 | Validar que el numero de trabajadores informado en REME sea consistente con el detalle REMED cuando ambos archivos esten presentes. | REME -> REMED. |
| RF-REL-003 | Validar que PAGODET se relacione con PAGO por `Numero ID_DEUDA (AFP)`. | PAGO -> PAGODET. |
| RF-REL-004 | Validar que REBAJADET se relacione con REBAJA por `Numero ID_DEUDA (AFP)`. | REBAJA -> REBAJADET. |
| RF-REL-005 | Validar que codigos de institucion y AFP existan en catalogos disponibles. | Archivos operacionales -> catalogos AFP-IPS-AFC. |
| RF-REL-006 | Validar que rubro/tipo producto exista en catalogo disponible. | REMED, PAGODET, REBAJADET, MP -> rubro/tipo producto. |

## 14. Requerimientos de salida y reportes

| ID | Requerimiento | Contenido minimo |
| --- | --- | --- |
| RF-REP-001 | Generar resumen de validacion por ejecucion. | Fecha, archivos procesados, resultado general, cantidad de errores y advertencias. |
| RF-REP-002 | Generar detalle de errores por archivo. | Archivo, tipo detectado, regla incumplida, severidad y descripcion. |
| RF-REP-003 | Generar detalle de errores por registro cuando aplique. | Numero de linea/registro, campo, valor recibido y valor esperado. |
| RF-REP-004 | Informar reglas no evaluadas. | Regla, motivo y accion requerida. |
| RF-REP-005 | Exportar resultados en un formato legible para revision funcional. | Markdown, CSV, Excel o JSON, a definir tecnicamente. |

## 15. Severidad de errores

| Severidad | Definicion funcional | Ejemplos |
| --- | --- | --- |
| Error bloqueante | Impide aceptar el archivo completo. | Nombre invalido, estructura incompatible, extension/contenedor invalido, largo fijo incorrecto. |
| Error de registro | Invalida uno o mas registros, pero permite revisar el resto del archivo. | Campo obligatorio vacio, formato invalido, codigo no catalogado. |
| Advertencia | No impide procesar, pero requiere revision. | Regla ambigua, campo opcional con formato dudoso, version de esquema no confirmada. |
| Informativo | Entrega contexto de la ejecucion. | Archivo reconocido, reglas aplicadas, catalogos usados. |

## 16. Trazabilidad

| ID | Requerimiento |
| --- | --- |
| RF-TRZ-001 | Registrar identificador unico de cada ejecucion de validacion. |
| RF-TRZ-002 | Registrar nombre original, tipo detectado y ruta de cada archivo validado. |
| RF-TRZ-003 | Registrar fecha y hora de inicio y termino de validacion. |
| RF-TRZ-004 | Registrar version o fecha del esquema usado para validar. |
| RF-TRZ-005 | Registrar resultado final: aprobado, aprobado con advertencias o rechazado. |
| RF-TRZ-006 | Mantener relacion entre errores detectados y reglas funcionales aplicadas. |

## 17. Requerimientos no funcionales iniciales

| ID | Requerimiento |
| --- | --- |
| RNF-001 | El sistema debe ser auditable: cada resultado debe poder rastrearse al archivo y regla aplicada. |
| RNF-002 | El sistema debe separar reglas funcionales de la logica tecnica para facilitar cambios de esquema. |
| RNF-003 | El sistema debe permitir incorporar nuevos esquemas sin redisenar todo el proceso. |
| RNF-004 | Los reportes deben ser comprensibles para usuarios funcionales, no solo tecnicos. |
| RNF-005 | El sistema debe evitar modificar archivos originales recibidos. |

## 18. Supuestos

1. Los Excel ubicados en `schemas/originales/` son la fuente documental inicial.
2. Los nombres de archivo detectados en los Excel son patrones esperados de intercambio.
3. Las hojas de catalogo incluidas en los Excel pueden usarse como catalogos iniciales.
4. Las reglas condicionales indicadas en texto deben ser confirmadas antes de automatizarse.
5. Cuando existan dos versiones de una misma estructura, se debe confirmar la version vigente.

## 19. Dudas abiertas

1. Falta `AGENTS.md`; no existen instrucciones adicionales de proyecto.
2. Se debe confirmar si `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` es definitivo o solo propuesta.
3. Se debe confirmar la version vigente para MP entre archivos separados y archivo consolidado.
4. Se debe definir el formato real de entrada: texto plano, CSV, Excel, archivo comprimido u otro por cada tipo.
5. Se debe normalizar el concepto de codigo institucion/AFP/IIPP/COD_ADM.
6. Se debe definir si los errores de registro rechazan el archivo completo o solo el registro.
7. Se debe confirmar si las sumas de montos cabecera-detalle son obligatorias para todos los casos o solo para algunos tipos.
8. Se debe confirmar el formato final de reportes esperado por el usuario funcional.

## 20. Criterios de aceptacion del modulo inicial

1. Dado un archivo con nombre conocido, el sistema identifica su tipo correctamente.
2. Dado un archivo con nombre desconocido, el sistema informa rechazo por nomenclatura.
3. Dado un archivo reconocido, el sistema valida estructura de campos segun el esquema correspondiente.
4. Dado un campo obligatorio vacio, el sistema informa error con archivo, registro y campo.
5. Dado un campo con formato invalido, el sistema informa el valor recibido y el formato esperado.
6. Dado un codigo no existente en catalogo disponible, el sistema informa error de catalogo.
7. Dado un lote REME/REMED, el sistema evalua relaciones basicas por deuda cuando ambos archivos esten presentes.
8. Dado un lote PAGO/PAGODET o REBAJA/REBAJADET, el sistema evalua relacion cabecera-detalle cuando ambos archivos esten presentes.
9. Al finalizar, el sistema genera un resumen y detalle de errores.
10. La ejecucion queda registrada con trazabilidad suficiente para auditoria.
