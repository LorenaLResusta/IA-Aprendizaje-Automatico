---
title: "UD01 · Teoría"
weight: 1
bookToc: true
---

# UD01 · Sistemas inteligentes

## Resumen del tema

La **inteligencia artificial** (IA) es la parte de la informática que construye sistemas capaces de hacer tareas que, hechas por una persona, diríamos que requieren inteligencia: razonar, planificar, entender lenguaje, reconocer imágenes o aprender de la experiencia. No es una técnica, sino una familia entera. En esta unidad conoces sus **principios**, su **historia** y sus **campos de aplicación**, y programas las tres familias de modelos que existían mucho antes de que se hablara de aprendizaje automático: la **búsqueda**, los **sistemas basados en reglas** y el **razonamiento impreciso**, además de la **automatización de tareas**.

{{< ra "RA1:a,b" >}}

> [!TIP]
> **Desde cero.** Imagina que tienes que decidir cada mañana dónde llevar el camión que recoloca bicis de BiciTuria. Puedes **buscar** la mejor ruta entre estaciones, puedes seguir **reglas** que te dio la persona con más experiencia («si es lunes y llueve, el centro se queda lleno»), puedes razonar con conceptos **imprecisos** («la estación está bastante vacía») o puedes **aprender** de los datos de años anteriores. Las cuatro son IA. Esta unidad trata de las tres primeras.

### Objetivos de aprendizaje

- Explicar qué es un sistema inteligente y qué es un agente.
- Situar en el tiempo los grandes hitos y los «inviernos» de la IA.
- Identificar campos de aplicación de la IA y ejemplos concretos de cada uno.
- Resolver un problema con búsqueda en un espacio de estados.
- Construir un sistema basado en reglas con su motor de inferencia.
- Razonar con incertidumbre con lógica difusa y con probabilidad.
- Distinguir la automatización de tareas de la inteligencia artificial.

---

## 1. Qué es un sistema inteligente

No hay una definición única de inteligencia artificial. La que manda en Europa es la del {{< g "aiact" "Reglamento europeo de IA" >}} (artículo 3), que habla de un **sistema basado en una máquina** que funciona con cierta **autonomía**, puede **adaptarse** después de desplegarse y, a partir de la información que recibe, **infiere** cómo generar resultados (predicciones, contenidos, recomendaciones o decisiones) que influyen en entornos físicos o virtuales.

Fíjate en las palabras clave: *autonomía*, *adaptación* e *inferencia*. Un programa que calcula la nómina con una fórmula fija no es IA: no infiere nada, aplica lo que alguien le dijo. Un programa que estima cuántas bicis se pedirán mañana a partir de lo que pasó otros días sí lo es.

Los libros de texto suelen usar la idea de **{{< g "agente" "agente inteligente" >}}**: algo que **percibe** su entorno con sensores y **actúa** sobre él para conseguir un objetivo.

```mermaid
flowchart LR
    E[Entorno<br/>estaciones, bicis,<br/>tiempo, personas] -- percepciones --> S[Sensores<br/>lecturas de anclajes,<br/>previsión, app]
    S --> A[Agente<br/>decide qué hacer]
    A --> X[Actuadores<br/>orden al camión,<br/>aviso en la app]
    X -- acciones --> E
```

Hay agentes de muy distinta complejidad:

| Tipo de agente | Cómo decide | Ejemplo en BiciTuria |
|---|---|---|
| Reactivo simple | regla fija «si percibo X, hago Y» | si una estación tiene 0 bicis, la app la pinta en rojo |
| Con modelo del mundo | recuerda lo que no ve ahora | sabe que el camión ya va hacia Ruzafa aunque no lo vea |
| Basado en objetivos | busca acciones que lleven a una meta | planifica la ruta del camión para dejar todas las estaciones por encima del 20 % |
| Basado en utilidad | elige la mejor entre varias metas | equilibra kilómetros, combustible y quejas evitadas |
| Que aprende | mejora con la experiencia | ajusta sus previsiones con los datos de cada semana |

### Cuatro maneras de mirar la IA

Una clasificación clásica (Russell y Norvig) cruza dos preguntas: ¿queremos que la máquina **piense** o que **actúe**? ¿Que lo haga **como una persona** o de forma **racional** (óptima)?

| | Como las personas | Racionalmente |
|---|---|---|
| **Pensar** | modelar cómo razonamos (ciencia cognitiva) | lógica: deducir conclusiones correctas |
| **Actuar** | parecer humano: el {{< g "turing" "test de Turing" >}} | agente racional: hacer lo mejor posible con lo que sabe |

Casi toda la IA práctica de hoy está en la casilla de abajo a la derecha: **agentes que actúan racionalmente**, sin pretender imitar cómo piensa una persona.

{{< practicas "1.1" >}}

## 2. Una historia en siete etapas

La IA no empezó con los asistentes conversacionales. Lleva setenta años alternando épocas de entusiasmo y de desencanto, los llamados **inviernos de la IA**.

| Época | Qué pasó | Idea dominante |
|---|---|---|
| **1943-1956 · Nacimiento** | neurona artificial de McCulloch y Pitts (1943), test de Turing (1950), conferencia de Dartmouth (1956), donde se acuña el nombre | la inteligencia se puede describir con tanta precisión que una máquina la simule |
| **1956-1974 · Optimismo** | programas que demuestran teoremas, juegan a damas, ELIZA conversa (1966), el perceptrón aprende | razonamiento simbólico y búsqueda |
| **1974-1980 · Primer invierno** | las promesas no se cumplen; los problemas reales explotan en combinaciones; recortes de financiación | — |
| **1980-1987 · Sistemas expertos** | MYCIN, XCON y cientos de sistemas basados en reglas en empresas | conocimiento experto codificado en reglas |
| **1987-1993 · Segundo invierno** | los sistemas expertos son caros de mantener y frágiles fuera de su campo | — |
| **1993-2011 · Aprendizaje estadístico** | Deep Blue (1997), máquinas de vectores soporte, filtros de spam bayesianos, recomendadores | aprender de datos en lugar de escribir reglas |
| **2012-hoy · Aprendizaje profundo** | AlexNet gana ImageNet (2012), AlphaGo (2016), *transformers* (2017), grandes modelos de lenguaje (2020 en adelante) | redes neuronales enormes, muchos datos y mucho cálculo |

> [!NOTE]
> La lección de la historia: cada ola resolvió problemas reales **y** prometió más de lo que podía cumplir. Cuando leas que una técnica «lo resolverá todo», recuerda los dos inviernos.

## 3. Dónde se aplica la inteligencia artificial

Hoy la IA está en casi todos los sectores. Esta tabla no es exhaustiva, pero sí representativa:

| Campo | Ejemplos | Técnica principal |
|---|---|---|
| **Salud** | detectar tumores en radiografías, predecir reingresos, descubrir fármacos | visión artificial, aprendizaje supervisado |
| **Movilidad** | planificar rutas, prever la demanda de bicis o taxis, conducción asistida | búsqueda, series temporales, visión |
| **Industria** | mantenimiento predictivo, control de calidad con cámaras, robots | aprendizaje supervisado, visión, refuerzo |
| **Finanzas** | detección de fraude, *scoring* de crédito, atención al cliente | clasificación, detección de anomalías, PLN |
| **Comercio** | recomendaciones, precios dinámicos, previsión de stock | filtrado colaborativo, regresión |
| **Administración** | clasificar expedientes, asistentes para trámites, detectar fraude fiscal | PLN, clasificación |
| **Agricultura** | riego inteligente, detección de plagas con drones | sensores IoT, visión, lógica difusa |
| **Energía** | prever producción solar y eólica, equilibrar la red | series temporales, optimización |
| **Educación** | tutores adaptativos, detección de abandono | recomendación, clasificación |
| **Ocio y cultura** | videojuegos, generación de música e imágenes, subtítulos automáticos | refuerzo, modelos generativos, voz |

Para cada aplicación conviene hacerse tres preguntas: **qué decide** el sistema, **con qué datos** y **qué pasa si se equivoca**. Las respuestas a la tercera pregunta serán clave en la [UD03](/ud03-etica-y-ley/).

{{< practicas "1.3" >}}

## 4. Resolver problemas buscando

Muchos problemas se pueden plantear como **{{< g "busqueda" "búsqueda en un espacio de estados" >}}**: un **estado inicial**, unas **acciones** que pasan de un estado a otro, un **coste** por acción y un **test de objetivo**. Encontrar la ruta más corta del camión entre estaciones es el ejemplo de manual.

| Elemento | En la ruta del camión |
|---|---|
| Estado | estación en la que está el camión |
| Estado inicial | el almacén |
| Acciones | ir a una estación conectada |
| Coste | kilómetros del tramo |
| Objetivo | llegar a la estación que hay que reponer |

Hay dos grandes familias de algoritmos:

- **Búsqueda no informada** (a ciegas): recorre los estados sin saber si se acerca al objetivo. La **búsqueda en anchura** (BFS) explora por niveles; la de **coste uniforme** (Dijkstra) siempre expande el camino más barato hasta ahora.
- **Búsqueda informada**: usa una **{{< g "heuristica" "heurística" >}}**, una estimación de lo que falta. **A\*** expande el nodo con menor `f = g + h`, donde `g` es el coste recorrido y `h` la estimación del coste restante. Si `h` nunca sobreestima (la distancia en línea recta nunca es mayor que la real por carretera), A\* encuentra siempre la ruta óptima explorando muchos menos estados.

{{< animacion titulo="A* busca la ruta del almacén a Benimaclet" alto="300" >}}
nodos:
  - {id: alm, x: 70, y: 150, t: "Almacén", sub: "h = 6", forma: caja, w: 110, h: 50, c: 3}
  - {id: rus, x: 240, y: 70, t: "Ruzafa", sub: "h = 4", forma: caja, w: 110, h: 50, c: 1}
  - {id: pat, x: 240, y: 230, t: "Patraix", sub: "h = 5", forma: caja, w: 110, h: 50, c: 1}
  - {id: alg, x: 410, y: 70, t: "Algirós", sub: "h = 1", forma: caja, w: 110, h: 50, c: 1}
  - {id: cam, x: 410, y: 230, t: "Campanar", sub: "h = 3", forma: caja, w: 110, h: 50, c: 1}
  - {id: ben, x: 570, y: 150, t: "Benimaclet", sub: "objetivo", forma: caja, w: 120, h: 50, c: 2}
  - {id: l1, x: 150, y: 100, t: "3 km", forma: texto, w: 50, h: 16}
  - {id: l2, x: 150, y: 200, t: "2 km", forma: texto, w: 50, h: 16}
  - {id: l3, x: 325, y: 56, t: "3 km", forma: texto, w: 50, h: 16}
  - {id: l4, x: 325, y: 244, t: "4 km", forma: texto, w: 50, h: 16}
  - {id: l5, x: 500, y: 96, t: "1 km", forma: texto, w: 50, h: 16}
  - {id: l6, x: 500, y: 204, t: "3 km", forma: texto, w: 50, h: 16}
  - {id: m, x: 320, y: 285, t: "", forma: texto, w: 600, h: 20}
flechas:
  - {id: f1, de: alm, a: rus}
  - {id: f2, de: alm, a: pat}
  - {id: f3, de: rus, a: alg}
  - {id: f4, de: pat, a: cam}
  - {id: f5, de: alg, a: ben}
  - {id: f6, de: cam, a: ben}
pasos:
  - texto: "Cada estación lleva su **heurística h**: los kilómetros en línea recta hasta Benimaclet. Nunca es mayor que la distancia real, así que A* encontrará la ruta óptima."
    mostrar: [alm, rus, pat, alg, cam, ben, f1, f2, f3, f4, f5, f6, l1, l2, l3, l4, l5, l6, m]
    cambiar: {m: "Frontera: Almacén (f = 0 + 6 = 6)"}
    resaltar: [alm]
  - texto: "Se expande el almacén. Ruzafa: g = 3, f = 3 + 4 = **7**. Patraix: g = 2, f = 2 + 5 = **7**. Empate: A* toma cualquiera, por ejemplo Ruzafa."
    cambiar: {m: "Frontera: Ruzafa (f = 7) · Patraix (f = 7)"}
    resaltar: [rus, pat]
  - texto: "Desde Ruzafa se llega a Algirós: g = 3 + 3 = 6, f = 6 + 1 = **7**. Sigue siendo de las más prometedoras."
    cambiar: {m: "Frontera: Algirós (f = 7) · Patraix (f = 7)"}
    resaltar: [alg]
    viaje: [{de: rus, a: alg, t: "g = 6", c: 1}]
  - texto: "Desde Algirós se alcanza Benimaclet con g = 6 + 1 = **7** y h = 0. Patraix daría como mínimo f = 7 y, por Campanar, g = 2 + 4 + 3 = 9: peor."
    cambiar: {m: "Objetivo alcanzado con coste 7 km"}
    viaje: [{de: alg, a: ben, t: "g = 7", c: 2}]
  - texto: "Ruta óptima: **Almacén → Ruzafa → Algirós → Benimaclet, 7 km**. A* no ha necesitado explorar Campanar: la heurística le ha dicho que no merecía la pena."
    cambiar: {m: "Almacén → Ruzafa → Algirós → Benimaclet · 7 km"}
    resaltar: [alm, rus, alg, ben]
{{< /animacion >}}

En Python, la biblioteca **NetworkX** trae A\* listo para usar:

```python
import networkx as nx

G = nx.Graph()
G.add_weighted_edges_from([("Almacén", "Ruzafa", 3), ("Almacén", "Patraix", 2), ("Ruzafa", "Algirós", 3),
                           ("Patraix", "Campanar", 4), ("Algirós", "Benimaclet", 1), ("Campanar", "Benimaclet", 3)])
h = {"Almacén": 6, "Ruzafa": 4, "Patraix": 5, "Algirós": 1, "Campanar": 3, "Benimaclet": 0}
ruta = nx.astar_path(G, "Almacén", "Benimaclet", heuristic=lambda a, b: h[a], weight="weight")
print(ruta)   # ['Almacén', 'Ruzafa', 'Algirós', 'Benimaclet']
```

La búsqueda también resuelve juegos (con el algoritmo **minimax**, que supone que el rival juega lo mejor posible) y problemas de **optimización**, como repartir los turnos del personal de mantenimiento cumpliendo restricciones.

{{< practicas "1.4" >}}

## 5. Sistemas basados en reglas

Un **{{< g "sistema_experto" "sistema experto" >}}** guarda el conocimiento de una persona experta en forma de **reglas** `SI condiciones ENTONCES conclusión` y lo aplica con un **{{< g "motor_inferencia" "motor de inferencia" >}}**. Tiene tres partes:

| Parte | Qué contiene | Ejemplo |
|---|---|---|
| **Base de hechos** | lo que se sabe del caso actual | «la cadena hace ruido», «la bici tiene más de 3 años» |
| **Base de conocimiento** | las reglas | SI ruido_cadena Y antigüedad > 3 ENTONCES cadena_desgastada |
| **Motor de inferencia** | decide qué reglas disparar y en qué orden | encadenamiento hacia delante o hacia atrás |

Los dos modos de razonar:

- **Encadenamiento hacia delante** (guiado por los datos): parte de los hechos, dispara todas las reglas cuyas condiciones se cumplen, añade sus conclusiones como hechos nuevos y repite hasta que no se pueda deducir nada más. Sirve para diagnosticar o vigilar.
- **Encadenamiento hacia atrás** (guiado por el objetivo): parte de una hipótesis («¿hay que cambiar la cadena?») y busca reglas que la concluyan, comprobando sus condiciones, que a su vez pueden ser subobjetivos. Es lo que hacen los asistentes que te hacen preguntas una a una.

Un motor hacia delante cabe en veinte líneas de Python:

```python
REGLAS = [
    ({"ruido_cadena", "mas_de_3_años"}, "cadena_desgastada"),
    ({"cadena_desgastada"}, "cambiar_cadena"),
    ({"frena_poco", "lluvia_reciente"}, "zapatas_mojadas"),
    ({"frena_poco"}, "revisar_frenos"),
    ({"revisar_frenos", "zapatas_mojadas"}, "retirar_bici_hoy"),
]

def inferir(hechos: set[str]) -> set[str]:
    """Encadenamiento hacia delante: aplica reglas hasta que no aparece ningún hecho nuevo."""
    hechos = set(hechos)
    cambio = True
    while cambio:
        cambio = False
        for condiciones, conclusion in REGLAS:
            if condiciones <= hechos and conclusion not in hechos:   # <= es «es subconjunto de»
                print(f"Disparo: {sorted(condiciones)} → {conclusion}")
                hechos.add(conclusion)
                cambio = True
    return hechos

inferir({"frena_poco", "lluvia_reciente"})
# Disparo: ['frena_poco', 'lluvia_reciente'] → zapatas_mojadas
# Disparo: ['frena_poco'] → revisar_frenos
# Disparo: ['revisar_frenos', 'zapatas_mojadas'] → retirar_bici_hoy
```

**Ventajas**: son transparentes (cada conclusión se explica con la cadena de reglas disparadas), no necesitan datos de entrenamiento y son fáciles de auditar. **Inconvenientes**: alguien tiene que escribir y mantener las reglas, se contradicen al crecer, no aprenden y fallan en cuanto el caso se sale de lo previsto. Por eso hoy se usan sobre todo donde la **explicación** es obligatoria (normativa, banca, sanidad) o como **barandilla** alrededor de un modelo que aprende.

{{< ilustra id="ud01-reglas" alt="Un sistema basado en reglas tiene tres piezas: los hechos, lo que se sabe del caso; las reglas, del tipo si pasa esto entonces aquello; y el motor, que aplica las reglas a los hechos y saca conclusiones." pie="El motor junta lo que se sabe con las reglas y saca una conclusión." >}}

> [!NOTE]
> Los sistemas basados en reglas no han desaparecido: las reglas de un cortafuegos, las validaciones de un formulario o las políticas de un antivirus son sistemas de reglas. Lo que cambió es que ya no se espera que sean *inteligentes* por sí solos.

{{< practicas "1.5" >}}

## 6. Razonar con imprecisión e incertidumbre

El mundo real no es de sí o no. «La estación está casi llena», «puede que llueva» o «el freno va regular» son afirmaciones vagas o inciertas, y la IA tiene dos herramientas para tratarlas: la **lógica difusa** para la **vaguedad** y la **probabilidad** para la **incertidumbre**.

### Lógica difusa

En la **{{< g "difusa" "lógica difusa" >}}** (Lotfi Zadeh, 1965) una afirmación es verdadera **en un grado** entre 0 y 1. Cada concepto vago se define con una **{{< g "pertenencia" "función de pertenencia" >}}**. Para la ocupación de una estación:

```text
grado
 1 ┤▔▔▔╲              ╱▔▔▔╲              ╱▔▔▔▔
   │    ╲   VACÍA    ╱ MEDIA ╲   LLENA   ╱
 0 ┤     ╲─────────╱─────────╲─────────╱
   0 %   20 %     40 %   60 %   80 %   100 %   ocupación
```

Una estación al 70 % es «media» en grado 0,5 y «llena» en grado 0,5 a la vez. Un **controlador difuso** tiene tres pasos:

1. **Difusificar**: convertir los valores de entrada en grados de pertenencia.
2. **Evaluar reglas difusas**: `SI ocupación es LLENA Y demanda es BAJA ENTONCES retirar MUCHAS`. El Y se calcula con el mínimo de los grados; el O, con el máximo.
3. **Concretar** (*defuzzificar*): combinar las conclusiones en un número concreto, por ejemplo con la media ponderada de los centros.

Los controladores difusos están en lavadoras, cámaras, frenos ABS o metros automáticos: funcionan bien con pocas reglas escritas con el lenguaje del experto y responden de forma suave, sin saltos bruscos.

{{< ilustra id="ud01-difusa" alt="Tres conjuntos difusos de temperatura: frío, templado y calor, con bordes en pendiente. A 23 grados se es templado en 0,7 y calor en 0,3 a la vez." pie="A 23 grados es bastante templado y un poco caluroso a la vez." >}}

### Probabilidad y teorema de Bayes

Cuando lo que falta es **información**, se razona con probabilidades. El **{{< g "bayes" "teorema de Bayes" >}}** dice cómo actualizar lo que creemos al ver una evidencia:

```text
P(avería de frenos | aviso dice «chirría») = P(«chirría» | frenos) · P(frenos) / P(«chirría»)
```

Con números de BiciTuria: el 20 % de los avisos son de frenos; el 60 % de los avisos de frenos contienen «chirría»; y el 15 % de todos los avisos contienen «chirría». Entonces:

```text
P(frenos | «chirría») = 0,60 · 0,20 / 0,15 = 0,80
```

Ver la palabra «chirría» sube la probabilidad de que sea de frenos del 20 % al 80 %. Este razonamiento, aplicado a miles de palabras a la vez, es el **clasificador bayesiano ingenuo** que filtró el *spam* durante veinte años y que usarás en la [UD02](/ud02-lenguaje-natural/).

| | Lógica difusa | Probabilidad |
|---|---|---|
| Trata | vaguedad: el concepto no tiene borde claro | incertidumbre: no sabemos qué pasará o qué pasó |
| Pregunta | ¿en qué grado está llena? | ¿qué probabilidad hay de que se llene? |
| Ejemplo | «hace bastante calor» | «70 % de probabilidad de lluvia» |

{{< ilustra id="ud01-bayes" alt="De mil correos, 200 son spam. De esos, 160 llevan la palabra premio. De los 800 normales la llevan 40. Hay 200 con la palabra y 160 son spam: el 80 por ciento." pie="De los 200 correos con «premio», 160 son spam: el 80 %." >}}

{{< practicas "1.6" >}}

## 7. Automatización de tareas

No todo lo que se automatiza es IA. Conviene distinguir tres niveles:

| Nivel | Qué hace | Ejemplo en BiciTuria | ¿Es IA? |
|---|---|---|---|
| **Automatización clásica** | ejecuta pasos fijos programados | un *script* que cada noche copia las lecturas de los sensores a la base de datos | no |
| **{{< g "rpa" "RPA" >}}** | imita los clics y tecleos de una persona en aplicaciones existentes | un robot que pasa los avisos del correo al programa de mantenimiento | no, aunque se venda así |
| **Automatización inteligente** | añade una decisión aprendida o inferida a la automatización | el robot lee el aviso, **clasifica** la avería y la asigna al taller correcto | sí, la parte de clasificar |

La automatización inteligente combina lo mejor de ambos mundos: la automatización garantiza que los pasos se hacen siempre igual, y la IA se encarga de la parte que requiere interpretar (leer un texto, mirar una foto, estimar una cantidad). En el currículo se habla de **modelos de automatización de tareas**: son esos sistemas que encadenan percepción, decisión y acción con poca o ninguna intervención humana.

> [!WARNING]
> Automatizar una decisión **no la hace neutral**. Si el robot asigna siempre las averías de los barrios del extrarradio al taller más lento porque así se hizo históricamente, lo hará más rápido y sin que nadie lo vea. Lo verás en la UD03.

{{< practicas "1.7" >}}

## 8. De escribir reglas a aprender de los datos

Todo lo de esta unidad tiene algo en común: **una persona escribe el conocimiento** (el grafo y la heurística, las reglas, las funciones de pertenencia, las probabilidades). Funciona muy bien cuando ese conocimiento existe y cabe en unas decenas de reglas.

Pero hay problemas en los que nadie sabe escribir las reglas: ¿qué combinación exacta de hora, día, temperatura, lluvia, barrio y eventos hace que una estación se vacíe? Para esos problemas la IA cambia de estrategia: en vez de programar las reglas, se le dan **muchos ejemplos** y el sistema **aprende** las reglas por sí mismo. Eso es el **{{< g "ml" "aprendizaje automático" >}}**, al que dedicas la [UD04](/ud04-ia-debil-y-fuerte/), la [UD05](/ud05-tipos-de-aprendizaje/) y el resto del curso.

```mermaid
flowchart LR
    subgraph Programación clásica
      R1[Reglas] --> P1((Programa))
      D1[Datos] --> P1
      P1 --> S1[Respuestas]
    end
    subgraph Aprendizaje automático
      D2[Datos] --> P2((Entrenamiento))
      S2[Respuestas conocidas] --> P2
      P2 --> R2[Reglas aprendidas<br/>= modelo]
    end
```

> [!TIP]
> **¿Reglas o aprendizaje?** Intenta escribir la regla en una frase. Si puedes, prográmala. Si acabas diciendo «se nota al verlo», necesitas ejemplos.

{{< practicas "1.8" >}}

## Autoevaluación

{{< quiz >}}
- q: "Según el Reglamento europeo de IA, ¿qué distingue a un sistema de IA de un programa convencional?"
  options: ["Que use redes neuronales", "Que infiera cómo generar resultados a partir de la información que recibe, con cierta autonomía", "Que funcione en la nube", "Que hable en lenguaje natural"]
  answer: 1
  explain: "La definición se basa en la autonomía, la adaptación y la inferencia, no en una técnica concreta: un sistema experto también puede ser IA."
- q: "En A*, ¿qué condición debe cumplir la heurística para garantizar la ruta óptima?"
  options: ["Ser siempre cero", "No sobreestimar nunca el coste real que falta", "Ser mayor que el coste real", "Calcularse con una red neuronal"]
  answer: 1
  explain: "Una heurística admisible (optimista) garantiza que A* no descarta el camino óptimo."
- q: "Un asistente te pregunta «¿hace ruido la cadena?», «¿tiene más de tres años la bici?» para comprobar si hay que cambiar la cadena. ¿Qué tipo de razonamiento usa?"
  options: ["Encadenamiento hacia delante", "Encadenamiento hacia atrás", "Lógica difusa", "Aprendizaje por refuerzo"]
  answer: 1
  explain: "Parte de la hipótesis (cambiar la cadena) y busca las condiciones que la demostrarían, preguntando por cada una."
- q: "Una estación al 70 % es «media» en grado 0,5 y «llena» en grado 0,5. ¿Qué técnica describe esa situación?"
  options: ["Probabilidad", "Lógica difusa", "Búsqueda", "RPA"]
  answer: 1
  explain: "La lógica difusa permite pertenecer en cierto grado a varios conjuntos vagos a la vez. No es incertidumbre: la ocupación se conoce exactamente."
- q: "El 20 % de los avisos son de frenos, el 60 % de esos contienen «chirría» y el 15 % de todos los avisos contienen «chirría». ¿Qué probabilidad hay de que un aviso con «chirría» sea de frenos?"
  options: ["12 %", "20 %", "60 %", "80 %"]
  answer: 3
  explain: "Por Bayes: 0,60 × 0,20 / 0,15 = 0,80."
- q: "Un robot de software copia cada aviso del correo al programa de mantenimiento sin interpretarlo. ¿Qué es?"
  options: ["Un sistema experto", "Automatización (RPA), no IA", "Aprendizaje automático", "Un agente basado en utilidad"]
  answer: 1
  explain: "Imitar clics y tecleos con pasos fijos es automatización. Sería IA si además interpretara el contenido, por ejemplo clasificando la avería."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud01-sistemas-inteligentes/ud01-juego/): quiz, parejas y caza de errores.
