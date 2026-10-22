# Especificaciones técnicas para adquisición de desfibriladores

Especificaciones técnicas (EETT) y metodología de evaluación para la compra pública de
un **monitor desfibrilador bifásico multiparámetro con modo DEA y marcapaso**,
desarrolladas como trabajo académico de Ingeniería Civil Biomédica, Universidad de
Valparaíso.

El repositorio contiene la plantilla de EETT en blanco y la metodología con que se
construyó y se evalúa. **No incluye ofertas de proveedores, precios ni evaluaciones
de equipos comerciales.**

---

## Tabla de contenidos

- [Contexto](#contexto)
- [Qué es el Formulario N°4](#qué-es-el-formulario-n4)
- [Estructura de las EETT](#estructura-de-las-eett)
- [Exigibles y deseables](#exigibles-y-deseables)
- [Cómo se redacta una especificación evaluable](#cómo-se-redacta-una-especificación-evaluable)
- [Marco normativo aplicable](#marco-normativo-aplicable)
- [Contenido del repositorio](#contenido-del-repositorio)
- [Alcance](#alcance)

---

## Contexto

En Chile, la adquisición de equipamiento médico en el sistema público se realiza por
licitación a través de Mercado Público. El documento que define qué se está comprando
es el pliego de especificaciones técnicas, y de su redacción dependen dos cosas que
ocurren mucho después: si las ofertas recibidas son comparables entre sí, y si el
equipo adjudicado efectivamente sirve para el uso clínico previsto.

Una EETT mal redactada produce dos fallas típicas:

- **Demasiado abierta:** se adjudica el precio más bajo y llega un equipo que no cubre
  el uso clínico real, o que no tiene servicio técnico en el país.
- **Demasiado cerrada:** la especificación describe un modelo concreto, se cae la
  competencia y la licitación queda expuesta a impugnación.

Este trabajo apunta a redactar especificaciones que discriminen por **desempeño
verificable**, no por marca.

---

## Qué es el Formulario N°4

Es el formato en que el oferente declara, línea por línea, si su equipo cumple cada
especificación. Para cada requisito el proveedor debe indicar:

| Campo | Qué exige |
|---|---|
| Cumple (SÍ/NO) | Declaración explícita de cumplimiento |
| Nombre del documento de respaldo | Catálogo, hoja técnica o manual que lo acredita |
| Página del documento | Ubicación exacta dentro de ese documento |
| Comentario del oferente | Precisión o aclaración cuando corresponda |

La exigencia de **documento y página** es la pieza clave del formulario. Sin ella, la
evaluación se convierte en revisar afirmaciones del proveedor; con ella, cada
cumplimiento declarado es verificable contra documentación del fabricante, y el
evaluador puede rechazar una línea que no esté respaldada.

---

## Estructura de las EETT

Las especificaciones están organizadas en siete capítulos, que siguen el ciclo de vida
del equipo y no solo sus características de catálogo:

| | Capítulo | Qué cubre |
|---|---|---|
| 1 | General | Tipo de equipo, alimentación, alarmas, categorías de paciente |
| 2 | Desfibrilación y monitorización | Onda bifásica, modos, energía, tiempo de carga, autocomprobaciones, pantalla |
| 3 | Dimensiones, peso y resistencia ambiental | Portabilidad, grado IP, rango de operación |
| 4 | Registro de eventos, datos e interoperabilidad | Memoria, exportación, conectividad, control de acceso |
| 5 | Accesorios y configuración clínica | Electrodos, palas, cable de ECG, baterías, impresora, RCP, capnografía |
| 6 | Consideraciones especiales y soporte postventa | Demostración, garantía, servicio técnico, mantenciones, capacitación, repuestos, certificaciones |
| 7 | Exigencias documentales y de entrega | Manuales en español, integridad de la oferta |

Los capítulos 6 y 7 son los que suelen quedar débiles en pliegos mal construidos, y son
justamente los que determinan el costo real del equipo durante su vida útil: un
desfibrilador sin servicio técnico local, sin repuestos acreditados o sin manual de
servicio es un equipo que quedará fuera de operación mucho antes del fin de su vida
útil nominal.

---

## Exigibles y deseables

Cada especificación se clasifica en una de dos categorías:

- **Exigible (marcado `*`)** — el incumplimiento deja la oferta fuera de bases. Se
  reserva para lo que define la aptitud clínica mínima del equipo: desfibrilación
  bifásica, modos de operación, energía, tiempo de carga, electrodos, garantía y
  servicio técnico en Chile.
- **Deseable (con puntaje)** — no elimina la oferta, suma puntos. Se usa para
  prestaciones que agregan valor pero cuya ausencia no impide el uso clínico:
  conectividad de red, integración a registro clínico electrónico, asistencia de RCP,
  capnografía, batería de respaldo, impresora, repuestos más allá del mínimo.

El puntaje total de las especificaciones evaluables del pliego es de **62 puntos**.

La decisión de qué va en cada categoría es el corazón del trabajo. Llevar a exigible
una prestación que solo un fabricante ofrece equivale a dirigir la licitación;
dejar en deseable algo clínicamente indispensable abre la puerta a adjudicar un equipo
inadecuado al menor precio.

---

## Cómo se redacta una especificación evaluable

Los criterios aplicados en la redacción:

**Verificable contra documentación.** Cada línea debe poder confirmarse en un catálogo
o manual del fabricante. Si no se puede señalar un documento y una página, la
especificación no es evaluable.

**Por desempeño, con umbral y unidad.** Se especifica el resultado requerido y su
magnitud, no la solución técnica concreta:

> *Tiempo de carga menor o igual a 7 segundos hasta una energía de al menos …*

**Mínimos y no igualdades.** Las magnitudes se expresan como "al menos" o "igual o
superior a". Una especificación con valor exacto elimina equipos que superan el
requisito, que es lo contrario de lo buscado.

**Obligación de declarar cuando el valor depende del modelo.** Cuando fijar un umbral
sería arbitrario, se exige que el oferente declare el valor —por ejemplo, las
dimensiones máximas del equipo—, de modo que quede comparable entre ofertas y sea
exigible después de la adjudicación.

**Condiciones locales explícitas.** Compatibilidad con la red eléctrica nacional,
manuales en español, servicio técnico autorizado en Chile. Son requisitos que un
pliego traducido de otro país suele omitir y que determinan si el equipo es operable
en su destino real.

---

## Marco normativo aplicable

El capítulo 6 exige certificados de cumplimiento de:

| Norma | Alcance |
|---|---|
| **IEC 60601-1** | Requisitos generales de seguridad básica y desempeño esencial de equipos electromédicos |
| **IEC 60601-1-2** | Norma colateral de compatibilidad electromagnética |
| **IEC 60601-2-4** | Norma particular para desfibriladores cardíacos |

En Chile, la comercialización y distribución de dispositivos médicos bajo control
sanitario requiere además **registro sanitario ante el Instituto de Salud Pública
(ISP)**, conforme al Decreto Supremo N°825/1998 y al artículo 111 del Código
Sanitario. El régimen de control obligatorio se ha ido ampliando: el **Decreto Exento
N°25 del MINSAL**, publicado el 19 de marzo de 2026, incorporó 39 dispositivos médicos
y dispositivos de diagnóstico in vitro de mayor riesgo al régimen de control
sanitario del artículo 111.

---

## Contenido del repositorio

```bash
git clone https://github.com/max1jrdn/eett-desfibriladores.git
```

```
eett-desfibriladores/
├── plantillas/
│   └── Formulario-4-EETT-desfibrilador.xlsx    Formulario en blanco
└── README.md
```

La plantilla contiene las especificaciones redactadas y su clasificación en exigibles
y deseables, con los campos del oferente vacíos y listos para ser completados.

---

## Alcance

- Trabajo **académico**. El campo de ID de licitación está marcado como
  "NO APLICA – ACTIVIDAD ACADÉMICA" y el documento no corresponde a ningún proceso de
  compra real.
- El repositorio **no incluye** ofertas de proveedores, cotizaciones, precios ni
  evaluaciones de equipos comerciales concretos.
- Las especificaciones son un ejercicio de redacción técnica y no sustituyen el
  criterio de la unidad clínica ni del referente técnico que corresponde en un
  proceso de adquisición real.

---

## Fuentes

- Instituto de Salud Pública de Chile — [Registro sanitario de dispositivos médicos](https://www.ispch.gob.cl/)
- ChileAtiende — [Registro sanitario de dispositivos médicos bajo control obligatorio](https://www.chileatiende.gob.cl/fichas/14538-solicitud-de-registro-sanitario-de-dispositivos-medicos-bajo-control-obligatorio)
- IEC 60601 — serie de normas de equipos electromédicos
