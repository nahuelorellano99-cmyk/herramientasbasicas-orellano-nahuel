# Delitos en la Ciudad de Buenos Aires (2025)

**Autor:** Nahuel Orellano

**Curso:** Herramientas básicas para el Análisis de Datos (UTN-BA)

**Cohorte:** 186376

## Objetivo

Trabajo en seguridad privada y quise aprovechar este proyecto para conocer mejor el tema. La pregunta principal es: ¿dónde, cuándo y qué tipo de delitos ocurren en CABA en 2025?

## Datos

Usé el dataset [Delitos](https://data.buenosaires.gob.ar/dataset/6976d312-54e9-4398-b721-1504aedcce89) de Buenos Aires Data, que tiene 133.203 registros de 2025.

- [CSV original](data/raw/delitos_2025.csv)
- [CSV limpio](data/processed/delitos_2025_limpio.csv)

## Pasos

1. **Limpieza en Python:** saqué 11.760 siniestros viales, corregí los formatos de fecha y hora, dejé vacías las coordenadas en 0 y puse "Sin dato" donde faltaba el barrio. Quedaron 121.443 delitos.
2. **Análisis:** hice los gráficos y sus interpretaciones en el [notebook](notebooks/analisis_delitos_2025.ipynb).
3. **Tablero en Power BI:** armé tres indicadores, cuatro visuales y filtros por barrio, tipo y mes. Se puede descargar el [archivo .pbix](dashboard/dashboard_delitos.pbix).

## Tablero

![Tablero de delitos en CABA 2025](dashboard/dashboard.png)

La tabla por día y hora suma 121.288 casos porque 155 registros no tienen la hora cargada en la fuente original.

## Resultados

- **Dónde:** Palermo (9.804), Balvanera (7.158) y Flores (6.675) son los barrios con más delitos. En los robos con arma, los primeros son Villa Soldati, Villa Lugano y Barracas.
- **Cuándo:** el momento más fuerte es de lunes a viernes, entre las 17 y las 20. Hay un promedio de 332,7 delitos por día.
- **Qué tipo:** 8 de cada 10 son robos o hurtos. El 11,1% de los robos fue con arma, y casi la mitad de esos ocurrió entre las 20 y las 6.

## Limitaciones

Son hechos registrados, así que no incluyen lo que nadie denunció. Además, son cantidades totales: que un barrio tenga más casos no significa que sea el más peligroso, porque no se tiene en cuenta cuánta gente vive o circula por ahí.

## Fuentes

- Datos: [Buenos Aires Data](https://data.buenosaires.gob.ar), Ministerio de Seguridad de la Ciudad de Buenos Aires. Licencia Creative Commons Atribución.
- Imágenes: el tablero y los gráficos son de elaboración propia.
