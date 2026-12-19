---
title: "UD03 · Prácticas"
weight: 2
bookToc: true
---

# UD03 · Prácticas

{{< ra "RA2:a,b,c" >}}

| Práctica | Tipo | Nivel | Horas | CE principales |
|---|---|---|--:|---|
| [3.1 ¿Qué dice el Reglamento de este sistema?](#práctica-31--qué-dice-el-reglamento-de-este-sistema) | Autónoma | ●○○ | 1 | RA2: a |
| [3.2 Datos personales en un proyecto de IA](#práctica-32--datos-personales-en-un-proyecto-de-ia) | Guiada | ●●○ | 1 | RA2: a |
| [3.3 Auditoría de sesgo de un modelo de descuentos](#práctica-33--auditoría-de-sesgo-de-un-modelo-de-descuentos) | Guiada | ●●○ | 1,5 | RA2: b |
| [3.4 Dilemas en BiciTuria](#práctica-34--dilemas-en-bicituria) | Reto | ●●○ | 1 | RA2: c |
| [Tarea del proyecto · Evaluación ética y legal](#tarea-del-proyecto--evaluación-ética-y-legal) | Proyecto | ●●○ | 0,5 | RA2: a, b, c |
| **Total** | | | **5 h** | |

---

## Práctica 3.1 · ¿Qué dice el Reglamento de este sistema?

{{< practica num="3.1" tipo="Autónoma" duracion="1 h" nivel="1" ra="RA2: a" teo="3.3" entorno="Texto del Reglamento (UE) 2024/1689 · web de la AESIA" entrega="informes/p3_1-riesgo.md" >}}

{{< teoria "3.1" >}}

#### Objetivo

Aplicar los niveles de riesgo del Reglamento europeo de IA a sistemas concretos, citando el artículo o el anexo que lo justifica.

#### Desarrollo

{{% steps %}}

1. **Lee** en el [texto oficial](https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX:32024R1689) el artículo 5 (prohibiciones), el artículo 6 y el anexo III (alto riesgo) y el artículo 50 (transparencia). No hace falta leerlo entero: usa el índice.
2. **Clasifica** estos diez sistemas en una tabla con su nivel de riesgo, el artículo o punto del anexo que lo justifica y la obligación principal:
   1. Previsión de la demanda de bicis por estación.
   2. Asistente conversacional en la app de BiciTuria.
   3. Programa que puntúa los currículos de las personas que se presentan a mecánica.
   4. Cámaras en las estaciones que reconocen la cara de quien coge una bici para cobrarle.
   5. Sistema que decide si una persona con deudas puede renovar el abono social subvencionado.
   6. Filtro antispam del correo de atención al cliente.
   7. Generador de imágenes para las campañas publicitarias.
   8. Sistema que detecta el cansancio de los conductores del camión de reequilibrado por su cara.
   9. Herramienta que corrige automáticamente los exámenes de un curso de mecánica de bicis.
   10. Ranking de «ciudadanía responsable» que da bicis gratis a quien no recibe multas.
3. **Duda razonada.** Elige el caso que te haya resultado más dudoso y explica los dos niveles posibles y por qué te decides por uno.
4. **Proveedor o responsable.** En los casos 3 y 5, indica qué obligaciones tendría BiciTuria si compra el sistema a una empresa (responsable del despliegue) y cuáles si lo desarrolla ella misma (proveedor).

{{% /steps %}}

#### Lista de comprobación

- [ ] Diez sistemas clasificados con su artículo o anexo.
- [ ] Obligación principal de cada uno.
- [ ] Caso dudoso razonado.
- [ ] Diferencia entre proveedor y responsable del despliegue en dos casos.

---

## Práctica 3.2 · Datos personales en un proyecto de IA

{{< practica num="3.2" tipo="Guiada" duracion="1 h" nivel="2" ra="RA2: a" teo="3.1 3.2" entorno="Python 3.12 · pandas" entrega="cuadernos/p3_2-privacidad.ipynb" >}}

{{< teoria "3.2" >}}

#### Objetivo

Comprobar en la práctica que unos datos aparentemente inofensivos permiten identificar personas, y aplicar medidas de minimización y seudonimización.

#### Desarrollo

{{% steps %}}

1. **Inventario.** Lista las columnas de `usuarios.csv` y `viajes.csv`. Marca cuáles son datos personales, cuáles son identificadores directos y cuáles indirectos (cuasiidentificadores).
2. **Unicidad.** Con `usuarios.csv`, calcula cuántas personas son **únicas** en la combinación (año de nacimiento, género, código postal) con `groupby(...).size()`. ¿Qué porcentaje de personas se podría identificar si alguien conoce esos tres datos?
3. **Rastro de viajes.** Para una persona cualquiera, busca su estación de origen más frecuente entre las 7:00 y las 9:00 y su destino más frecuente. ¿Qué podrías deducir de ella?
4. **Generaliza.** Sustituye el año de nacimiento por tramos de 10 años y el código postal por sus 3 primeras cifras. Repite el cálculo de unicidad. ¿Cuánto baja?
5. **Seudonimiza** el identificador de usuario con un HMAC (`hmac.new(clave, str(id).encode(), "sha256").hexdigest()[:12]`), con la clave guardada en una variable de entorno. Explica por qué el resultado sigue siendo dato personal.
6. **Minimiza.** Para el modelo de previsión de demanda por estación, ¿qué columnas hacen falta realmente? Construye el conjunto mínimo (agregado por estación y hora, sin identificador de persona) y justifica que ya no contiene datos personales.

{{% /steps %}}

#### Lista de comprobación

- [ ] Inventario de columnas clasificado.
- [ ] Porcentaje de personas únicas antes y después de generalizar.
- [ ] Ejemplo de deducción a partir del rastro de viajes.
- [ ] Seudonimización con clave fuera del código.
- [ ] Conjunto mínimo para la previsión de demanda.

---

## Práctica 3.3 · Auditoría de sesgo de un modelo de descuentos

{{< practica num="3.3" tipo="Guiada" duracion="1,5 h" nivel="2" ra="RA2: b" teo="3.4 3.5" entorno="Python 3.12 · pandas · scikit-learn" entrega="cuadernos/p3_3-sesgo.ipynb" >}}

{{< teoria "3.3" >}}

#### Objetivo

Ver cómo un sesgo histórico de los datos pasa a un modelo aunque se elimine la variable sensible, medirlo con métricas de equidad y probar una corrección.

#### Desarrollo

{{% steps %}}

1. **Grupos.** Añade a `usuarios.csv` la columna `zona`: `centro` para los códigos postales 46001, 46002, 46004 y 46005 y `periferia` para el resto (normaliza antes los códigos mal escritos).
2. **Historia sesgada.** Cuenta los viajes de cada persona. Simula que el año pasado la periferia tenía menos estaciones multiplicando por 0,6 los viajes de la periferia. Define la etiqueta `buen_cliente` = 1 para el 30 % de personas con más viajes «históricos».
3. **Modelo sin la variable sensible.** Entrena un árbol de decisión (`DecisionTreeClassifier(max_depth=4)`) que prediga `buen_cliente` a partir de **año de nacimiento, tipo de abono y código postal** (codificado con `pd.get_dummies`). No uses la columna `zona`.
4. **Mide** por zona: tasa de predicción positiva, impacto dispar (cociente) y tasa de verdaderos positivos con respecto a la etiqueta **sin sesgo** (los viajes reales sin multiplicar). Presenta una tabla.
5. **Proxy.** Muestra las variables más importantes del árbol (`feature_importances_`) y dibuja el árbol con `plot_tree`. ¿Qué variable está haciendo de proxy de la zona?
6. **Corrige** con dos estrategias y compara las métricas: (a) quitar el código postal; (b) mantenerlo pero elegir un umbral de decisión distinto para cada zona que iguale la tasa de positivos. ¿Cuánto cambia el acierto global?
7. **Concluye**: ¿qué corrección recomendarías y por qué? ¿Qué decisión ética has tenido que tomar al elegirla?

{{% /steps %}}

#### Lista de comprobación

- [ ] Etiqueta con sesgo histórico simulado.
- [ ] Modelo entrenado sin la variable sensible.
- [ ] Tabla de métricas de equidad por zona.
- [ ] Variable proxy identificada.
- [ ] Dos correcciones comparadas y recomendación razonada.

---

## Práctica 3.4 · Dilemas en BiciTuria

{{< practica num="3.4" tipo="Reto" duracion="1 h" nivel="2" ra="RA2: c" teo="3.6" entorno="Debate en grupo" entrega="informes/p3_4-dilema.md (uno por grupo)" >}}

{{< teoria "3.4" >}}

#### Objetivo

Analizar en grupo un dilema ético real de un proyecto de IA con el método de cinco pasos y proponer una solución argumentada.

#### Desarrollo

{{% steps %}}

1. **Grupos de cuatro.** Cada grupo recibe uno de estos dilemas:
   - **A · Cámaras contra el vandalismo.** Las bicis rotas cuestan 200 000 € al año. Una empresa ofrece cámaras con IA en las estaciones que detectan comportamientos sospechosos y avisan a la policía local.
   - **B · Precios dinámicos.** Un modelo podría subir el precio del viaje en hora punta y bajarlo en horas valle: más ingresos y mejor reparto, pero quien no puede cambiar de horario (porque trabaja a turnos fijos) pagará más.
   - **C · Reubicar estaciones.** El modelo de demanda recomienda trasladar 8 estaciones de la periferia, con poco uso, al centro, donde se quedan vacías. El uso total subiría un 12 %.
   - **D · Datos para la investigación.** Una universidad pide los viajes de los últimos cinco años para estudiar la movilidad y la contaminación. Los datos ayudarían a diseñar carriles bici.
2. **Aplicad el método** del apartado 6: hechos, personas afectadas (incluidas las que no tienen voz), valores en conflicto, al menos tres opciones y decisión.
3. **Lista de requisitos.** Comprobad vuestra decisión contra los siete requisitos de una IA fiable, uno por uno.
4. **Ley.** Indicad qué dicen el RGPD o el Reglamento de IA de vuestro caso, si dicen algo.
5. **Debate.** Cada grupo expone en 4 minutos; el resto hace de «abogado del diablo» con una objeción. Recoged la objeción más fuerte y vuestra respuesta en el informe.

{{% /steps %}}

#### Lista de comprobación

- [ ] Los cinco pasos del método completos.
- [ ] Tres opciones como mínimo, incluida una intermedia.
- [ ] Revisión con los siete requisitos.
- [ ] Referencia a la normativa aplicable.
- [ ] Objeción recibida y respuesta.

---

## Tarea del proyecto · Evaluación ética y legal

{{< practica etiqueta="Proyecto" num="UD03" tipo="Proyecto" duracion="0,5 h" nivel="2" ra="RA2: a, b, c" teo="3.2 3.3 3.4" entorno="Markdown" entrega="informes/evaluacion-etica.md" >}}

{{< teoria "3.P" >}}

Para cada una de las cinco preguntas de BiciTuria, completa en `informes/evaluacion-etica.md`:

| Pregunta | Nivel de riesgo (Reglamento IA) | Datos personales que usa | Base legal posible | Sesgos que podrían aparecer | Medidas |
|---|---|---|---|---|---|

Añade al final una **lista de comprobación ética** de diez puntos que el equipo debería revisar antes de poner en marcha cualquier modelo. La reutilizarás en los módulos de modelos y de explotación.
