# Caracterización y simulación de celdas solares de silicio y maqui

Proyecto de investigación desarrollado en la asignatura Tópicos en Física I, Departamento de Física, Facultad de Ciencias Físicas y Matemáticas, Universidad de Concepción, Chile.

## Descripción

Estudio experimental y computacional del comportamiento de celdas solares de silicio y celdas sensibilizadas con colorante natural de maqui (DSSC), 
considerando el efecto de la inclinación y las distintas condiciones de irradiancia solar.

Para la simulación se utilizan mediciones experimentales y datos horarios de irradiancia solar obtenidos de PVGIS para Concepción, Chile, durante el año 2023.

## Objetivo

Estudiar y comparar el comportamiento fotovoltaico de ambas celdas bajo distintas inclinaciones fijas, estimando su generación eléctrica y eficiencia anual y estacional.

## Metodología computacional

```mermaid
flowchart TD
    A[Datos solares PVGIS] --> B[Procesamiento de irradiancia]
    C[Mediciones experimentales] --> D[Modelo de silicio]
    C --> E[Modelo de maqui]
    B --> D
    B --> E
    D --> F[Comparación de resultados]
    E --> F
```

### Métodos numéricos

- Interpolación lineal mediante el método de Lagrange.
- Extrapolación proporcional.
- Integración numérica mediante el método de los rectángulos.
- Evaluación del error de interpolación.
- Análisis de sensibilidad.

### Cuadernos de Jupyter

- `1_pvgis.ipynb`: Procesamiento de datos solares y cálculo de irradiancia para distintas inclinaciones.
- `2_silicio.ipynb`: Caracterización experimental y simulación de la celda de silicio.
- `3_maqui.ipynb`: Caracterización experimental y simulación de la celda sensibilizada con maqui.
- `4_comparacion.ipynb`: Comparación y representación gráfica de los resultados.

## Resultados principales

| Parámetro | Silicio | Maqui |
|---|---:|---:|
| Área activa (cm²) | 4 | 1,5 |
| Inclinación de máxima generación (°) | 30 | 30 |
| Máxima energía anual (Wh) | 101.1005 | 0.2537 |
| Máxima eficiencia anual (%) | 12.5380 | 0.0819 |
| Inclinación de máxima eficiencia (°) | 60 | 30 |

Los resultados numéricos completos se encuentran disponibles
en la carpeta [Resultados](Resultados/), mientras que las
representaciones gráficas se encuentran en [Figuras](Figuras/).

Los procedimientos de cálculo se encuentran documentados
en los respectivos cuadernos de Jupyter.

## Herramientas utilizadas

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Pvlib
- PVGIS

## Instrucciones de ejecución

Instalar las dependencias necesarias mediante:

```bash
pip install -r requirements.txt
```

Ejecutar los cuadernos de Jupyter en el orden indicado, desde el procesamiento de los datos solares hasta la comparación de resultados.

## Autoras

- Francisca Licandeo
- Rocío Sánchez
- Constanza Vega

Departamento de Física  
Universidad de Concepción, Chile.