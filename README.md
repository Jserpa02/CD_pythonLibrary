# analizador

Librería modular de análisis estadístico exploratorio para datasets CSV y Excel, construida sobre `pandas`, `numpy` y `matplotlib`. Diseñada con arquitectura de librería real: separación de responsabilidades, funciones puras reutilizables y salidas estructuradas.

Desarrollada como parte del proyecto **Conflicto Armado en Colombia y sus Efectos Territoriales** — Universidad Tecnológica de Bolívar, Programación para Ciencia de Datos.

---

## Instalación

No requiere copiar archivos. Instala directamente desde GitHub:

```bash
pip install git+https://github.com/Jserpa02/CD_armed_conflict_colombia
```

---

## Dependencias

```
python  >= 3.9
pandas  >= 1.5
numpy   >= 1.23
matplotlib >= 3.6
openpyxl   >= 3.0
```

Se instalan automáticamente con el comando anterior.

---

## Uso rápido

```python
from analizador import analizar

# Desde archivo
resultado = analizar("mi_dataset.csv")
resultado = analizar("mi_dataset.xlsx")

# Desde DataFrame ya cargado
import pandas as pd
df = pd.read_excel("mi_dataset.xlsx")
resultado = analizar(df)
```

---

## Estructura del resultado

`analizar()` devuelve un diccionario con cuatro claves:

```python
{
    "calidad":     { ... },
    "descriptiva": { ... },
    "frecuencias": { ... },
    "graficos":    { ... }
}
```

### `resultado["calidad"]`

| Clave | Contenido |
|---|---|
| `"datos_faltantes"` | `DataFrame` — total de registros, datos faltantes y % faltante por variable |
| `"valores_repetidos"` | `DataFrame` — variable, valor repetido y frecuencia |

```python
resultado["calidad"]["datos_faltantes"]
resultado["calidad"]["valores_repetidos"]
```

### `resultado["descriptiva"]`

| Clave | Contenido |
|---|---|
| `"mdtc"` | Media, Mediana, Moda(s) y Rango |
| `"mdd"` | Varianza, Desv. Estándar, CV (%) y Rango |
| `"mdl"` | Cuartiles Q1, Q2, Q3 e IQR — interpolación lineal |
| `"mdf"` | Asimetría, Curtosis e interpretación |

```python
resultado["descriptiva"]["mdtc"]
resultado["descriptiva"]["mdd"]
resultado["descriptiva"]["mdl"]
resultado["descriptiva"]["mdf"]
```

### `resultado["frecuencias"]`

Un `DataFrame` por cada variable categórica con frecuencia absoluta, relativa y acumulada.

```python
resultado["frecuencias"].keys()           # variables categóricas disponibles
resultado["frecuencias"]["Departamento"]  # tabla de una variable específica
```

### `resultado["graficos"]`

| Clave | Contenido |
|---|---|
| `"histogramas"` | `Figure` — histogramas de todas las variables numéricas |
| `"kde"` | `Figure` — curvas de densidad KDE |
| `"boxplots"` | `Figure` — boxplots |
| `"barras"` | `dict[str, Figure]` — una figura por variable categórica |

```python
resultado["graficos"]["histogramas"]
resultado["graficos"]["kde"]
resultado["graficos"]["boxplots"]

# Gráficos cualitativos
for col, fig in resultado["graficos"]["barras"].items():
    display(fig)

# Guardar una figura
resultado["graficos"]["histogramas"].savefig("histogramas.png", dpi=150, bbox_inches="tight")
```

---

## Parámetros de `analizar()`

```python
analizar(
    fuente,                    # str, Path o DataFrame
    top_n_categorias = 10,     # top N categorías en frecuencias y gráficos cualitativos
    bins_histograma  = 30,     # bins para histogramas
    ncols_graficos   = 2,      # columnas en las cuadrículas de gráficos
    incluir_graficos = True    # False para pipelines sin display
)
```

---

## Uso de funciones individuales

Todas las funciones pueden usarse sin pasar por `analizar()`.

```python
from analizador import porcentaje_datos_faltantes, valores_repetidos
from analizador import calcular_mdtc, calcular_mdd, calcular_mdl, calcular_mdf
from analizador import tabla_frecuencias_categoricas
from analizador import histogramas, curvas_kde, boxplots
from analizador import barras_frecuencia, barras_todas_categoricas

# Calidad
porcentaje_datos_faltantes(df)
valores_repetidos(df)

# Descriptiva
calcular_mdtc(df)   # Media, Mediana, Moda, Rango
calcular_mdd(df)    # Varianza, Desv. Std, CV, Rango
calcular_mdl(df)    # Q1, Q2, Q3, IQR
calcular_mdf(df)    # Asimetría, Curtosis

# Frecuencias
tabla_frecuencias_categoricas(df, "Departamento", top_n=10)

# Gráficos individuales
fig = histogramas(df, bins=20, ncols=3)
fig = curvas_kde(df)
fig = boxplots(df)
fig = barras_frecuencia(df, "Departamento", top_n=15, color="#1BB9EB")
figs = barras_todas_categoricas(df, top_n=10)
```

### Paleta personalizada

Todas las funciones de gráficos aceptan el parámetro `palette`:

```python
mi_paleta = ["#FF6B6B", "#4ECDC4", "#45B7D1", "#96CEB4"]
fig = histogramas(df, palette=mi_paleta)
```

---

## Estructura del paquete

```
analizador/
├── __init__.py      # API pública
├── core.py          # Orquestador principal — analizar()
├── calidad.py       # Datos faltantes y valores repetidos
├── descriptiva.py   # Medidas de tendencia, dispersión, posición y forma
├── frecuencias.py   # Tablas de frecuencia categóricas
└── graficos.py      # Histogramas, KDE, boxplots, barras
```

### Helpers privados en `graficos.py`

| Función | Descripción |
|---|---|
| `_aplicar_estilo_base()` | Aplica el tema oscuro a un eje matplotlib |
| `_crear_grilla()` | Crea subplots en cuadrícula y oculta ejes sobrantes |
| `_calcular_kde()` | Kernel gaussiano con ancho de banda de Silverman |
| `_color_para_indice()` | Cicla sobre una paleta dado un índice |

---

## Notas técnicas

- **Sin dependencias estadísticas externas** — `calcular_mdl` implementa interpolación lineal manualmente; `_calcular_kde` implementa el kernel gaussiano con la regla de Silverman. Ninguno depende de `scipy`.
- **Varianza muestral** — `calcular_mdd` usa `n - 1` en el denominador (corrección de Bessel).
- **Gráficos headless** — `incluir_graficos=False` evita toda inicialización de matplotlib, útil en servidores o pipelines sin display.
- **Las figuras no hacen `plt.show()`** — devuelven el objeto `Figure` para que el llamador decida cómo usarlo (mostrar, guardar, incrustar en un dashboard).

---

## Ejemplo completo en notebook

```python
import pandas as pd
import matplotlib.pyplot as plt
from IPython.display import display
from analizador import analizar

df = pd.read_excel("tu csv o excel")
resultado = analizar(df, top_n_categorias=10, bins_histograma=30)

# Calidad
display(resultado["calidad"]["datos_faltantes"])
display(resultado["calidad"]["valores_repetidos"])

# Descriptiva
display(resultado["descriptiva"]["mdtc"])
display(resultado["descriptiva"]["mdd"])
display(resultado["descriptiva"]["mdl"])
display(resultado["descriptiva"]["mdf"])

# Frecuencias
display(resultado["frecuencias"]["Departamento"])

# Gráficos cuantitativos
display(resultado["graficos"]["histogramas"])
display(resultado["graficos"]["kde"])
display(resultado["graficos"]["boxplots"])

# Gráficos cualitativos
for col, fig in resultado["graficos"]["barras"].items():
    display(fig)
    plt.close(fig)

# Guardar una figura
resultado["graficos"]["histogramas"].savefig(
    "histogramas.png", dpi=150, bbox_inches="tight"
)
```

---

## Autores

| Integrante | Código |
|---|---|
| Juan Diego Serpa | T00076352 |

Universidad Tecnológica de Bolívar — Programación para Ciencia de Datos, NRC 2479
