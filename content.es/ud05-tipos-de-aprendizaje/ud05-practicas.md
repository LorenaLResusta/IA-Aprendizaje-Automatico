---
title: "UD05 · Prácticas"
weight: 2
bookToc: true
---

# UD05 · Prácticas

{{< ra "RA3:d,e" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [5.1 ¿Se quedará vacía la estación?](#práctica-51--se-quedará-vacía-la-estación) | Guiada | ●●○ | 2 | RA3: d, e |
| [5.2 Perfiles de estaciones con k-means](#práctica-52--perfiles-de-estaciones-con-k-means) | Guiada | ●●○ | 1,5 | RA3: d, e |
| [5.3 Con pocas etiquetas: autoentrenamiento](#práctica-53--con-pocas-etiquetas-autoentrenamiento) | Guiada | ●●○ | 1 | RA3: e |
| [5.4 Q-learning: del lago helado al camión](#práctica-54--q-learning-del-lago-helado-al-camión) | Guiada | ●●● | 1,5 | RA3: e |
| [5.5 Elegir la técnica](#práctica-55--elegir-la-técnica) | Autónoma | ●○○ | 0,5 | RA3: d |
| [Tarea del proyecto · Un algoritmo para cada pregunta](#tarea-del-proyecto--un-algoritmo-para-cada-pregunta) | Proyecto | ●●○ | 0,5 | RA3: d, e |
| **Total** | | | **7 h** | |

---

## Práctica 5.1 · ¿Se quedará vacía la estación?

{{< practica num="5.1" tipo="Guiada" duracion="2 h" nivel="2" ra="RA3: d, e" teo="5.2 5.3" entorno="Python 3.12 · pandas · scikit-learn" entrega="cuadernos/p5_1-supervisado.ipynb" >}}

{{< teoria "5.1" >}}

#### Objetivo

Resolver un problema de clasificación supervisada de principio a fin y comparar varios algoritmos con la misma interfaz de scikit-learn.

#### Desarrollo

{{% steps %}}

1. **Datos.** Carga `ocupacion.jsonl` con `pd.read_json(..., lines=True)`. Quita las lecturas vacías o negativas y los duplicados (los estudiarás a fondo en el módulo de Depuración).
2. **Etiqueta.** Para cada lectura, crea `vacia_1h` = 1 si **una hora después** la estación tiene 2 bicis o menos (usa `groupby("estacion")["bicis"].shift(-1)`).
3. **Características.** Bicis ahora, hora, día de la semana, fin de semana, estación (como categoría) y temperatura y lluvia de `tiempo.json` a esa hora.
4. **Divide** en entrenamiento (enero-septiembre) y test (octubre-diciembre).
5. **Línea base.** ¿Qué porcentaje de aciertos tendría un «modelo» que dijera siempre «no se vacía»? Es el mínimo que hay que superar.
6. **Compara** cinco algoritmos con la misma interfaz: regresión logística, kNN, árbol de decisión, bosque aleatorio y Naive Bayes gaussiano. Para cada uno, anota aciertos en test, tiempo de entrenamiento y, para el árbol, el aspecto de su primera regla.
7. **Sobreajuste.** Entrena árboles con profundidad de 1 a 20 y dibuja en una gráfica el acierto en entrenamiento y en test. Señala dónde empieza el sobreajuste.
8. **Aciertos no lo es todo.** Calcula, para el mejor modelo, cuántas estaciones vacías **no detectó** (falsos negativos). ¿Qué es peor para BiciTuria, un falso negativo o un falso positivo?

{{% /steps %}}

#### Lista de comprobación

- [ ] Etiqueta construida con el valor una hora después.
- [ ] Partición temporal y línea base.
- [ ] Cinco algoritmos comparados en una tabla.
- [ ] Gráfica de sobreajuste según la profundidad.
- [ ] Análisis de falsos negativos.

---

## Práctica 5.2 · Perfiles de estaciones con k-means

{{< practica num="5.2" tipo="Guiada" duracion="1,5 h" nivel="2" ra="RA3: d, e" teo="5.4" entorno="Python 3.12 · pandas · scikit-learn · Matplotlib" entrega="cuadernos/p5_2-kmeans.ipynb" >}}

{{< teoria "5.2" >}}

#### Objetivo

Descubrir sin etiquetas grupos de estaciones con un uso parecido y aprender a evaluar y a interpretar un agrupamiento.

#### Desarrollo

{{% steps %}}

1. **Perfil horario.** Con `viajes.csv`, calcula para cada estación de origen el porcentaje de sus salidas que ocurre en cada hora del día: una tabla de 60 filas y 24 columnas que suman 100.
2. **Escala** con `StandardScaler`. Explica por qué en este caso, con todas las columnas en porcentaje, podrías no hacerlo.
3. **Elige k.** Prueba k de 2 a 8 y dibuja la inercia (método del codo) y el coeficiente de silueta. Elige k y justifícalo.
4. **Agrupa** con `KMeans(n_clusters=k, n_init=10, random_state=0)`.
5. **Interpreta.** Dibuja el perfil horario medio de cada grupo. Ponle nombre a cada uno («residencial», «trabajo», «ocio nocturno»…).
6. **Mapa.** Dibuja las estaciones en sus coordenadas, coloreadas por grupo. ¿Coinciden con los barrios?
7. **Reduce la dimensión.** Proyecta los 24 valores en 2 con `PCA` y dibuja las estaciones en ese plano, coloreadas por grupo. ¿Se separan bien?
8. **Anomalías.** Usa `IsolationForest` sobre la misma tabla. ¿Qué estación es la más rara? Mira su perfil: ¿por qué?

{{% /steps %}}

#### Lista de comprobación

- [ ] Tabla de perfiles horarios por estación.
- [ ] Codo y silueta con k elegido y justificado.
- [ ] Perfiles medios con nombre para cada grupo.
- [ ] Mapa y proyección PCA.
- [ ] Estación anómala explicada.

---

## Práctica 5.3 · Con pocas etiquetas: autoentrenamiento

{{< practica num="5.3" tipo="Guiada" duracion="1 h" nivel="2" ra="RA3: e" teo="5.5" entorno="Python 3.12 · scikit-learn" entrega="cuadernos/p5_3-semisupervisado.ipynb" >}}

{{< teoria "5.3" >}}

#### Objetivo

Comprobar cuándo ayuda el aprendizaje semisupervisado a clasificar avisos de avería con muy pocas etiquetas.

#### Desarrollo

{{% steps %}}

1. **Prepara** los avisos con categoría y texto no vacío y vectorízalos con `TfidfVectorizer` (puedes reutilizar `src/bicituria/texto.py` de la UD02). Aparta un 25 % como test.
2. **Simula la escasez.** Del 75 % restante, deja la etiqueta solo en 30 avisos (5 por categoría) y marca el resto con −1.
3. **Supervisado con pocos.** Entrena `LogisticRegression` solo con los 30 etiquetados y mide el acierto en test.
4. **Autoentrenamiento.** Entrena `SelfTrainingClassifier` con los 30 etiquetados y todos los −1. Mide el acierto. Prueba umbrales de confianza de 0,6, 0,8 y 0,95.
5. **Curva.** Repite los pasos 3 y 4 con 10, 30, 100 y 300 etiquetas y dibuja el acierto de ambos en función del número de etiquetas. ¿A partir de cuántas deja de compensar el semisupervisado?
6. **Contagio del error.** Mira cuántas etiquetas añadidas por el autoentrenamiento son incorrectas (compara con las etiquetas reales que ocultaste) y explica el riesgo.

{{% /steps %}}

#### Lista de comprobación

- [ ] Escasez de etiquetas simulada correctamente.
- [ ] Comparación supervisado frente a autoentrenamiento.
- [ ] Efecto del umbral de confianza.
- [ ] Curva según el número de etiquetas.
- [ ] Análisis de las etiquetas añadidas erróneas.

---

## Práctica 5.4 · Q-learning: del lago helado al camión

{{< practica num="5.4" tipo="Guiada" duracion="1,5 h" nivel="3" ra="RA3: e" teo="5.6" entorno="Python 3.12 · Gymnasium · NumPy" entrega="cuadernos/p5_4-refuerzo.ipynb" >}}

{{< teoria "5.4" >}}

#### Objetivo

Programar Q-learning desde cero, verlo aprender en un entorno clásico y aplicarlo a un problema simplificado de BiciTuria.

#### Desarrollo

{{% steps %}}

1. **Lago helado.** Crea el entorno `gym.make("FrozenLake-v1", is_slippery=False)`. Imprime el número de estados y de acciones y prueba una partida con acciones al azar.
2. **Tabla Q.** Programa Q-learning con una tabla de NumPy de estados × acciones, α = 0,1, γ = 0,99 y ε-voraz con ε que baja de 1 a 0,05 a lo largo de 2 000 episodios.
3. **Aprendizaje.** Dibuja la recompensa media de cada bloque de 100 episodios. Muestra la política aprendida como flechas sobre la cuadrícula.
4. **Resbaladizo.** Repite con `is_slippery=True`. ¿Qué cambia? ¿Por qué cuesta más?
5. **Mini BiciTuria.** Programa tu propio entorno: una estación de capacidad 10, estado = bicis (0-10) y hora (0-23), acciones = retirar 2, nada o dejar 2. Cada hora llegan y salen bicis según el perfil horario medio de una estación real. Recompensa: −5 si se queda vacía o llena, −1 por cada movimiento del camión.
6. **Entrena** y compara la política aprendida con «no hacer nada nunca» y con la regla difusa de la práctica 1.4: recompensa media por día en 100 días simulados.
7. **Trampa de la recompensa.** Cambia la recompensa a «+1 por cada hora sin quejas» y quita el coste de mover el camión. ¿Qué hace ahora el agente? Explica el riesgo de diseñar mal la recompensa.

{{% /steps %}}

#### Lista de comprobación

- [ ] Q-learning programado desde cero.
- [ ] Curva de aprendizaje y política en el lago helado.
- [ ] Comparación resbaladizo / no resbaladizo.
- [ ] Entorno propio de una estación.
- [ ] Comparación con políticas sencillas y experimento de recompensa mal diseñada.

---

## Práctica 5.5 · Elegir la técnica

{{< practica num="5.5" tipo="Autónoma" duracion="0,5 h" nivel="1" ra="RA3: d" teo="5.1 5.7" entorno="Markdown" entrega="informes/p5_5-elegir.md" >}}

{{< teoria "5.5" >}}

#### Objetivo

Valorar la aplicabilidad de cada tipo de aprendizaje y de cada herramienta ante problemas nuevos.

#### Desarrollo

Para estos ocho problemas, indica el tipo de aprendizaje, un algoritmo para empezar, la herramienta, la fase de CRISP-DM que crees que costará más y por qué:

1. Detectar transacciones fraudulentas con tarjeta, con un histórico etiquetado.
2. Agrupar las noticias de un periódico por temas sin categorías previas.
3. Enseñar a un robot de almacén a coger cajas de formas distintas.
4. Clasificar radiografías con 200 etiquetadas por radiólogos y 50 000 sin etiquetar.
5. Predecir el consumo eléctrico de un edificio para mañana.
6. Detectar sensores averiados en una red de 3 000 sensores de temperatura.
7. Decidir en qué orden mostrar los ejercicios a cada estudiante en una plataforma de aprendizaje.
8. Saber qué productos se compran juntos en un supermercado.

---

## Tarea del proyecto · Un algoritmo para cada pregunta

{{< practica etiqueta="Proyecto" num="UD05" tipo="Proyecto" duracion="0,5 h" nivel="2" ra="RA3: d, e" teo="5.1 5.7" entorno="Python 3.12 · scikit-learn" entrega="cuadernos/ud05-primeros-modelos.ipynb" >}}

{{< teoria "5.P" >}}

Reúne en `cuadernos/ud05-primeros-modelos.ipynb` un **modelo de base** para cada una de las cinco preguntas de BiciTuria, reutilizando las prácticas del módulo: el bosque de la práctica 4.3 (demanda), el clasificador de la 5.1 (estación vacía), el de la 2.2 o la 5.3 (tipo de avería), el k-means de la 5.2 adaptado a personas usuarias (perfiles) y el sistema de reglas de la 1.3 como embrión del asistente. Para cada uno, una celda de texto con: tipo de aprendizaje, fase de CRISP-DM en la que está, resultado obtenido y qué haría falta para mejorarlo. Estos modelos de base son los que tendrás que superar en el resto del curso.
