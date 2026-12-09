# Análisis estadístico de la demanda en Cercanías Madrid

Estudio estadístico desarrollado en **R** que analiza los factores que determinan el flujo diario de viajeros en una muestra de **$N = 30$ estaciones de Cercanías Madrid**, evaluando el peso de la infraestructura de red frente al nivel socioeconómico del entorno.

---

## Objetivo y variables

El estudio contrasta si la demanda de viajeros depende principalmente de factores operativos de la red ferroviaria o de la renta del barrio donde se ubica cada estación:

| Variable | Rol | Descripción | Fuente |
| :--- | :--- | :--- | :--- |
| `viajeros_dia` ($Y$) | Dependiente | Media diaria de viajeros estimada por estación | Datos Abiertos Renfe / CRTM |
| `num_lineas` ($X_1$) | Independiente | Número total de líneas de Cercanías que operan en la estación | Grupo Renfe |
| `num_incidencias` ($X_2$) | Independiente | Incidencias operativas registradas (enero – noviembre 2026) | Canal oficial Renfe Cercanías |
| `renta_mediana` ($X_3$) | Independiente | Mediana de la renta por unidad de consumo del distrito/sección censal (€) | Instituto Nacional de Estadística (INE) |

---

## Principales hallazgos

1. **Fuerte polarización de la red (Análisis Unidimensional):**
   * El flujo de viajeros presenta una gran dispersión ($CV = 1,564$; media de $30.165$ frente a mediana de $16.767$ viajeros/día) arrastrada por cuatro grandes intercambiadores atípicos.
   * La renta mediana de los barrios es la variable más homogénea ($CV = 0,285$) y no presenta valores atípicos.

2. **Predominio estructural frente a socioeconómico (Regresión Simple):**
   * **Conectividad ($X_1$):** Correlación positiva fuerte ($r = 0,7803$, $R^2 = 60,89\%$, $p = 3,68 \cdot 10^{-7}$).
   * **Incidencias ($X_2$):** Correlación positiva fuerte ($r = 0,7652$, $R^2 = 58,55\%$, $p = 8,44 \cdot 10^{-7}$).
   * **Renta ($X_3$):** Relación prácticamente nula ($r = 0,1089$, $R^2 = 1,19\%$, $p = 0,567$), evidenciando un uso transversal del transporte público.

3. **Modelo conjunto (Regresión Lineal Múltiple):**
   $$\hat{y} = -26420 + 11930 X_1 + 601,8 X_2 + 0,00621 X_3$$
   * El modelo global es estadísticamente significativo ($F = 18,34$, $p = 1,34 \cdot 10^{-6}$) y alcanza un **$R^2 = 0,6791$** (**$R^2_{\text{ajustado}} = 0,6421$**).
   * Tanto el número de líneas ($p = 0,0107$) como las incidencias ($p = 0,0249$) mantienen un efecto diferencial significativo, mientras que la renta resulta irrelevante ($p = 0,9929$).

---

## Autores

**Luis Enrique Esandi Castro**

**Oliver Isaias Colque Blas**

Proyecto realizado para la asignatura de Estadística — Grado en Ingeniería de Sistemas de Información (UAH).
