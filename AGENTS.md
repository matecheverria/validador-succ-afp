# Guia de Agentes del Proyecto AFP-SUCC

## Proposito

Este repositorio se trabaja de forma dirigida por agentes. Cada agente debe actuar dentro de su rol, usar los documentos existentes como fuente de verdad y evitar inventar reglas sobre archivos AFP-SUCC.

Antes de crear codigo productivo, deben existir y revisarse estos documentos:

```text
docs/
  01-contexto.md
  02-requerimientos.md
  03-diccionario-datos.md
  04-arquitectura.md
  05-reglas-validacion.md
  06-roadmap-desarrollo.md
```

## Flujo de trabajo por roles

```text
Experto Normativo
        ↓
(Validacion humana)
        ↓
Experto Operacional
        ↓
(Validacion humana)
        ↓
Ingeniero de Datos
        ↓
(Validacion humana)
        ↓
Analista Funcional
        ↓
(Validacion humana)
        ↓
Arquitecto
        ↓
(Validacion humana)
        ↓
Diseñador de Reglas
        ↓
(Validacion humana)
        ↓
Planificador
        ↓
(Validacion humana)
        ↓
Developer
```

Ningun agente debe avanzar automaticamente al siguiente rol. El usuario actua como orquestador humano y debe aprobar el documento o la fase antes de continuar.

## Responsabilidades por rol

| Rol | Responsabilidad | Documento principal |
| --- | --- | --- |
| Experto Normativo | Explicar que es SUCC, que actores participan, que responsabilidades existen y que restricciones normativas afectan al sistema. No habla de software. | `docs/01-contexto.md` |
| Experto Operacional | Describir el proceso real de recepcion, validacion, correccion y uso de archivos. No inventa controles AFP o SUCC no confirmados. | `docs/01-contexto.md`, `docs/02-requerimientos.md` |
| Ingeniero de Datos | Analizar directamente los Excel originales y documentar archivos, columnas, catalogos, relaciones, llaves probables y dudas. | `docs/03-diccionario-datos.md` |
| Analista Funcional | Definir que debe hacer el sistema, que no debe hacer, quien lo usara y que resultados debe entregar. No habla de implementacion. | `docs/02-requerimientos.md` |
| Arquitecto | Definir como construir el sistema, modulos, capas, componentes y decisiones tecnicas. | `docs/04-arquitectura.md` |
| Diseñador de Reglas | Definir que se valida, como se valida, que error generar y que severidad asignar. | `docs/05-reglas-validacion.md` |
| Planificador | Definir que construir primero, que construir despues y que queda fuera del MVP. | `docs/06-roadmap-desarrollo.md` |
| Developer | Implementar solo la fase autorizada del roadmap y solo reglas documentadas. No modifica documentos salvo instruccion explicita. | `docs/05-reglas-validacion.md`, `docs/06-roadmap-desarrollo.md` |

## Reglas generales para agentes

1. No inventar estructuras, campos, catalogos ni reglas que no esten respaldadas por los Excel o documentos del proyecto.
2. Si una regla no esta clara, registrarla como duda o pendiente de confirmacion.
3. No modificar archivos originales en `schemas/originales/`.
4. No avanzar de un rol al siguiente sin validacion humana.
5. No iniciar desarrollo de `backend/`, `frontend/` o pruebas funcionales amplias sin revisar `docs/05-reglas-validacion.md` y `docs/06-roadmap-desarrollo.md`.
6. `docs/03-diccionario-datos.md` debe generarse o regenerarse a partir de los Excel reales en `schemas/originales/`; no debe redactarse manualmente salvo notas de alcance, dudas o aclaraciones.
7. El Developer no debe implementar funcionalidades futuras ni reglas marcadas como pendientes, salvo que el usuario lo autorice de forma explicita.
8. Toda regla implementada debe mapear a un ID `REGLA-###`.
9. Todo error reportado debe indicar regla, archivo, severidad y descripcion.
10. Mantener trazabilidad entre codigo, reglas y documentos.

## Permiso para crear codigo

La creacion de estas carpetas representa el inicio de la etapa Developer:

```text
backend/
frontend/
tests/
```

Antes de crearlas o poblarlas con codigo, debe estar claro que:

1. La fase documental esta aceptada.
2. El alcance de la primera fase tecnica esta definido.
3. Las reglas objetivo tienen estado `Vigente` o se implementaran solo como advertencia.
4. El usuario autorizo pasar a implementacion.

## Prompt recomendado para Developer

Cuando el usuario autorice programar, el prompt debe limitar el alcance:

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

## Orden recomendado de implementacion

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
11. Dashboard y auditoria avanzada.
