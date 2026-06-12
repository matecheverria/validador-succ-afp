# Roadmap de Desarrollo

## 1. Proposito

Ordenar la construccion del Validador AFP-SUCC por fases pequeñas y verificables.

Este roadmap evita que el desarrollo comience por funcionalidades avanzadas antes de tener una base confiable de identificacion, estructura, reglas, reportes y trazabilidad.

## 2. Principios de ejecucion

1. No implementar reglas que esten marcadas como pendientes de confirmacion.
2. Priorizar validaciones de mayor impacto: nombre, estructura, formato y obligatoriedad.
3. Cada fase debe dejar artefactos ejecutables y probables.
4. Cada regla implementada debe mapearse a `docs/05-reglas-validacion.md`.
5. No modificar archivos originales ubicados en `schemas/originales/`.
6. Mantener pruebas automatizadas desde la primera fase tecnica.
7. No avanzar de una fase a la siguiente sin validacion humana.
8. El Developer solo debe implementar la fase autorizada por el usuario.

## 3. Fase 0 - Preparacion documental

| Item | Entregable | Estado |
| --- | --- | --- |
| Contexto del proyecto | `docs/01-contexto.md` | Completado |
| Requerimientos funcionales | `docs/02-requerimientos.md` | Completado |
| Diccionario de datos | `docs/03-diccionario-datos.md` | Completado |
| Arquitectura inicial | `docs/04-arquitectura.md` | Completado |
| Reglas de validacion | `docs/05-reglas-validacion.md` | Completado |
| Roadmap de desarrollo | `docs/06-roadmap-desarrollo.md` | Completado |

Salida obligatoria de fase:

1. El usuario revisa y aprueba los documentos base.
2. Las dudas criticas quedan registradas.
3. El usuario autoriza explicitamente pasar a etapa Developer.

## 4. Fase 1 - Base del backend y carga de archivos

Objetivo: crear el esqueleto tecnico minimo para recibir archivos y clasificarlos.

| Item | Alcance |
| --- | --- |
| Estructura backend | Crear proyecto backend con capas basicas. |
| Modelo de archivo recibido | Representar nombre, ruta, tipo detectado, estado y errores. |
| Carga de archivos | Leer archivos desde `data/entrada/`. |
| Identificacion de tipo | Detectar REME, REMED, PAGO, PAGODET, REBAJA, REBAJADET, DEMO, MDF, ACLARADOSMP y REGULARIZADOSMP por nombre. |
| Resultado inicial | Generar salida simple con tipo detectado o error de nomenclatura. |

Reglas objetivo:

| Regla | Descripcion |
| --- | --- |
| REGLA-001 | Patron conocido. |
| REGLA-002 | Fecha en nombre `AAAAMMDD`. |
| REGLA-016 a REGLA-024 | Nomenclatura por tipo de archivo. |

Criterios de salida:

1. Un archivo con nombre valido queda clasificado.
2. Un archivo con nombre invalido genera error critico.
3. La ejecucion deja un resultado basico consultable.

## 5. Fase 2 - Esquemas normalizados

Objetivo: convertir el conocimiento documental en artefactos consumibles por el backend.

| Item | Alcance |
| --- | --- |
| Definir formato de esquemas | Elegir YAML, JSON o similar. |
| Crear esquemas por archivo | REME, REMED, PAGO, PAGODET, REBAJA, REBAJADET, DEMO, MDF, MP. |
| Crear catalogos iniciales | AFP-IPS-AFC, tipos de deuda, rubro, indicadores MDF. |
| Trazabilidad de fuente | Cada campo debe poder rastrearse al Excel/documento fuente. |

Reglas objetivo:

| Regla | Descripcion |
| --- | --- |
| REGLA-004 | Cantidad de campos esperada. |
| REGLA-005 | Orden de campos. |
| REGLA-013 | Catalogos disponibles. |

Criterios de salida:

1. Los esquemas procesados existen en `schemas/procesados/`.
2. Cada tipo de archivo tiene una definicion minima.
3. Los catalogos iniciales estan disponibles para validacion.

## 6. Fase 3 - Validaciones estructurales

Objetivo: validar que cada archivo tenga la estructura esperada antes de revisar contenido.

| Item | Alcance |
| --- | --- |
| Parser por formato inicial | Implementar lectura del formato real confirmado. |
| Validacion de cantidad de campos | Comparar registros contra esquema. |
| Validacion de orden/posicion | Verificar campos por posicion. |
| Validacion de largo fijo MP | Usar `L`, `Ini` y `Fin` para MP. |
| Validacion MDF contenedor/nombre | Implementar solo reglas confirmadas. |

Reglas objetivo:

| Regla | Descripcion |
| --- | --- |
| REGLA-004 | Cantidad de campos. |
| REGLA-005 | Orden. |
| REGLA-006 | Encabezados si aplica. |
| REGLA-025 | Nomenclatura MDF si esta confirmada. |
| REGLA-085 | Largo fijo MP. |

Criterios de salida:

1. El sistema rechaza archivos con estructura incompatible.
2. El sistema identifica archivo, registro y regla incumplida.
3. Las validaciones MP respetan posiciones definidas.

## 7. Fase 4 - Validaciones de formato y obligatoriedad

Objetivo: validar campos individuales.

| Item | Alcance |
| --- | --- |
| Validar numericos | Campos `9(...)`, `Numerico`, montos, codigos. |
| Validar texto | Campos `X(...)`, `Char`, `Texto`. |
| Validar fechas | `AAAAMMDD`, `YYYYMMDD`, `00000000` cuando aplique. |
| Validar periodos | `AAAAMM`. |
| Validar obligatorios | Campos obligatorios directos. |
| Validar condicionales | Solo reglas claras y documentadas. |
| Validar RUT/DV | Modulo 11 para empleador, afiliado y trabajador cuando aplique. |

Reglas objetivo:

| Regla | Descripcion |
| --- | --- |
| REGLA-007 a REGLA-012 | Formato y obligatoriedad general. |
| REGLA-031 a REGLA-035 | REME RUT, DV, periodo y campos centrales. |
| REGLA-042 a REGLA-048 | REMED trabajador/afiliado. |
| REGLA-071 a REGLA-076 | DEMO. |
| REGLA-078 a REGLA-081 | MDF. |
| REGLA-087 a REGLA-091 | MP. |

Criterios de salida:

1. El sistema detecta obligatorios vacios.
2. El sistema detecta formatos invalidos.
3. El sistema valida RUT/DV donde corresponda.
4. El reporte incluye valor recibido y esperado.

## 8. Fase 5 - Catalogos

Objetivo: validar valores contra catalogos extraidos o normalizados.

| Item | Alcance |
| --- | --- |
| Catalogo AFP-IPS-AFC | Validar codigos de institucion/AFP si equivalencia confirmada. |
| Catalogo tipos de deuda | Validar tipos de deuda REME, PAGO y relacionados. |
| Catalogo rubro/tipo producto | Validar REMED, detalle de pago/rebaja y MP. |
| Indicadores MDF | Validar valores definidos para cuentas personales. |
| Catalogos embebidos | Tipo registro, tipo pago, tipo planilla, tipo pagador si estan formalizados. |

Reglas objetivo:

| Regla | Descripcion |
| --- | --- |
| REGLA-013 | Catalogos generales. |
| REGLA-028 | Tipo deuda REME. |
| REGLA-046 | Rubro REMED. |
| REGLA-059 | Tipo deuda PAGO. |
| REGLA-064 | Rubro PAGODET. |
| REGLA-080 | Indicadores MDF. |
| REGLA-088 | Tipo producto MP cuando se confirme equivalencia. |

Criterios de salida:

1. Codigos inexistentes generan error de catalogo.
2. El reporte identifica catalogo usado.
3. Las reglas pendientes no se ejecutan como definitivas.

## 9. Fase 6 - Reportes funcionales

Objetivo: entregar resultados utilizables por usuarios funcionales.

| Item | Alcance |
| --- | --- |
| Resumen de ejecucion | Archivos, estado general, errores y advertencias. |
| Detalle de errores | Archivo, registro, campo, regla, severidad, valor recibido, esperado. |
| Reglas no evaluadas | Listado con motivo y accion requerida. |
| Export inicial | Markdown, CSV o Excel segun definicion tecnica. |

Reglas objetivo:

| Regla | Descripcion |
| --- | --- |
| REGLA-099 | Resumen por ejecucion. |
| REGLA-100 | Detalle de errores. |
| REGLA-101 | Registro/campo/valor esperado. |
| REGLA-102 | Reglas no evaluadas. |

Criterios de salida:

1. Toda validacion genera reporte.
2. El reporte permite explicar por que se rechazo un archivo.
3. El reporte separa errores criticos, errores, advertencias e informativos.

## 10. Fase 7 - Validaciones cruzadas

Objetivo: validar consistencia entre archivos del mismo lote.

| Item | Alcance |
| --- | --- |
| REME -> REMED | Asociacion por `ID_DEUDA` y codigo institucion. |
| REME -> REMED | Numero de trabajadores y montos, si regla confirmada. |
| PAGO -> PAGODET | Asociacion por `Numero ID_DEUDA (AFP)`. |
| REBAJA -> REBAJADET | Asociacion por `Numero ID_DEUDA (AFP)`. |
| Catalogos cruzados | Verificar codigos compartidos en el lote. |

Reglas objetivo:

| Regla | Descripcion |
| --- | --- |
| REGLA-092 | REMED asociado a REME. |
| REGLA-093 | Numero trabajadores REME/REMED. |
| REGLA-094 | Suma deuda detalle vs empleador. |
| REGLA-095 | PAGODET asociado a PAGO. |
| REGLA-096 | Sumas PAGO/PAGODET. |
| REGLA-097 | REBAJADET asociado a REBAJA. |
| REGLA-098 | Sumas REBAJA/REBAJADET. |

Criterios de salida:

1. El sistema puede validar un lote de archivos relacionados.
2. Relaciones faltantes generan error.
3. Reglas de suma se ejecutan solo si estan confirmadas.

## 11. Fase 8 - Trazabilidad e historial

Objetivo: convertir cada validacion en evidencia auditable.

| Item | Alcance |
| --- | --- |
| ID de ejecucion | Identificador unico por validacion. |
| Historial local | Guardar ejecuciones anteriores. |
| Version de esquema | Registrar esquema/reglas usadas. |
| Logs tecnicos | Guardar errores tecnicos y tiempos. |
| Consulta de resultados | Permitir revisar validaciones pasadas. |

Reglas objetivo:

| Regla | Descripcion |
| --- | --- |
| REGLA-014 | Trazabilidad general. |
| REGLA-015 | Reglas no evaluadas. |
| REGLA-099 a REGLA-102 | Reportes trazables. |

Criterios de salida:

1. Cada ejecucion tiene ID unico.
2. Cada resultado indica version de reglas.
3. Se puede recuperar un reporte historico.

## 12. Fase 9 - Frontend o interfaz operativa

Objetivo: entregar una experiencia de uso para cargar, validar y revisar resultados.

| Item | Alcance |
| --- | --- |
| Carga de archivos | Subir o seleccionar lote. |
| Vista de ejecucion | Ver progreso y resultado. |
| Resumen visual | Errores por archivo, severidad y tipo. |
| Detalle navegable | Revisar errores por registro/campo. |
| Descarga de reportes | Exportar evidencia. |

Criterios de salida:

1. Usuario funcional puede ejecutar una validacion sin usar terminal.
2. Usuario puede descargar reporte.
3. La interfaz no permite editar archivos originales.

## 13. Fase 10 - Auditoria avanzada y dashboard

Objetivo: agregar capacidades de seguimiento y gestion.

| Item | Alcance |
| --- | --- |
| Dashboard | Indicadores de archivos procesados, errores frecuentes y tendencias. |
| Auditoria | Consulta por fecha, archivo, AFP/institucion y resultado. |
| Administracion de reglas | Ver version de esquemas y reglas usadas. |
| Alertas | Identificar errores recurrentes o archivos no conformes. |

Criterios de salida:

1. Existen indicadores historicos.
2. Se puede auditar una ejecucion desde resumen hasta detalle.
3. Las reglas aplicadas son visibles por version.

## 14. Orden recomendado de implementacion

1. Backend minimo.
2. Identificacion de archivos.
3. Esquemas normalizados.
4. Validaciones estructurales.
5. Validaciones de formato y obligatoriedad.
6. Catalogos.
7. Reportes.
8. Validaciones cruzadas.
9. Trazabilidad e historial.
10. Frontend.
11. Dashboard/auditoria avanzada.

## 15. Bloqueos antes de programar reglas avanzadas

| Bloqueo | Impacto |
| --- | --- |
| Confirmar formato real de entrada | Define parser y validacion estructural. |
| Confirmar version vigente MP | Evita implementar reglas contradictorias. |
| Confirmar esquema Pago/Rebajas | Evita automatizar una propuesta no definitiva. |
| Confirmar equivalencias de codigos | Evita errores falsos de catalogo. |
| Confirmar reglas de suma cabecera-detalle | Evita rechazos incorrectos. |

## 16. Definicion de listo para desarrollo

Una fase esta lista para implementarse cuando:

1. Las reglas asociadas estan documentadas en `docs/05-reglas-validacion.md`.
2. Las reglas objetivo tienen estado `Vigente` o se decide explicitamente implementar una regla pendiente como advertencia.
3. Existen ejemplos o archivos de prueba suficientes.
4. El resultado esperado esta definido.
5. La salida de reporte esta especificada para esa fase.
6. El usuario aprobo avanzar a esa fase.

## 17. Prompt recomendado para iniciar desarrollo

```text
Lee:

docs/01-contexto.md
docs/02-requerimientos.md
docs/03-diccionario-datos.md
docs/04-arquitectura.md
docs/05-reglas-validacion.md
docs/06-roadmap-desarrollo.md

Implementa unicamente la Fase 1 del roadmap.

No implementes funcionalidades futuras.
No modifiques los documentos.
No implementes reglas pendientes de confirmacion.
Toda validacion implementada debe mapearse a un ID REGLA-###.
```
