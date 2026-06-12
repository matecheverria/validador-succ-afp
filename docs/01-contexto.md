# Contexto del Proyecto

## Nombre

Validador de Archivos AFP-SUCC

## Objetivo

Construir una plataforma capaz de recibir, analizar y validar archivos enviados entre Administradoras de Fondos de Pensiones, IPS, AFC y el Sistema Unico de Cobranza de Cotizaciones.

El sistema debe verificar que los archivos cumplan con las estructuras definidas por SUCC, detectando errores de nomenclatura, estructura, formato, obligatoriedad, catalogos e inconsistencias entre archivos relacionados.

## Problema a resolver

Los archivos de intercambio previsional contienen informacion sensible y estructurada sobre empleadores, trabajadores, deudas, pagos, rebajas, regularizaciones, aclaraciones y fondos.

La revision manual de estos archivos puede ser lenta, inconsistente y dificil de auditar. El proyecto busca estandarizar la validacion para reducir errores operativos, mejorar trazabilidad y facilitar la incorporacion de nuevos esquemas.

## Alcance inicial

El alcance inicial se basa en los esquemas Excel disponibles en `schemas/originales/` y considera los siguientes grupos de informacion:

| Grupo | Archivos / estructuras |
| --- | --- |
| Deudas | REME, REMED |
| Pagos | PAGO, PAGODET |
| Rebajas | REBAJA, REBAJADET |
| Datos demograficos | DEMO |
| Maestro de fondos | MDF |
| Movimientos previsionales | ACLARADOSMP, REGULARIZADOSMP, MP Rebajas |
| Catalogos | AFP-IPS-AFC, tipos de deuda, rubros, indicadores y valores cerrados detectados |

## Entidades relevantes

| Entidad | Descripcion |
| --- | --- |
| AFP | Administradora que participa en el intercambio de archivos previsionales. |
| IPS | Institucion incluida en codigos y estructuras MP. |
| AFC | Entidad incluida en catalogos de administradores. |
| SUCC | Sistema Unico de Cobranza de Cotizaciones, receptor o emisor segun el flujo. |
| Empleador | Persona natural o juridica asociada a deuda, pago, rebaja o datos demograficos. |
| Trabajador / afiliado | Persona asociada a deuda, pago, rebaja, fondo o movimiento previsional. |
| Deuda | Obligacion previsional informada a nivel empleador y detalle trabajador. |
| Pago | Operacion que reduce o regulariza una deuda segun reglas de archivo. |
| Rebaja | Movimiento administrativo o de pago parcial asociado a una deuda. |
| Regularizacion | Movimiento previsional informado en estructuras MP. |
| Aclaracion | Movimiento previsional aclarado en estructuras MP. |
| Fondo / cuenta personal | Informacion del maestro de fondos asociada al afiliado. |

## Objetivos funcionales

1. Identificar automaticamente el tipo de archivo recibido.
2. Validar nombre de archivo contra patrones esperados.
3. Validar estructura, cantidad, orden y definicion de campos.
4. Validar tipos de datos, largos, fechas, periodos y montos.
5. Validar campos obligatorios y obligatorios condicionales.
6. Validar codigos contra catalogos detectados.
7. Validar relaciones entre archivos cuando se procese un lote.
8. Generar reportes de errores, advertencias y reglas no evaluadas.
9. Mantener trazabilidad de cada validacion realizada.
10. Facilitar la evolucion de esquemas y reglas de negocio.

## Objetivos tecnicos

1. Separar las reglas de validacion de la logica de ejecucion.
2. Mantener los archivos originales sin modificaciones.
3. Centralizar esquemas, catalogos y reglas en artefactos versionables.
4. Permitir validaciones repetibles y auditables.
5. Generar salidas legibles para usuarios funcionales y tecnicos.
6. Preparar una base extensible para futuras integraciones.

## Documentos base

| Documento | Proposito |
| --- | --- |
| `docs/01-contexto.md` | Define vision, problema, alcance y entidades del proyecto. |
| `docs/02-requerimientos.md` | Define requerimientos funcionales, validaciones y criterios de aceptacion. |
| `docs/03-diccionario-datos.md` | Documenta estructuras, campos, catalogos, relaciones y dudas detectadas desde los Excel. |
| `docs/04-arquitectura.md` | Propone la arquitectura inicial del validador. |

## Supuestos actuales

1. Los Excel ubicados en `schemas/originales/` son la fuente documental inicial.
2. El proyecto todavia esta en fase de definicion funcional y tecnica.
3. No se debe implementar logica de validacion hasta cerrar las ambiguedades principales.
4. El repositorio debe conservar separadas las fuentes originales, los documentos y el futuro codigo.
5. Las reglas ambiguas deben registrarse como dudas antes de automatizarse.

## Dudas abiertas

1. Falta confirmar si existe una version oficial de `AGENTS.md` para instrucciones del proyecto.
2. Falta confirmar la version vigente de los esquemas MP.
3. Falta confirmar si el esquema de Pago/Rebajas marcado como propuesta es definitivo.
4. Falta definir el formato real de los archivos de entrada por tipo: texto plano, CSV, Excel, comprimido u otro.
5. Falta definir el formato de reporte final que usara el usuario funcional.
