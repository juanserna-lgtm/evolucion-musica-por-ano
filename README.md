# Evolución de la música por año

Tercera pieza de mi portafolio de análisis de datos, con los mismos datos de Spotify de la pieza 1. Pregunta: **¿cómo cambia la popularidad y el sonido de las canciones según su año de lanzamiento?**

## Datos y método

- Dataset: TidyTuesday **Spotify Songs**. Después de la limpieza: 32,828 filas; 28,352 canciones distintas (`df_unicas`), que es la base de este análisis para que una canción en varias playlists no pese varias veces.
- Año extraído de `track_album_release_date` (fecha del álbum, no necesariamente del sencillo), rango 1957–2020.
- Tablas: canciones y popularidad promedio por año (`por_anio.csv`); sonido promedio por año (`sonido_por_anio.csv`); popularidad por año y género (`pop_anio_genero.csv`); artistas con 1 canción vs. consolidados con 3 o más (`nuevos_vs_consolidados.csv`).

## Advertencia importante

`track_popularity` es la popularidad **actual** (enero 2020), no la popularidad histórica de la canción en su año. Las canciones viejas que siguen en playlists son las que sobrevivieron, por lo que la comparación por año tiene **sesgo de supervivencia**: no significa que la música de un año antiguo "era más popular", sino que las canciones de ese año que siguen sonando hoy tienden a ser las más recordadas. Antes de 1970 hay solo 135 canciones, así que esos promedios son inestables y no se deben sobreinterpretar.

## Hallazgos

### 1. Canciones y popularidad promedio por año (resumen por década)

| Década | Canciones | Popularidad promedio |
|---|---|---:|
| 1960s | 132 | 46.45 |
| 1970s | 783 | 44.26 |
| 1980s | 1,090 | 42.19 |
| 1990s | 2,081 | 37.97 |
| 2000s | 3,807 | 31.93 |
| 2010s | 19,830 | 40.39 |

- El volumen se dispara en los años recientes: 2019 aporta 7,406 canciones (26% de todo el dataset), seguida de 2018 (2,917) y 2017 (2,151). 2020 solo tiene 626 porque los datos son de enero de 2020.
- La popularidad promedio más alta con volumen suficiente es 2019 (47.41) y la más baja es 2008 (25.62, con 590 canciones); 2005 (29.62) y 2013 (29.88) son los siguientes más bajos. La curva baja de los 60 a los 2000 y rebota en los 2010, impulsada por 2018 (42.57) y 2019 (47.41).

### 2. Sonido promedio por año (resumen por década)

| Década | Danceability | Energy | Valence | Tempo | Acousticness | Loudness |
|---|---|---|---|---|---|---|
| 1960s | 0.51 | 0.59 | 0.62 | 122.91 | 0.34 | −9.92 |
| 1970s | 0.54 | 0.64 | 0.61 | 123.22 | 0.24 | −9.69 |
| 1980s | 0.61 | 0.69 | 0.63 | 121.41 | 0.16 | −9.49 |
| 1990s | 0.67 | 0.67 | 0.60 | 115.81 | 0.14 | −8.55 |
| 2000s | 0.65 | 0.71 | 0.60 | 119.31 | 0.16 | −6.64 |
| 2010s | 0.66 | 0.70 | 0.47 | 121.65 | 0.18 | −6.39 |

- El sonido se vuelve más bailable (danceability 0.51 en los 60 → 0.67 en los 90 y 2010) y más fuerte (loudness de −9.92 a −6.39), y menos acústico (acousticness 0.34 → 0.14–0.19).
- La energía sube poco (0.59 → 0.70) y el tempo se mantiene estable (≈116–123 BPM).
- El cambio más claro es la valence: cae de 0.60–0.63 hasta los 2000 a 0.47 en los 2010; la música reciente del dataset suena menos "alegre" en promedio.

### 3. Popularidad promedio por año y género (años recientes)

| Año | pop | rap | latin | r&b | edm | rock |
|---|---:|---:|---:|---:|---:|---:|
| 2017 | 46.55 | 37.01 | 40.06 | 42.65 | 29.84 | 35.35 |
| 2018 | 49.87 | 42.12 | 45.55 | 44.31 | 33.67 | 40.46 |
| 2019 | 53.24 | 52.59 | 50.02 | 49.60 | 38.53 | 36.20 |
| 2020 | 46.20 | 49.83 | 41.30 | 37.90 | 34.24 | 37.10 |

- En 2019 el pop es el género con mayor popularidad actual (53.24), seguido del rap (52.59) y el latin (50.02); el rock es el más bajo (36.20), frente a 53.77 en 1999. El EDM es el más bajo en casi todos los años recientes.

### 4. Artistas nuevos vs. consolidados

- En 2019 hay casi lo mismo de cada lado: 3,691 canciones de artistas con 1 canción en el dataset vs. 3,715 de artistas consolidados (3+ canciones).
- En 2020 la proporción se invierte por el corte de enero: 426 nuevas vs. 200 consolidadas. Esto mide presencia en estas playlists, no la carrera real del artista.

## Conclusión

En este dataset, la popularidad actual es más alta en 2019 (47.41) y más baja en 2008 (25.62), mientras el sonido se vuelve más bailable, más fuerte, menos acústico y menos alegre (valence de ~0.60 a ~0.47), pero como la popularidad es la actual de enero 2020 y las canciones viejas están sujetas a sesgo de supervivencia, la lectura es sobre qué canciones siguen sonando hoy, no sobre la popularidad histórica de cada año.

## Herramientas

Python, pandas, Kaggle y GitHub.

## Enlaces

- Notebook en Kaggle: https://www.kaggle.com/code/juansernarivera/g-neros-y-playlists-en-spotify
- Primera pieza del portafolio (Géneros y playlists en Spotify): https://github.com/juanserna-lgtm/generos-playlists-spotify
- Segunda pieza del portafolio (¿Qué hace exitosa una canción?): https://github.com/juanserna-lgtm/que-hace-exitosa-una-cancion
