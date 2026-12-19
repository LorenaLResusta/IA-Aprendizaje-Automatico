---
title: "UD02 · Prácticas"
weight: 2
bookToc: true
---

# UD02 · Prácticas

{{< ra "RA1:c" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [2.1 Los avisos bajo la lupa de spaCy](#práctica-21--los-avisos-bajo-la-lupa-de-spacy) | Guiada | ●○○ | 1 | RA1: c |
| [2.2 Reglas contra TF-IDF](#práctica-22--reglas-contra-tf-idf) | Guiada | ●●○ | 1,5 | RA1: c |
| [2.3 Poner a prueba un modelo de lenguaje](#práctica-23--poner-a-prueba-un-modelo-de-lenguaje) | Reto | ●●○ | 1 | RA1: c |
| [Tarea del proyecto · Primer análisis de los avisos](#tarea-del-proyecto--primer-análisis-de-los-avisos) | Proyecto | ●○○ | 0,5 | RA1: c |
| **Total** | | | **4 h** | |

---

## Práctica 2.1 · Los avisos bajo la lupa de spaCy

{{< practica num="2.1" tipo="Guiada" duracion="1 h" nivel="1" ra="RA1: c" teo="2.1 2.3" entorno="Python 3.12 · spaCy · pandas" entrega="cuadernos/p2_1-spacy.ipynb" >}}

{{< teoria "2.1" >}}

#### Objetivo

Preprocesar los avisos de avería de BiciTuria con spaCy y descubrir qué dificultades del lenguaje aparecen en textos reales.

#### Desarrollo

{{% steps %}}

1. **Carga** `incidencias.csv` con pandas y muestra 20 avisos al azar. Clasifícalos a mano según la dificultad que tengan (ironía, abreviaturas, mayúsculas, codificación rota, vacío…), usando la tabla del apartado 1.
2. **Normaliza.** Escribe una función `normalizar(texto)` que pase a minúsculas, intente reparar la codificación rota (`texto.encode("latin-1").decode("utf-8")` dentro de un `try`) y quite los emojis. Cuenta cuántos avisos ha cambiado.
3. **Analiza** con `nlp.pipe` (mucho más rápido que llamar a `nlp` aviso por aviso) y guarda, para cada aviso, la lista de lemas que no son palabras vacías ni signos de puntuación.
4. **Frecuencias.** Muestra los 20 lemas más frecuentes de todo el conjunto y los 10 más frecuentes de cada categoría. ¿Coinciden con lo que esperabas?
5. **Palabras vacías peligrosas.** Comprueba si «no» y «sin» están en `nlp.Defaults.stop_words`. Busca dos avisos cuyo significado cambie al quitarlas.
6. **Entidades.** Escribe tres avisos inventados con un nombre de persona, un teléfono y una calle, y comprueba qué detecta `doc.ents`. ¿Bastaría spaCy para anonimizar avisos? Añade una expresión regular para los teléfonos.

{{% /steps %}}

#### Lista de comprobación

- [ ] 20 avisos clasificados por tipo de dificultad.
- [ ] Función de normalización y recuento de cambios.
- [ ] Lemas más frecuentes, global y por categoría.
- [ ] Dos ejemplos de palabras vacías que cambian el significado.
- [ ] Prueba de entidades con conclusión sobre la anonimización.

---

## Práctica 2.2 · Reglas contra TF-IDF

{{< practica num="2.2" tipo="Guiada" duracion="1,5 h" nivel="2" ra="RA1: c" teo="2.4 2.7" entorno="Python 3.12 · scikit-learn · spaCy" entrega="cuadernos/p2_2-clasificar.ipynb" >}}

{{< teoria "2.2" >}}

#### Objetivo

Clasificar los avisos por tipo de avería con dos enfoques, uno basado en reglas y otro que aprende de ejemplos, y comparar sus resultados y sus límites.

#### Desarrollo

{{% steps %}}

1. **Separa** los avisos que tienen categoría de los que no. Con los que la tienen, aparta un 25 % al azar para evaluar (`train_test_split` con `random_state=42` y `stratify=categorias`).
2. **Reglas.** Escribe un diccionario de palabras clave por categoría (por ejemplo, `"frenos": ["fren", "zapata", "maneta"]`) y una función que asigne la categoría con más coincidencias, o `"desconocida"` si no hay ninguna. Ajusta las palabras mirando **solo** los avisos de entrenamiento.
3. **TF-IDF.** Construye el *pipeline* `TfidfVectorizer` + `MultinomialNB` del apartado 4 y entrénalo con el 75 %.
4. **Evalúa** los dos con el 25 % apartado: porcentaje de aciertos y `classification_report`. Haz una tabla con los aciertos por categoría.
5. **Errores.** Muestra 10 avisos que falle cada enfoque. Clasifica los fallos: ¿palabras que las reglas no preveían?, ¿avisos ambiguos?, ¿texto vacío o roto?
6. **Explicación.** Para el modelo TF-IDF, muestra las 8 palabras con más peso de cada categoría (`feature_log_prob_` del clasificador y `get_feature_names_out()` del vectorizador). ¿Tienen sentido? Compáralo con lo fácil que es explicar una regla.
7. **Sin etiqueta.** Clasifica con el mejor de los dos los avisos que no tenían categoría y revisa a mano 15. ¿Te fiarías de él para enrutar los avisos al taller?

{{% /steps %}}

#### Lista de comprobación

- [ ] Partición estratificada con semilla fija.
- [ ] Clasificador por reglas ajustado solo con entrenamiento.
- [ ] Modelo TF-IDF + Naive Bayes.
- [ ] Tabla comparativa y análisis de errores.
- [ ] Palabras más influyentes por categoría y conclusión.

---

## Práctica 2.3 · Poner a prueba un modelo de lenguaje

{{< practica num="2.3" tipo="Reto" duracion="1 h" nivel="2" ra="RA1: c" teo="2.5 2.6 2.7" entorno="Cualquier asistente conversacional gratuito" entrega="informes/p2_3-llm.md" >}}

{{< teoria "2.3" >}}

#### Objetivo

Determinar con experimentos el potencial y las limitaciones de un gran modelo de lenguaje en tareas de BiciTuria.

#### Desarrollo

{{% steps %}}

1. **Clasificación.** Pide al asistente que clasifique 15 avisos (cópialos de `incidencias.csv`) en las seis categorías. Compara con la categoría real y con tu modelo de la práctica 2.2.
2. **Repetibilidad.** Repite exactamente la misma petición en otra conversación. ¿Da las mismas respuestas? Anota las diferencias.
3. **Extracción.** Pide que convierta cinco avisos en JSON con los campos `componente`, `gravedad` (1-3) y `necesita_retirar` (sí/no). ¿Respeta el formato siempre?
4. **Alucinación.** Pregunta por «el artículo del Reglamento europeo de IA que regula los servicios de bicicleta compartida» y por «tres estudios científicos sobre la demanda de BiciTuria». Comprueba cada dato que dé. Documenta qué inventa.
5. **Ironía y jerga.** Escribe cinco avisos con ironía, abreviaturas o expresiones coloquiales y comprueba si los entiende. Pruébalo también en valenciano.
6. **Informe.** Resume en una tabla: tarea, ¿lo hace bien?, ¿con qué fallos?, ¿lo usarías en producción y con qué condiciones? Termina con tres reglas de uso responsable para el equipo de BiciTuria.

{{% /steps %}}

> [!CAUTION]
> No pegues en el asistente datos de personas reales ni nada que no quisieras ver publicado. Los avisos de BiciTuria son inventados y puedes usarlos.

#### Lista de comprobación

- [ ] Comparación de 15 clasificaciones con la realidad y con tu modelo.
- [ ] Experimento de repetibilidad documentado.
- [ ] Prueba de extracción a JSON.
- [ ] Al menos dos alucinaciones detectadas y comprobadas.
- [ ] Tabla de conclusiones y reglas de uso.

---

## Tarea del proyecto · Primer análisis de los avisos

{{< practica etiqueta="Proyecto" num="UD02" tipo="Proyecto" duracion="0,5 h" nivel="1" ra="RA1: c" teo="2.2 2.4" entorno="Python 3.12 · spaCy · scikit-learn" entrega="cuadernos/ud02-avisos.ipynb" >}}

{{< teoria "2.P" >}}

Reúne en `cuadernos/ud02-avisos.ipynb` lo mejor de las prácticas 2.1 y 2.2: la función de normalización, los lemas más frecuentes por categoría en un gráfico de barras y el clasificador que haya dado mejor resultado, con su porcentaje de aciertos. Añade una celda de texto con **tres tareas de PLN** (apartado 2) que podrían ser útiles para BiciTuria además de clasificar, y qué datos haría falta para cada una. Guarda la función de normalización en `src/bicituria/texto.py`: la reutilizarás en otros módulos.
