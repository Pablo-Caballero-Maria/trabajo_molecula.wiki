[`fase2_seleccion.py`](https://github.com/Pablo-Caballero-Maria/trabajo_molecula/blob/main/src/fase2_seleccion.py) responde a dos preguntas con el mismo protocolo: CV estratificada
de 5 particiones sobre las 5612 moléculas de entrenamiento de CDS29, con el Random Forest y la regresión logística de
Optuna, y el test reservado solo para la medición final.

> [!IMPORTANT]
> Todo el preprocesado —*rankings*, umbrales, transformación por cuantiles y variables de similitud— se ajusta
> **dentro** de cada partición de entrenamiento: la validación nunca ve información derivada de las moléculas que
> evalúa.

## ¿Cuántos bits hacen falta?

Cinco criterios de tres familias, conservando 16, 32, 64, 128, 256 y 512 de los 1024 bits:

| Familia | Criterio |
| --- | --- |
| Filtrado univariante | chi cuadrado · información mutua |
| Embebida | importancia por impureza del Random Forest · magnitud de los coeficientes de una logística L1 (C = 0,1) |
| Envolvente | eliminación recursiva de características (RFE) con la logística, quitando un 10 % por paso |

![GMean frente al número de bits](https://raw.githubusercontent.com/Pablo-Caballero-Maria/trabajo_molecula/main/src/fig_seleccion_cds29.png)

- **Con 256 bits no se pierde nada medible**: 0,627 en el Random Forest (referencia: 0,625) y 0,632 en la logística
  (referencia: 0,632). Por debajo de 64 bits la GMean cae con claridad.
- **Ningún criterio domina**: el RFE, el más caro, es el mejor con 16 bits (0,584 y 0,590), pero chi cuadrado y la
  información mutua se quedan a pocas milésimas con una fracción del coste.
- **Los bits elegidos son estables**: FP111 está entre los 16 primeros de los cinco criterios en las cinco particiones;
  FP98 y FP379, en cuatro criterios; FP450, FP695 y FP831, en tres. Son los mismos que encabezan
  [SHAP](Explicabilidad-con-SHAP).

## ¿Hay una representación mejor que los bits?

Representaciones recalculadas con **RDKit** desde el SMILES. Primero se comprueba que el Morgan de radio 2 y 1024 bits
reproduce exactamente `mfp.bits` (un test lo verifica), así que las cuentas son la misma representación sin binarizar.

| Representación | Variables | Cómo se prepara |
| --- | ---: | --- |
| Bits de Morgan (base) | 1024 | tal cual |
| Cuentas de subestructuras | 1024 | `log1p` (cola larga) |
| Descriptores fisicoquímicos | 217 | transformación por cuantiles; ausentes → mediana del entrenamiento |
| Claves MACCS | 167 | tal cual |
| Variables de similitud | 5 | máximo y media de los 5 vecinos más similares de cada clase, y su diferencia |
| Combinaciones | — | bits + descriptores, bits + MACCS, bits + similitud, todas… |

![GMean de cada espacio de representación](https://raw.githubusercontent.com/Pablo-Caballero-Maria/trabajo_molecula/main/src/fig_ingenieria_cds29.png)

| Hallazgo | Cifras |
| --- | --- |
| 🏆 **La similitud es lo único que mejora a los bits** | en test, la logística con bits + similitud llega a **GMean 0,669 y AUROC 0,723**, el mejor resultado del trabajo |
| Los descriptores estorban al Random Forest | solos, 0,590 (RF) y 0,604 (logística); con los bits, el RF cae a 0,586 |
| MACCS casi iguala a Morgan | 0,613 con solo 167 bits |
| El test tiene su propio azar | para el RF, bits + similitud gana en CV (0,635) pero no en test (0,625 frente a 0,632) |

Las cinco variables de similitud codifican el **principio de similitud** de Johnson y Maggiora (moléculas parecidas
tienen actividades parecidas): lo que el k-NN hacía mal como clasificador funciona aquí como información añadida.

Detalle completo: [`seleccion_salida.txt`](https://github.com/Pablo-Caballero-Maria/trabajo_molecula/blob/main/src/seleccion_salida.txt).
