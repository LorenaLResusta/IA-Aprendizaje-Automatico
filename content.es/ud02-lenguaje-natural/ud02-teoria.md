---
title: "UD02 · Teoría"
weight: 1
bookToc: true
---

# UD02 · Procesamiento del lenguaje natural

## Resumen del tema

El **{{< g "pln" "procesamiento del lenguaje natural" >}}** (PLN) es la rama de la IA que trabaja con lenguaje humano: entenderlo, clasificarlo, traducirlo, resumirlo o generarlo. Es uno de los campos más útiles (casi toda la información de una organización está en textos) y uno de los más difíciles, porque el lenguaje es **ambiguo** y depende del **contexto**. En esta unidad ves cómo trocea y representa el texto una máquina, desde las reglas y la bolsa de palabras hasta los *embeddings* y los grandes modelos de lenguaje, y valoras qué pueden hacer y qué no.

{{< ra "RA1:c" >}}

> [!TIP]
> **Desde cero.** Para un ordenador, «la rueda está pinchada» es una fila de caracteres. Para trabajar con ella tiene que **trocearla** (palabras), **normalizarla** (pinchada → pinchar), **convertirla en números** (un vector) y solo entonces puede **compararla** con otros textos o **clasificarla**. Todo el PLN es una variación de esos cuatro pasos.

### Objetivos de aprendizaje

- Explicar por qué el lenguaje natural es difícil para una máquina.
- Relacionar las tareas de PLN con sus aplicaciones.
- Preprocesar texto en español: tokens, lemas, categorías y entidades.
- Representar textos como vectores con bolsa de palabras, TF-IDF y *embeddings*.
- Describir cómo funciona un gran modelo de lenguaje.
- Valorar el potencial y las limitaciones del PLN en un caso concreto.

---

## 1. Por qué el lenguaje es difícil

El lenguaje humano está pensado para personas que comparten contexto, no para máquinas. Mira estos avisos reales (inventados, pero verosímiles) de BiciTuria:

| Aviso | Dificultad |
|---|---|
| «La bici del banco de la plaza no frena» | *banco* ¿de sentarse o de dinero? Ambigüedad **léxica** |
| «Vi a la chica con los prismáticos» | ¿quién tenía los prismáticos? Ambigüedad **sintáctica** |
| «Genial, otra vez sin bicis 🙄» | dice *genial* pero es una queja: **ironía** |
| «La de siempre, en la misma estación» | ¿cuál? Hace falta el **contexto** de avisos anteriores |
| «q no va el freno xfa arreglarlo» | abreviaturas, faltas, sin puntuación: **ruido** |

Los lingüistas distinguen varios **niveles** del lenguaje, y cada uno añade dificultad:

| Nivel | Estudia | Ejemplo |
|---|---|---|
| Morfológico | cómo se forman las palabras | *frenaban* = frenar + imperfecto + 3.ª plural |
| Sintáctico | cómo se combinan en frases | sujeto, verbo, complementos |
| Semántico | qué significan | *pinchada* aplicado a *rueda* |
| Pragmático | qué quiere decir quien habla en su contexto | «¿Tienes hora?» no se responde con «sí» |

> [!NOTE]
> El español añade sus propios retos: mucha flexión verbal (un verbo tiene más de cincuenta formas), sujeto omitido («No frena» ¿quién?), y muchas menos horas de texto de entrenamiento que el inglés para los modelos.

{{< practicas "2.1" >}}

## 2. Tareas y aplicaciones

El PLN agrupa muchas tareas distintas. Esta es la relación entre las más comunes y sus aplicaciones:

| Tarea | Qué hace | Aplicaciones |
|---|---|---|
| **Clasificación de textos** | asigna una categoría a un texto | filtro de *spam*, enrutar avisos al taller correcto, detectar noticias falsas |
| **Análisis de sentimiento** | decide si un texto es positivo, negativo o neutro | opiniones de clientes, reputación en redes |
| **Reconocimiento de entidades** | localiza nombres de personas, lugares, fechas… | extraer datos de facturas o contratos, anonimizar documentos |
| **Extracción de información** | rellena una ficha a partir de texto libre | pasar avisos a un formulario de averías |
| **Búsqueda semántica** | encuentra textos por su significado, no por palabras exactas | buscadores internos, preguntas frecuentes |
| **Traducción automática** | pasa de un idioma a otro | webs multilingües, atención al turismo |
| **Resumen** | condensa un texto largo | actas, informes, noticias |
| **Respuesta a preguntas y conversación** | responde en lenguaje natural | asistentes virtuales, ayuda en trámites |
| **Voz a texto y texto a voz** | transcribe audio o lo sintetiza | subtítulos, accesibilidad, centralitas |
| **Generación de texto** | redacta textos nuevos | borradores, descripciones de productos, código |

En el módulo de [Explotación de servicios de analítica](https://lorenalresusta.github.io/Analitica-Datos/) usarás varias de estas tareas como servicios de una plataforma; aquí entiendes qué hay dentro.

{{< practicas "2.2" >}}

## 3. Preprocesar el texto

Casi cualquier análisis empieza por preparar el texto. Los pasos habituales:

| Paso | Qué hace | «Las ruedas NO frenaban bien!!» |
|---|---|---|
| **Normalizar** | minúsculas, quitar símbolos raros, corregir codificación | «las ruedas no frenaban bien!!» |
| **Tokenizar** | partir en **{{< g "token" "tokens" >}}** | `las` `ruedas` `no` `frenaban` `bien` `!` `!` |
| **Quitar palabras vacías** | eliminar *stop words* muy frecuentes | `ruedas` `no` `frenaban` `bien` |
| **Lematizar** | reducir cada palabra a su **{{< g "lema" "lema" >}}** | `rueda` `no` `frenar` `bien` |
| **Etiquetar** | categoría gramatical de cada token | rueda/NOUN · frenar/VERB |
| **Reconocer entidades** | marcar nombres propios, fechas… | — |

> [!WARNING]
> Las palabras vacías no son siempre prescindibles. Si quitas «no», «el freno no funciona» y «el freno funciona» quedan iguales. Revisa la lista antes de usarla.

**spaCy** es la biblioteca de Python más usada para estos pasos. Con su modelo de español:

```python
import spacy
nlp = spacy.load("es_core_news_sm")
doc = nlp("Ayer en la estación de Ruzafa la bici B0123 no frenaba y el anclaje no la soltaba.")

for t in doc:
    print(f"{t.text:10} {t.lemma_:10} {t.pos_:6} {'vacía' if t.is_stop else ''}")
# Ayer       ayer       ADV    vacía
# estación   estación   NOUN
# frenaba    frenar     VERB
# ...
for ent in doc.ents:
    print(ent.text, ent.label_)      # Ruzafa LOC
```

El {{< g "ner" "reconocimiento de entidades" >}} es especialmente útil para **anonimizar**: localizar nombres, teléfonos o direcciones en los avisos antes de guardarlos o de enviarlos a un servicio externo.

{{< ilustra id="ud02-preprocesar" alt="Un texto se limpia en cuatro pasos. Se parte de Las bicis NO funcionan, exclamación. Se pasa a minúsculas y sin signos, se parte en palabras, se quitan las vacías y se reduce cada una a su raíz: bici, no, funcionar." pie="Cuidado con quitar «no»: cambia el sentido de la frase." >}}

{{< practicas "2.3" >}}

## 4. Convertir texto en números

Un modelo de aprendizaje automático solo entiende números. La forma más sencilla de convertir un texto en un vector es la **bolsa de palabras**: un vocabulario con todas las palabras del conjunto de textos y, para cada texto, cuántas veces aparece cada una. Se pierde el orden («perro muerde a hombre» y «hombre muerde a perro» quedan iguales), pero para clasificar funciona sorprendentemente bien.

El problema es que las palabras más repetidas («bici», «estación») no distinguen nada, porque salen en todos los avisos. **{{< g "tfidf" "TF-IDF" >}}** lo corrige: multiplica la frecuencia de la palabra en el texto (TF) por un factor que baja cuanto más documentos la contienen (IDF).

```text
tfidf(palabra, texto) = tf(palabra, texto) × log( N / nº de textos que contienen la palabra )
```

{{< animacion titulo="De aviso a vector: bolsa de palabras y TF-IDF" alto="280" >}}
nodos:
  - {id: a1, x: 130, y: 40, t: "«freno no frena»", forma: caja, w: 200, h: 36, c: 1}
  - {id: a2, x: 130, y: 90, t: "«rueda pinchada»", forma: caja, w: 200, h: 36, c: 1}
  - {id: a3, x: 130, y: 140, t: "«bici sin freno»", forma: caja, w: 200, h: 36, c: 1}
  - {id: voc, x: 470, y: 40, t: "freno · frenar · rueda · pinchar · bici", forma: etiqueta, w: 300, h: 28, c: 3}
  - {id: v1, x: 470, y: 90, t: "[1, 1, 0, 0, 0]", forma: caja, w: 220, h: 36, c: 2}
  - {id: v2, x: 470, y: 140, t: "[0, 0, 1, 1, 0]", forma: caja, w: 220, h: 36, c: 2}
  - {id: v3, x: 470, y: 190, t: "[1, 0, 0, 0, 1]", forma: caja, w: 220, h: 36, c: 2}
  - {id: m, x: 320, y: 250, t: "", forma: texto, w: 600, h: 20}
pasos:
  - texto: "Tres avisos cortos. Primero se **preprocesan**: minúsculas, lemas y fuera las palabras vacías (para simplificar, también «no» y «sin», aunque ya sabes que es peligroso)."
    mostrar: [a1, a2, a3, m]
    cambiar: {m: "1 · Avisos preprocesados"}
  - texto: "Se construye el **vocabulario**: cada lema distinto ocupa una posición del vector."
    mostrar: [voc]
    cambiar: {m: "2 · Vocabulario de 5 lemas"}
  - texto: "Cada aviso se convierte en un vector que cuenta cuántas veces sale cada lema: es la **bolsa de palabras**."
    mostrar: [v1, v2, v3]
    cambiar: {m: "3 · Bolsa de palabras"}
    viaje: [{de: a1, a: v1, t: "contar", c: 2}]
  - texto: "Con **TF-IDF**, «freno» sale en 2 de 3 avisos y pesa menos; «pinchar» solo sale en uno y pesa más. Los vectores destacan lo que **caracteriza** a cada aviso."
    cambiar: {v1: "[0,4, 1,1, 0, 0, 0]", v2: "[0, 0, 1,1, 1,1, 0]", v3: "[0,4, 0, 0, 0, 1,1]", m: "4 · Pesos TF-IDF (log natural)"}
    resaltar: [v1, v2, v3]
  - texto: "Ahora se pueden **comparar** avisos (los vectores 1 y 3 se parecen: los dos hablan de frenos) o dárselos a un **clasificador**."
    cambiar: {m: "5 · Listos para comparar o clasificar"}
    resaltar: [v1, v3]
{{< /animacion >}}

Con scikit-learn, la conversión y un clasificador caben en tres líneas:

```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.naive_bayes import MultinomialNB
from sklearn.pipeline import make_pipeline

modelo = make_pipeline(TfidfVectorizer(), MultinomialNB())
modelo.fit(textos_entrenamiento, categorias_entrenamiento)
modelo.predict(["se ha salido la cadena otra vez"])     # array(['cadena'])
```

{{< practicas "2.4" >}}

## 5. Embeddings: números con significado

La bolsa de palabras no sabe que «rueda» y «neumático» significan casi lo mismo: son posiciones distintas del vector. Un **{{< g "embedding" "embedding" >}}** representa cada palabra (o frase) como un vector denso de cientos de números, aprendido a partir de millones de textos, de forma que **las palabras que aparecen en contextos parecidos quedan cerca**.

La idea viene de una frase del lingüista J. R. Firth (1957): *«conocerás una palabra por la compañía que tiene»*. Los *embeddings* tienen propiedades curiosas: la resta `rey − hombre + mujer` da un vector cercano a `reina`, y `Madrid − España + Francia` uno cercano a `París`.

| | Bolsa de palabras / TF-IDF | Embeddings |
|---|---|---|
| Tamaño del vector | tantas posiciones como palabras del vocabulario (miles) | fijo y pequeño (100 a 1 000) |
| Valores | casi todos cero (vector disperso) | todos con valor (vector denso) |
| Sinónimos | no los relaciona | quedan cerca |
| Entrenamiento | se calcula con tus textos | se aprende con millones de textos, o se descarga ya entrenado |
| Interpretación | cada posición es una palabra | las posiciones no tienen significado aislado |

Los *embeddings* de **frases** permiten la **búsqueda semántica**: convertir la pregunta «¿dónde dejo la bici si la estación está llena?» y todas las preguntas frecuentes en vectores, y devolver la más cercana aunque no comparta palabras.

{{< ilustra id="ud02-embeddings" alt="Cada palabra es un punto. Bici, patinete y tranvía quedan juntas, lluvia y viento forman otro grupo y pan está lejos. Palabras de significado parecido caen cerca." pie="Lo que se parece cae cerca." >}}

{{< practicas "2.5" >}}

## 6. Modelos de lenguaje

Un **modelo de lenguaje** estima la probabilidad de la siguiente palabra dada las anteriores. Es una idea antigua; lo que ha cambiado es la escala.

| Generación | Cómo predice | Época |
|---|---|---|
| **N-gramas** | cuenta qué palabra suele seguir a las n − 1 anteriores en un corpus | años 80-2000 (teclados predictivos, primeros traductores) |
| **Redes recurrentes** (RNN, LSTM) | lee la frase palabra a palabra con una memoria | 2013-2017 |
| ***Transformers*** | atiende a **todas** las palabras de la frase a la vez, ponderando cuáles importan para cada una (mecanismo de **atención**) | desde 2017 |
| **{{< g "llm" "Grandes modelos de lenguaje" >}}** | *transformers* de miles de millones de parámetros entrenados con buena parte del texto público de internet, ajustados después con ejemplos y valoraciones humanas para seguir instrucciones | desde 2020 |

Un LLM hace una sola cosa: **predecir el siguiente {{< g "token" "token" >}}**, una y otra vez. Que con eso pueda redactar, resumir, traducir o programar es lo sorprendente. Que **no compruebe** si lo que dice es cierto es lo peligroso.

```mermaid
flowchart LR
    P["Indicación (prompt)<br/>«Resume este aviso:<br/>la rueda de delante…»"] --> T[Tokenizar] --> M((Modelo:<br/>probabilidad del<br/>siguiente token))
    M --> E["Elegir token<br/>(temperatura)"] --> S[«La»] --> M
    E --> F[… hasta un token de fin]
```

La **temperatura** controla cuánto se arriesga al elegir: con temperatura baja casi siempre elige el token más probable (respuestas repetibles y sosas); con temperatura alta elige tokens menos probables (respuestas más variadas y más propensas a errores).

> [!WARNING]
> **Error típico:** creer algo porque está bien escrito. Un modelo de lenguaje puede inventar una ley con número y fecha. Busca siempre la fuente.

{{< practicas "2.6" >}}

## 7. Potencial y limitaciones

| Potencial | Limitación |
|---|---|
| Procesa en segundos miles de textos que una persona tardaría semanas en leer | no «entiende» como una persona: relaciona patrones estadísticos |
| Funciona con texto desordenado, con faltas y abreviaturas | **{{< g "alucinacion" "alucina" >}}**: inventa datos, citas o referencias con total seguridad |
| Un solo modelo sirve para muchas tareas cambiando la indicación | reproduce los **sesgos** de los textos con que se entrenó |
| Disponible en muchos idiomas | rinde peor en idiomas y variantes con menos texto (valenciano, por ejemplo) y con jerga técnica |
| Puede explicar y reformular | tiene un **límite de contexto**: no recuerda lo que no cabe en él |
| | sus respuestas **varían** de una ejecución a otra |
| | enviar textos a un servicio externo puede vulnerar la **privacidad** |
| | coste y consumo energético altos en los modelos grandes |

> [!CAUTION]
> Regla de oro: un texto generado por un modelo de lenguaje es un **borrador** que una persona debe revisar, nunca una fuente. Si contiene datos, cítalos de su fuente original o no los uses.

¿Cuándo usar cada enfoque para una tarea concreta como clasificar los avisos de BiciTuria?

| Enfoque | Cuándo conviene |
|---|---|
| **Reglas** (palabras clave, expresiones regulares) | pocas categorías muy claras, explicación obligatoria, sin datos etiquetados |
| **TF-IDF + clasificador clásico** | cientos o miles de ejemplos etiquetados, necesidad de rapidez y bajo coste |
| ***Embeddings* + clasificador** | pocos ejemplos, mucha variedad de redacción, sinónimos |
| **LLM con indicaciones** | sin ejemplos etiquetados, tareas que cambian a menudo, volumen bajo; siempre con revisión |

{{< practicas "2.7" >}}

## Autoevaluación

{{< quiz >}}
- q: "«Genial, otra vez sin bicis». ¿Qué dificultad del lenguaje hace que un analizador ingenuo lo clasifique como positivo?"
  options: ["Ambigüedad léxica", "Ironía (nivel pragmático)", "Flexión verbal", "Tokenización"]
  answer: 1
  explain: "La palabra «genial» es positiva, pero quien escribe la usa con ironía: hace falta interpretar la intención, que es el nivel pragmático."
- q: "¿Qué obtienes al lematizar «frenaban»?"
  options: ["fren", "frenar", "freno", "frenaban"]
  answer: 1
  explain: "El lema es la forma del diccionario; para un verbo, el infinitivo."
- q: "¿Por qué TF-IDF da poco peso a la palabra «bici» en los avisos de BiciTuria?"
  options: ["Porque es corta", "Porque aparece en casi todos los avisos y no distingue unos de otros", "Porque es un sustantivo", "Porque está en mayúsculas"]
  answer: 1
  explain: "El factor IDF baja cuando una palabra aparece en muchos documentos."
- q: "¿Qué ventaja tienen los embeddings frente a la bolsa de palabras?"
  options: ["Son más fáciles de interpretar", "Relacionan palabras de significado parecido, como rueda y neumático", "No necesitan entrenamiento", "Conservan el texto original"]
  answer: 1
  explain: "Los embeddings colocan cerca las palabras que aparecen en contextos similares."
- q: "¿Qué hace realmente un gran modelo de lenguaje al responder?"
  options: ["Busca la respuesta en una base de datos verificada", "Predice el siguiente token una y otra vez", "Razona con reglas lógicas", "Copia la respuesta de internet"]
  answer: 1
  explain: "Genera token a token según probabilidades aprendidas; por eso puede producir textos fluidos y falsos."
- q: "Hay que clasificar 50 000 avisos al mes en 6 categorías y tienes 5 000 ejemplos etiquetados. ¿Qué enfoque es más razonable para empezar?"
  options: ["Un LLM para cada aviso", "TF-IDF con un clasificador clásico", "Reglas escritas a mano para todo", "No se puede hacer"]
  answer: 1
  explain: "Con miles de ejemplos y mucho volumen, un clasificador clásico es rápido, barato y fácil de evaluar. Es la línea base que hay que superar."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud02-lenguaje-natural/ud02-juego/): quiz, parejas y caza de errores.
