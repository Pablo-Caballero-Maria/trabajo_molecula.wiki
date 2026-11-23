<p align="center">
  <a href="https://github.com/Pablo-Caballero-Maria/trabajo_molecula/actions/workflows/ci.yml"><img src="https://github.com/Pablo-Caballero-Maria/trabajo_molecula/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/Pablo-Caballero-Maria/trabajo_molecula/releases"><img src="https://img.shields.io/github/v/release/Pablo-Caballero-Maria/trabajo_molecula?label=versi%C3%B3n" alt="Versión"></a>
  <img src="https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white" alt="Python 3.14">
  <img src="https://img.shields.io/badge/pytest-77_tests-0A9EDC?logo=pytest&logoColor=white" alt="77 tests">
</p>

Bienvenido a la wiki de las **Prácticas ADP (Apartado I)** 🧪 del Máster en Inteligencia Computacional e IoT de la
Universidad de Córdoba: MongoDB, predicción de la actividad biológica de compuestos a partir de su fingerprint
molecular y cribado virtual por similitud. El [README](https://github.com/Pablo-Caballero-Maria/trabajo_molecula#readme)
resume los resultados; aquí se explica cada parte con más calma.

## Páginas

| | Página | De qué trata |
| :---: | --- | --- |
| 🗄️ | [Fase 1 de E-R a MongoDB](Fase-1-de-E-R-a-MongoDB) | referencias frente a incrustación, validación `$jsonSchema` e informes Q1-Q11 |
| 🤖 | [Fase 2 Clasificación](Fase-2-Clasificación) | datos, siete clasificadores, métricas, Optuna y test |
| 🔊 | [Ruido y outliers](Ruido-y-outliers) | doce combinaciones en la validación cruzada y sus fronteras de decisión |
| ✂️ | [Selección e ingeniería de características](Selección-e-ingeniería-de-características) | cinco criterios de selección y seis representaciones con RDKit |
| 🔍 | [Explicabilidad con SHAP](Explicabilidad-con-SHAP) | qué bits empujan hacia activa o inactiva |
| 🧲 | [Cribado por similitud](Cribado-por-similitud) | Tanimoto con el framework de agregación y sus filtros exactos |
| 🔁 | [Reproducción y pruebas](Reproducción-y-pruebas) | entorno, tiempos, tests, cobertura y CI |
| ❓ | [Preguntas frecuentes](Preguntas-frecuentes) | dudas habituales |

## El trabajo de un vistazo

```mermaid
flowchart TB
    A["Fase 1<br/>DEPT/EMP en MongoDB"] --> B["Fase 2<br/>CDS16 (82) y CDS29 (7015 moléculas)"]
    B --> C["7 clasificadores · CV estratificada repetida"]
    C --> D["Optuna en CDS29 · test hold-out 80/20"]
    D --> E["Ruido × outliers"]
    D --> F["Selección e ingeniería"]
    D --> G["SHAP"]
    B --> H["Ampliación · cribado por Tanimoto"]
    F --> I["🏆 Logística con bits + similitud<br/>GMean 0,669 · AUROC 0,723 en test"]
```

| Resultado | Valor |
| --- | --- |
| Mejor modelo en test (CDS29) | regresión logística con bits + similitud: **GMean 0,669, AUROC 0,723** |
| Bits necesarios | **256 de 1024**, sin pérdida medible |
| Cribado con T = 0,8 en CDS29 | evalúa el **5,8 %** de la colección, con el mismo resultado que la búsqueda exhaustiva |
| Reproducibilidad | los tests de integración reproducen las salidas entregadas a partir de `instrucciones/dump.tar` |

Resumen en inglés en mi [portfolio](https://pablo-portfolio-woad.vercel.app/projects/molecular-activity).
