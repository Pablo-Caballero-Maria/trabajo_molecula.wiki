El esquema clásico **DEPT/EMP** tiene una interrelación 1:N (un departamento tiene empleados) y una **reflexiva**
(un empleado es jefe de otros):

```mermaid
erDiagram
    DEPT ||--o{ EMP : "tiene (0,N)"
    EMP |o--o{ EMP : "es jefe de (0,N) / subordinado de (0,1)"
    DEPT {
        int DEPTNO PK
        string DNAME
        string LOC
    }
    EMP {
        int EMPNO PK
        string ENAME
        string JOB
        date HIREDATE
        double SAL
        double COMM
        int DEPTNO FK
        int MGR FK
    }
```

## Referencias, no incrustación

MongoDB podría incrustar los empleados dentro de su departamento o referenciarlos desde una colección propia. Se eligen
**referencias**, por tres razones:

1. Los empleados tienen identidad propia: `EMPNO` es clave y varios informes los consultan directamente.
2. La jefatura cruza departamentos: BLAKE dirige a personas del departamento 30, pero su jefe, KING, está en el 10.
   Con empleados incrustados no se podría resolver dentro de un documento.
3. Las cardinalidades mínimas 0 (empleados sin departamento, departamentos sin empleados) son solo un campo `deptno`
   ausente; incrustar exigiría un departamento ficticio.

## Validación

Las dos colecciones se crean con **`$jsonSchema` estricto** (`validationLevel: strict`, `additionalProperties: false`),
con las claves naturales como `_id`:

| Colección | Obligatorios | Reglas |
| --- | --- | --- |
| `dept` | `_id`, `dname`, `loc` | `_id` int; `dname` ≤ 14 caracteres; `loc` ≤ 13 |
| `emp` | `_id`, `ename`, `job`, `hiredate`, `sal` | `ename` ≤ 10; `job` ≤ 9; `hiredate` fecha; `sal` y `comm` ≥ 0; `deptno` y `mgr` int opcionales |

Índices secundarios en `deptno`, `mgr` y `job` (aceleran `$lookup` y `$graphLookup`). Como MongoDB no impone la
integridad referencial, el script la comprueba de forma explícita.

> [!NOTE]
> Una inserción con salario negativo se rechaza:
> `Document failed validation (regla 'properties', propiedad 'sal': minimum = {'minimum': 0})`.

## Los informes

| Informe | Qué muestra | Técnica |
| --- | --- | --- |
| Q1 | empleados con su departamento | `$lookup` emp → dept, `$unwind` conservando nulos |
| Q2 | resumen salarial por departamento, incluidos los vacíos | `$lookup` dept → emp, `$size`, `$avg` |
| Q3 | empleado y jefe directo | `$lookup` reflexivo |
| Q4 | jefes y número de subordinados | `$group` + `$reduce` para concatenar nombres |
| Q5 | organigrama completo bajo JONES | **`$graphLookup`** descendente con `depthField` |
| Q6 | cadena de mando de ADAMS hasta la cima | **`$graphLookup`** ascendente |
| Q7 | empleados que ganan lo mismo o más que su jefe | `$expr` con `$gte` |
| Q8 | retribución total de los vendedores | `sal + comm` |
| Q9 | contrataciones por año | `$year`, `$addToSet`, `$sortArray` |
| Q10 | casos límite de las cardinalidades (0,1) y (0,N) | `$exists`, `$size: 0` |
| Q11 | subida del 5 % a los CLERK del departamento 20 | **`updateMany` con pipeline** y `$round` |

Al final, el plan de ejecución de `find({deptno: 30})` confirma que usa el índice (`IXSCAN deptno_1`).

La salida completa está en [`fase1_salida.txt`](https://github.com/Pablo-Caballero-Maria/trabajo_molecula/blob/main/src/fase1_salida.txt); un test comprueba que el script la
reproduce byte a byte.
