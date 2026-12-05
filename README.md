# Precios Claros (SEPA): análisis de la bandera Carrefour

Trabajo práctico integrador · Análisis de Datos · CEIA (FIUBA)

**Grupo 8**
- Martin Emmanuel Quintero
- Mateo Aya Zuñiga

Todo el trabajo está en [`analisis_carrefour.ipynb`](analisis_carrefour.ipynb), guardado con sus salidas para poder leerlo sin ejecutarlo. Los gráficos y la tabla de hallazgos de calidad están en [`graficos/`](graficos/).

## Dónde está cada punto de la consigna

| Punto | Tema | Secciones del notebook |
|---|---|---|
| 1 | Exploración y comprensión de los datos | 1, 2 y 4 a 7 |
| 2 | Visualización | 3, y los gráficos de las secciones 5 a 11 |
| 3 | Problema de ML supervisado | 8 |
| 4 | Preprocesamiento y limpieza | 9 |
| 5 | Feature engineering | 10 |
| 6 | Reducción de dimensionalidad | 11 |
| | Conclusiones | 13 |

## Datos

Paquete SEPA del **viernes 27/11/2026**, publicado como release de este repositorio. Para ejecutar el notebook, descargar `sepa_viernes.zip` en la carpeta `datos_sepa/`:

```
gh release download datos-sepa-2026-11-27 -R Theblackerset/analisis-de-datos-tp-grupo8 -D datos_sepa
```

También se puede bajar desde la página [Releases](https://github.com/Theblackerset/analisis-de-datos-tp-grupo8/releases/tag/datos-sepa-2026-11-27).

## Cómo ejecutarlo

Python 3.11 con `pandas`, `numpy`, `matplotlib`, `seaborn`, `missingno`, `scipy` y `scikit-learn`. La primera ejecución tarda unos 10 minutos, porque descomprime y lee todos los comercios del paquete SEPA.
