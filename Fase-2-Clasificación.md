## Los datos

Dos bases de datos guardan, por cada molécula, su SMILES, su clase (`Active` o `Inactive`) y su **fingerprint de
Morgan** de 1024 bits como la lista de posiciones a 1 (`mfp.bits`) y su número (`mfp.count`). `cargar_dataset`
reconstruye la matriz binaria y elimina las columnas que son siempre 0.

| Base | Moléculas | Activas | Bits útiles | Bits a 1 por molécula (media) | Densidad |
| --- | ---: | ---: | ---: | ---: | ---: |
| **CDS16** | 82 | 41 (50 %) | 772 de 1024 | 41,9 | 5,4 % |
| **CDS29** | 7015 | 1374 (19,6 %) | 1024 de 1024 | 45,1 | 4,4 % |

CDS29 tiene el desbalance habitual del cribado virtual.

## Siete clasificadores

| Modelo | Configuración | Cómo trata el desbalance |
| --- | --- | --- |
| Regresión logística (L2) | C = 0,1 | `class_weight="balanced"` |
| SVM (RBF) | C = 1, `gamma="scale"` | `class_weight="balanced"` |
| k-NN | 5 vecinos, **distancia de Jaccard**, ponderados | — |
| Naive Bayes de Bernoulli | α = 1 | — |
| Random Forest | 500 árboles | `balanced_subsample` |
| Extra Trees | 500 árboles | `balanced_subsample` |
| Red neuronal (MLP) | 100 neuronas, α = 1 | pesos de muestra inversos a la frecuencia (`MLPBalanceada`) |

## Métricas que resisten el desbalance

| Métrica | Definición | Por qué |
| --- | --- | --- |
| **GMean** | √(sensibilidad · especificidad) | cae a 0 si un modelo ignora una clase |
| Kappa de Cohen | acuerdo corregido por el azar | penaliza acertar «por mayoría» |
| **AUROC** | área bajo la curva ROC | independiente del umbral |

> [!WARNING]
> La exactitud engaña: en CDS29 el Random Forest tiene la mejor (0,802) pero solo encuentra el **14,7 %** de las
> moléculas activas.

## Validación cruzada estratificada repetida

CDS16: 10 particiones × 5 repeticiones. CDS29: 5 particiones × 2 repeticiones. GMean media:

| Modelo | CDS16 | CDS29 |
| --- | ---: | ---: |
| Regresión logística (L2) | 0,857 | 0,627 |
| SVM (RBF) | 0,840 | **0,643** |
| k-NN (Jaccard) | 0,752 | 0,466 |
| Naive Bayes de Bernoulli | 0,831 | 0,602 |
| Random Forest | **0,881** | 0,376 |
| Extra Trees | 0,870 | 0,436 |
| Red neuronal (MLP) | 0,838 | 0,630 |

![GMean y AUROC de los siete modelos](https://raw.githubusercontent.com/Pablo-Caballero-Maria/trabajo_molecula/main/src/fig_cv_modelos.png)

En la pequeña CDS16 los intervalos casi se solapan por completo; en CDS29 todos los modelos caen y las diferencias se
vuelven significativas.

## Optuna y el test reservado

Sobre CDS29 se separa un **test del 20 %** estratificado (1403 moléculas, 275 activas) que no se toca hasta la medición
final. Con el 80 % restante (5612 moléculas), **Optuna** (TPE con poda por mediana, 40 pruebas por modelo) maximiza la
GMean media de una CV interna de 3 particiones:

| Modelo | Mejores hiperparámetros | GMean en test | AUROC en test |
| --- | --- | ---: | ---: |
| Regresión logística (L2) | C ≈ 0,0122 | 0,643 | 0,711 |
| SVM (RBF) | C ≈ 1,24, γ ≈ 0,0107 | **0,665** | **0,725** |
| Random Forest | max_features ≈ 0,045, min_samples_leaf = 28 | 0,632 | 0,717 |
| Red neuronal (MLP) | 1 capa de 96 neuronas, α ≈ 4,95 | 0,651 | 0,709 |

<p align="center">
  <img src="https://raw.githubusercontent.com/Pablo-Caballero-Maria/trabajo_molecula/main/src/fig_optuna_cds29.png" alt="Historia de las pruebas de Optuna" width="49%">
  <img src="https://raw.githubusercontent.com/Pablo-Caballero-Maria/trabajo_molecula/main/src/fig_roc_cds29.png" alt="Curvas ROC en el test" width="40%">
</p>

> [!TIP]
> `optuna.trial.FixedTrial(best_params)` reconstruye el modelo ganador con la misma función `espacio()` que define el
> espacio de búsqueda, de modo que los scripts posteriores (ruido, selección y SHAP) reentrenan exactamente el mismo
> modelo sin repetir la búsqueda. Un test comprueba que el Random Forest así reconstruido da la misma GMean y AUROC.
