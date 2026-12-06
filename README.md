# Análisis del voto inválido en las elecciones municipales y regionales de Chile 2024

Dashboard en Power BI que explora la relación entre el voto inválido y
variables socioeconómicas a nivel comunal, en las primeras elecciones
con voto obligatorio en Chile.

> Proyecto realizado en conjunto con [nombre de tu compañera], Universidad de Chile.

## Vista del dashboard

![Reporte: mapa y resultados por elección](capturas/3.png)
![Reporte: voto inválido por comuna](capturas/4.png)
![Análisis de relaciones](capturas/5.png)

## Pregunta
¿Cómo se relaciona el porcentaje de voto inválido por comuna con la
ruralidad, la pobreza y la escolaridad?

## Contexto y datos
![Contexto](capturas/1.png)
![Selección y preparación de datos](capturas/2.png)

- **Servel**: resultados de alcaldía, concejalía, consejería regional y gobernación (2024)
- **INE (Censo 2024)**: años de escolaridad promedio por comuna
- **SINIM**: índice de pobreza y población rural por comuna

## Proceso
1. Limpieza e integración en R (RStudio): unión de 4 elecciones, estandarización
   de nombres de comunas y regiones, cruce por comuna y cálculo del % de inválido.
2. Modelo y medidas en Power BI.
3. Visualización: mapa regional, comparación entre elecciones, ranking por comuna
   y gráficos de dispersión por variable socioeconómica.

## Hallazgos
- [Hallazgo 1]
- [Hallazgo 2]
- [Hallazgo 3]

## Mi aporte
[Qué hiciste tú: limpieza en R, medidas DAX, diseño de las páginas, etc.]

## Archivos
- `Informe_BI_Urrutia.pbix`: dashboard completo
- `Informe_BI_Urrutia.pdf`: versión exportada
- `capturas/`: imágenes de cada página

## Herramientas
R (tidyverse), Power BI (Power Query, DAX).
