# Cuadernos interactivos de FVM

[![DOI](https://zenodo.org/badge/github/1488963163.svg)](https://doi.org/10.5281/zenodo.25017764)

Material docente para la asignatura **Métodos Computacionales en Ingeniería de Fluidos** del Máster Universitario en Ingeniería Industrial (UNED).

**▶ Abrir en el navegador:** https://adolfoest.github.io/cuadernos-volumenes-finitos/lab/index.html?path=00_inicio.ipynb

Los cuadernos se ejecutan **completamente en el navegador** con [JupyterLite](https://jupyterlite.readthedocs.io) y [Pyodide](https://pyodide.org): no se necesita instalar Python ni ningún otro programa. Cada cuaderno se puede abrir de dos formas:

- **Vista de aplicación** (Voici): se ejecuta automáticamente al abrir la página y muestra explicaciones, resultados y controles interactivos, sin el código. Ejemplo: `https://adolfoest.github.io/cuadernos-volumenes-finitos/app/voici/render/01_difusion_estacionaria.html`
- **Cuaderno con código** (JupyterLite): los resultados ya aparecen calculados (se guardan en el propio cuaderno) y el código se puede modificar y volver a ejecutar.

## Contenido

| Cuaderno | Contenido | Versteeg y Malalasekera (2007) |
|---|---|---|
| `00_inicio.ipynb` | Presentación e instrucciones de uso | — |
| `01_difusion_estacionaria.ipynb` | Difusión 1D: ejemplos 4.1, 4.2 y 4.3 | Cap. 4 |
| `02_conveccion_difusion.ipynb` | Esquemas centrado, upwind, híbrido y power-law: ejemplos 5.1, 5.2 y 5.3 | Cap. 5 |
| `03_quick_tvd.ipynb` | QUICK (ejemplo 5.4) y esquemas TVD | Cap. 5 |
| `04_difusion_transitoria.ipynb` | Explícito, Crank–Nicolson e implícito (ejemplo 8.1); convección-difusión transitoria con QUICK (ejemplo 8.3) | Cap. 8 |

Todos los resultados numéricos se comparan con la solución analítica correspondiente.

## Estructura del repositorio

```
content/                     Cuadernos (lo que ven los estudiantes)
.github/workflows/deploy.yml Genera la web y la publica en GitHub Pages en cada push a main
requirements.txt             Versiones de JupyterLite usadas para generar la web
jupyter-lite.json            Configuración de la web
.zenodo.json, CITATION.cff   Metadatos para Zenodo y para citar el material
```

Cada nueva *release* genera un DOI de versión nuevo. La web se actualiza sola con cada push a `main`.

## Uso local (opcional)

```bash
pip install numpy matplotlib ipywidgets jupyterlab
jupyter lab content/
```

Para generar la web en local, reproduce los pasos de `.github/workflows/deploy.yml`.

Si modificas un cuaderno, vuelve a ejecutarlo entero y guárdalo con los resultados (*Run → Run All Cells* y guardar) antes de subirlo, para que los estudiantes vean los resultados ya calculados.

## Cómo citar

Esteban Paz, A. (2026). *Cuadernos interactivos para Métodos Computacionales en Ingeniería de Fluidos* (v1.0.0). Zenodo. https://doi.org/10.5281/zenodo.25017764

## Licencia

Textos y figuras: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es). Código: licencia MIT (ver `LICENSE`).

Los ejemplos se han redactado de nuevo a partir de H. K. Versteeg y W. Malalasekera, *An Introduction to Computational Fluid Dynamics: The Finite Volume Method*, 2.ª ed., Pearson, 2007, que es el texto base de la asignatura. Se usan los datos numéricos de los ejemplos del libro para poder comparar resultados, pero no se reproduce su texto ni sus figuras.
