[`fase2_ruido_outliers.py`](https://github.com/Pablo-Caballero-Maria/trabajo_molecula/blob/main/src/fase2_ruido_outliers.py) toma el Random Forest de Optuna y lo evalúa con una
validación cruzada estratificada de 5 particiones sobre las 5612 moléculas de entrenamiento de CDS29, con **12
combinaciones** de tratamiento aplicadas **solo a la parte de entrenamiento** de cada partición.

```mermaid
flowchart LR
    T["Entrenamiento del fold"] --> O{"Eliminar outliers<br/>(5 % de cada clase)"}
    O -- "ninguno" --> N
    O -- "Isolation Forest" --> N
    O -- "LOF con distancia de Jaccard" --> N
    N{"Añadir una copia ruidosa"} -- "ninguno" --> M["Random Forest"]
    N -- "gaussiano σ = 0,15" --> M
    N -- "volteo de bits p = 0,005" --> M
    N -- "enmascarado p = 0,10" --> M
    M --> V["GMean en la validación del fold"]
```

| Tratamiento | Qué hace |
| --- | --- |
| Isolation Forest | 200 árboles; marca el 5 % más aislado **de cada clase por separado**, para no vaciar la minoritaria |
| LOF (Jaccard) | factor de anomalía local con 20 vecinos sobre la distancia 1 − Tanimoto |
| Gaussiano | suma ruido N(0; 0,15) a los bits |
| Volteo de bits | invierte cada bit con p = 0,005 (unos 5 bits por molécula) |
| Enmascarado | apaga cada bit encendido con p = 0,10 (subestructuras no detectadas) |

![Fronteras de decisión de las 12 combinaciones](https://raw.githubusercontent.com/Pablo-Caballero-Maria/trabajo_molecula/main/src/fig_ruido_outliers.png)

Cada celda dibuja P(activa) en el plano de las dos primeras componentes principales con las moléculas de validación
del primer fold encima, coloreadas por su **clase real**. Como un modelo de 1024 dimensiones no tiene una frontera
dibujable en 2D, el fondo es el mismo Random Forest reentrenado con los datos proyectados: es su frontera exacta, no una
aproximación.

## Resultados

| Resultado | Valor |
| --- | --- |
| GMean en CV de las 12 combinaciones | entre **0,610** y **0,630** |
| Caso base (sin ruido ni eliminación) | 0,625 |
| Mejor | **volteo de bits sin eliminar outliers**: 0,630 |
| Peor | Isolation Forest sin ruido: 0,610 |
| GMean del modelo 2D (solo para dibujar) | ≈ 0,52 |

- **Ninguna combinación cambia el resultado de forma clara** (desviaciones de ±0,01-0,02).
- **Eliminar outliers no ayuda**: en un conjunto químicamente diverso, las moléculas raras no son errores, sino parte
  del espacio que el modelo tiene que cubrir.
- En el test, el caso base reproduce el Random Forest de la fase 2 (GMean 0,632, AUROC 0,717) y el volteo de bits sube
  a GMean 0,660 y AUROC 0,727; la mejora es mayor que en la CV, así que parte puede deberse al azar de un único test.
- Las dos primeras componentes explican solo el **7,2 %** de la varianza: la información que separa las clases está
  repartida entre muchos bits.

Detalle completo: [`ruido_outliers_salida.txt`](https://github.com/Pablo-Caballero-Maria/trabajo_molecula/blob/main/src/ruido_outliers_salida.txt).
