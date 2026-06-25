# ⚽ Análisis Histórico de Copas del Mundo FIFA (1930-2022)

Análisis exploratorio de datos sobre la historia de las Copas del Mundo de la FIFA,
cubriendo más de 90 años de fútbol mundial (1930-2022). Este proyecto responde 6 preguntas
de negocio mediante limpieza de datos, análisis estadístico y visualizaciones con Python.

> 📁 Este proyecto forma parte de mi portafolio de Ciencia de Datos, donde documento
> mi proceso de aprendizaje combinando desarrollo de software con análisis de datos.

---

## 🎯 Preguntas que responde este análisis

| # | Pregunta |
|---|----------|
| 1 | ¿Qué selecciones han ganado más Copas del Mundo? |
| 2 | ¿Qué países han sido sede más veces? |
| 3 | ¿Cómo ha evolucionado el número de goles por edición? |
| 4 | ¿Cuáles han sido los partidos con más goles en la historia? |
| 5 | ¿Qué tan seguido gana el país anfitrión su propio Mundial? |
| 6 | ¿Cómo ha evolucionado la asistencia de público a los partidos? |

---

## 🛠️ Tecnologías utilizadas

- **Python 3.13**
- **pandas** — manipulación y limpieza de datos
- **matplotlib** y **seaborn** — visualización de datos
- **Jupyter Notebook** — desarrollo interactivo

---

## 📁 Estructura del proyecto

```
Proyecto_02_Mundiales_FIFA/
│
├── data/
│   ├── raw/                        # Datasets originales sin modificar
│   └── processed/                  # Datasets limpios listos para análisis
│
├── notebooks/
│   ├── 01_exploracion.ipynb        # Exploración inicial del dataset (EDA)
│   ├── 02_limpieza.ipynb           # Limpieza y corrección de datos
│   └── 03_analisis.ipynb           # Análisis y visualizaciones
│
├── resultados/
│   └── graficas/                   # Gráficas generadas en PNG
│
├── src/
│   └── utils.py
│
├── .gitignore
├── README.md
└── requirements.txt
```

---

## ⚠️ Contexto histórico del dataset

Este dataset no incluye ediciones de **1942 y 1946** — no porque falten datos,
sino porque esos Mundiales **nunca se jugaron**. La Segunda Guerra Mundial obligó
a la FIFA a cancelar ambas ediciones. Es un detalle histórico que vale la pena
conocer antes de analizar los datos.

---

## 📊 Resultados

### 1. Selecciones con más títulos mundiales

![Títulos por selección](resultados/graficas/pregunta_01_ganadores.png)

**Brasil** lidera con 5 títulos. Nota: "Germany FR" y "Germany" aparecen separados
porque el primero corresponde a Alemania Occidental durante la Guerra Fría — sumados,
Alemania también alcanzaría 4 títulos.

### 2. Países que más veces han sido sede

![Países sede](resultados/graficas/pregunta_02_sedes.png)

Italia, Francia, Brasil, México y Alemania han organizado el torneo **2 veces** cada uno.

### 3. Evolución de goles por edición

![Evolución de goles](resultados/graficas/pregunta_03_goles.png)

Las tendencia general es al alza, con un pico atípico en **1954** que sobresale
claramente del resto de ediciones.

### 4. Partidos con más goles en la historia

![Partidos más goleadores](resultados/graficas/pregunta_04_partidos_goles.png)

**Austria vs Switzerland (1954)** con 12 goles es el partido más goleador de la historia.
Cuatro de los diez partidos más goleadores pertenecen al mismo Mundial de 1954.

### 5. ¿Qué tan seguido gana el país anfitrión?

![Anfitrión campeón](resultados/graficas/pregunta_05_anfitrion.png)

Solo el **22.7%** de las veces ganó el país anfitrión — solo 5 de 22 Mundiales.
Tener la localía ayuda, pero claramente no garantiza el título.

### 6. Evolución de la asistencia promedio por partido

![Evolución asistencia](resultados/graficas/pregunta_06_asistencia.png)

**1994 (USA)** tuvo la mayor asistencia promedio de la historia con casi 70,000
espectadores por partido, gracias a los grandes estadios americanos.

---

## 📋 Lo que encontré en este análisis

Después de explorar más de 90 años de historia mundialista, tres cosas me llamaron
especialmente la atención:

**1. Los Mundiales que nunca existieron:**
Al revisar los datos noté que faltaban las ediciones de 1942 y 1946. Investigando
encontré que no son datos faltantes — esos Mundiales fueron cancelados por la
Segunda Guerra Mundial. Es un recordatorio de que detrás de cada dataset hay
contexto histórico que vale la pena entender.

**2. El dataset de partidos tiene sus límites:**
Los datos de partidos individuales solo llegan hasta 2014. Los Mundiales de
Rusia 2018 y Qatar 2022 no pudieron incluirse en ese análisis porque no encontré
una fuente con el mismo formato y estructura. Lo documenté como limitación en
vez de ignorarlo — algo que aprendí que es importante hacer.

**3. El Mundial de 1954 fue completamente atípico:**
Aparece constantemente como un caso fuera de lo normal: el más goleador por partido,
con el partido más alto de la historia (12 goles) y con 4 de los 10 partidos más
goleadores de toda la historia. Fue claramente una edición diferente — en ese año
el reglamento permitía más cambios y el estilo de juego era mucho más abierto.

---

## 🚀 Cómo ejecutar este proyecto

1. Clona el repositorio
```bash
git clone https://github.com/joanjz10/analisis-mundiales-fifa.git
cd analisis-mundiales-fifa
```

2. Instala las dependencias
```bash
pip install -r requirements.txt
```

3. Abre los notebooks en orden desde la carpeta `notebooks/`:
   - `01_exploracion.ipynb`
   - `02_limpieza.ipynb`
   - `03_analisis.ipynb`

---

## 📬 Contacto

**Joan Steven Jiménez**

- GitHub: [@joanjz10](https://github.com/joanjz10)
- LinkedIn: [Joan Jiménez](https://www.linkedin.com/in/joan-jim%C3%A9nez-826910342)