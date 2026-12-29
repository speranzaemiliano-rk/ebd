# Datos que vienen con el sistema

## `alicuotas-arba-2026.json`

La tabla de alícuotas del impuesto sobre los ingresos brutos de la **Provincia
de Buenos Aires** para **2026**: 1.022 actividades del nomenclador NAIIB-18, con
la alícuota general de cada una y los **tramos por facturación** del art. 28 de
la Ley Impositiva.

**De dónde sale.** Del archivo *Alicuotaria* que publica ARBA en
<https://www.arba.gov.ar/archivos/Publicaciones/naiib.html>, período
`202601`-`202612`. Ninguno de los porcentajes está estimado ni redondeado: son
los del archivo oficial, tal cual.

**Cómo se generó.** Con el mismo intérprete que usa la aplicación
(`parsearAlicuotariaArba` en `index.html`), para que este archivo no pueda
diferir de lo que el sistema entiende cuando se sube el `.xls` de ARBA a mano.

**Cuándo hay que tocarlo.** Cuando salga la Ley Impositiva del año que viene.
No hace falta editarlo: se baja el archivo nuevo de ARBA y se carga desde
**Alícuotas IIBB → Cargar la tabla**, que se queda con el período más nuevo y
actualiza los códigos que ya estaban. Este JSON queda como el atajo del año en
que se armó.

**Forma del archivo.**

```json
{
  "jurisdiccion": "arba",
  "vigencia": "2026",
  "fuente": "…",
  "minimo": 10967,
  "filas": {
    "691001": {
      "desc": "Servicios jurídicos",
      "alicuota": 4.5,
      "tramos": [[15286053, 3.5], [917163000, 4], [null, 4.5]]
    }
  }
}
```

`tramos` va de menor a mayor: `[techo de facturación, alícuota]`, con `null` en
el último ("de ahí para arriba"). `alicuota` es la general de la actividad, la
que se usa cuando no se sabe cuánto facturó el contribuyente. `minimo` es el
impuesto mínimo mensual, que en este archivo es el mismo para todas las
actividades y por eso va una sola vez arriba.

## `alicuotas-santafe-2026.json` y `alicuotas-santafe-2027.json`

La alícuota de ingresos brutos de la **Provincia de Santa Fe** para las 1.009
actividades del nomenclador **NAES**, que la provincia usa desde 2018 (RG API
28/2017). El de 2026 vale hasta el período diciembre; el de 2027, desde enero.

**En qué se diferencia de la de ARBA.** Santa Fe **no publica una tabla por
código**. La Ley Impositiva fija una alícuota básica (art. 6) y una lista de
diferenciales por **descripción de la actividad** (art. 7). Acá cada código lleva
el inciso que le corresponde por su descripción, y `notas` dice cuál es. Los
porcentajes son los de la ley; la asignación a cada código es nuestra.

**Lo que quedó sin alícuota.** 109 códigos tienen `alicuota: null` y una nota que
empieza con «A CONFIRMAR» y da las opciones: la ley no los nombra con claridad
(instalaciones y terminaciones de obra, 2% o 3%) o el porcentaje depende de la
operación (préstamos, distribución de energía). **Quien use esta tabla para
calcular tiene que frenar en un `null`** y no caer en la alícuota general.

**De dónde sale.**

- Ley 3650, arts. 6 a 14, texto con la Ley 14.426, y Código Fiscal, arts. 174 a
  219: <https://www.santafe.gov.ar> → Impuestos → API → Normas.
- Ley 14.504 (B.O. 22/12/2026), que rige desde el 1/1/2027:
  <https://www.santafe.gob.ar/normativa>.
- Las descripciones de los códigos son las del NAES.

**Qué cambia entre 2026 y 2027.** Los porcentajes son los mismos. Cambian los topes
de ingresos del año anterior:

| | 2026 | 2027 |
|---|---|---|
| Industria exenta hasta | $1.300 M | $1.700 M |
| Venta de carne por faenadores, exenta hasta | $620 M | $810 M |
| Acopiadores, 0,25% hasta (0,45% arriba) | $600 M | $780 M |
| Bancos, 6,25% hasta (9% arriba) | $175.000 M | $225.000 M |
| Comercio y alojamiento con 2,5%, menos de | $180 M | $400 M |

**Lo que la tabla no incluye.**

- El 5% que reemplaza a la básica cuando se supera el tope MiPyME de cada sector:
  está en las notas.
- La **estabilidad fiscal** de las pymes con domicilio fiscal en Santa Fe, que
  mantiene alícuotas anteriores a 2018, más bajas (Ley 14.504, arts. 71 a 74).
- El **régimen simplificado**, que es una cuota fija por categoría.
- El **impuesto mínimo**: depende de la cantidad de empleados y se fija en Módulos
  Tributarios, así que no hay un importe por actividad.

**Cuándo hay que tocarlo.** Cuando salga la ley tributaria de cada año, a fines de
diciembre.
