---
title: "UD05 · Teoría"
weight: 1
bookToc: true
---

# UD05 · Técnicas y tipos de aprendizaje

## Resumen del tema

Hay cuatro grandes maneras de que una máquina aprenda: con ejemplos que traen la respuesta (**{{< g "supervisado" "supervisado" >}}**), con ejemplos sin respuesta (**{{< g "no_supervisado" "no supervisado" >}}**), con unos pocos ejemplos con respuesta y muchos sin ella (**{{< g "semisupervisado" "semisupervisado" >}}**) o probando y recibiendo premios y castigos (**por {{< g "refuerzo" "refuerzo" >}}**). En esta unidad recorres las fases de un proyecto de aprendizaje automático, las herramientas del ecosistema Python y los algoritmos más usados de cada tipo, y aprendes a elegir el adecuado para cada problema.

{{< ra "RA3:d,e" >}}

> [!TIP]
> **Desde cero.** Piensa en cómo aprende una persona a reconocer setas. Con un libro de fotos y nombres (supervisado). Separando en montones las que se parecen, sin saber sus nombres (no supervisado). Con una experta que le nombra diez y ella deduce el resto (semisupervisado). O comiéndolas y viendo qué pasa (refuerzo: por favor, no lo hagas con setas).

### Objetivos de aprendizaje

- Enumerar y explicar las fases de un proyecto de aprendizaje automático.
- Reconocer las técnicas y herramientas habituales y su aplicabilidad.
- Diferenciar el aprendizaje supervisado del no supervisado y explicar sus algoritmos principales.
- Explicar el aprendizaje semisupervisado y cuándo conviene.
- Explicar el aprendizaje por refuerzo y sus elementos.
- Elegir el tipo de aprendizaje y el algoritmo adecuados para un problema.

---

## 1. Las fases de un proyecto

Entrenar el modelo es solo una de las fases, y casi nunca la más larga. La metodología más usada, **CRISP-DM** (*Cross Industry Standard Process for Data Mining*, 1999), sigue vigente con pequeñas adaptaciones:

```mermaid
flowchart LR
    A[1 · Entender<br/>el problema] --> B[2 · Entender<br/>los datos]
    B --> C[3 · Preparar<br/>los datos]
    C --> D[4 · Modelar]
    D --> E[5 · Evaluar]
    E --> F[6 · Desplegar<br/>y vigilar]
    E -. no es suficiente .-> A
    D -. faltan variables .-> C
    F -. los datos cambian .-> B
```

| Fase | Preguntas | Módulo del curso donde se trabaja |
|---|---|---|
| 1 · Entender el problema | ¿qué se quiere decidir?, ¿cómo se medirá el éxito?, ¿es ético y legal? | este módulo |
| 2 · Entender los datos | ¿qué datos hay, dónde, con qué calidad? | [Extracción, transformación y carga](https://lorenalresusta.github.io/ETL-Datos/) |
| 3 · Preparar los datos | limpiar, completar, transformar, crear variables, dividir | [Depuración, limpieza y clasificación](https://lorenalresusta.github.io/Depuracion-Datos/) |
| 4 · Modelar | elegir algoritmos, entrenar, ajustar hiperparámetros | [Diseño y evaluación de modelos](https://lorenalresusta.github.io/Modelos-AA/) y [Componentes software](https://lorenalresusta.github.io/Componentes-AA/) |
| 5 · Evaluar | ¿funciona con datos nuevos?, ¿es justo?, ¿responde a la pregunta de negocio? | [Diseño y evaluación de modelos](https://lorenalresusta.github.io/Modelos-AA/) |
| 6 · Desplegar y vigilar | ponerlo en producción, monitorizar, reentrenar | [Explotación de servicios](https://lorenalresusta.github.io/Analitica-Datos/) |

> [!NOTE]
> Una estimación repetida en el sector es que la preparación de datos se lleva entre el 60 % y el 80 % del tiempo de un proyecto. Es la razón de que el curso le dedique dos módulos completos.

{{< practicas "5.1" >}}

## 2. Técnicas y herramientas

El ecosistema de aprendizaje automático en Python es el más extendido. Estas son las herramientas que usarás en el curso y para qué sirve cada una:

| Herramienta | Para qué sirve | Aplicabilidad |
|---|---|---|
| **Jupyter** | cuadernos que mezclan código, resultados y texto | explorar, experimentar y documentar |
| **NumPy** | cálculo con matrices | base de casi todo lo demás |
| **pandas** / **Polars** | tablas de datos (*DataFrame*) | leer, limpiar y transformar datos tabulares |
| **Matplotlib** / **seaborn** | gráficos | exploración y comunicación de resultados |
| **scikit-learn** | algoritmos clásicos con una interfaz común (`fit`, `predict`) | la gran mayoría de problemas con datos tabulares |
| **XGBoost** / **LightGBM** | árboles potenciados muy eficaces | competiciones y producción con datos tabulares |
| **PyTorch** / **Keras** | redes neuronales y aprendizaje profundo | imágenes, texto, audio, problemas muy complejos |
| **Hugging Face** | modelos ya entrenados de lenguaje, visión y voz | aprovechar modelos de otros (transferencia) |
| **MLflow** | registrar experimentos y versiones de modelos | trabajo en equipo y despliegue |
| **Plataformas AutoML** | prueban muchos modelos automáticamente | primeras pruebas rápidas, equipos sin especialistas |

La interfaz común de scikit-learn es la gran ventaja para aprender: **todos** los modelos se usan igual.

```python
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier

X_ent, X_test, y_ent, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
modelo = RandomForestClassifier()     # cambiar de algoritmo es cambiar esta línea
modelo.fit(X_ent, y_ent)              # entrenar
print(modelo.score(X_test, y_test))   # evaluar con datos que no ha visto
modelo.predict(X_nuevos)              # usar
```

{{< practicas "5.2" >}}

## 3. Aprendizaje supervisado

En el aprendizaje supervisado cada ejemplo trae la **respuesta correcta** (la **etiqueta** o variable objetivo). El modelo aprende la relación entre las entradas y la etiqueta para predecirla en ejemplos nuevos. Hay dos tipos de problema según la etiqueta:

- **{{< g "regresion" "Regresión" >}}**: la etiqueta es un **número** (viajes de mañana, minutos de un trayecto).
- **{{< g "clasificacion" "Clasificación" >}}**: la etiqueta es una **categoría** (¿se vaciará la estación?, ¿qué tipo de avería?).

Algoritmos más usados:

| Algoritmo | Idea | Regresión | Clasificación | A favor | En contra |
|---|---|:-:|:-:|---|---|
| Regresión lineal / logística | una suma ponderada de las entradas | ● | ● | rápida, interpretable | solo relaciones simples |
| k vecinos más próximos (kNN) | predice lo que tienen los k ejemplos más parecidos | ● | ● | sin entrenamiento, intuitivo | lento con muchos datos, sensible a la escala |
| Árbol de decisión | preguntas sí/no encadenadas | ● | ● | muy interpretable | se sobreajusta con facilidad |
| Bosque aleatorio y árboles potenciados | muchos árboles que votan o se corrigen | ● | ● | muy precisos con tablas | menos interpretables |
| Naive Bayes | probabilidades con el teorema de Bayes | | ● | rapidísimo con texto | supone independencia entre variables |
| Máquinas de vectores soporte (SVM) | la frontera con el mayor margen | ● | ● | buenas con pocos datos y muchas variables | lentas con muchos datos |
| Redes neuronales | capas de funciones simples | ● | ● | relaciones muy complejas | datos, cálculo, opacidad |

El gran enemigo del aprendizaje supervisado es el **{{< g "sobreajuste" "sobreajuste" >}}**: un modelo que memoriza los datos de entrenamiento, incluido su ruido, y falla con datos nuevos. Se detecta porque el error en entrenamiento es muy bajo y en test, mucho más alto. Se combate con más datos, modelos más simples o regularización, y siempre evaluando con datos que el modelo no ha visto.

{{< ilustra id="ud05-clasificar-predecir" alt="Regresión: predecir un número, la recta que pasa entre los puntos. Clasificación: predecir una clase, la línea que separa dos grupos." pie="¿La respuesta es un número o una categoría?" >}}

> [!TIP]
> **Guarda el examen en un cajón.** Los datos de prueba son el examen final. Si el modelo lo ha visto antes, la nota no vale.

{{< practicas "5.3" >}}

## 4. Aprendizaje no supervisado

Aquí los datos **no traen respuesta**. El objetivo es descubrir **estructura**:

| Tarea | Qué busca | Algoritmos | Ejemplo en BiciTuria |
|---|---|---|---|
| **{{< g "clustering" "Agrupamiento" >}}** | grupos de ejemplos parecidos | k-means, DBSCAN, jerárquico | perfiles de personas usuarias según sus horarios y trayectos |
| **Reducción de dimensión** | resumir muchas variables en pocas | PCA, t-SNE, UMAP, autocodificadores | dibujar en 2D las 60 estaciones según su patrón de uso por horas |
| **Detección de anomalías** | ejemplos raros | Isolation Forest, distancias | viajes de duración imposible, sensores que fallan |
| **Reglas de asociación** | qué cosas aparecen juntas | Apriori | «quien sale de Benimaclet a las 8 suele ir a Algirós» |

**K-means**, el algoritmo de agrupamiento más conocido, es muy sencillo:

{{< animacion titulo="K-means agrupa estaciones en dos grupos" alto="280" >}}
nodos:
  - {id: a, x: 120, y: 70, t: "", forma: circulo, r: 10, c: 5}
  - {id: b, x: 160, y: 110, t: "", forma: circulo, r: 10, c: 5}
  - {id: c, x: 100, y: 140, t: "", forma: circulo, r: 10, c: 5}
  - {id: d, x: 180, y: 60, t: "", forma: circulo, r: 10, c: 5}
  - {id: e, x: 450, y: 170, t: "", forma: circulo, r: 10, c: 5}
  - {id: f, x: 500, y: 200, t: "", forma: circulo, r: 10, c: 5}
  - {id: g, x: 470, y: 230, t: "", forma: circulo, r: 10, c: 5}
  - {id: h, x: 540, y: 160, t: "", forma: circulo, r: 10, c: 5}
  - {id: k1, x: 300, y: 80, t: "C1", forma: caja, w: 40, h: 30, c: 1}
  - {id: k2, x: 320, y: 220, t: "C2", forma: caja, w: 40, h: 30, c: 3}
  - {id: m, x: 320, y: 265, t: "", forma: texto, w: 600, h: 20}
pasos:
  - texto: "Ocho estaciones según dos variables (por ejemplo, viajes por la mañana y por la tarde). Queremos **k = 2** grupos y no sabemos cuáles son."
    mostrar: [a, b, c, d, e, f, g, h, m]
    cambiar: {m: "Datos sin etiqueta"}
  - texto: "**Paso 1:** se colocan dos centros (C1 y C2) al azar."
    mostrar: [k1, k2]
    cambiar: {m: "1 · Centros iniciales al azar"}
  - texto: "**Paso 2:** cada estación se asigna al centro más cercano. Con estos centros, alguna asignación es mejorable."
    cambiar: {m: "2 · Asignar cada punto al centro más cercano"}
    resaltar: [a, b, c, d]
  - texto: "**Paso 3:** cada centro se mueve a la **media** de las estaciones que tiene asignadas."
    mover: {k1: [140, 95], k2: [490, 190]}
    cambiar: {m: "3 · Mover cada centro a la media de su grupo"}
  - texto: "Se repiten los pasos 2 y 3 hasta que ningún punto cambia de grupo. Ahora hay dos grupos claros: estaciones **de mañana** (residenciales) y **de tarde** (de trabajo o estudio). Ponerles nombre es trabajo humano."
    cambiar: {m: "Convergencia: dos perfiles de estación"}
    resaltar: [k1, k2]
{{< /animacion >}}

Lo difícil del no supervisado es **evaluar**: no hay una respuesta correcta con la que comparar. Se usan medidas internas (como el coeficiente de silueta, que mide si cada punto está más cerca de su grupo que de los demás) y, sobre todo, el criterio de alguien que conozca el problema: ¿tienen sentido los grupos?, ¿sirven para algo?

{{< ilustra id="ud05-grupos" alt="Los mismos puntos antes y después. Antes no llevan etiqueta. Después el algoritmo ha encontrado tres grupos, pero el nombre de cada grupo lo pone una persona." pie="El algoritmo hace los grupos; el nombre lo pone una persona." >}}

{{< practicas "5.4" >}}

## 5. Aprendizaje semisupervisado

Etiquetar es caro: alguien tiene que leer cada aviso y decir de qué avería es, o mirar cada foto. A menudo hay **pocos datos etiquetados y muchos sin etiquetar**. El aprendizaje semisupervisado aprovecha los segundos para mejorar lo aprendido con los primeros.

Dos técnicas sencillas:

- **Autoentrenamiento** (*self-training*): se entrena un modelo con los datos etiquetados, se predicen los no etiquetados, se añaden como etiquetados los que el modelo predice **con mucha confianza** y se repite.
- **Propagación de etiquetas**: se construye un grafo de similitud entre todos los ejemplos y las etiquetas «se contagian» a los vecinos más parecidos.

```python
from sklearn.semi_supervised import SelfTrainingClassifier
from sklearn.linear_model import LogisticRegression
# en y, las etiquetas desconocidas se marcan con -1
modelo = SelfTrainingClassifier(LogisticRegression(max_iter=1000), threshold=0.9)
modelo.fit(X, y)
```

Funciona bien cuando los datos sin etiquetar siguen la misma distribución que los etiquetados y los grupos están bien separados. Si el modelo inicial se equivoca con confianza, el error se **refuerza** a sí mismo: hay que vigilarlo.

Hoy es muy común una variante: el **aprendizaje autosupervisado**, en el que la propia estructura de los datos genera las etiquetas (tapar una palabra y predecirla, tapar un trozo de imagen y reconstruirlo). Así se entrenan los grandes modelos de lenguaje antes de ajustarlos con pocos ejemplos etiquetados.

{{< ilustra id="ud05-semi" alt="Aprendizaje semisupervisado. Con pocas etiquetas, dos puntos, y muchos puntos sin ellas, la etiqueta se extiende a los vecinos de cada grupo." pie="Pocas etiquetas y muchos datos sin ellas: la etiqueta se contagia a los vecinos." >}}

{{< practicas "5.5" >}}

## 6. Aprendizaje por refuerzo

En el aprendizaje por refuerzo no hay un conjunto de datos de partida: hay un **agente** que actúa en un **entorno**, recibe **recompensas** y aprende qué hacer para maximizarlas a largo plazo.

```mermaid
flowchart LR
    A((Agente)) -- acción a --> E[Entorno]
    E -- nuevo estado s' --> A
    E -- recompensa r --> A
```

| Elemento | En un camión que reequilibra BiciTuria |
|---|---|
| Estado | ocupación de cada estación, hora, posición del camión |
| Acción | ir a una estación, recoger o dejar bicis |
| Recompensa | +1 por cada estación entre el 20 % y el 80 %, −1 por cada kilómetro, −10 por cada estación vacía |
| Política | la regla que dice qué acción tomar en cada estado: lo que se aprende |

El algoritmo clásico es **{{< g "qlearning" "Q-learning" >}}**: el agente mantiene una tabla `Q[estado][acción]` con lo que espera ganar si toma esa acción en ese estado, y la actualiza tras cada paso:

```text
Q[s][a] ← Q[s][a] + α · ( r + γ · máx Q[s'][·] − Q[s][a] )
```

donde α es la tasa de aprendizaje y γ cuánto importan las recompensas futuras. El dilema central es **explorar o explotar**: ¿pruebo una acción nueva por si es mejor, o repito la que ya sé que funciona? La estrategia ε-voraz explora al azar con probabilidad ε y explota el resto del tiempo.

El refuerzo ha conseguido éxitos espectaculares en juegos (AlphaGo, videojuegos de Atari), robótica y control (refrigeración de centros de datos), y se usa para ajustar los modelos de lenguaje con valoraciones humanas (RLHF). Su inconveniente: necesita **muchísimas** pruebas, así que suele entrenarse en **simulación**, y diseñar la recompensa es delicado: el agente encontrará cualquier atajo que la maximice aunque no sea lo que queríamos.

{{< practicas "5.6" >}}

## 7. Elegir el tipo de aprendizaje

| | Supervisado | No supervisado | Semisupervisado | Por refuerzo |
|---|---|---|---|---|
| Datos | ejemplos con etiqueta | ejemplos sin etiqueta | pocos con etiqueta, muchos sin ella | interacción con un entorno |
| Objetivo | predecir la etiqueta | descubrir estructura | predecir aprovechando lo no etiquetado | aprender una política de acciones |
| Evaluación | fácil: comparar con la etiqueta real | difícil: medidas internas y criterio experto | como el supervisado | recompensa acumulada |
| Ejemplos | demanda, fraude, diagnóstico | segmentación, anomalías | clasificar textos o imágenes con pocas etiquetas | juegos, robots, control, recomendación secuencial |

Y un árbol de decisión rápido para empezar:

```mermaid
flowchart TD
    Q1{¿Hay que decidir<br/>acciones en secuencia<br/>con un entorno?} -- sí --> R[Refuerzo]
    Q1 -- no --> Q2{¿Tienes la respuesta<br/>correcta en los datos?}
    Q2 -- en todos --> Q3{¿La respuesta es<br/>un número?}
    Q3 -- sí --> RG[Supervisado:<br/>regresión]
    Q3 -- no --> CL[Supervisado:<br/>clasificación]
    Q2 -- en pocos --> SS[Semisupervisado]
    Q2 -- en ninguno --> NS[No supervisado:<br/>agrupar, reducir,<br/>detectar anomalías]
```

{{< practicas "5.7" >}}

## Autoevaluación

{{< quiz >}}
- q: "¿En qué fase de CRISP-DM se decide cómo se medirá el éxito del proyecto?"
  options: ["Modelar", "Entender el problema", "Desplegar", "Preparar los datos"]
  answer: 1
  explain: "Antes de tocar los datos hay que saber qué se quiere decidir y cómo se sabrá si el modelo sirve."
- q: "Predecir cuántos minutos durará un viaje es un problema de…"
  options: ["Clasificación", "Regresión", "Agrupamiento", "Refuerzo"]
  answer: 1
  explain: "La etiqueta es un número continuo: regresión supervisada."
- q: "Un modelo tiene un 99 % de aciertos en entrenamiento y un 62 % en test. ¿Qué le pasa?"
  options: ["Está infraajustado", "Está sobreajustado", "Es perfecto", "Le faltan etiquetas"]
  answer: 1
  explain: "Memoriza los datos de entrenamiento y no generaliza."
- q: "Quieres descubrir perfiles de personas usuarias sin tener ninguna categoría previa. ¿Qué técnica usas?"
  options: ["Regresión lineal", "Agrupamiento, por ejemplo k-means", "Q-learning", "Naive Bayes"]
  answer: 1
  explain: "Sin etiquetas y buscando grupos: aprendizaje no supervisado, agrupamiento."
- q: "Tienes 300 avisos etiquetados y 20 000 sin etiquetar. ¿Qué tipo de aprendizaje encaja mejor?"
  options: ["Por refuerzo", "Semisupervisado", "No supervisado puro", "Ninguno"]
  answer: 1
  explain: "Pocos etiquetados y muchos sin etiquetar es el caso típico del semisupervisado."
- q: "En Q-learning, ¿qué representa el dilema de explorar o explotar?"
  options: ["Elegir entre datos de entrenamiento y test", "Probar acciones nuevas o repetir las que ya funcionan", "Elegir la tasa de aprendizaje", "Usar CPU o GPU"]
  answer: 1
  explain: "Explorar permite descubrir acciones mejores; explotar aprovecha lo aprendido."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud05-tipos-de-aprendizaje/ud05-juego/): quiz, parejas y caza de errores.
