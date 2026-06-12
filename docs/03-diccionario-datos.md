# Diccionario de Datos AFP-SUCC

Fuente analizada: archivos Excel ubicados en `schemas/originales/`.

Nota de alcance: `AGENTS.md` no existe en el repositorio al momento del analisis. `README.md` solo contiene el titulo `# validador-succ-afp`.

## 1. Inventario de archivos

| # | Archivo fuente | Hojas |
| --- | --- | --- |
| 1 | `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` | Esquema Deudas, Codigos AFP-IPS-AFC, tipos de deudas |
| 2 | `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` | Regularizados |
| 3 | `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` | Esquema Deudas, tipos de deudas, Codigos AFP-IPS-AFC, rubro |
| 4 | `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` | 1 Registro Empleador, 2 Registro Detalle Trabajador, tipos de deudas, Codigos AFP-IPS-AFC, rubro |
| 5 | `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` | Demográfico |
| 6 | `7.- Maestro de Fondos_MDF.xlsx` | MDF, Val-Esctruc, Val-Format |
| 7 | `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` | Aclarados |
| 8 | `9.- Estructura Archivos SUCC-AFP_MP.xlsx` | Aclarados (Previred), Regularizados, Rebajas |

## 2. Nombre esperado de cada archivo recibido

| Archivo fuente | Hoja | Nombres/patrones detectados |
| --- | --- | --- |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` | Esquema Deudas | REME_(CODAFP)_AAAAMMDD |
| `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` | Regularizados | REGULARIZADOSMP_CODIGOAFP-IPS_AAAAMMDD |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` | Esquema Deudas | REMED_(CODAFP)_AAAAMMDD |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` | 1 Registro Empleador | PAGO_AFP_AAAAMMDD / REBAJA_AFP_AAAAMMDD; PAGO_AFP_AAAAMMDD; PAGODET_AFP_AAAAMMDD; REBAJA_AFP_AAAAMMDD; REBAJADET_AFP_AAAAMMDD |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` | 2 Registro Detalle Trabajador | PAGODET_AFP_AAAAMMDD / REBAJADET_AFP_AAAAMMDD |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` | Demográfico | DEMO_AFP(cod_afp)_AAAAMMDD |
| `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` | Aclarados | ACLARADOSMP_CODIGOAFP-IPS_AAAAMMDD |

## 3. Hojas detectadas

| Archivo fuente | Hoja | Filas | Columnas | Descripcion inicial detectada |
| --- | --- | ---: | ---: | --- |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` | Esquema Deudas | 32 | 8 | Archivo: "REME_(CODAFP)_AAAAMMDD" (Archivo datos de cobro al empleador, fecha de archivo corresponde a la fecha de envío del archivo.) notas reu / DATOS EMPLEADOR |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` | Codigos AFP-IPS-AFC | 12 | 4 | ID_ADM_INTERNO COD_ADM COD_ADM_ALFA NOMBRE / 1 1000 AF IPS |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` | tipos de deudas | 25 | 5 | Tipo de Registros de Deudas / Tipo Registro Deudas Detalle Proceso de Cobranza Insituciónes de Gestión |
| `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` | Regularizados | 42 | 13 | Desde las AFP-IPS al SUCC: "REGULARIZADOSMP_CODIGOAFP-IPS_AAAAMMDD" / # Información del campo Tamaño L Ini Fin Formato o Contenido |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` | Esquema Deudas | 28 | 6 | Archivo: "REMED_(CODAFP)_AAAAMMDD" ( Archivo de detalle de los trabajadores excesivo para información) / DATOS TRABAJADOR |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` | tipos de deudas | 13 | 5 | Tipo de Registros de Deudas / Tipo Registro Deudas Detalle Proceso de Cobranza Insituciónes de Gestión |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` | Codigos AFP-IPS-AFC | 13 | 5 | ID_ADM_INTERNO COD_ADM COD_ADM_ALFA NOMBRE / 1 1000 AF IPS |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` | rubro | 20 | 4 | Tipo producto de SEGRD (Rubro) / Código Glosa PRODUCTO |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` | 1 Registro Empleador | 67 | 10 | Nombre Archivo : PAGO_AFP_AAAAMMDD / REBAJA_AFP_AAAAMMDD / Nombre Tipo/Formato Largo Valor Estado de Registro |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` | 2 Registro Detalle Trabajador | 24 | 6 | Nombre Archivo : PAGODET_AFP_AAAAMMDD / REBAJADET_AFP_AAAAMMDD / Nombre Tipo/Formato Largo Valor Estado de Registro |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` | tipos de deudas | 13 | 6 | Tipo de Registros de Deudas / Tipo Registro Deudas Detalle Proceso de Cobranza Insituciónes de Gestión Deuda REME |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` | Codigos AFP-IPS-AFC | 12 | 4 | ID_ADM_INTERNO COD_ADM NOMBRE / 1 1000 IPS |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` | rubro | 19 | 3 | Tipo producto de SEGRD (Rubro) / Código Glosa |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` | Demográfico | 33 | 6 | Esquema Datos Demográficos Empleadores con Deudas / Archivo: "DEMO_AFP(cod_afp)_AAAAMMDD" (Archivo datos adicionales de Empleador) |
| `7.- Maestro de Fondos_MDF.xlsx` | MDF | 28 | 5 | # Información del Campo Tipo Formato o Contenido / 1 Rut Afiliado Numérico |
| `7.- Maestro de Fondos_MDF.xlsx` | Val-Esctruc | 16 | 5 | Validaciones del archivo Respuesta / Nomenclatura Estructura del nombre Solo acepta 'MDF' Rechazo de archivo completo |
| `7.- Maestro de Fondos_MDF.xlsx` | Val-Format | 28 | 4 | Validaciones de Formato / Campo N° Descripción |
| `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` | Aclarados | 43 | 12 | Desde las AFP-IPS al SUCC "ACLARADOSMP_CODIGOAFP-IPS_AAAAMMDD" / # Información del campo Tamaño L Ini Fin Formato o Contenido |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` | Aclarados (Previred) | 42 | 12 | Desde las AFP-IPS al SUCC / # Información del campo Tamaño L Ini Fin Formato o Contenido |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` | Regularizados | 41 | 13 | # Información del campo Tamaño L Ini Fin Formato o Contenido / 1 Tipo Registro X(01) 1 1 1 R: Regularización |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` | Rebajas | 32 | 12 | Esquema desde el SUCC a las Instituciones AFP-IPS / # Información del campo Tamaño L Ini Fin Formato o Contenido |

## 4. Columnas por hoja

### 1- Esquema Deudas Empleador_SUCC-AFP.xlsx - Esquema Deudas

| Posición | Información del campo | Tamaño | Formato |
| --- | --- | --- | --- |
| 1 | Folio único de la Planilla de Deuda de la Institución (ID_DEUDA) | 9(12) | Obligatorio |
| 2 | Tipo de Registro de Deudas | 9(02) | Obligatorio |
| 3 | N°planilla deuda Solo DNP (Folio PreviRed) | 9(16) | Obligatorio |
| 4 | Código Institución | 9(04) | Obligatorio |
| 5 | Fecha de Generación de la Remesa (Fecha de Envío de Deuda) | 9(08) | Obligatorio |
| 6 | RUT Empleador | 9(08) | Obligatorio |
| 7 | Dígito Verificador RUT Empleador | X(1) | Obligatorio |
| 8 | Nombre o Razón Social del Empleador | X(100) | Obligatorio |
| 9 | Cód. de Act. económica | 9(06) | Obligatorio (Tipo de deudas DNP = 01 / DNPA = 07) |
| 10 | Rut Rep. Legal Empleador | 9(08) | Obligatorio Solo tipo deuda / DNP (1) y DNPA (7) |
| 11 | Dígito verificador Rut Rep. Legal Empleador | X(1) |  |
| 12 | Nombre Rep. Legal | X(100) |  |
| 13 | Correo Electrónico Empleador | X(100) | Obligatorio Solo tipo deuda = DNP (1) |
| 14 | Domicilio Empleador | X(100) | Obligatorio |
| 15 | Comuna Empleador | 9(05) | Obligatorio |
| 16 | Región Empleador | 9(02) | Obligatorio |
| 17 | Teléfono Fijo | 9(15) | Obligatorio Solo si el campo 18 se registra sin datos |
| 18 | Teléfono Celular | 9(15) | Obligatorio Solo si el campo 17 se registra sin datos |
| 19 | Periodo Devengado (Del mes de remuneración) | 9(06) | Obligatorio |
| 20 | Total Monto nominal de la cotización adeudada | 9(15) | Obligatorio |
| 21 | Numero de Trabajadores Informados en el detalle de deudas | 9(5) | Obligatorio |
| 22 | Indicador Empleador Fallecido | X(1) | Opcional |
| 23 | Fecha de Generación Deuda | 9(08) | Obligatorio |
| 24 | Filer | 9(25) | Completar con ceros |
| 25 | Filer | X(25) | Completar con espacios |
| Total Registros |  | 588 |  |

### 10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx - Regularizados

| # | Información del campo | Tamaño | L | Ini | Fin | Formato o Contenido |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Tipo Registro | X(01) | 1 | 1 | 1 | R: Regularización |
| 2 | Código de la Institucion | 9(04) | 4 | 2 | 5 | 1200: IPS Seguro Social |
| 3 | RUT Empleador | 9(08) | 8 | 6 | 13 |  |
| 4 | Dígito Verificador RUT Empleador | X(01) | 1 | 14 | 14 |  |
| 5 | Razón Social | X(50) | 50 | 15 | 64 |  |
| 6 | Correo Electrónico Empleador | X(50) | 50 | 65 | 114 |  |
| 7 | Domicilio Empleador | X(100) | 100 | 115 | 214 | Calle, número, resto |
| 8 | Comuna Empleador | 9(05) | 5 | 215 | 219 | Códigos de comunas indicado por la SP |
| 9 | RUT Afiliado | 9(08) | 8 | 220 | 227 |  |
| 10 | Dígito Verificador RUT Afiliado | X(1) | 1 | 228 | 228 |  |
| 11 | Apellido Paterno Afiliado | X(20) | 20 | 229 | 248 |  |
| 12 | Apellido Materno Afiliado | X(20) | 20 | 249 | 268 |  |
| 13 | Nombres Afiliado | X(30) | 30 | 269 | 298 |  |
| 14 | Tipo Producto | 9(02) | 2 | 299 | 300 | 10: Compensación expectativa de vida |
| 15 | Periodo Devengado | 9(08) | 8 | 301 | 308 | Formato aaaammdd |
| 16 | Remuneración Imponible | 9(09) | 9 | 309 | 317 | En Pesos sin decimales |
| 17 | Monto nominal de la cotización | 9(09) | 9 | 318 | 326 | En Pesos sin decimales |
| 18 | Fecha de Pago | 9(08) | 8 | 327 | 334 | Formato aaaammdd cuando causal es 11; 20; 30; 40; 53. |
| 19 | Causal de regularización | 9(02) | 2 | 335 | 336 | Causales Informadas en Actas |
| 20 | Código Origen | 9(04) | 4 | 337 | 340 | Códigos de origen de la regularización Previred 1111 0000=Otros |
| 21 | Fecha Inicio | 9(08) | 8 | 341 | 348 | Puede ser 00000000 |
| 22 | Fecha Término | 9(08) | 8 | 349 | 356 | Puede ser 00000000 |
| 23 | AFP donde se pagó | 9(04) | 4 | 357 | 360 | Código de la AFP de la planilla de pago |

### 2- Esquema Deudas Detalles_SUCC-AFP.xlsx - Esquema Deudas

| POSICIÓN | Información del campo | Tamaño | Formato | Contenido |
| --- | --- | --- | --- | --- |
| 1 | Folio único de la Planilla de Deuda de la Institución (ID_DEUDA) | 9(12) | Obligatorio |  |
| 2 | Código Institución | 9(04) | Obligatorio |  |
| 3 | RUT Afiliado | 9(08) | Obligatorio | Validación Modulo 11 |
| 4 | Dígito Verificador RUT Afiliado | X(1) | Obligatorio |  |
| 5 | Apellido Paterno Afiliado | X(30) | Obligatorio |  |
| 6 | Apellido Materno Afiliado | X(30) | Opcional |  |
| 7 | Nombres Afiliado | X(50) | Obligatorio |  |
| 8 | Remuneración Imponible | 9(12) | Obligatorio Para el producto CCICO / CAI | >0 solo en cotizacion obligatoria |
| 9 | Tipo Producto (codigo Rubro) | 9(02) | Obligatorio |  |
| 10 | Monto Nominal Adeudado | 9(12) | Obligatorio |  |
| 11 | Correo Electrónico Afiliados | X(100) | Opcional |  |
| 12 | Domicilio Afiliado | X(100) | Opcional |  |
| 13 | Comuna Afiliado | 9(05) | Opcional |  |
| 14 | Región Afiliado | 9(02) | Opcional |  |
| 15 | Teléfono Fijo | 9(15) | Opcional |  |
| 16 | Teléfono Celular | 9(15) | Opcional |  |
| 17 | Indicador de Afiliado Fallecido | X(1) | Obligatorio | S: Si Fallecido / N: No se encuentra Fallecido (Solo empleador persona Natural) |
| 18 | Fecha de Nacimiento | 9(8) | Opcional | AAAAMMDD |
| 19 | Filer | 9(25) | Completar con ceros |  |
| 20 | Filer | X(25) | Completar con espacios |  |
|  | Total Largo de Registros | 457 |  |  |

### 3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx - 1 Registro Empleador

| Nombre | Tipo/Formato | Largo | Valor | Estado de Registro |
| --- | --- | --- | --- | --- |
| Tipo Registro | Char | 1 | 1 | obligatorio |
| Numero ID_DEUDA (AFP) | Numérico | 12 |  | obligatorio |
| Código de identificación de AFP | Numérico | 4 |  | obligatorio |
| Tipo Rebaja | Numérico | 2 | 1. Pago - 2. Rebaja Administrativa (2 no informa fechas, montos de pago, etc), 3.- Pago parcial | obligatorio |
| Número de Folio Pago PreviRed o manual | Numérico | 16 |  | obligatorio (Solo para TIPO_REBAJA = 01 y 03) |
| PER_COTIZA | aaaamm | 6 |  | obligatorio |
| Tipo Pago | Char | 1 | 1 à Internet | Opcional |
|  |  |  | 2 à Mixta |  |
|  |  |  | 3 à Cupón /Manual |  |
| Notificación judicial por Email | Char | 1 | 1 à NO | obligatorio (Solo para TIPO_REBAJA = 01 y 03) |
|  |  |  | 2 à SÍ |  |
| Rut del Empleador | Numérico | 9 |  | obligatorio |
| Digito Verificador Empleador | Char | 1 |  | obligatorio |
| Razón Social del Empleador | Char | 50 |  | obligatorio |
| Rut del representante legal | Numérico | 9 |  | Opcional |
| Digito Verificador Representante Legal | Char | 1 |  | Opcional |
| Nombre completo representante legal | Char | 50 |  | Opcional |
| Fecha de la operación | aaaammdd | 8 | Timbre Caja | obligatorio (Solo para TIPO_REBAJA = 01 y 03) |
| Fecha de la Acreditación | aaaammdd | 8 | Acreditación | obligatorio (Solo para TIPO_REBAJA = 01 y 03) |
| Rut del pagador | Numérico | 9 |  | Opcional |
| Digito Verificador Pagador | Char | 1 |  | Opcional |
| Tipo de Pagador | Char | 2 | 01 à TE = Empresa | Opcional |
|  |  |  | 02 à TPS = Pagador de Subsidios. |  |
|  |  |  | 03 à TIV = Trabajador Independiente Voluntario. |  |
|  |  |  | 04 à TCP = Trabajador de Casa Particular. |  |
|  |  |  | 05 à PDR = Pago Directo . |  |
|  |  |  | 06 à Pago directo de afiliado Voluntario. |  |
|  |  |  | 07 à TIO = Trabajador Independiente Obligatorio (Boleta Honorarios). |  |
|  |  |  | 08 à CJ = Cobranza Judicial. |  |
|  |  |  | 09 à CJ = Recaudación en sitio de la AFP. |  |
|  |  |  | 10 à TPP = Pensión Mutualidad. |  |
| Correo electrónico del Pagador | Char | 50 |  | Opcional |
| Tipo de planilla | Char | 2 | 00 à Planilla normal | obligatorio (Solo para TIPO_REBAJA = 01 y 03) |
|  |  |  | 01 à Planilla DNP |  |
|  |  |  | 02 à Planilla DNP pagada |  |
|  |  |  | 03 -> Planilla pago atrasado |  |
|  |  |  | 04 -> Planilla pago retroactivo |  |
|  |  |  | 05 à Planilla de deudas |  |
|  |  |  | 06 à Planilla de deudas sin detalle (sólo costas) |  |
|  |  |  | 07 à Pago parcial por de DNP |  |
|  |  |  | 08 àPlanilla DNP suspensión LPE |  |
|  |  |  | 09 àPlanilla DNP suspensión LPE pagada |  |
|  |  |  | 10 àPlanilla pago atrasado suspensión LPE |  |
|  |  |  | 11 àPago Parcial de DNP suspensión LPE. |  |
|  |  |  | 12 -> Planilla Parcialidad Convenio LPE |  |
|  |  |  | 13 -> Pago de Parcialidad Convenio LPE |  |
|  |  |  | 14-> Planilla MisBeneficiosAFP |  |
|  |  |  | 15-> Otros |  |
| Estado Deuda | Char | 2 | 00 àPre Judicial | Opcional |
|  |  |  | 01 àJudicial |  |
|  |  |  | 02 à En Proceso de interposición de demanda |  |
| Tipo de deuda | Char | 2 | Tipo_deuda | obligatorio |
| Número trabajadores Empresa | Numérico | 12 | Resultado del Conteo de RUT de trabajadores del detalle | obligatorio |
| Folio original Previred (DNP) | Numérico | 16 | Identifica la planilla original declarada cuando el tipo de planilla es 01 | obligatorio |
| RIT (Letra - Correlativo – año) | Char | 12 | Ej: D123452015 | Opcional |
| Tribunal | Numérico | 6 | Código tribunal (tabla) | Opcional |
| Rut Empresa Mandante | Numérico | 9 | Empresa Mandante que realizó el pago por Subrogación | Opcional |
| Rut Empresa Mandante dv | Char | 1 |  | Opcional |
| Monto Nominal Pagado | Numérico | 12 | Suma del archivo de detalle >=0 | obligatorio |
| Monto por reajuste, Intereses y Recargo por trabajador | Numérico | 12 | Suma del archivo de detalle >=0 | obligatorio (Solo para TIPO_REBAJA = 01 y 03) |
| Monto Costas Personales | Numérico | 12 | Suma del archivo de detalle >=0 | Opcional |
| Monto Costas Procesales | Numérico | 12 | Suma del archivo de detalle >=0 | Opcional |

### 3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx - 2 Registro Detalle Trabajador

| Nombre | Tipo/Formato | Largo | Valor | Estado de Registro |
| --- | --- | --- | --- | --- |
| Tipo Registro | Char | 1 | 3 | obligatorio |
| Numero ID_DEUDA (AFP) | Numérico | 12 |  | obligatorio |
| Rut del Trabajador | Numérico | 9 |  | obligatorio |
| Digito Verificador del Trabajador | Char | 1 |  | obligatorio |
| Apellido paterno del Trabajador | Char | 30 |  | obligatorio |
| Apellido materno del Trabajador | Char | 30 |  | opcional |
| Nombres del Trabajador | Char | 50 |  | obligatorio |
| Renta Imponible del trabajador para cotización Obligatoria | Numérico | 12 |  | obligatorio |
| Rubro | Numérico | 2 |  | obligatorio |
| Código de movimiento de personal | Numérico | 2 | Según tabla anexo D4 | opcional |
| Fecha de inicio de movimiento personal | aaaammdd | 8 |  | opcional |
| Fecha de Término de movimiento personal | aaaammdd | 8 |  | opcional |
| Monto Nominal Pagado | Numérico | 12 | >=0 | obligatorio |
| Monto por reajuste, Intereses y Recargo por trabajador | Numérico | 12 | >=0 | obligatorio |
| Total Días cubiertos con el subsidio | Numérico | 4 |  | opcional |
| Nombre Puesto de trabajo | Char | 50 |  | opcional |
| Cotización Por trabajos pesados | Numérico | 12 | 1% - 2% - 4% | opcional |
| Tipo de Pago | Numérico | 2 | 1. Pago total de la planilla - 2. Pago Parcial (Ley Bustos) - 3. Abono Parcial (ley 21.735) - 4. Rebaja Administrativa Total (Tipo de rebaja 2) - 5. Rebaja Administrativa Parcial (Tipo de rebaja 2) | obligatorio |
|  |  | 257 |  |  |

### 4. Esquema Datos Demográficos_SUCC-AFP.xlsx - Demográfico

| POSICIÓN | Información del campo | Tamaño | Formato o Contenido | Observación del Campo |
| --- | --- | --- | --- | --- |
| 1 | RUT Empleador | 9(08) | Obligatorio. | Empleador Persona Natural o Persona Jurídica, que adeuda al sistema previsional las debidas cotizaciones de sus trabajadores |
| 2 | Dígito Verificador RUT Empleador | X(01) | Obligatorio. |  |
| 3 | Nombre o Razón Social del Empleador | X(100) | Obligatorio. |  |
| 4 | Rut Rep. Legal Empleador | 9(08) | Opcional | Representante legal del empleador moroso Persona Natural |
| 5 | Dígito verificador Rut Rep. Legal Empleador | X(01) | Opcional |  |
| 6 | Nombre Rep. Legal | X(100) | Opcional |  |
| 7 | Correo Electrónico Empleador (1) | X(100) | Obligatorio. |  |
| 8 | Domicilio Empleador (1) | X(100) | Obligatorio. |  |
| 9 | Comuna Empleador (1) | 9(05) | Obligatorio. |  |
| 10 | Región Empleador (1) | 9(02) | Obligatorio. |  |
| 11 | Teléfono Fijo (1) | 9(15) | Obligatorio. | Es obligatorio en la medida que no se entregue el campo N°12 |
| 12 | Teléfono Celular (1) | 9(15) | Obligatorio. | Es obligatorio en la medida que no se entregue el campo N°11 |
| 13 | Fecha de generación del Contacto (1) | 9(8) | Obligatorio. | YYYYMMDD |
| 14 | Correo Electrónico Empleador (2) | X(100) | Opcional |  |
| 15 | Domicilio Empleador (2) | X(100) | Opcional |  |
| 16 | Comuna Empleador (2) | 9(05) | Opcional |  |
| 17 | Región Empleador (2) | 9(02) | Opcional |  |
| 18 | Teléfono Fijo (2) | 9(15) | Opcional |  |
| 19 | Teléfono Celular (2) | 9(15) | Opcional |  |
| 20 | Fecha de generación del Contacto (2) | 9(8) | Opcional | YYYYMMDD |
| 21 | Correo Electrónico Empleador (3) | X(100) | Opcional |  |
| 22 | Domicilio Empleador (3) | X(100) | Opcional |  |
| 23 | Comuna Empleador (3) | 9(05) | Opcional |  |
| 24 | Región Empleador (3) | 9(02) | Opcional |  |
| 25 | Teléfono Fijo (3) | 9(15) | Opcional |  |
| 26 | Teléfono Celular (3) | 9(15) | Opcional |  |
| 27 | Fecha de generación del Contacto (3) | 9(8) | Opcional | YYYYMMDD |
| 28 | Filer | 9(50) |  |  |
|  | Total Largo de Registros | 1003 |  |  |

### 7.- Maestro de Fondos_MDF.xlsx - MDF

| # | Información del Campo | Tipo | Formato o Contenido |
| --- | --- | --- | --- |
| 1 | Rut Afiliado | Numérico |  |
| 2 | Digito Verificador Rut Afiliado | Texto |  |
| 3 | Indicadores de Cuentas Personales | Numérico | 1: CCICO |
|  |  |  | 2: CCICV |
|  |  |  | 3: CCIDC |
|  |  |  | 4: CAV |
|  |  |  | 5: CAI |
|  |  |  | 6: CCIAV |
|  |  |  | 7: APVC |
| 4 | Fondo 1 | Texto | Toma valores A, B, C, D, E |
| 5 | Distribución Fondo 1 | Numérico | Porcentaje (1 - 100) |
| 6 | Fondo 2 | Texto | Toma valores A, B, C, D, E |
|  |  |  | Cuando no se informe se espera vacío. |
| 7 | Distribución Fondo 2 | Numérico | Porcentaje (0 - 99) |
| 8 | Fecha de la información. | Texto | aaaammdd (20250731) |
|  |  |  | Es la fecha en que la administradora obtuvo la información. |
| 9 | Periodo remuneración | Numérico | aaaaMM |
|  |  |  | Para el cálculo de gravamen se consultará este periodo. |
|  |  |  | “202508 contiene la foto de último día de julio.” |
| *Este archivo presenta más de 9 millones de registros mensuales |  |  |  |
| 13247802 | 3 | 1 |  |

### 9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx - Aclarados

| # | Información del campo | Tamaño | L | Ini | Fin | Formato o Contenido |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Tipo Registro | X(01) | 1 | 1 | 1 | A: Aclaración |
| 2 | Código de la Institución | 9(04) | 4 | 2 | 5 | COD_SPEN |
| 3 | RUT Empleador | 9(08) | 8 | 6 | 13 |  |
| 4 | Dígito Verificador RUT Empleador | X(01) | 1 | 14 | 14 |  |
| 5 | Razón Social | X(50) | 50 | 15 | 64 |  |
| 6 | Correo Electrónico Empleador | X(50) | 50 | 65 | 114 |  |
| 7 | Domicilio Empleador | X(100) | 100 | 115 | 214 | Calle, número, resto |
| 8 | Comuna Empleador | 9(05) | 5 | 215 | 219 | Códigos de comunas indicado por la SP |
| 9 | RUT Afiliado | 9(08) | 8 | 220 | 227 |  |
| 10 | Dígito Verificador RUT Afiliado | X(1) | 1 | 228 | 228 |  |
| 11 | Apellido Paterno Afiliado | X(20) | 20 | 229 | 248 |  |
| 12 | Apellido Materno Afiliado | X(20) | 20 | 249 | 268 |  |
| 13 | Nombres Afiliado | X(30) | 30 | 269 | 298 |  |
| 14 | Tipo Producto | 9(02) | 2 | 299 | 300 | 10: Compensación expectativa de vida |
| 15 | Periodo Devengado | 9(08) | 8 | 301 | 308 | Formato aaaammdd |
| 16 | Remuneración Imponible | 9(09) | 9 | 309 | 317 | En Pesos sin decimales |
| 17 | Monto nominal de la cotización | 9(09) | 9 | 318 | 326 | En Pesos sin decimales |
| 18 | Fecha de Pago | 9(08) | 8 | 327 | 334 | Formato aaaammdd |
| 19 | Causal de aclaración | 9(02) | 2 | 335 | 336 | Causales informadas en el acta |
| 20 | Código Origen | 9(04) | 4 | 337 | 340 | 1099: Ceses AFC. 1111: Cese Previred. 2222: Movimiento de personal retroactivo. 9999: Planillas recaudación otras entidades. 5555: Ceses Dirección del Trabajo. |
| 21 | Fecha de Inicio | 9(08) | 8 | 341 | 348 | Formato aaaammdd |
| 22 | Fecha de Término | 9(08) | 8 | 349 | 356 | Formato aaaammdd |
| 23 | AFP donde se pagó | 9(04) | 4 | 357 | 360 | Cuando exista pago en Previred |

### 9.- Estructura Archivos SUCC-AFP_MP.xlsx - Aclarados (Previred)

| # | Información del campo | Tamaño | L | Ini | Fin | Formato o Contenido |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Tipo Registro | X(01) | 1 | 1 | 1 | A: Aclaración |
| 2 | Código de la IIPP | 9(04) | 4 | 2 | 5 | 1200: IPS Seguro Social |
| 3 | RUT Empleador | 9(08) | 8 | 6 | 13 |  |
| 4 | Dígito Verificador RUT Empleador | X(01) | 1 | 14 | 14 |  |
| 5 | Razón Social | X(50) | 50 | 15 | 64 |  |
| 6 | Correo Electrónico Empleador | X(50) | 50 | 65 | 114 |  |
| 7 | Domicilio Empleador | X(100) | 100 | 115 | 214 | Calle, número, resto |
| 8 | Comuna Empleador | 9(05) | 5 | 215 | 219 | Códigos de comunas indicado por la SP |
| 9 | RUT Afiliado | 9(08) | 8 | 220 | 227 |  |
| 10 | Dígito Verificador RUT Afiliado | X(1) | 1 | 228 | 228 |  |
| 11 | Apellido Paterno Afiliado | X(20) | 20 | 229 | 248 |  |
| 12 | Apellido Materno Afiliado | X(20) | 20 | 249 | 268 |  |
| 13 | Nombres Afiliado | X(30) | 30 | 269 | 298 |  |
| 14 | Tipo Producto | 9(02) | 2 | 299 | 300 | 10: Compensación expectativa de vida |
| 15 | Periodo Devengado | 9(08) | 8 | 301 | 308 | Formato aaaammdd |
| 16 | Remuneración Imponible | 9(09) | 9 | 309 | 317 | En Pesos sin decimales |
| 17 | Monto nominal de la cotización | 9(09) | 9 | 318 | 326 | En Pesos sin decimales |
| 18 | Fecha de Pago | 9(08) | 8 | 327 | 334 | Formato aaaammdd |
| 19 | Causal de aclaración | 9(02) | 2 | 335 | 336 | Causales informadas en el acta |
| 20 | Código Origen | 9(04) | 4 | 337 | 340 | 1099: Ceses AFC. 1111: Base de datos Previred. 2222: Movimiento de personal retroactivo. 9999: Planillas recaudación otras entidades. 5555: Ceses Dirección del Trabajo. |
| 21 | Fecha de Inicio | 9(08) | 8 | 341 | 348 | Formato aaaammdd |
| 22 | Fecha de Término | 9(08) | 8 | 349 | 356 | Formato aaaammdd |
| 23 | AFP donde se pagó | 9(04) | 4 | 357 | 360 | Cuando exista pago en Previred |

### 9.- Estructura Archivos SUCC-AFP_MP.xlsx - Regularizados

| # | Información del campo | Tamaño | L | Ini | Fin | Formato o Contenido |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Tipo Registro | X(01) | 1 | 1 | 1 | R: Regularización |
| 2 | Código de la Institucion | 9(04) | 4 | 2 | 5 | 1200: IPS Seguro Social |
| 3 | RUT Empleador | 9(08) | 8 | 6 | 13 |  |
| 4 | Dígito Verificador RUT Empleador | X(01) | 1 | 14 | 14 |  |
| 5 | Razón Social | X(50) | 50 | 15 | 64 |  |
| 6 | Correo Electrónico Empleador | X(50) | 50 | 65 | 114 |  |
| 7 | Domicilio Empleador | X(100) | 100 | 115 | 214 | Calle, número, resto |
| 8 | Comuna Empleador | 9(05) | 5 | 215 | 219 | Códigos de comunas indicado por la SP |
| 9 | RUT Afiliado | 9(08) | 8 | 220 | 227 |  |
| 10 | Dígito Verificador RUT Afiliado | X(1) | 1 | 228 | 228 |  |
| 11 | Apellido Paterno Afiliado | X(20) | 20 | 229 | 248 |  |
| 12 | Apellido Materno Afiliado | X(20) | 20 | 249 | 268 |  |
| 13 | Nombres Afiliado | X(30) | 30 | 269 | 298 |  |
| 14 | Tipo Producto | 9(02) | 2 | 299 | 300 | 10: Compensación expectativa de vida |
| 15 | Periodo Devengado | 9(08) | 8 | 301 | 308 | Formato aaaammdd |
| 16 | Remuneración Imponible | 9(09) | 9 | 309 | 317 | En Pesos sin decimales |
| 17 | Monto nominal de la cotización | 9(09) | 9 | 318 | 326 | En Pesos sin decimales |
| 18 | Fecha de Pago | 9(08) | 8 | 327 | 334 | Formato aaaammdd cuando causal es 11; 20; 30; 40; 53. |
| 19 | Causal de regularización | 9(02) | 2 | 335 | 336 | Causales Informadas en Actas |
| 20 | Código Origen | 9(04) | 4 | 337 | 340 | Códigos de origen de la regularización Previred 1111 |
| 21 | Fecha Inicio | 9(08) | 8 | 341 | 348 | Puede ser 00000000 |
| 22 | Fecha Término | 9(08) | 8 | 349 | 356 | Puede ser 00000000 |
| 23 | AFP donde se pagó | 9(04) | 4 | 357 | 360 | Código de la AFP de la planilla de pago |

### 9.- Estructura Archivos SUCC-AFP_MP.xlsx - Rebajas

| # | Información del campo | Tamaño | L | Ini | Fin | Formato o Contenido |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Tipo Registro | X(01) | 1 | 1 | 1 | B: Rebajas (IPS) |
| 2 | Código de la IIPP | 9(04) | 4 | 2 | 5 | 1200: IPS Seguro Social |
| 3 | RUT Empleador | 9(08) | 8 | 6 | 13 |  |
| 4 | Dígito Verificador RUT Empleador | X(01) | 1 | 14 | 14 |  |
| 5 | RUT Afiliado | 9(08) | 8 | 15 | 22 |  |
| 6 | Dígito Verificador RUT Afiliado | X(1) | 1 | 23 | 23 |  |
| 7 | Tipo Producto | 9(02) | 2 | 24 | 25 | 10: Compensación expectativa de vida |
| 8 | Periodo Devengado | 9(08) | 8 | 26 | 33 | Formato aaaammdd Siendo dd="01" |
| 9 | Causal de rebaja | 9(02) | 2 | 34 | 35 | Informa los códigos de las causales de Regularización o exclusión |
| 10 | Fecha de Inicio | 9(08) | 8 | 36 | 43 | Formato aaaammdd |
| 11 | Fecha de Término | 9(08) | 8 | 44 | 51 | Formato aaaammdd |

## 5. Tipos de datos esperados

| Archivo/hoja | Campo | Tipo/Formato detectado | Largo/Tamano |
| --- | --- | --- | --- |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Folio único de la Planilla de Deuda de la Institución (ID_DEUDA) | 9(12) | 9(12) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Tipo de Registro de Deudas | 9(02) | 9(02) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | N°planilla deuda Solo DNP (Folio PreviRed) | 9(16) | 9(16) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Código Institución | 9(04) | 9(04) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Fecha de Generación de la Remesa (Fecha de Envío de Deuda) | 9(08) | 9(08) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | RUT Empleador | 9(08) | 9(08) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Dígito Verificador RUT Empleador | X(1) | X(1) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Nombre o Razón Social del Empleador | X(100) | X(100) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Cód. de Act. económica | 9(06) | 9(06) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Rut Rep. Legal Empleador | 9(08) | 9(08) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Dígito verificador Rut Rep. Legal Empleador | X(1) | X(1) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Nombre Rep. Legal | X(100) | X(100) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Correo Electrónico Empleador | X(100) | X(100) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Domicilio Empleador | X(100) | X(100) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Comuna Empleador | 9(05) | 9(05) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Región Empleador | 9(02) | 9(02) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Teléfono Fijo | 9(15) | 9(15) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Teléfono Celular | 9(15) | 9(15) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Periodo Devengado (Del mes de remuneración) | 9(06) | 9(06) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Total Monto nominal de la cotización adeudada | 9(15) | 9(15) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Numero de Trabajadores Informados en el detalle de deudas | 9(5) | 9(5) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Indicador Empleador Fallecido | X(1) | X(1) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Fecha de Generación Deuda | 9(08) | 9(08) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Filer | 9(25) | 9(25) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Filer | X(25) | X(25) |
| `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Regularizados | Tipo Registro | X(01) | X(01) |
| `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Regularizados | Código de la Institucion | 9(04) | 9(04) |
| `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Regularizados | RUT Empleador | 9(08) | 9(08) |
| `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Regularizados | Dígito Verificador RUT Empleador | X(01) | X(01) |
| `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Regularizados | Razón Social | X(50) | X(50) |
| `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Regularizados | Correo Electrónico Empleador | X(50) | X(50) |
| `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Regularizados | Domicilio Empleador | X(100) | X(100) |
| `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Regularizados | Comuna Empleador | 9(05) | 9(05) |
| `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Regularizados | RUT Afiliado | 9(08) | 9(08) |
| `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Regularizados | Dígito Verificador RUT Afiliado | X(1) | X(1) |
| `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Regularizados | Apellido Paterno Afiliado | X(20) | X(20) |
| `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Regularizados | Apellido Materno Afiliado | X(20) | X(20) |
| `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Regularizados | Nombres Afiliado | X(30) | X(30) |
| `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Regularizados | Tipo Producto | 9(02) | 9(02) |
| `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Regularizados | Periodo Devengado | 9(08) | 9(08) |
| `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Regularizados | Remuneración Imponible | 9(09) | 9(09) |
| `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Regularizados | Monto nominal de la cotización | 9(09) | 9(09) |
| `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Regularizados | Fecha de Pago | 9(08) | 9(08) |
| `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Regularizados | Causal de regularización | 9(02) | 9(02) |
| `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Regularizados | Código Origen | 9(04) | 9(04) |
| `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Regularizados | Fecha Inicio | 9(08) | 9(08) |
| `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Regularizados | Fecha Término | 9(08) | 9(08) |
| `10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Regularizados | AFP donde se pagó | 9(04) | 9(04) |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Folio único de la Planilla de Deuda de la Institución (ID_DEUDA) | 9(12) | 9(12) |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Código Institución | 9(04) | 9(04) |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | RUT Afiliado | 9(08) | 9(08) |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Dígito Verificador RUT Afiliado | X(1) | X(1) |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Apellido Paterno Afiliado | X(30) | X(30) |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Apellido Materno Afiliado | X(30) | X(30) |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Nombres Afiliado | X(50) | X(50) |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Remuneración Imponible | 9(12) | 9(12) |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Tipo Producto (codigo Rubro) | 9(02) | 9(02) |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Monto Nominal Adeudado | 9(12) | 9(12) |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Correo Electrónico Afiliados | X(100) | X(100) |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Domicilio Afiliado | X(100) | X(100) |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Comuna Afiliado | 9(05) | 9(05) |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Región Afiliado | 9(02) | 9(02) |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Teléfono Fijo | 9(15) | 9(15) |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Teléfono Celular | 9(15) | 9(15) |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Indicador de Afiliado Fallecido | X(1) | X(1) |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Fecha de Nacimiento | 9(8) | 9(8) |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Filer | 9(25) | 9(25) |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Filer | X(25) | X(25) |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Total Largo de Registros | 457 | 457 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Tipo Registro | Char | 1 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Numero ID_DEUDA (AFP) | Numérico | 12 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Código de identificación de AFP | Numérico | 4 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Tipo Rebaja | Numérico | 2 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Número de Folio Pago PreviRed o manual | Numérico | 16 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | PER_COTIZA | aaaamm | 6 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Tipo Pago | Char | 1 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Notificación judicial por Email | Char | 1 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Rut del Empleador | Numérico | 9 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Digito Verificador Empleador | Char | 1 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Razón Social del Empleador | Char | 50 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Rut del representante legal | Numérico | 9 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Digito Verificador Representante Legal | Char | 1 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Nombre completo representante legal | Char | 50 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Fecha de la operación | aaaammdd | 8 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Fecha de la Acreditación | aaaammdd | 8 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Rut del pagador | Numérico | 9 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Digito Verificador Pagador | Char | 1 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Tipo de Pagador | Char | 2 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Correo electrónico del Pagador | Char | 50 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Tipo de planilla | Char | 2 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Estado Deuda | Char | 2 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Tipo de deuda | Char | 2 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Número trabajadores Empresa | Numérico | 12 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Folio original Previred (DNP) | Numérico | 16 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | RIT (Letra - Correlativo – año) | Char | 12 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Tribunal | Numérico | 6 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Rut Empresa Mandante | Numérico | 9 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Rut Empresa Mandante dv | Char | 1 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Monto Nominal Pagado | Numérico | 12 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Monto por reajuste, Intereses y Recargo por trabajador | Numérico | 12 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Monto Costas Personales | Numérico | 12 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Monto Costas Procesales | Numérico | 12 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Tipo Registro | Char | 1 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Numero ID_DEUDA (AFP) | Numérico | 12 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Rut del Trabajador | Numérico | 9 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Digito Verificador del Trabajador | Char | 1 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Apellido paterno del Trabajador | Char | 30 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Apellido materno del Trabajador | Char | 30 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Nombres del Trabajador | Char | 50 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Renta Imponible del trabajador para cotización Obligatoria | Numérico | 12 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Rubro | Numérico | 2 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Código de movimiento de personal | Numérico | 2 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Fecha de inicio de movimiento personal | aaaammdd | 8 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Fecha de Término de movimiento personal | aaaammdd | 8 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Monto Nominal Pagado | Numérico | 12 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Monto por reajuste, Intereses y Recargo por trabajador | Numérico | 12 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Total Días cubiertos con el subsidio | Numérico | 4 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Nombre Puesto de trabajo | Char | 50 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Cotización Por trabajos pesados | Numérico | 12 |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Tipo de Pago | Numérico | 2 |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | RUT Empleador | 9(08) | 9(08) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Dígito Verificador RUT Empleador | X(01) | X(01) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Nombre o Razón Social del Empleador | X(100) | X(100) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Rut Rep. Legal Empleador | 9(08) | 9(08) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Dígito verificador Rut Rep. Legal Empleador | X(01) | X(01) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Nombre Rep. Legal | X(100) | X(100) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Correo Electrónico Empleador (1) | X(100) | X(100) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Domicilio Empleador (1) | X(100) | X(100) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Comuna Empleador (1) | 9(05) | 9(05) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Región Empleador (1) | 9(02) | 9(02) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Teléfono Fijo (1) | 9(15) | 9(15) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Teléfono Celular (1) | 9(15) | 9(15) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Fecha de generación del Contacto (1) | 9(8) | 9(8) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Correo Electrónico Empleador (2) | X(100) | X(100) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Domicilio Empleador (2) | X(100) | X(100) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Comuna Empleador (2) | 9(05) | 9(05) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Región Empleador (2) | 9(02) | 9(02) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Teléfono Fijo (2) | 9(15) | 9(15) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Teléfono Celular (2) | 9(15) | 9(15) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Fecha de generación del Contacto (2) | 9(8) | 9(8) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Correo Electrónico Empleador (3) | X(100) | X(100) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Domicilio Empleador (3) | X(100) | X(100) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Comuna Empleador (3) | 9(05) | 9(05) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Región Empleador (3) | 9(02) | 9(02) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Teléfono Fijo (3) | 9(15) | 9(15) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Teléfono Celular (3) | 9(15) | 9(15) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Fecha de generación del Contacto (3) | 9(8) | 9(8) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Filer | 9(50) | 9(50) |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Total Largo de Registros | 1003 | 1003 |
| `7.- Maestro de Fondos_MDF.xlsx` / MDF | Rut Afiliado | Numérico |  |
| `7.- Maestro de Fondos_MDF.xlsx` / MDF | Digito Verificador Rut Afiliado | Texto |  |
| `7.- Maestro de Fondos_MDF.xlsx` / MDF | Indicadores de Cuentas Personales | Numérico |  |
| `7.- Maestro de Fondos_MDF.xlsx` / MDF | Fondo 1 | Texto |  |
| `7.- Maestro de Fondos_MDF.xlsx` / MDF | Distribución Fondo 1 | Numérico |  |
| `7.- Maestro de Fondos_MDF.xlsx` / MDF | Fondo 2 | Texto |  |
| `7.- Maestro de Fondos_MDF.xlsx` / MDF | Distribución Fondo 2 | Numérico |  |
| `7.- Maestro de Fondos_MDF.xlsx` / MDF | Fecha de la información. | Texto |  |
| `7.- Maestro de Fondos_MDF.xlsx` / MDF | Periodo remuneración | Numérico |  |
| `7.- Maestro de Fondos_MDF.xlsx` / MDF | 3 | 1 |  |
| `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Aclarados | Tipo Registro | X(01) | X(01) |
| `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Aclarados | Código de la Institución | 9(04) | 9(04) |
| `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Aclarados | RUT Empleador | 9(08) | 9(08) |
| `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Aclarados | Dígito Verificador RUT Empleador | X(01) | X(01) |
| `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Aclarados | Razón Social | X(50) | X(50) |
| `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Aclarados | Correo Electrónico Empleador | X(50) | X(50) |
| `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Aclarados | Domicilio Empleador | X(100) | X(100) |
| `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Aclarados | Comuna Empleador | 9(05) | 9(05) |
| `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Aclarados | RUT Afiliado | 9(08) | 9(08) |
| `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Aclarados | Dígito Verificador RUT Afiliado | X(1) | X(1) |
| `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Aclarados | Apellido Paterno Afiliado | X(20) | X(20) |
| `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Aclarados | Apellido Materno Afiliado | X(20) | X(20) |
| `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Aclarados | Nombres Afiliado | X(30) | X(30) |
| `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Aclarados | Tipo Producto | 9(02) | 9(02) |
| `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Aclarados | Periodo Devengado | 9(08) | 9(08) |
| `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Aclarados | Remuneración Imponible | 9(09) | 9(09) |
| `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Aclarados | Monto nominal de la cotización | 9(09) | 9(09) |
| `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Aclarados | Fecha de Pago | 9(08) | 9(08) |
| `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Aclarados | Causal de aclaración | 9(02) | 9(02) |
| `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Aclarados | Código Origen | 9(04) | 9(04) |
| `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Aclarados | Fecha de Inicio | 9(08) | 9(08) |
| `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Aclarados | Fecha de Término | 9(08) | 9(08) |
| `9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx` / Aclarados | AFP donde se pagó | 9(04) | 9(04) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Aclarados (Previred) | Tipo Registro | X(01) | X(01) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Aclarados (Previred) | Código de la IIPP | 9(04) | 9(04) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Aclarados (Previred) | RUT Empleador | 9(08) | 9(08) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Aclarados (Previred) | Dígito Verificador RUT Empleador | X(01) | X(01) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Aclarados (Previred) | Razón Social | X(50) | X(50) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Aclarados (Previred) | Correo Electrónico Empleador | X(50) | X(50) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Aclarados (Previred) | Domicilio Empleador | X(100) | X(100) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Aclarados (Previred) | Comuna Empleador | 9(05) | 9(05) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Aclarados (Previred) | RUT Afiliado | 9(08) | 9(08) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Aclarados (Previred) | Dígito Verificador RUT Afiliado | X(1) | X(1) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Aclarados (Previred) | Apellido Paterno Afiliado | X(20) | X(20) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Aclarados (Previred) | Apellido Materno Afiliado | X(20) | X(20) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Aclarados (Previred) | Nombres Afiliado | X(30) | X(30) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Aclarados (Previred) | Tipo Producto | 9(02) | 9(02) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Aclarados (Previred) | Periodo Devengado | 9(08) | 9(08) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Aclarados (Previred) | Remuneración Imponible | 9(09) | 9(09) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Aclarados (Previred) | Monto nominal de la cotización | 9(09) | 9(09) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Aclarados (Previred) | Fecha de Pago | 9(08) | 9(08) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Aclarados (Previred) | Causal de aclaración | 9(02) | 9(02) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Aclarados (Previred) | Código Origen | 9(04) | 9(04) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Aclarados (Previred) | Fecha de Inicio | 9(08) | 9(08) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Aclarados (Previred) | Fecha de Término | 9(08) | 9(08) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Aclarados (Previred) | AFP donde se pagó | 9(04) | 9(04) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Regularizados | Tipo Registro | X(01) | X(01) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Regularizados | Código de la Institucion | 9(04) | 9(04) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Regularizados | RUT Empleador | 9(08) | 9(08) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Regularizados | Dígito Verificador RUT Empleador | X(01) | X(01) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Regularizados | Razón Social | X(50) | X(50) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Regularizados | Correo Electrónico Empleador | X(50) | X(50) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Regularizados | Domicilio Empleador | X(100) | X(100) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Regularizados | Comuna Empleador | 9(05) | 9(05) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Regularizados | RUT Afiliado | 9(08) | 9(08) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Regularizados | Dígito Verificador RUT Afiliado | X(1) | X(1) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Regularizados | Apellido Paterno Afiliado | X(20) | X(20) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Regularizados | Apellido Materno Afiliado | X(20) | X(20) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Regularizados | Nombres Afiliado | X(30) | X(30) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Regularizados | Tipo Producto | 9(02) | 9(02) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Regularizados | Periodo Devengado | 9(08) | 9(08) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Regularizados | Remuneración Imponible | 9(09) | 9(09) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Regularizados | Monto nominal de la cotización | 9(09) | 9(09) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Regularizados | Fecha de Pago | 9(08) | 9(08) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Regularizados | Causal de regularización | 9(02) | 9(02) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Regularizados | Código Origen | 9(04) | 9(04) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Regularizados | Fecha Inicio | 9(08) | 9(08) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Regularizados | Fecha Término | 9(08) | 9(08) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Regularizados | AFP donde se pagó | 9(04) | 9(04) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Rebajas | Tipo Registro | X(01) | X(01) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Rebajas | Código de la IIPP | 9(04) | 9(04) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Rebajas | RUT Empleador | 9(08) | 9(08) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Rebajas | Dígito Verificador RUT Empleador | X(01) | X(01) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Rebajas | RUT Afiliado | 9(08) | 9(08) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Rebajas | Dígito Verificador RUT Afiliado | X(1) | X(1) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Rebajas | Tipo Producto | 9(02) | 9(02) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Rebajas | Periodo Devengado | 9(08) | 9(08) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Rebajas | Causal de rebaja | 9(02) | 9(02) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Rebajas | Fecha de Inicio | 9(08) | 9(08) |
| `9.- Estructura Archivos SUCC-AFP_MP.xlsx` / Rebajas | Fecha de Término | 9(08) | 9(08) |

## 6. Campos obligatorios

| Archivo/hoja | Campo | Evidencia |
| --- | --- | --- |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Folio único de la Planilla de Deuda de la Institución (ID_DEUDA) | Obligatorio |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Tipo de Registro de Deudas | Obligatorio |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | N°planilla deuda Solo DNP (Folio PreviRed) | Obligatorio |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Código Institución | Obligatorio |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Fecha de Generación de la Remesa (Fecha de Envío de Deuda) | Obligatorio |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | RUT Empleador | Obligatorio |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Dígito Verificador RUT Empleador | Obligatorio |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Nombre o Razón Social del Empleador | Obligatorio |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Cód. de Act. económica | Obligatorio (Tipo de deudas DNP = 01 / DNPA = 07) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Rut Rep. Legal Empleador | Obligatorio Solo tipo deuda / DNP (1) y DNPA (7) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Correo Electrónico Empleador | Obligatorio Solo tipo deuda = DNP (1) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Domicilio Empleador | Obligatorio |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Comuna Empleador | Obligatorio |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Región Empleador | Obligatorio |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Teléfono Fijo | Obligatorio Solo si el campo 18 se registra sin datos |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Teléfono Celular | Obligatorio Solo si el campo 17 se registra sin datos |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Periodo Devengado (Del mes de remuneración) | Obligatorio; Obligatorio (YYYYMM) |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Total Monto nominal de la cotización adeudada | Obligatorio |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Numero de Trabajadores Informados en el detalle de deudas | Obligatorio |
| `1- Esquema Deudas Empleador_SUCC-AFP.xlsx` / Esquema Deudas | Fecha de Generación Deuda | Obligatorio; Obligatorio (YYYYMMDD) / cuando la AFP genero en sus sistemas la Deuda |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Folio único de la Planilla de Deuda de la Institución (ID_DEUDA) | Obligatorio |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Código Institución | Obligatorio |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | RUT Afiliado | Obligatorio |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Dígito Verificador RUT Afiliado | Obligatorio |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Apellido Paterno Afiliado | Obligatorio |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Nombres Afiliado | Obligatorio |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Remuneración Imponible | Obligatorio Para el producto CCICO / CAI |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Tipo Producto (codigo Rubro) | Obligatorio |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Monto Nominal Adeudado | Obligatorio |
| `2- Esquema Deudas Detalles_SUCC-AFP.xlsx` / Esquema Deudas | Indicador de Afiliado Fallecido | Obligatorio |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Tipo Registro | obligatorio |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Numero ID_DEUDA (AFP) | obligatorio |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Código de identificación de AFP | obligatorio |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Tipo Rebaja | obligatorio |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Número de Folio Pago PreviRed o manual | obligatorio (Solo para TIPO_REBAJA = 01 y 03) |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | PER_COTIZA | obligatorio |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Notificación judicial por Email | obligatorio (Solo para TIPO_REBAJA = 01 y 03) |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Rut del Empleador | obligatorio |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Digito Verificador Empleador | obligatorio |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Razón Social del Empleador | obligatorio |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Fecha de la operación | obligatorio (Solo para TIPO_REBAJA = 01 y 03) |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Fecha de la Acreditación | obligatorio (Solo para TIPO_REBAJA = 01 y 03) |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Tipo de planilla | obligatorio (Solo para TIPO_REBAJA = 01 y 03) |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Tipo de deuda | obligatorio |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Número trabajadores Empresa | obligatorio |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Folio original Previred (DNP) | obligatorio |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Monto Nominal Pagado | obligatorio |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 1 Registro Empleador | Monto por reajuste, Intereses y Recargo por trabajador | obligatorio (Solo para TIPO_REBAJA = 01 y 03) |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Tipo Registro | obligatorio |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Numero ID_DEUDA (AFP) | obligatorio |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Rut del Trabajador | obligatorio |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Digito Verificador del Trabajador | obligatorio |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Apellido paterno del Trabajador | obligatorio |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Nombres del Trabajador | obligatorio |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Renta Imponible del trabajador para cotización Obligatoria | obligatorio |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Rubro | obligatorio |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Monto Nominal Pagado | obligatorio |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Monto por reajuste, Intereses y Recargo por trabajador | obligatorio |
| `3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx` / 2 Registro Detalle Trabajador | Tipo de Pago | obligatorio |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | RUT Empleador | Obligatorio. |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Dígito Verificador RUT Empleador | Obligatorio. |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Nombre o Razón Social del Empleador | Obligatorio. |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Correo Electrónico Empleador (1) | Obligatorio. |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Domicilio Empleador (1) | Obligatorio. |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Comuna Empleador (1) | Obligatorio. |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Región Empleador (1) | Obligatorio. |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Teléfono Fijo (1) | Obligatorio.; Es obligatorio en la medida que no se entregue el campo N°12 |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Teléfono Celular (1) | Obligatorio.; Es obligatorio en la medida que no se entregue el campo N°11 |
| `4. Esquema Datos Demográficos_SUCC-AFP.xlsx` / Demográfico | Fecha de generación del Contacto (1) | Obligatorio. |

## 7. Catalogos detectados

### Codigos AFP-IPS-AFC (`1- Esquema Deudas Empleador_SUCC-AFP.xlsx`)

| ID_ADM_INTERNO | COD_ADM | COD_ADM_ALFA | NOMBRE |
| --- | --- | --- | --- |
| 1 | 1000 | AF | IPS |
| 2 | 1003 | CU | AFP CUPRUM S.A. |
| 3 | 1005 | HA | AFP HABITAT |
| 4 | 1008 | PR | AFP PROVIDA |
| 5 | 1032 | PM | AFP PLANVITAL S.A. |
| 6 | 1033 | CA | AFP CAPITAL S.A. |
| 7 | 1034 | MO | AFP MODELO |
| 8 | 1035 | UN | AFP UNO |
| 9 | 1099 | AF | AFC |
| 10 | 1100 | SU | SUCC |
| 11 | 1200 | AF | FAPP |

### tipos de deudas (`1- Esquema Deudas Empleador_SUCC-AFP.xlsx`)

| Tipo Registro Deudas | Detalle | Proceso de Cobranza | Insituciónes de Gestión |
| --- | --- | --- | --- |
| 01 | Declaración y No Pago (DNP) | Prejudicial y Judicial | Cobranza TGR / CAPJ-SITCO |
| 02 | Cheque Protestado No Aportado | Judicial | CAPJ-SITCO |
| 03 | Reclamo Trabajador, Normativo | Judicial | CAPJ-SITCO |
| 04 | Reclamo Art. 4°, Ley 17.322 | Judicial | CAPJ-SITCO |
| 05 | Planilla Descuadrada (Complementarias) | Prejudicial | SUCC - PreviRed |
| 06 | Demanda Laboral (Sentencias) | Judicial | CAPJ-SITCO |
| 07 | Declaración y No Pago Automática (DNPA) | Prejudicial y Judicial | Cobranza TGR / CAPJ-SITCO |
| 08 | Acta de Fiscalización | Judicial | CAPJ-SITCO |
| 09 | Afiliado independiente | Prejudicial | SUCC |
| 10 | Mora Presunta | Aclaración | FONASA/ISAPRES/AFC/TGR/SII |

### tipos de deudas (`2- Esquema Deudas Detalles_SUCC-AFP.xlsx`)

| Tipo Registro Deudas | Detalle | Proceso de Cobranza | Insituciónes de Gestión |
| --- | --- | --- | --- |
| 01 | Declaración y No Pago (DNP) | Prejudicial y Judicial | Cobranza TGR / CAPJ-SITCO |
| 02 | Cheque Protestado No Aportado | Judicial | CAPJ-SITCO |
| 03 | Reclamo Trabajador, Normativo | Judicial | CAPJ-SITCO |
| 04 | Reclamo Art. 4°, Ley 17.322 | Judicial | CAPJ-SITCO |
| 05 | Planilla Descuadrada (Complementarias) | Prejudicial | SUCC - PreviRed |
| 06 | Demanda Laboral (Sentencias) | Judicial | CAPJ-SITCO |
| 07 | Declaración y No Pago Automática (DNPA) | Prejudicial y Judicial | Cobranza TGR / CAPJ-SITCO |
| 08 | Acta de Fiscalización | Judicial | CAPJ-SITCO |
| 09 | Afiliado independiente | Prejudicial | SUCC |
| 10 | Mora Presunta | Aclaración | FONASA/ISAPRES/AFC/TGR/SII |

### Codigos AFP-IPS-AFC (`2- Esquema Deudas Detalles_SUCC-AFP.xlsx`)

| ID_ADM_INTERNO | COD_ADM | COD_ADM_ALFA | NOMBRE |
| --- | --- | --- | --- |
| 1 | 1000 | AF | IPS |
| 2 | 1003 | CU | AFP CUPRUM S.A. |
| 3 | 1005 | HA | AFP HABITAT |
| 4 | 1008 | PR | AFP PROVIDA |
| 5 | 1032 | PM | AFP PLANVITAL S.A. |
| 6 | 1033 | CA | AFP CAPITAL S.A. |
| 7 | 1034 | MO | AFP MODELO |
| 8 | 1035 | UN | AFP UNO |
| 9 | 1099 | AF | AFC |
| 10 | 1100 | SU | SUCC |
| 11 | 1200 | AF | FAPP |

### rubro (`2- Esquema Deudas Detalles_SUCC-AFP.xlsx`)

| Código | Glosa | PRODUCTO |
| --- | --- | --- |
| 1 | Cotización obligatoria | CCO |
| 2 | Cotización Voluntaria | CCV / APV |
| 3 | APV colectivo trabajador | CVC / APVC |
| 4 | Deposito convenido | CDC |
| 5 | Afiliado Voluntario | CAF |
| 6 | indemnización TCP | CAI |
| 7 | Ahorro Voluntario | CAV |
| 8 | Trabajo pesado | CCO |
| 9 | Seguro de cesantía empleador | CCO |
| 10 | Aporte SIS | CCICO |
| 11 | Comisión | CCO |
| 12 | APV colectivo empleador | APVC |
| 13 | Indemnización sustitutiva | CAI |

### tipos de deudas (`3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx`)

| Tipo Registro Deudas | Detalle | Proceso de Cobranza | Insituciónes de Gestión | Deuda REME |
| --- | --- | --- | --- | --- |
| 01 | Declaración y No Pago (DNP) | Prejudicial y Judicial | Cobranza TGR / CAPJ-SITCO | SI |
| 02 | Cheque Protestado No Aportado | Judicial | CAPJ-SITCO | SI |
| 03 | Reclamo Trabajador, Normativo | Judicial | CAPJ-SITCO | SI |
| 04 | Reclamo Art. 4°, Ley 17.322 | Judicial | CAPJ-SITCO | NO |
| 05 | Planilla Descuadrada (Complementarias) | Prejudicial | SUCC - PreviRed | SI |
| 06 | Demanda Laboral (Sentencias) | Judicial | CAPJ-SITCO | NO |
| 07 | Declaración y No Pago Automática (DNPA) | Prejudicial y Judicial | Cobranza TGR / CAPJ-SITCO | SI |
| 08 | Acta de Fiscalización | Judicial | CAPJ-SITCO | NO |
| 09 | Afiliado independiente | Prejudicial | SUCC | SI |
| 10 | Mora Presunta | Aclaración | FONASA/ISAPRES/AFC/TGR/SII | NO |

### Codigos AFP-IPS-AFC (`3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx`)

| ID_ADM_INTERNO | COD_ADM | NOMBRE | Col 4 |
| --- | --- | --- | --- |
| 1 | 1000 | IPS |  |
| 2 | 1003 | AFP CUPRUM S.A. |  |
| 3 | 1005 | AFP HABITAT |  |
| 4 | 1008 | AFP PROVIDA |  |
| 5 | 1032 | AFP PLANVITAL S.A. |  |
| 6 | 1033 | AFP CAPITAL S.A. |  |
| 7 | 1034 | AFP MODELO |  |
| 8 | 1035 | AFP UNO |  |
| 9 | 1099 | AFC |  |
| 10 | 1100 | SUCC |  |
| 11 | 1200 | FAPP | **AGREGADO EL 16/04 CON AXITY |

### rubro (`3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx`)

| Código | Glosa |
| --- | --- |
| 1 | Cotización obligatoria |
| 2 | Cotización Voluntaria |
| 3 | APV colectivo trabajador |
| 4 | Deposito convenido |
| 5 | Afiliado Voluntario |
| 6 | indemnización TCP |
| 7 | Ahorro Voluntario |
| 8 | Trabajo pesado |
| 9 | Seguro de cesantía empleador |
| 10 | Aporte SIS |
| 11 | Comisión |
| 12 | APV colectivo empleador |
| 13 | Indemnización sustitutiva |

## 8. Entidades participantes

| Entidad | Evidencia detectada en campos/hojas |
| --- | --- |
| AFP / IPS / AFC / institucion administradora | Código Institución, Código de identificación de AFP, Código de la IIPP |
| SUCC | Detectada por nombre de archivo/hoja o contexto del esquema |
| Empleador | Domicilio Empleador, Domicilio Empleador (1), Domicilio Empleador (2), Domicilio Empleador (3), Dígito Verificador RUT Empleador, Nombre o Razón Social del Empleador, RUT Empleador, Razón Social, Razón Social del Empleador |
| Trabajador / afiliado | Digito Verificador Rut Afiliado, Dígito Verificador RUT Afiliado, Nombres Afiliado, Nombres del Trabajador, RUT Afiliado, Rut Afiliado, Rut del Trabajador |
| Deuda | Folio único de la Planilla de Deuda de la Institución (ID_DEUDA), Numero ID_DEUDA (AFP) |
| Pago | AFP donde se pagó, Fecha de Pago, Número de Folio Pago PreviRed o manual, Tipo Pago, Tipo de Pago |
| Rebaja | Causal de rebaja, Tipo Rebaja |
| Movimiento previsional MP | Causal de aclaración, Causal de regularización, Tipo Registro |
| Fondo / cuenta personal | Digito Verificador Rut Afiliado, Dígito Verificador RUT Afiliado, Indicadores de Cuentas Personales, RUT Afiliado, Rut Afiliado, Tipo Producto, Tipo Producto (codigo Rubro) |

## 9. Relaciones entre archivos

| Relacion detectada | Evidencia |
| --- | --- |
| REME Deudas Empleador -> REMED Deudas Detalle | Ambos esquemas contienen `Folio ?nico de la Planilla de Deuda de la Instituci?n (ID_DEUDA)` y `C?digo Instituci?n`. |
| PAGO/REBAJA Registro Empleador -> PAGODET/REBAJADET Registro Detalle Trabajador | Ambas hojas contienen `Numero ID_DEUDA (AFP)`; la hoja detalle agrega identificacion del trabajador. |
| REME/REMED/PAGO/REBAJA -> catalogo AFP-IPS-AFC | Los archivos usan codigos de institucion/AFP y los catalogos listan `COD_ADM`, `COD_ADM_ALFA` y `NOMBRE`. |
| REMED/PAGO-REBAJA/MP -> catalogo rubro o tipo producto | Los esquemas incluyen rubro/tipo producto y existen hojas de catalogo `rubro` o campos `Tipo Producto`. |
| MP Aclarados/Regularizados/Rebajas -> Empleador y Afiliado | Las estructuras MP comparten RUT/DV empleador y RUT/DV afiliado. |
| MDF Maestro de Fondos -> Afiliado | MDF se estructura por `Rut Afiliado`, `Digito Verificador Rut Afiliado` e indicadores de cuentas personales. |

## 10. Llaves de union probables

| Llave probable | Archivos/hojas donde aparece | Uso probable |
| --- | --- | --- |
| Numero ID_DEUDA (AFP) | 3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx / 1 Registro Empleador; 3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx / 2 Registro Detalle Trabajador | Llave probable, requiere confirmacion funcional. |
| RUT Empleador | 1- Esquema Deudas Empleador_SUCC-AFP.xlsx / Esquema Deudas; 10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx / Regularizados; 4. Esquema Datos Demográficos_SUCC-AFP.xlsx / Demográfico; 9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx / Aclarados ; 9.- Estructura Archivos SUCC-AFP_MP.xlsx / Aclarados (Previred); 9.- Estructura Archivos SUCC-AFP_MP.xlsx / Rebajas; 9.- Estructura Archivos SUCC-AFP_MP.xlsx / Regularizados | Llave probable, requiere confirmacion funcional. |
| D?gito Verificador RUT Empleador | 1- Esquema Deudas Empleador_SUCC-AFP.xlsx / Esquema Deudas; 10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx / Regularizados; 4. Esquema Datos Demográficos_SUCC-AFP.xlsx / Demográfico; 9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx / Aclarados ; 9.- Estructura Archivos SUCC-AFP_MP.xlsx / Aclarados (Previred); 9.- Estructura Archivos SUCC-AFP_MP.xlsx / Rebajas; 9.- Estructura Archivos SUCC-AFP_MP.xlsx / Regularizados | Llave probable, requiere confirmacion funcional. |
| RUT Afiliado | 10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx / Regularizados; 2- Esquema Deudas Detalles_SUCC-AFP.xlsx / Esquema Deudas; 7.- Maestro de Fondos_MDF.xlsx / MDF; 9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx / Aclarados ; 9.- Estructura Archivos SUCC-AFP_MP.xlsx / Aclarados (Previred); 9.- Estructura Archivos SUCC-AFP_MP.xlsx / Rebajas; 9.- Estructura Archivos SUCC-AFP_MP.xlsx / Regularizados | Llave probable, requiere confirmacion funcional. |
| Rut del Trabajador | 3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx / 2 Registro Detalle Trabajador | Llave probable, requiere confirmacion funcional. |
| Digito Verificador Rut Afiliado | 10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx / Regularizados; 2- Esquema Deudas Detalles_SUCC-AFP.xlsx / Esquema Deudas; 7.- Maestro de Fondos_MDF.xlsx / MDF; 9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx / Aclarados ; 9.- Estructura Archivos SUCC-AFP_MP.xlsx / Aclarados (Previred); 9.- Estructura Archivos SUCC-AFP_MP.xlsx / Rebajas; 9.- Estructura Archivos SUCC-AFP_MP.xlsx / Regularizados | Llave probable, requiere confirmacion funcional. |
| PER_COTIZA | 3-Propuesta Esquema Archivos de Pago-Rebajas_SUCC-AFP.xlsx / 1 Registro Empleador | Llave probable, requiere confirmacion funcional. |
| Periodo Devengado | 1- Esquema Deudas Empleador_SUCC-AFP.xlsx / Esquema Deudas; 10- Estructura MP Regularizados REGULARIZADOSMP_Desde AFP-IPS_al_SUCC.xlsx / Regularizados; 9- Estructura MP Aclarados ACLARADOSMP_Desde AFP-IPS_al_SUCC.xlsx / Aclarados ; 9.- Estructura Archivos SUCC-AFP_MP.xlsx / Aclarados (Previred); 9.- Estructura Archivos SUCC-AFP_MP.xlsx / Rebajas; 9.- Estructura Archivos SUCC-AFP_MP.xlsx / Regularizados | Llave probable, requiere confirmacion funcional. |

## 11. Validaciones estructurales sugeridas

| Validacion | Evidencia en esquemas |
| --- | --- |
| Validar nomenclatura del archivo recibido | Los esquemas declaran patrones como REME, REMED, PAGO, PAGODET, REBAJA, REBAJADET, DEMO, MDF, ACLARADOSMP y REGULARIZADOSMP. |
| Validar existencia de estructura esperada segun tipo de archivo | Cada Excel define una o mas hojas/tablas de estructura. |
| Validar cantidad, orden y nombre de campos | Las tablas incluyen posicion, informacion del campo, largo/tamano e inicio/fin en archivos MP. |
| Validar largo fijo en MP | Las hojas MP incluyen columnas `L`, `Ini` y `Fin`. |
| Validar tipo/formato por campo | Los esquemas usan `9(...)`, `X(...)`, `Num?rico`, `Char`, `Texto` y formatos de periodo/fecha. |
| Validar obligatoriedad | Multiples campos estan marcados como `Obligatorio` u `obligatorio`. |
| Validar extension/compresion de MDF | La hoja `Val-Esctruc` indica reglas de `.rar`, `.txt`, nombre del `.txt` y largo de nombre. |
## 12. Validaciones de negocio sugeridas

| Validacion | Sustento detectado |
| --- | --- |
| Modulo 11 para RUT y DV de empleador/afiliado | Los esquemas REME, REMED, DEMO y MDF mencionan validacion Modulo 11 o digito verificador. |
| Consistencia entre codigo de institucion/AFP y catalogos AFP-IPS-AFC | Existen catalogos con codigos administradores y campos de codigo institucion/AFP. |
| Tipo de deuda debe existir en catalogo de tipos de deuda | Hojas `tipos de deudas` listan codigos y detalle. |
| Rubro o tipo producto debe existir en catalogo de rubro/tipo producto | Hojas `rubro` y campos `Tipo Producto` listan codigos/glosas. |
| Pagos/rebajas deben referenciar una deuda informada | `Numero ID_DEUDA (AFP)` aparece en registros de pago/rebaja y detalle. |
| Detalle trabajador debe poder asociarse al registro cabecera por ID_DEUDA | Cabecera y detalle de PAGO/REBAJA comparten `Numero ID_DEUDA (AFP)`. |
| Periodos y fechas deben respetar formatos declarados | Se observan formatos `aaaamm`, `aaaammdd`, `YYYYMMDD` y periodo devengado con dia `01` en MP. |
| MDF debe validar indicadores de cuentas personales contra valores permitidos | La hoja MDF lista indicadores 1 a 7 para cuentas personales. |

## 13. Dudas o ambiguedades encontradas

1. No existe `AGENTS.md`; no fue posible aplicar instrucciones especificas de ese archivo.
2. `README.md` no contiene definiciones funcionales adicionales.
3. Hay dos fuentes para estructuras MP (`9.- Estructura Archivos SUCC-AFP_MP.xlsx` y archivos separados de Aclarados/Regularizados); se debe confirmar cual es la version vigente.
4. El archivo de Pago/Rebajas se denomina propuesta; se debe confirmar si es esquema definitivo.
5. En algunos catalogos aparecen variantes de codigos o nombres (`C?digo Instituci?n`, `C?digo de la IIPP`, `C?digo de identificaci?n de AFP`, `COD_ADM`); se debe normalizar el concepto.
6. La obligatoriedad de algunos campos depende de condiciones, por ejemplo tipo de rebaja o tipo de registro; esas reglas requieren validacion funcional.
7. Los formatos `9(...)`, `X(...)`, `Char`, `Texto` y `Num?rico` deben mapearse a tipos tecnicos definitivos en una etapa posterior.
