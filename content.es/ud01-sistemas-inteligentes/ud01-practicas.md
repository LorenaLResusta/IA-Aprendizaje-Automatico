---
title: "UD01 · Prácticas"
weight: 2
bookToc: true
---

# UD01 · Prácticas

{{< ra "RA1:a,b" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [1.1 Mapa de aplicaciones de la IA](#práctica-11--mapa-de-aplicaciones-de-la-ia) | Autónoma | ●○○ | 1 | RA1: a |
| [1.2 La ruta del camión de reequilibrado](#práctica-12--la-ruta-del-camión-de-reequilibrado) | Guiada | ●●○ | 1,5 | RA1: b |
| [1.3 Sistema experto de diagnóstico de averías](#práctica-13--sistema-experto-de-diagnóstico-de-averías) | Guiada | ●●○ | 1,5 | RA1: b |
| [1.4 Controlador difuso de reequilibrado](#práctica-14--controlador-difuso-de-reequilibrado) | Guiada | ●●○ | 1,5 | RA1: b |
| [Tarea del proyecto · Ficha de oportunidades de IA](#tarea-del-proyecto--ficha-de-oportunidades-de-ia) | Proyecto | ●○○ | 0,5 | RA1: a, b |
| **Total** | | | **6 h** | |

---

## Práctica 1.1 · Mapa de aplicaciones de la IA

{{< practica num="1.1" tipo="Autónoma" duracion="1 h" nivel="1" ra="RA1: a" teo="1.1 1.3" entorno="Navegador · editor Markdown" entrega="informes/p1_1-mapa.md" >}}

{{< teoria "1.1" >}}

#### Objetivo

Recopilar información sobre campos en los que se aplica la IA y reconocer en cada caso qué hace el sistema, con qué datos y qué pasa si se equivoca.

#### Desarrollo

{{% steps %}}

1. **Elige seis campos** distintos de la tabla del apartado 3 (al menos uno que no conocieras).
2. **Busca un sistema real** de cada campo, en funcionamiento hoy, en una fuente fiable (web de la empresa o institución, prensa seria, artículo). Anota el enlace.
3. **Rellena una ficha** por sistema con esta tabla:

   | Campo | Sistema | Qué decide o produce | Datos que usa | Tipo de agente (apartado 1) | Si se equivoca… |
   |---|---|---|---|---|---|

4. **Dibuja** el ciclo percepción-decisión-acción de uno de ellos con un diagrama Mermaid como el del apartado 1.
5. **Concluye** en un párrafo: ¿en cuál de los seis te preocuparía más un error? ¿Por qué?

{{% /steps %}}

#### Lista de comprobación

- [ ] Seis sistemas reales de seis campos, cada uno con su fuente.
- [ ] Tabla completa, sin celdas vacías.
- [ ] Diagrama del ciclo de un agente.
- [ ] Conclusión razonada sobre el riesgo de error.

---

## Práctica 1.2 · La ruta del camión de reequilibrado

{{< practica num="1.2" tipo="Guiada" duracion="1,5 h" nivel="2" ra="RA1: b" teo="1.4" entorno="Python 3.12 · NetworkX · JupyterLab" entrega="cuadernos/p1_2-rutas.ipynb" >}}

{{< teoria "1.2" >}}

#### Objetivo

Plantear la planificación de rutas de BiciTuria como un problema de búsqueda y comparar una búsqueda a ciegas con una búsqueda informada.

#### Desarrollo

{{% steps %}}

1. **Datos.** Genera los datos de BiciTuria (`python3 bicituria.py`) y carga `estaciones.csv` con pandas. Añade `networkx` al proyecto: `uv add networkx`.
2. **Grafo.** Crea un grafo en el que cada estación esté conectada con sus **4 estaciones más cercanas**. El peso de cada arista es la distancia en kilómetros, que puedes aproximar así:

   ```python
   import math
   def km(a, b):   # a y b son filas con lat y lon
       return math.hypot((a.lat - b.lat) * 111, (a.lon - b.lon) * 85.4)
   ```

3. **Búsqueda a ciegas.** Calcula la ruta más corta de la estación 1 a la 45 con `nx.dijkstra_path`. Cuenta los nodos que expande: usa `nx.dijkstra_predecessor_and_distance` o, mejor, programa tú Dijkstra con `heapq` y un contador.
4. **Búsqueda informada.** Repite con `nx.astar_path` usando como heurística la distancia en línea recta al destino. Programa también tu propio A\* con contador.
5. **Compara** en una tabla, para 5 parejas de estaciones elegidas al azar, la longitud de la ruta y los nodos expandidos por cada algoritmo.
6. **Heurística tramposa.** Multiplica la heurística por 3 y repite. ¿Siguen siendo óptimas las rutas? Explica por qué con el concepto de heurística admisible.
7. **Dibuja** el grafo con las coordenadas reales (`nx.draw` con `pos={id: (lon, lat)}`) y la ruta resaltada en otro color.

{{% /steps %}}

#### Lista de comprobación

- [ ] Grafo de 60 estaciones con aristas ponderadas.
- [ ] Dijkstra y A\* propios con contador de nodos expandidos.
- [ ] Tabla comparativa de 5 rutas.
- [ ] Experimento con la heurística multiplicada y explicación.
- [ ] Mapa con la ruta dibujada.

---

## Práctica 1.3 · Sistema experto de diagnóstico de averías

{{< practica num="1.3" tipo="Guiada" duracion="1,5 h" nivel="2" ra="RA1: b" teo="1.5" entorno="Python 3.12 · JupyterLab" entrega="src/bicituria/experto.py + cuadernos/p1_3-experto.ipynb" >}}

{{< teoria "1.3" >}}

#### Objetivo

Construir un sistema basado en reglas que ayude al personal de taller a decidir qué hacer con una bici averiada y explique su razonamiento.

#### Desarrollo

{{% steps %}}

1. **Entrevista.** En parejas, una persona hace de mecánica experta y otra de ingeniera del conocimiento. Redactad **al menos 12 reglas** sobre frenos, cadena, ruedas, luces y sillín, con conclusiones intermedias (por ejemplo, `zapatas_gastadas`) y finales (`reparar_en_estacion`, `llevar_al_taller`, `retirar_bici`).
2. **Base de conocimiento.** Escribid las reglas como lista de tuplas `(condiciones, conclusión)` en `src/bicituria/experto.py`.
3. **Hacia delante.** Programad la función `inferir(hechos)` del apartado 5 y modificadla para que devuelva también la **traza** de reglas disparadas.
4. **Explicación.** Añadid `explicar(conclusion, traza)`, que responda a «¿por qué?» mostrando la cadena de reglas que llevó a esa conclusión.
5. **Hacia atrás.** Programad `demostrar(objetivo, hechos, preguntar)`, que intenta probar un objetivo y, cuando le falta un hecho básico, **pregunta** con `input()` (en el cuaderno, simuladlo con un diccionario de respuestas).
6. **Prueba con casos.** Escribid 6 casos de prueba con la decisión que tomaría la experta y comprobad que el sistema coincide. Anotad los casos en que no.
7. **Conflicto.** Añadid dos reglas que se contradigan (una manda reparar y otra retirar). ¿Qué hace vuestro motor? Proponed una estrategia de resolución de conflictos (prioridad, especificidad o la regla más reciente).

{{% /steps %}}

#### Lista de comprobación

- [ ] Al menos 12 reglas con conclusiones intermedias y finales.
- [ ] Encadenamiento hacia delante con traza y explicación.
- [ ] Encadenamiento hacia atrás que pregunta lo que falta.
- [ ] Seis casos de prueba con resultado esperado y obtenido.
- [ ] Estrategia de resolución de conflictos implementada y explicada.

---

## Práctica 1.4 · Controlador difuso de reequilibrado

{{< practica num="1.4" tipo="Guiada" duracion="1,5 h" nivel="2" ra="RA1: b" teo="1.6" entorno="Python 3.12 · NumPy · Matplotlib" entrega="cuadernos/p1_4-difuso.ipynb" >}}

{{< teoria "1.4" >}}

#### Objetivo

Programar desde cero un controlador de lógica difusa que decida cuántas bicis retirar o dejar en una estación, y compararlo con una regla nítida.

#### Desarrollo

{{% steps %}}

1. **Variables.** Entrada 1: `ocupacion` (0-100 %), con los conjuntos VACÍA, MEDIA y LLENA. Entrada 2: `demanda` prevista para la próxima hora (0-20 viajes), con BAJA, NORMAL y ALTA. Salida: `movimiento` (de −10, retirar diez bicis, a +10, dejar diez), con RETIRAR, NADA y DEJAR.
2. **Funciones de pertenencia.** Programa una función `triangular(x, a, b, c)` y otra `trapecio(x, a, b, c, d)` con NumPy. Dibuja los tres conjuntos de cada variable.
3. **Reglas.** Escribe al menos 6 reglas, por ejemplo: *SI ocupación es LLENA Y demanda es BAJA ENTONCES movimiento es RETIRAR*. Usa el mínimo para el Y y el máximo para combinar reglas con la misma salida.
4. **Concreción.** Calcula la salida con la media ponderada de los centros de RETIRAR (−7), NADA (0) y DEJAR (+7).
5. **Superficie.** Evalúa el controlador en una rejilla de 50 × 50 valores y dibuja la superficie de decisión con `plt.contourf`. Describe con palabras qué hace.
6. **Comparación.** Programa la regla nítida «si ocupación > 80 % retirar 5; si < 20 % dejar 5; si no, nada». Dibuja su superficie. ¿Qué diferencia ves en el comportamiento cerca de los límites (79 % y 81 %)?
7. **Datos reales.** Aplica el controlador a las lecturas de `ocupacion.jsonl` de un día cualquiera de la estación 1 (suponiendo una demanda fija de 10) y representa ocupación y movimiento recomendado a lo largo del día.

{{% /steps %}}

#### Lista de comprobación

- [ ] Funciones de pertenencia programadas y dibujadas.
- [ ] Seis reglas o más con mínimo y máximo.
- [ ] Superficies de decisión difusa y nítida, con comentario.
- [ ] Gráfica de un día real con el movimiento recomendado.

---

## Tarea del proyecto · Ficha de oportunidades de IA

{{< practica etiqueta="Proyecto" num="UD01" tipo="Proyecto" duracion="0,5 h" nivel="1" ra="RA1: a, b" teo="1.7 1.8" entorno="Markdown" entrega="informes/oportunidades.md" >}}

{{< teoria "1.P" >}}

Crea el repositorio `bicituria` siguiendo la [estructura del proyecto](/guia/proyecto/) y escribe `informes/oportunidades.md`. Para cada una de las cinco preguntas de BiciTuria y para **tres problemas más** que se te ocurran (reparto de turnos del taller, respuesta a correos, detección de vandalismo…), indica:

| Problema | ¿Automatización, reglas, búsqueda, lógica difusa o aprendizaje? | Por qué | Datos que haría falta | Riesgo si falla (bajo, medio, alto) |
|---|---|---|---|---|

Termina con una lista de los problemas ordenados de más a menos prometedores para empezar, y justifica el primero.
