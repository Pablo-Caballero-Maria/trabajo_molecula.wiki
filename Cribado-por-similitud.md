La ampliación parte del ejemplo de la asignatura
([`screening_Mol-database-only_mongo_p.py`](https://github.com/Pablo-Caballero-Maria/trabajo_molecula/blob/main/src/screening_Mol-database-only_mongo_p.py)) y busca las moléculas
parecidas a una consulta, la **guanosina**, con el coeficiente de **Tanimoto**:

```text
T(A, B) = |A ∩ B| / (|A| + |B| − |A ∩ B|)
```

## Dos filtros exactos antes de calcular nada

Si la consulta tiene Nₐ bits a 1 y se piden moléculas con T ≥ t:

1. **Cota del número de bits**: una molécula similar tiene entre t·Nₐ y Nₐ/t bits a 1 (`mfp.count`).
2. **Bits requeridos**: tiene que compartir al menos ⌈t·Nₐ⌉ bits con la consulta, así que contiene al menos uno de los
   Nₐ − ⌊t·Nₐ⌋ + 1 **bits más raros** de la consulta. La colección `mfp_counts` guarda cuántas moléculas tienen cada
   bit, para elegirlos.

```javascript
db.molecules.aggregate([
  {$match: {"mfp.count": {$gte: qmin, $lte: qmax}, "mfp.bits": {$in: reqbits}}},
  {$project: {tanimoto: {$let: {
      vars: {common: {$size: {$setIntersection: ["$mfp.bits", qfp]}}},
      in: {$divide: ["$$common", {$subtract: [{$add: [qn, "$mfp.count"]}, "$$common"]}]}}},
    smiles: 1, class: 1}},
  {$match: {tanimoto: {$gte: threshold}}},
  {$sort: {tanimoto: -1}}
])
```

Los dos filtros son **exactos**: no descartan ninguna molécula que supere el umbral.
[`screening_ampliado.py`](https://github.com/Pablo-Caballero-Maria/trabajo_molecula/blob/main/src/screening_ampliado.py) lo comprueba comparando cada resultado con un recorrido
exhaustivo de la colección, y los tests lo repiten con 300 moléculas aleatorias, quince consultas y cinco umbrales.

## Resultados

| Base | T | Cota de bits | Bits requeridos | Candidatas | Recuperadas | = exhaustiva |
| --- | ---: | :---: | ---: | ---: | ---: | :---: |
| CDS16 | 0,8 | [34, 53] | 10 | 9 de 82 | 1 | ✅ |
| CDS16 | 0,6 | [25, 71] | 19 | 27 de 82 | 1 | ✅ |
| CDS16 | 0,4 | [17, 107] | 27 | 45 de 82 | 6 | ✅ |
| CDS16 | 0,3 | [12, 143] | 32 | 63 de 82 | 8 | ✅ |
| CDS29 | 0,8 | [34, 53] | 10 | **407 de 7015 (5,8 %)** | 0 | ✅ |
| CDS29 | 0,6 | [25, 71] | 19 | 1404 de 7015 | 1 | ✅ |
| CDS29 | 0,4 | [17, 107] | 27 | 3229 de 7015 | 2 | ✅ |
| CDS29 | 0,3 | [12, 143] | 32 | 5029 de 7015 (72 %) | 2 | ✅ |

![Moléculas evaluadas y aceleración](https://raw.githubusercontent.com/Pablo-Caballero-Maria/trabajo_molecula/main/src/fig_screening.png)

Con umbrales altos los filtros descartan casi toda la colección y la agregación responde mucho más rápido que la
búsqueda exhaustiva (en CDS29 con T = 0,8, 7,1 ms frente a 68,1 ms en la ejecución entregada); con T = 0,3 dejan pasar
el 72 % y la ventaja desaparece.
