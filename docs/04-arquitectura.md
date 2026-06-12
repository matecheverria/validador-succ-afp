# Arquitectura Inicial

## 1. Proposito

Definir una arquitectura inicial para el Validador de Archivos AFP-SUCC, alineada con el contexto, los requerimientos funcionales y el diccionario de datos.

Este documento no implementa codigo. Su objetivo es orientar la futura construccion del sistema y separar responsabilidades antes de programar.

## 2. Principios de arquitectura

1. Los archivos originales no deben modificarse.
2. Las reglas deben ser versionables y trazables.
3. La logica de validacion debe separarse por capas.
4. Los catalogos deben administrarse como datos de referencia.
5. Cada ejecucion debe generar evidencia auditable.
6. El sistema debe permitir incorporar nuevos esquemas sin redisenar la solucion completa.
7. Las reglas ambiguas deben quedar marcadas como pendientes y no asumirse como definitivas.

## 3. Vista general

```text
Archivos recibidos
      |
      v
Modulo de ingestion
      |
      v
Identificacion de tipo de archivo
      |
      v
Carga de esquema y catalogos
      |
      v
Motor de validacion
      |
      +--> Validaciones de nomenclatura
      +--> Validaciones estructurales
      +--> Validaciones de formato
      +--> Validaciones de obligatoriedad
      +--> Validaciones de catalogo
      +--> Validaciones entre archivos
      |
      v
Resultado de validacion
      |
      +--> Reporte funcional
      +--> Detalle tecnico
      +--> Trazabilidad
```

## 4. Componentes principales

| Componente | Responsabilidad |
| --- | --- |
| Ingestor de archivos | Recibir archivos desde una carpeta, lote o fuente futura. |
| Identificador de archivo | Clasificar archivos por nombre/patron: REME, REMED, PAGO, DEMO, MDF, MP, etc. |
| Registro de esquemas | Mantener definiciones de campos, tipos, largos, obligatoriedad y posiciones. |
| Registro de catalogos | Mantener catalogos AFP-IPS-AFC, tipos de deuda, rubros y valores cerrados. |
| Parser de archivos | Leer el contenido segun formato real de entrada. |
| Motor de reglas | Ejecutar validaciones de estructura, formato, negocio y relaciones. |
| Consolidador de resultados | Agrupar errores, advertencias, reglas no evaluadas y resumen. |
| Generador de reportes | Emitir salidas funcionales y tecnicas. |
| Trazabilidad | Registrar ejecuciones, archivos, reglas aplicadas y resultado. |

## 5. Capas propuestas

| Capa | Contenido esperado |
| --- | --- |
| Entrada | Archivos recibidos, carpetas de entrada, metadatos de lote. |
| Dominio | Tipos de archivo, campos, reglas, errores, severidades, catalogos. |
| Aplicacion | Orquestacion de validacion, seleccion de esquema, ejecucion de reglas. |
| Infraestructura | Lectura de archivos, almacenamiento, reportes, logs, configuracion. |
| Presentacion | CLI, interfaz web o reportes consumidos por usuarios funcionales. |

## 6. Flujo de datos

1. El usuario deja archivos en `data/entrada/` o en la fuente definida.
2. El sistema crea una ejecucion de validacion.
3. Cada archivo se clasifica por nombre.
4. El sistema carga el esquema y catalogos correspondientes.
5. El parser lee registros y campos segun el tipo de archivo.
6. El motor aplica reglas de validacion.
7. Los resultados se consolidan por archivo, registro, campo y regla.
8. El sistema escribe reportes en `reports/` o `data/salida/`.
9. Los errores tecnicos o archivos rechazados pueden copiarse o referenciarse desde `data/errores/`.

## 7. Estructura de carpetas propuesta

```text
data/
  entrada/        Archivos recibidos para validar.
  errores/        Evidencia o salidas asociadas a errores.
  salida/         Resultados generados por ejecuciones.
docs/
  01-contexto.md
  02-requerimientos.md
  03-diccionario-datos.md
  04-arquitectura.md
reports/          Reportes funcionales o tecnicos.
schemas/
  originales/     Excel originales recibidos.
  procesados/     Esquemas normalizados futuros.
scripts/          Automatizaciones futuras.
src/              Codigo fuente futuro.
tests/            Pruebas futuras.
```

## 8. Modelo conceptual inicial

| Concepto | Descripcion |
| --- | --- |
| EjecucionValidacion | Proceso completo de validacion de uno o mas archivos. |
| ArchivoRecibido | Archivo individual detectado dentro de una ejecucion. |
| TipoArchivo | Clasificacion funcional: REME, REMED, PAGO, PAGODET, REBAJA, REBAJADET, DEMO, MDF, MP. |
| EsquemaArchivo | Definicion esperada de campos, tipos, largos y reglas. |
| CampoArchivo | Campo individual dentro de un esquema. |
| Catalogo | Lista de valores permitidos o de referencia. |
| ReglaValidacion | Condicion evaluable sobre archivo, registro, campo o lote. |
| ResultadoValidacion | Estado final y metricas de una ejecucion o archivo. |
| ErrorValidacion | Incumplimiento detectado por una regla. |

## 9. Tipos de validacion

| Tipo | Descripcion | Ejemplos |
| --- | --- | --- |
| Nomenclatura | Valida nombre, fecha, codigo y extension del archivo. | `REME_(CODAFP)_AAAAMMDD`, MDF, MP. |
| Estructura | Valida cantidad, orden, largo y posiciones. | Campos REME, posiciones MP `Ini`/`Fin`. |
| Formato | Valida tipo de dato, largo, fecha, periodo y monto. | `9(08)`, `X(100)`, `AAAAMMDD`. |
| Obligatoriedad | Valida campos obligatorios y condicionales. | RUT, DV, periodo, montos, contactos. |
| Catalogo | Valida codigos contra listas permitidas. | AFP-IPS-AFC, tipo deuda, rubro. |
| Relacional | Valida consistencia entre archivos del lote. | REME/REMED, PAGO/PAGODET, REBAJA/REBAJADET. |
| Trazabilidad | Registra reglas aplicadas y resultado. | ID ejecucion, fecha, esquema usado. |

## 10. Severidades

| Severidad | Uso |
| --- | --- |
| Bloqueante | El archivo no puede aceptarse o procesarse. |
| Error | El registro o campo incumple una regla funcional. |
| Advertencia | Hay una inconsistencia o ambiguedad que requiere revision. |
| Informativo | Dato de contexto de la ejecucion. |

## 11. Estrategia de esquemas

En una etapa posterior, los Excel originales deberian convertirse a esquemas normalizados en `schemas/procesados/`.

Formato sugerido futuro:

```text
schemas/procesados/
  archivos.yml
  campos/
    reme.yml
    remed.yml
    pago.yml
    pagodet.yml
    rebaja.yml
    rebajadet.yml
    demo.yml
    mdf.yml
    mp_aclarados.yml
    mp_regularizados.yml
  catalogos/
    administradoras.yml
    tipos_deuda.yml
    rubros.yml
```

La decision final de formato puede ser YAML, JSON, CSV o base de datos, pero debe mantener trazabilidad al Excel original.

## 12. Estrategia de reportes

Los reportes deben tener al menos dos niveles:

| Reporte | Audiencia | Contenido |
| --- | --- | --- |
| Resumen funcional | Usuario validador | Resultado general, archivos procesados, errores y advertencias. |
| Detalle de errores | Usuario funcional / tecnico | Archivo, registro, campo, regla, valor recibido y valor esperado. |
| Trazabilidad tecnica | Equipo tecnico | ID ejecucion, tiempos, esquema usado, version de reglas y logs. |

## 13. Riesgos tecnicos y funcionales

| Riesgo | Impacto | Mitigacion |
| --- | --- | --- |
| Esquemas ambiguos o duplicados | Reglas incorrectas o contradictorias. | Mantener dudas abiertas y confirmar version vigente. |
| Formato real de entrada no definido | Parser incorrecto. | Confirmar si cada archivo es texto plano, CSV, Excel o comprimido. |
| Catalogos incompletos | Falsos errores de validacion. | Versionar catalogos y registrar fuente. |
| Reglas condicionales no formalizadas | Automatizacion incompleta. | Documentar condiciones y validar con usuario funcional. |
| Cambios frecuentes de esquema | Alto costo de mantencion. | Externalizar reglas y esquemas. |

## 14. Roadmap tecnico sugerido

1. Cerrar dudas funcionales criticas.
2. Normalizar esquemas desde Excel a archivos procesados.
3. Definir formato real de entrada por tipo de archivo.
4. Implementar identificador de archivo.
5. Implementar parser base por formato.
6. Implementar motor de validaciones estructurales.
7. Implementar validaciones de formato y obligatoriedad.
8. Incorporar catalogos.
9. Incorporar validaciones relacionales por lote.
10. Generar reportes y trazabilidad.

## 15. Decisiones pendientes

1. Lenguaje y stack tecnico final.
2. Formato de esquemas normalizados.
3. Formato de archivos reales de entrada.
4. Formato de reportes finales.
5. Persistencia requerida para trazabilidad.
6. Version vigente de esquemas MP.
7. Version definitiva del esquema Pago/Rebajas.
