[`fase2_shap.py`](https://github.com/Pablo-Caballero-Maria/trabajo_molecula/blob/main/src/fase2_shap.py) reentrena el Random Forest de Optuna con la misma partición y semilla (es el
mismo bosque evaluado en test) y calcula con `shap.TreeExplainer`, **exacto para bosques**, la contribución de cada
bit a la probabilidad de ser activa de cada una de las 1403 moléculas de test.

![Gráfico de enjambre de SHAP](https://raw.githubusercontent.com/Pablo-Caballero-Maria/trabajo_molecula/main/src/fig_shap_cds29.png)

## Cómo se lee

- Cada **fila** es un bit, ordenado por su impacto medio |SHAP|.
- Cada **punto** es una molécula de test; su posición en x es cuánto desplaza P(activa).
- El **color** es el valor del bit: morado si la subestructura está presente, gris si no.
- Los puntos de un mismo intervalo se apilan por encima y por debajo de la fila, como en `shap.plots.beeswarm`
  (función `enjambre`, con su test).

## Qué dice

| Bit | Efecto cuando está presente | Dato |
| --- | --- | --- |
| FP98, FP111 | empujan con fuerza hacia **activa** | 45-48 % de activas entre las moléculas que los tienen, frente al 19,6 % global |
| FP363, FP185 | hacia activa | — |
| FP379, FP695, FP722 | hacia **inactiva** | — |
| FP831 | el que más empuja hacia inactiva | — |

- El valor base es **0,500** (el bosque pondera las clases) y la suma de las contribuciones reproduce la probabilidad
  predicha con un error máximo de **1e-9**.
- 7 de los 10 bits más importantes según SHAP coinciden con la importancia por impureza de la fase 2; SHAP añade lo que
  la impureza no da: **el sentido** del efecto y su tamaño en cada molécula.

Detalle completo: [`shap_salida.txt`](https://github.com/Pablo-Caballero-Maria/trabajo_molecula/blob/main/src/shap_salida.txt).
