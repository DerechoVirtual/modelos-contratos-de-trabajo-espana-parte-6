---
name: indice
description: "Índice de los 32 formularios (parte 6 de 6) de contratación laboral (contratos indefinidos, temporales y formativos, fijos discontinuos, información al trabajador, ETT, relaciones especiales). Úsala cuando el usuario pida un escrito de esta materia y no esté claro qué formulario usar: elige la skill del formulario adecuado. Requiere Jurisprudenciator."
---

# Contratación laboral: índice de formularios (parte 6 de 6)

## Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Convenio colectivo aplicable** (salario, jornada, categorías, faltas y sanciones) → `buscar_convenio` → `leer_convenio`; si sigue vigente o está denunciado, `vigencia_convenio`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

## Cómo elegir

Busca por tipo de documento y título. Cada formulario es una skill de este plugin (`/modelos-contratos-de-trabajo-espana-parte-6:<skill>`). Si dudas entre dos, elige el más reciente o el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md`.

**Este plugin es la parte 6 de 6** de «Contratos de trabajo: indefinidos, temporales y formativos · España». Aquí están: Contratos, cláusulas y anexos (parte), Cartas y comunicaciones a la plantilla, Escritos y solicitudes, Documentos, certificados y modelos oficiales. Si el formulario que se necesita no aparece en este índice, está en otra parte: `modelos-contratos-de-trabajo-espana` (Contratos, cláusulas y anexos (parte)); `modelos-contratos-de-trabajo-espana-parte-2` (Contratos, cláusulas y anexos (parte)); `modelos-contratos-de-trabajo-espana-parte-3` (Contratos, cláusulas y anexos (parte)); `modelos-contratos-de-trabajo-espana-parte-4` (Contratos, cláusulas y anexos (parte)); `modelos-contratos-de-trabajo-espana-parte-5` (Contratos, cláusulas y anexos (parte)). En ese caso, dilo al usuario y pídele que active o instale esa parte; no improvises el escrito sin su formulario.

## Cómo usar el formulario elegido

Invoca su skill. Si esa skill no aparece en tu lista de skills disponibles (puede pasar cuando hay muchas skills instaladas), lee directamente su fichero `SKILL.md`: está en `skills/<skill>/SKILL.md` dentro de este plugin, en la carpeta hermana de la de esta skill `indice` (`../<skill>/SKILL.md`). Síguelo igual que si la hubieras invocado, con el «Texto del formulario» que lleva al final y el `marco.md` de esta skill `indice`.

## Contratos, cláusulas y anexos (7)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 342 | Cláusulas adicionales del contrato de trabajo | 2017 | `clausulas-adicionales-contrato-trabajo-342` |
| 378 | Contrato de patrón de embarcaciones de recreo | 2016 | `contrato-patron-embarcaciones-recreo-378` |
| 385 | Puesta a disposición: contrato | 2015 | `puesta-disposicion-contrato-385` |
| 412 | Acuerdo con voluntarios | 2015 | `acuerdo-voluntarios-412` |
| 413 | Contrato de interinidad de profesor de religión | 2015 | `contrato-interinidad-profesor-religion-413` |
| 414 | Contrato indefinido de profesor de religión | 2015 | `contrato-indefinido-profesor-religion-414` |
| 415 | Contrato de personal civil de establecimientos militares | 2015 | `contrato-personal-civil-establecimientos-militares-415` |

## Cartas y comunicaciones a la plantilla (11)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 9 | Información al trabajador sobre los elementos esenciales del contrato: carta | 2026 | `informacion-trabajador-sobre-elementos-esenciales-9` |
| 32 | Llamamiento a la actividad del fijo discontinuo: comunicación de la empresa | 2024 | `llamamiento-actividad-fijo-discontinuo-comunicacion-32` |
| 34 | Prórroga del contrato de trabajo acogida al Real Decreto: comunicación (en valenciano) | 2024 | `prorroga-contrato-trabajo-acogida-real-decreto-34` |
| 35 | Prórroga del contrato de trabajo acogida al Real Decreto: comunicación (en euskera) | 2024 | `prorroga-contrato-trabajo-acogida-real-decreto-35` |
| 36 | Prórroga del contrato de trabajo acogida al Real Decreto: comunicación (en gallego) | 2024 | `prorroga-contrato-trabajo-acogida-real-decreto-36` |
| 37 | Prórroga del contrato de trabajo acogida al Real Decreto: comunicación (en catalán) | 2024 | `prorroga-contrato-trabajo-acogida-real-decreto-37` |
| 42 | Llamamiento a la actividad de fijos discontinuos: comunicación (en catalán) | 2024 | `llamamiento-actividad-fijos-discontinuos-comunicacion-42` |
| 43 | Llamamiento a la actividad de fijos discontinuos: comunicación (en gallego) | 2024 | `llamamiento-actividad-fijos-discontinuos-comunicacion-43` |
| 44 | Llamamiento a la actividad de fijos discontinuos: comunicación (en euskera) | 2024 | `llamamiento-actividad-fijos-discontinuos-comunicacion-44` |
| 45 | Llamamiento a la actividad de fijos discontinuos: comunicación (en valenciano) | 2024 | `llamamiento-actividad-fijos-discontinuos-comunicacion-45` |
| 353 | Interrupción de actividad del TRADE: comunicación | 2017 | `interrupcion-actividad-trade-comunicacion-353` |

## Escritos y solicitudes (3)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 10 | Pedir información sobre los elementos esenciales de la relación laboral | 2026 | `pedir-informacion-sobre-elementos-esenciales-relacion-10` |
| 182 | Pedir trabajar a distancia | 2020 | `pedir-trabajar-distancia-182` |
| 237 | Pedir que el contrato de trabajo conste por escrito | 2019 | `pedir-contrato-trabajo-conste-escrito-237` |

## Documentos, certificados y modelos oficiales (11)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 1 | Información al trabajador sobre los elementos esenciales del contrato | 2026 | `informacion-trabajador-sobre-elementos-esenciales-1` |
| 2 | Información al trabajador sobre los elementos esenciales del contrato (en valenciano) | 2026 | `informacion-trabajador-sobre-elementos-esenciales-2` |
| 3 | Información al trabajador sobre los elementos esenciales del contrato (en euskera) | 2026 | `informacion-trabajador-sobre-elementos-esenciales-3` |
| 4 | Información al trabajador sobre los elementos esenciales del contrato (en gallego) | 2026 | `informacion-trabajador-sobre-elementos-esenciales-4` |
| 5 | Información al trabajador sobre los elementos esenciales del contrato (en catalán) | 2026 | `informacion-trabajador-sobre-elementos-esenciales-5` |
| 202 | Asistencia a formación: hoja de firmas | 2020 | `asistencia-formacion-hoja-firmas-202` |
| 204 | Autónomo que contrata a un familiar: declaración jurada | 2019 | `autonomo-contrata-familiar-declaracion-jurada-204` |
| 210 | Currículum anónimo | 2019 | `curriculum-anonimo-210` |
| 247 | Declaración responsable de cumplimiento de la reserva de empleo para personas con discapacidad | 2018 | `declaracion-responsable-cumplimiento-reserva-empleo-247` |
| 258 | Memoria sobre la organización de una empresa de trabajo temporal | 2017 | `memoria-sobre-organizacion-empresa-trabajo-temporal-258` |
| 386 | Registro de contratos de puesta a disposición (CPD) | 2015 | `registro-contratos-puesta-disposicion-cpd-386` |
