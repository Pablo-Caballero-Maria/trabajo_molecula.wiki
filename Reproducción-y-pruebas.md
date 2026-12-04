## Entorno

| Necesitas | Para qué |
| --- | --- |
| [uv](https://docs.astral.sh/uv/) | instala Python 3.14 y las dependencias exactas de `uv.lock` |
| MongoDB Community Server, `mongosh` y `mongorestore` | ejecutar los scripts contra las bases de la asignatura |
| Chrome o Chromium | exportar las figuras a PNG (Kaleido) |

Los pasos completos están en el [README](https://github.com/Pablo-Caballero-Maria/trabajo_molecula#cómo-reproducirlo-en-nativo).

## Tiempos

| Script | Tiempo aproximado | Salidas |
| --- | --- | --- |
| `fase1_emp_dept.py` | segundos | `fase1_salida.txt` |
| `fase2_clasificacion.py` | ~30 min (CV + Optuna) | `fase2_salida.txt`, `fase2_resultados.json`, 3 figuras |
| `fase2_ruido_outliers.py` | ~6 min | `ruido_outliers_salida.txt` y `_resultados.json`, figura |
| `fase2_seleccion.py` | ~12 min | `seleccion_salida.txt` y `_resultados.json`, 2 figuras |
| `fase2_shap.py` | ~1 min | `shap_salida.txt` y `_resultados.json`, figura |
| `screening_ampliado.py` + `figuras_screening.py` | segundos | `screening_salida.txt` y `_resultados.json`, figura |

Los tres scripts posteriores a la clasificación leen los hiperparámetros de `fase2_resultados.json`, así que no
repiten la búsqueda de Optuna.

## Tests

```bash
uv run pytest                 # 77 tests; los de integración se saltan si no hay MongoDB
uv run pytest -m "not mongo"  # los 51 unitarios (unos 3 s)
uv run pytest --cov           # con cobertura de ramas
```

```mermaid
flowchart LR
    D[("instrucciones/dump.tar<br/>BSON de CDS16 y CDS29")] -- "bson.decode_all<br/>(sin mongorestore)" --> T[("bases temporales<br/>CDS16_test_xxxx · CDS29_test_xxxx")]
    T --> F1["fase 1: main() == fase1_salida.txt"]
    T --> F2["Random Forest de Optuna:<br/>GMean y AUROC == fase2_resultados.json"]
    T --> S["cribado: main() == screening_resultados.json"]
    T --> RD["RDKit reproduce mfp.bits"]
```

| Tipo | Tests | Qué comprueban |
| --- | ---: | --- |
| Unitarios | 51 | métricas, modelos, espacios de Optuna, CV, ruidos, distancia de Jaccard, detectores de outliers, Tanimoto, variables de similitud, filtros, *rankings*, enjambre de SHAP, las figuras reconstruidas desde los JSON y el esquema tipado de las colecciones |
| Integración (`mongo`) | 26 | esquemas y rechazo de documentos inválidos, Q1-Q11, reproducción de las salidas entregadas, agregación = búsqueda exhaustiva |

Para hacerlos posibles, `fase1_emp_dept.py`, `screening_ampliado.py` y `figuras_screening.py` se organizaron en
funciones con un `main()` (versión 1.1.0) **sin cambiar lo que imprimen**: la fase 1 reproduce
`fase1_salida.txt` byte a byte y la figura del cribado sale idéntica.

## Integración continua

[`ci.yml`](https://github.com/Pablo-Caballero-Maria/trabajo_molecula/blob/main/.github/workflows/ci.yml) ejecuta en cada *push* y *pull request* Ruff (lint y formato, con todas las firmas anotadas), ty 1.1 (con el perfil
común a los proyectos con Python: reglas de serie más `missing-type-argument`, `possibly-missing-*`,
`possibly-unresolved-reference` y `disjoint-cast`, avisos como errores) y los
tests con cobertura contra un **servicio `mongo:8`**, deja un resumen de la cobertura en la página de la ejecución y
publica la insignia del README; [`codeql.yml`](https://github.com/Pablo-Caballero-Maria/trabajo_molecula/blob/main/.github/workflows/codeql.yml) analiza el código y los *workflows*;
Dependabot vigila las dependencias de uv y de las Actions.

## Versiones

[Versionado semántico](https://semver.org/lang/es/) y [registro de cambios](https://github.com/Pablo-Caballero-Maria/trabajo_molecula/blob/main/CHANGELOG.md): la 1.0.0 es la versión
entregada, la 1.1.0 añade los tests y la integración continua, y la 1.2.0 las consultas tipadas.

## Consultas tipadas

Cada colección se usa como un `Collection[...]` de PyMongo con el `TypedDict` de su documento
([`src/documentos.py`](https://github.com/Pablo-Caballero-Maria/trabajo_molecula/blob/main/src/documentos.py)):
`Dept` y `Emp`, con los mismos campos obligatorios y opcionales que sus validadores `$jsonSchema` (un test lo
comprueba), y `Molecula` (su campo `class` obliga a la sintaxis funcional de `TypedDict`) y `FrecuenciaBit`, los del
volcado. `ty` comprueba así lo que se carga y lo que se lee de cada consulta; las consultas y las salidas entregadas no
cambian.
