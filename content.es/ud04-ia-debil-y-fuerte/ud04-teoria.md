---
title: "UD04 · Teoría"
weight: 1
bookToc: true
---

# UD04 · IA débil, IA fuerte y aprendizaje automático

## Resumen del tema

Cuando un asistente conversacional responde con soltura, es tentador pensar que «entiende». La distinción entre **{{< g "ia_debil" "IA débil" >}}** (sistemas que resuelven tareas concretas) e **{{< g "ia_fuerte" "IA fuerte" >}}** (una inteligencia general comparable a la humana) ayuda a poner los pies en el suelo: toda la IA que existe hoy es débil. En esta unidad conoces los argumentos clásicos sobre si una máquina puede pensar, lo que la IA puede y no puede hacer con la tecnología actual, y sitúas el **aprendizaje automático** y el **aprendizaje profundo** dentro del mapa de la IA.

{{< ra "RA3:a,b,c" >}}

> [!TIP]
> **Desde cero.** Una calculadora multiplica mejor que cualquier persona, y nadie dice que sea inteligente. Un programa que gana al ajedrez a la campeona del mundo tampoco sabe pedir un café. La pregunta no es si una máquina hace algo mejor que nosotros, sino si podría **aprender a hacer cualquier cosa**, como nosotros. Eso sería IA fuerte, y no existe.

### Objetivos de aprendizaje

- Diferenciar la IA débil de la IA fuerte y valorar si la segunda es posible hoy.
- Explicar el test de Turing y el argumento de la habitación china.
- Reconocer qué tareas resuelve bien la IA actual y cuáles no.
- Situar el aprendizaje automático dentro de la IA y explicar cómo aprende.
- Contraponer el aprendizaje automático clásico al aprendizaje profundo.
- Relacionar cada enfoque con los problemas que puede resolver, sus ventajas y sus inconvenientes.

---

## 1. IA débil e IA fuerte

La distinción la hizo el filósofo John Searle en 1980 y sigue siendo útil:

| | IA débil (estrecha) | IA fuerte (general) |
|---|---|---|
| **Qué es** | sistema diseñado para una tarea o un conjunto limitado de tareas | sistema con capacidad intelectual general, capaz de aprender cualquier tarea humana |
| **Comprensión** | simula un comportamiento inteligente, sin pretender entender | para muchos autores, tendría comprensión y estados mentales reales |
| **Transferencia** | lo que aprende en una tarea casi no sirve para otra | aplicaría lo aprendido en un campo a cualquier otro |
| **¿Existe?** | sí: toda la IA actual | no; es un objetivo de investigación y un debate abierto |
| **Ejemplos** | reconocimiento de voz, traducción, recomendadores, coches con asistencia, AlphaFold, asistentes conversacionales | la de la ciencia ficción: HAL 9000, los replicantes de *Blade Runner* |

En los últimos años se habla también de **IA general** (AGI, *artificial general intelligence*) como objetivo técnico: un sistema que iguale a una persona en la mayoría de las tareas cognitivas, tenga o no conciencia. Y de **superinteligencia** para una hipotética IA que superase a la humanidad en todo. Ninguna de las dos existe; sobre cuándo (o si) llegarán, las opiniones de los expertos van de «pocos años» a «nunca».

> [!NOTE]
> Los grandes modelos de lenguaje han complicado el debate porque son **muy generales**: el mismo modelo traduce, resume, programa y conversa. Pero siguen siendo IA débil en el sentido técnico: no aprenden de forma continua de su experiencia, no tienen objetivos propios, fallan de forma impredecible fuera de lo que vieron en el entrenamiento y no comprueban si lo que dicen es verdad.

{{< practicas "4.1" >}}

## 2. ¿Puede pensar una máquina?

### El test de Turing

En 1950 Alan Turing propuso sustituir la pregunta «¿puede pensar una máquina?», demasiado vaga, por un juego: una persona conversa por escrito con dos interlocutores ocultos, una persona y una máquina. Si no sabe distinguir cuál es cuál, la máquina pasa el **{{< g "turing" "test de Turing" >}}**.

El test ha recibido críticas: mide la capacidad de **engañar**, no de pensar; una máquina podría pasarlo imitando errores humanos; y una inteligencia muy distinta de la nuestra lo suspendería. Aun así, en 2024 un experimento de la Universidad de California en San Diego encontró que la gente identificaba a GPT-4 como humano en más de la mitad de las conversaciones de cinco minutos. ¿Significa eso que piensa? La mayoría de investigadores cree que no, y eso nos lleva a Searle.

### La habitación china

El experimento mental de la **{{< g "habitacion_china" "habitación china" >}}** (Searle, 1980):

{{< animacion titulo="La habitación china de Searle" alto="260" >}}
nodos:
  - {id: fuera, x: 90, y: 120, t: "Persona que sabe chino", forma: pc, w: 180, h: 64, c: 3}
  - {id: hab, x: 400, y: 120, t: "Habitación", sub: "alguien que NO sabe chino", forma: caja, w: 220, h: 110, c: 1}
  - {id: man, x: 400, y: 215, t: "Manual de reglas: «si ves 你好吗, responde 我很好»", forma: etiqueta, w: 380, h: 26, c: 5}
  - {id: m, x: 320, y: 30, t: "", forma: texto, w: 600, h: 20}
flechas:
  - {id: f1, de: fuera, a: hab, sin: true, discont: true}
pasos:
  - texto: "Dentro de una habitación cerrada hay una persona que **no sabe chino**, pero tiene un manual enorme con reglas para manipular símbolos chinos."
    mostrar: [hab, man, m]
    cambiar: {m: "Dentro: símbolos y reglas, ningún significado"}
  - texto: "Desde fuera, alguien que sí sabe chino desliza preguntas escritas por una rendija."
    mostrar: [fuera, f1]
    cambiar: {m: "1 · Entra una pregunta en chino"}
    viaje: [{de: fuera, a: hab, t: "你好吗?", c: 3}]
  - texto: "La persona de dentro busca los símbolos en el manual y copia la respuesta que indica. No sabe qué ha preguntado ni qué contesta."
    cambiar: {m: "2 · Sigue las reglas del manual"}
    resaltar: [man]
  - texto: "Desde fuera, las respuestas son perfectas: **parece** que en la habitación alguien entiende chino."
    cambiar: {m: "3 · Sale una respuesta perfecta"}
    viaje: [{de: hab, a: fuera, t: "我很好", c: 2}]
  - texto: "Searle concluye que **manipular símbolos según reglas** (lo que hace un programa) **no basta para comprender**. Un programa podría pasar el test de Turing sin entender nada: sería IA débil."
    cambiar: {m: "Sintaxis no es semántica"}
    resaltar: [hab]
{{< /animacion >}}

La respuesta más conocida (la «réplica del sistema») dice que quien entiende chino no es la persona, sino el **sistema completo**: persona, manual y habitación. Searle contestaba que, aunque la persona memorizase el manual, seguiría sin entender. El debate sigue abierto y es filosófico, no técnico, pero tiene consecuencias prácticas: **no conviene atribuir comprensión, intenciones o responsabilidad a un sistema de IA**.

{{< practicas "4.2" >}}

## 3. Qué puede hacer hoy la IA

Con la tecnología actual, la IA débil alcanza o supera el nivel humano en muchas tareas **bien definidas, con muchos datos y con una medida clara de éxito**:

| Lo hace muy bien | Le cuesta o lo hace mal |
|---|---|
| Reconocer objetos, caras o texto en imágenes | Entender situaciones nuevas que no se parecen a nada de lo que ha visto |
| Transcribir voz y traducir entre idiomas con muchos datos | Razonar con sentido común sobre el mundo físico y social |
| Jugar a juegos con reglas fijas (ajedrez, go, videojuegos) | Explicar de forma fiable por qué ha decidido algo |
| Predecir valores a partir de datos históricos abundantes | Aprender con muy pocos ejemplos como hace un niño |
| Encontrar patrones en millones de registros | Garantizar que no inventa datos (alucinaciones) |
| Generar textos, imágenes, música o código plausibles | Mantener objetivos a largo plazo y planificar en entornos abiertos |
| Plegar proteínas, descubrir materiales candidatos | Saber cuándo no sabe |

Una buena regla práctica: la IA actual es excelente **interpolando** (respondiendo dentro de lo que ha visto) y frágil **extrapolando** (respondiendo fuera). Un modelo de demanda de BiciTuria entrenado sin ningún día de nieve no sabrá qué hacer el primer día que nieve.

{{< practicas "4.3" >}}

## 4. El aprendizaje automático dentro de la IA

```mermaid
flowchart TB
    subgraph IA[Inteligencia artificial: máquinas que hacen tareas que requieren inteligencia]
      direction TB
      R[Búsqueda, reglas,<br/>lógica difusa, planificación]
      subgraph ML[Aprendizaje automático: aprenden de los datos]
        direction TB
        C[Modelos clásicos:<br/>regresión, árboles, SVM,<br/>k-vecinos, k-means…]
        subgraph DL[Aprendizaje profundo: redes neuronales de muchas capas]
          G[Visión, voz,<br/>modelos de lenguaje,<br/>IA generativa]
        end
      end
    end
```

El **{{< g "ml" "aprendizaje automático" >}}** es la parte de la IA en la que el sistema **mejora con la experiencia**. La definición clásica (Tom Mitchell, 1997): *un programa aprende de la experiencia E respecto a una tarea T y una medida de rendimiento P si su rendimiento en T, medido por P, mejora con E*.

| Elemento | En BiciTuria |
|---|---|
| Tarea T | predecir cuántos viajes saldrán de cada estación mañana |
| Experiencia E | los viajes de los últimos años, con el tiempo que hizo y el día de la semana |
| Rendimiento P | error medio entre lo predicho y lo que de verdad pasó |

Los ingredientes de cualquier proyecto de aprendizaje automático:

1. **Datos**: ejemplos del problema, cuantos más y más variados mejor.
2. **{{< g "caracteristica" "Características" >}}**: las variables de entrada (hora, día, temperatura, lluvia, barrio…).
3. **Modelo**: una familia de funciones con parámetros ajustables (una recta, un árbol, una red neuronal).
4. **Entrenamiento**: un algoritmo que ajusta los parámetros para que el modelo se equivoque lo menos posible con los datos de entrenamiento.
5. **Evaluación**: medir el error con datos que el modelo **no ha visto** (el {{< g "test" "conjunto de test" >}}), para saber si ha aprendido o solo ha memorizado.

{{< practicas "4.4" >}}

## 5. Aprendizaje automático clásico y aprendizaje profundo

El **{{< g "dl" "aprendizaje profundo" >}}** es la parte del aprendizaje automático que usa **{{< g "red_neuronal" "redes neuronales" >}}** con muchas capas. Su gran diferencia es **quién decide qué características mirar**:

- En el aprendizaje **clásico**, una persona **diseña las características** a partir de su conocimiento del problema («la hora punta importa», «la lluvia importa») y el modelo aprende a combinarlas.
- En el aprendizaje **profundo**, la red recibe los datos casi en bruto (los píxeles de una foto, los tokens de un texto) y **aprende ella misma las características** capa a capa: las primeras capas de una red de visión detectan bordes, las siguientes formas, las últimas objetos.

| | Aprendizaje automático clásico | Aprendizaje profundo |
|---|---|---|
| Características | diseñadas por personas | aprendidas por la red |
| Datos necesarios | de cientos a cientos de miles de ejemplos | normalmente cientos de miles a miles de millones |
| Tipo de datos ideal | **tablas** (filas y columnas) | **imágenes, audio, texto, vídeo** |
| Cálculo | un portátil, segundos o minutos | a menudo GPU, de horas a meses |
| Interpretabilidad | alta en muchos modelos (árboles, regresión) | baja: millones de parámetros |
| Ajuste | pocos hiperparámetros | muchas decisiones de arquitectura y entrenamiento |
| Dónde gana | datos tabulares de empresa, problemas con poca información | percepción y lenguaje |

> [!NOTE]
> Con **datos tabulares** (la mayoría de los datos de empresa, como los viajes de BiciTuria), los modelos clásicos basados en árboles siguen ganando a menudo a las redes neuronales, con mucho menos cálculo. Que una técnica sea más moderna no la hace mejor para todo.

Una forma intermedia muy usada hoy es el **aprendizaje por transferencia**: tomar una red profunda ya entrenada por otros con millones de ejemplos (por ejemplo, para reconocer objetos) y reentrenar solo sus últimas capas con unos pocos cientos de fotos propias (bicis con la rueda pinchada). Lo harás en el módulo de [Explotación de servicios](https://lorenalresusta.github.io/Analitica-Datos/).

{{< ilustra id="ud04-clasico-profundo" alt="En el aprendizaje clásico una persona elige qué medir, por ejemplo el número de ruedas, y el algoritmo decide con eso. En el profundo la red recibe la imagen entera y aprende sola qué mirar." pie="La diferencia: quién decide en qué fijarse." >}}

{{< practicas "4.5" >}}

## 6. Ámbitos de aplicación, ventajas e inconvenientes

| Enfoque | Problemas a los que hace frente | Ventajas | Inconvenientes |
|---|---|---|---|
| **IA débil simbólica** (reglas, búsqueda) | diagnóstico con conocimiento experto, planificación, normativa, juegos | transparente, sin datos de entrenamiento, auditable | hay que escribir y mantener el conocimiento; frágil fuera de lo previsto |
| **IA débil con aprendizaje clásico** | predicción con datos tabulares, detección de fraude, segmentación de clientes, previsión de demanda | eficaz con datos moderados, rápida, explicable | necesita datos etiquetados de calidad y diseñar características |
| **IA débil con aprendizaje profundo** | visión artificial, voz, traducción, generación de contenido | resultados de nivel humano en percepción y lenguaje | mucho dato y cálculo, opaca, puede alucinar, consumo energético |
| **IA fuerte** (hipotética) | cualquier tarea intelectual, incluidas las que hoy nadie sabe automatizar | resolvería problemas abiertos de ciencia y sociedad | no existe; plantea riesgos de control, alineamiento con valores humanos y concentración de poder que hoy se investigan |

Para elegir, la pregunta clave es: **¿existe el conocimiento para escribir las reglas, o solo existen ejemplos?** Si hay reglas claras, empieza por ellas. Si hay ejemplos en tabla, empieza por un modelo clásico. Si los datos son imágenes, sonido o texto libre, piensa en aprendizaje profundo, preferiblemente con un modelo ya entrenado.

{{< practicas "4.6" >}}

## Autoevaluación

{{< quiz >}}
- q: "Un asistente conversacional traduce, programa y resume. ¿Es IA fuerte?"
  options: ["Sí, porque hace muchas tareas", "No: sigue siendo IA débil, sin comprensión ni aprendizaje continuo comprobados", "Sí, si pasa el test de Turing", "Depende del idioma"]
  answer: 1
  explain: "Su generalidad es amplia, pero no cumple la definición de IA fuerte: no aprende de su experiencia de forma continua, no tiene objetivos propios y falla de forma impredecible fuera de su entrenamiento."
- q: "¿Qué pretende demostrar la habitación china?"
  options: ["Que las máquinas no pueden traducir", "Que manipular símbolos según reglas no implica comprender", "Que el chino es difícil", "Que el test de Turing es imposible de pasar"]
  answer: 1
  explain: "Searle argumenta que un programa puede producir respuestas correctas sin entender su significado."
- q: "En la definición de Mitchell, para el modelo de demanda de BiciTuria, ¿qué es la medida de rendimiento P?"
  options: ["Los viajes de años anteriores", "Predecir los viajes de mañana", "El error medio entre lo predicho y lo real", "El número de estaciones"]
  answer: 2
  explain: "E son los datos históricos, T la tarea de predecir y P cómo se mide si lo hace bien."
- q: "¿Cuál es la diferencia esencial entre el aprendizaje automático clásico y el profundo?"
  options: ["El clásico no usa datos", "En el profundo la red aprende por sí misma las características a partir de datos casi en bruto", "El profundo siempre es más preciso", "El clásico solo sirve para imágenes"]
  answer: 1
  explain: "En el clásico las características las diseña una persona; en el profundo las aprenden las capas de la red."
- q: "Para predecir la demanda de bicis con una tabla de 90 000 viajes, ¿qué enfoque conviene probar primero?"
  options: ["Una red neuronal profunda enorme", "Un modelo clásico, por ejemplo basado en árboles", "Un sistema experto", "Un gran modelo de lenguaje"]
  answer: 1
  explain: "Con datos tabulares de tamaño moderado, los modelos clásicos suelen dar muy buen resultado con poco cálculo y son más explicables."
- q: "Un modelo entrenado sin ningún día de nieve recibe el primer día nevado. ¿Qué es lo más probable?"
  options: ["Acierta, porque la IA generaliza a todo", "Falla, porque tiene que extrapolar fuera de lo que ha visto", "Se niega a responder", "Aprende solo en ese momento"]
  answer: 1
  explain: "La IA actual interpola bien y extrapola mal."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud04-ia-debil-y-fuerte/ud04-juego/): quiz, parejas y caza de errores.
