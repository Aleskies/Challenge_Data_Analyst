# Challenge Data Analyst — Análisis de fútbol europeo

Proyecto de análisis de datos orientado a explorar ligas, partidos y atributos de jugadores europeos. El objetivo principal es utilizar datos históricos y técnicas de exploración y agrupamiento para seleccionar un equipo inicial de 11 jugadores.

## Contenido

- Análisis de 11 ligas europeas y sus temporadas 2008/2009–2015/2016.
- Comparación del número de partidos, goles y equipos por liga.
- Limpieza y selección de variables de atributos de jugadores.
- Detección de correlaciones mediante Spearman.
- Segmentación de jugadores con clustering de 5 grupos.
- Selección final del equipo según características defensivas, ofensivas y de distribución.

## Fuente de datos

El análisis utiliza la base de datos **European Soccer Database** (`database.sqlite`), que contiene:

- Más de 25.000 partidos.
- Más de 10.000 jugadores.
- Información de partidos, equipos, ligas y países.
- Atributos históricos de jugadores y equipos.

La notebook espera encontrar la base de datos en la ruta relativa `../NeuralWorks_Data_Analyst/database.sqlite`. Para reproducir el proyecto, coloca el archivo SQLite en esa ubicación o modifica las rutas de conexión dentro del notebook.

## Hallazgos principales

- Inglaterra, Francia y España fueron las ligas con mayor cantidad de partidos: 3.040 cada una.
- Los Países Bajos presentó uno de los promedios de goles más altos a pesar de tener menos partidos que las grandes ligas.
- Los jugadores fueron agrupados en cinco perfiles mediante clustering.
- La selección final combina 4 defensores, 4 mediocampistas, 2 delanteros y 1 arquero.

## Equipo seleccionado

| Jugador | Posición |
|---|---|
| Manuel Neuer | Arquero |
| Christopher Samba | Defensa |
| George Elokobi | Defensa |
| Aleksandar Kolarov | Defensa |
| Leighton Baines | Defensa |
| Alban Meha | Centrocampista |
| Andrea Pirlo | Centrocampista |
| Christian Eriksen | Centrocampista |
| Hakan Calhanoglu | Centrocampista |
| Gonzalo Higuaín | Delantero |
| Javier Hernández | Delantero |

## Metodología

1. Conexión a SQLite y carga de tablas con `pandas`.
2. Exploración de partidos, ligas, equipos y goleadoras.
3. Filtrado de jugadores con atributos correspondientes a 2016.
4. Eliminación de duplicados y valores faltantes.
5. Cálculo de correlaciones de Spearman.
6. Exclusión de variables altamente correlacionadas.
7. Escalado y agrupamiento de jugadores en cinco clusters.
8. Selección de perfiles para conformar el once inicial.

## Visualizaciones

Las principales imágenes generadas durante el análisis se encuentran en [`imagenes/`](imagenes):

- `total_goles_xpais.png`: goles totales por liga.
- `resumne_ligas.png`: resumen de goles por liga y condición local/visitante.
- `resumen_5_cluster.png`: resumen de los cinco clusters.
- `grupo_0_1.png` a `grupo_4_3.png`: jugadores seleccionados por perfil.

## Tecnologías

- Python
- Jupyter Notebook
- pandas y NumPy
- SQLite
- Matplotlib y Seaborn
- SciPy y Pingouin
- statsmodels
- scikit-learn

## Ejecución

1. Instala las dependencias necesarias:

```bash
pip install pandas numpy matplotlib seaborn scipy pingouin statsmodels scikit-learn
```

2. Descarga o ubica `database.sqlite` en la ruta configurada por el notebook.
3. Abre el notebook:

```bash
jupyter notebook challenge_data_analityc.ipynb
```

4. Ejecuta las celdas desde el inicio y verifica las rutas de acceso a los datos.

## Estructura del proyecto

```text
Challenge_Data_Analyst/
├── challenge_data_analityc.ipynb  # Análisis y selección de jugadores
├── README.md                      # Documentación del proyecto
└── imagenes/                      # Gráficos y resultados exportados
```

## Limitaciones

La selección se basa exclusivamente en atributos estadísticos disponibles en la base de datos y en observaciones de 2016. No considera lesiones, contexto táctico, compatibilidad con un entrenador, química del plantel ni desempeño posterior a la selección.

## Resultados

### Comparación de las ligas

El análisis cubrió 11 ligas europeas y un total de 25.979 partidos entre las temporadas 2008/2009 y 2015/2016.

| Liga | Partidos |
|---:|---:|
| Inglaterra | 3.040 |
| Francia | 3.040 |
| España | 3.040 |
| Italia | 3.017 |
| Alemania | 2.448 |
| Países Bajos | 2.448 |
| Portugal | 2.052 |
| Polonia | 1.920 |
| Escocia | 1.824 |
| Bélgica | 1.728 |
| Suiza | 1.422 |

Inglaterra, Francia y España fueron las ligas con mayor cantidad de partidos. Esta relación coincide con que fueron las competiciones con 20 equipos por temporada consideradas en el análisis.

Los Países Bajos destacaron por su promedio de goles, a pesar de contar con menos partidos que las ligas con mayor volumen. Suiza presentó un promedio elevado con un volumen total menor de partidos y goles.

<p align="center">
  <img src="imagenes/total_goles_xpais.png" alt="Goles totales por liga" width="700">
</p>

<p align="center">
  <img src="imagenes/resumne_ligas.png" alt="Resumen de goles por liga" width="700">
</p>

### Segmentación de jugadores

Se eliminaron duplicados y registros incompletos, se calcularon correlaciones con el coeficiente de Spearman y se excluyeron variables con correlación igual o superior a 0,70. Las variables numéricas restantes fueron utilizadas para segmentar a los jugadores en cinco clusters.

| Cluster | Perfil obtenido | Jugadores seleccionados |
|---|---|---|
| 0 | Perfiles atléticos y defensivos, con mayor reacción, salto y fuerza | Manuel Neuer |
| 1 | Jugadores defensivos con fuerza, salto, resistencia y agresividad | Christopher Samba, George Elokobi |
| 2 | Jugadores ofensivos con finalización, cabeza, velocidad y reacción | Gonzalo Higuaín, Javier Hernández |
| 3 | Jugadores técnicos orientados al control y distribución del balón | Alban Meha, Andrea Pirlo, Christian Eriksen, Hakan Calhanoglu |
| 4 | Jugadores ofensivos con centros, pases largos, velocidad y reacción | Aleksandar Kolarov, Leighton Baines |

<p align="center">
  <img src="imagenes/resumen_5_cluster.png" alt="Resumen de los cinco clusters" width="700">
</p>

### Equipo final

La selección obtuvo un once inicial formado por:

- 1 arquero.
- 4 defensores.
- 4 mediocampistas.
- 2 delanteros.

| Jugador | Posición | Cluster |
|---|---|---:|
| Manuel Neuer | Arquero | 0 |
| Christopher Samba | Defensa | 1 |
| George Elokobi | Defensa | 1 |
| Aleksandar Kolarov | Defensa | 4 |
| Leighton Baines | Defensa | 4 |
| Alban Meha | Centrocampista | 3 |
| Andrea Pirlo | Centrocampista | 3 |
| Christian Eriksen | Centrocampista | 3 |
| Hakan Calhanoglu | Centrocampista | 3 |
| Gonzalo Higuaín | Delantero | 2 |
| Javier Hernández | Delantero | 2 |

El resultado combina perfiles con habilidades complementarias: reacción, fuerza y capacidad defensiva; distribución y control del balón; velocidad y capacidad ofensiva. La selección se realizó usando atributos de 2016, por lo que representa el equipo recomendado para la temporada 2017 dentro de las condiciones del análisis.







