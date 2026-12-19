---
title: "UD04 · Prácticas"
weight: 2
bookToc: true
---

# UD04 · Prácticas

{{< ra "RA3:a,b,c" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [4.1 ¿IA débil o IA fuerte?](#práctica-41--ia-débil-o-ia-fuerte) | Autónoma | ●○○ | 1 | RA3: a, c |
| [4.2 Un test de Turing en el aula](#práctica-42--un-test-de-turing-en-el-aula) | Reto | ●●○ | 1 | RA3: a |
| [4.3 Clásico contra red neuronal](#práctica-43--clásico-contra-red-neuronal) | Guiada | ●●○ | 2,5 | RA3: b |
| [Tarea del proyecto · Elegir el enfoque](#tarea-del-proyecto--elegir-el-enfoque) | Proyecto | ●○○ | 0,5 | RA3: b, c |
| **Total** | | | **5 h** | |

---

## Práctica 4.1 · ¿IA débil o IA fuerte?

{{< practica num="4.1" tipo="Autónoma" duracion="1 h" nivel="1" ra="RA3: a, c" teo="4.1 4.3 4.6" entorno="Navegador · Markdown" entrega="informes/p4_1-debil-fuerte.md" >}}

{{< teoria "4.1" >}}

#### Objetivo

Caracterizar sistemas reales como IA débil, valorar sus capacidades con la tecnología actual y separar los hechos de las promesas.

#### Desarrollo

{{% steps %}}

1. **Busca** cinco titulares de prensa de los últimos doce meses que digan que una IA «piensa», «entiende», «siente» o «supera a los humanos».
2. **Analiza** cada uno: ¿qué hace exactamente el sistema?, ¿en qué tarea concreta?, ¿cómo se ha medido?, ¿qué no puede hacer? Rellena una tabla con esas columnas y una última: «¿IA débil o fuerte? ¿Por qué?».
3. **Capacidades.** Para tres de los sistemas, sitúa su tarea en la tabla «lo hace muy bien / le cuesta» del apartado 3 y explica si interpola o extrapola.
4. **Reescribe** cada titular de forma precisa y sin exageraciones, en menos de 15 palabras.
5. **Debate en clase.** ¿Llegará la IA fuerte? Prepara un argumento a favor y otro en contra con al menos una fuente cada uno.

{{% /steps %}}

#### Lista de comprobación

- [ ] Cinco titulares con su fuente y fecha.
- [ ] Tabla de análisis completa.
- [ ] Tres sistemas situados según sus capacidades.
- [ ] Titulares reescritos.
- [ ] Argumentos a favor y en contra con fuentes.

---

## Práctica 4.2 · Un test de Turing en el aula

{{< practica num="4.2" tipo="Reto" duracion="1 h" nivel="2" ra="RA3: a" teo="4.2" entorno="Asistente conversacional gratuito · formulario de votación" entrega="informes/p4_2-turing.md (uno por grupo)" >}}

{{< teoria "4.2" >}}

#### Objetivo

Comprobar por experiencia propia las ideas del test de Turing y de la habitación china, y diseñar preguntas que pongan al descubierto los límites de un modelo de lenguaje.

#### Desarrollo

{{% steps %}}

1. **Preparación (grupos de tres).** Una persona responde de verdad; otra copia las respuestas de un asistente conversacional; la tercera transcribe ambas en el mismo formato (sin faltas, sin emojis) para que no se distingan por el estilo.
2. **Ronda de preguntas.** El resto de la clase envía por escrito diez preguntas. Cada grupo responde por las dos vías y la clase vota cuál es la humana.
3. **Recuento.** ¿Cuántas veces acertó la clase? ¿Qué preguntas delataron a la máquina?
4. **Preguntas trampa.** Diseñad cinco preguntas pensadas para descubrir a un modelo de lenguaje (sentido común físico, recuerdo de algo dicho hace diez mensajes, contar letras, sucesos de ayer, una pregunta sin respuesta posible). Probadlas y anotad los resultados.
5. **Reflexión.** Si el asistente hubiera engañado siempre a la clase, ¿significaría que entiende? Responded usando el argumento de la habitación china y la réplica del sistema.

{{% /steps %}}

#### Lista de comprobación

- [ ] Diez preguntas con las dos respuestas y el resultado de la votación.
- [ ] Análisis de qué delató a la máquina.
- [ ] Cinco preguntas trampa probadas.
- [ ] Reflexión que use Turing y Searle.

---

## Práctica 4.3 · Clásico contra red neuronal

{{< practica num="4.3" tipo="Guiada" duracion="2,5 h" nivel="2" ra="RA3: b" teo="4.4 4.5" entorno="Python 3.12 · scikit-learn · pandas" entrega="cuadernos/p4_3-clasico-vs-red.ipynb" >}}

{{< teoria "4.3" >}}

#### Objetivo

Contraponer en la práctica el aprendizaje automático clásico y una red neuronal sobre dos problemas distintos, uno con datos tabulares y otro con imágenes, y sacar conclusiones sobre cuándo conviene cada uno.

#### Desarrollo

{{% steps %}}

1. **Problema tabular.** A partir de `viajes.csv` y `tiempo.json`, construye una tabla con una fila por hora del año y estas columnas: hora del día, día de la semana, mes, festivo (sí/no), temperatura, lluvia y número de viajes. Es tu primer conjunto de datos «de verdad».
2. **Divide** en entrenamiento (enero-octubre) y test (noviembre-diciembre). ¿Por qué no al azar? Escribe la respuesta: lo verás a fondo en el módulo de modelos.
3. **Modelo clásico.** Entrena un `RandomForestRegressor(n_estimators=200)`. Mide el error absoluto medio en test y el tiempo de entrenamiento (`%%time`).
4. **Red neuronal.** Entrena un `MLPRegressor(hidden_layer_sizes=(64, 32), max_iter=500)` con las variables escaladas (`StandardScaler`). Mide lo mismo.
5. **Interpretación.** Muestra la importancia de las variables del bosque. ¿Puedes hacer lo mismo con la red? ¿Qué te dice sobre la interpretabilidad?
6. **Problema de imágenes.** Carga el conjunto de dígitos manuscritos `sklearn.datasets.load_digits` (imágenes de 8 × 8). Compara un modelo clásico con características diseñadas por ti (por ejemplo, la suma de píxeles de cada fila y cada columna: 16 características) con una red `MLPClassifier` que recibe los 64 píxeles en bruto. ¿Cuál gana?
7. **Poca muestra.** Repite el problema de imágenes entrenando solo con 100 ejemplos. ¿Cambia el ganador?
8. **Conclusión.** Escribe una tabla con los dos problemas, los dos enfoques, el resultado, el tiempo y la interpretabilidad, y una conclusión de cinco líneas sobre cuándo usar cada uno.

{{% /steps %}}

> [!NOTE]
> La red de scikit-learn (`MLP`) es una red neuronal pequeña, no un modelo de aprendizaje profundo de verdad, pero ilustra la diferencia. Las redes profundas las programarás en el módulo de [Componentes software](https://lorenalresusta.github.io/Componentes-AA/).

#### Lista de comprobación

- [ ] Tabla horaria de viajes con tiempo y calendario.
- [ ] Partición temporal justificada.
- [ ] Bosque aleatorio y red con error y tiempo medidos.
- [ ] Comparación con dígitos con características diseñadas y en bruto.
- [ ] Experimento con poca muestra.
- [ ] Tabla final y conclusión.

---

## Tarea del proyecto · Elegir el enfoque

{{< practica etiqueta="Proyecto" num="UD04" tipo="Proyecto" duracion="0,5 h" nivel="1" ra="RA3: b, c" teo="4.6" entorno="Markdown" entrega="informes/enfoques.md" >}}

{{< teoria "4.P" >}}

Completa `informes/enfoques.md` con una tabla que decida, para cada una de las cinco preguntas de BiciTuria, el enfoque que usarías para empezar (reglas, aprendizaje clásico o aprendizaje profundo), el tipo de datos que necesita (tabla, texto, imagen, serie temporal), si se puede aprovechar un modelo ya entrenado y la principal limitación que esperas. Guarda el `DataFrame` horario de la práctica 4.3 como `datos/horario.parquet`: lo usarás en la UD05.
