---
title: "UD03 · Teoría"
weight: 1
bookToc: true
---

# UD03 · Ética, ley y sesgos

## Resumen del tema

Un sistema de IA puede equivocarse, discriminar, invadir la intimidad o tomar decisiones que nadie sabe explicar. Por eso el desarrollo de la IA tiene **límites legales** (sobre todo el {{< g "rgpd" "RGPD" >}} y el Reglamento europeo de IA) y **principios éticos** que no son un añadido final, sino **parte del proceso** desde el primer día. En esta unidad aprendes a identificar los riesgos, a aplicar la normativa, a detectar y medir **sesgos** y a razonar ante **dilemas** en los que no hay una respuesta perfecta.

{{< ra "RA2:a,b,c" >}}

> [!TIP]
> **Desde cero.** Si BiciTuria entrena un modelo para decidir a quién ofrecer un descuento con los datos de quién usó más el servicio el año pasado, y el año pasado había menos estaciones en los barrios con menos renta, el modelo aprenderá que esos barrios «usan menos» y les ofrecerá menos descuentos. Nadie ha programado esa discriminación: estaba en los datos. Eso es un **sesgo**.

### Objetivos de aprendizaje

- Identificar los principales riesgos legales y éticos de la IA.
- Aplicar los principios del RGPD al tratamiento de datos para IA.
- Clasificar un sistema según los niveles de riesgo del Reglamento europeo de IA.
- Reconocer sesgos de género, sociales, políticos y éticos y sus fuentes.
- Medir un sesgo con métricas sencillas de equidad.
- Analizar un dilema ético con un método y proponer una solución.

---

## 1. Los riesgos de la IA

| Riesgo | Qué puede pasar | Ejemplo |
|---|---|---|
| **Privacidad** | se recogen o deducen datos personales sin control | un modelo que adivina el domicilio y el trabajo de cada persona por sus viajes |
| **Discriminación** | trato peor a un grupo por género, origen, edad, discapacidad… | un filtro de currículos que penaliza a las mujeres |
| **Opacidad** | nadie sabe por qué el sistema decide lo que decide | denegar una ayuda sin poder explicar el motivo |
| **Errores y seguridad** | decisiones equivocadas con consecuencias físicas o económicas | un coche autónomo que no reconoce a un peatón |
| **Manipulación** | influir en decisiones de las personas sin que lo sepan | contenidos diseñados para enganchar o polarizar |
| **Desinformación** | contenidos falsos creíbles a gran escala | vídeos ultrafalsos (*deepfakes*) de personas reales |
| **Responsabilidad difusa** | cuando falla, nadie responde | ¿quien desarrolló el modelo, quien lo usa o quien lo vende? |
| **Impacto social y ambiental** | cambios en el empleo, consumo de energía y agua | entrenar un gran modelo consume tanta electricidad como cientos de hogares en un año |

Ningún riesgo es exclusivo de la IA, pero la IA los **multiplica**: decide a gran escala, muy rápido y a menudo sin que la persona afectada sepa que ha intervenido una máquina.

{{< practicas "3.1" >}}

## 2. Privacidad y protección de datos

Casi todos los proyectos de IA tratan **datos personales**: cualquier información sobre una persona identificada o identificable. Los viajes de BiciTuria lo son: con el origen y el destino de los viajes de las 8:00 se puede deducir dónde vive y dónde trabaja alguien.

En la Unión Europea los regula el **{{< g "rgpd" "RGPD" >}}** (Reglamento (UE) 2016/679), completado en España por la **Ley Orgánica 3/2018** (LOPDGDD). Sus principios (artículo 5) se traducen así en un proyecto de IA:

| Principio | Qué significa en un proyecto de IA |
|---|---|
| **Licitud, lealtad y transparencia** | tener una base legal (consentimiento, contrato, interés legítimo…) y explicar a las personas qué se hace con sus datos |
| **Limitación de la finalidad** | no usar para entrenar un modelo de marketing los datos recogidos para gestionar el abono, salvo que sea compatible |
| **Minimización** | usar solo los datos necesarios: ¿hace falta la fecha de nacimiento completa o basta el rango de edad? |
| **Exactitud** | datos correctos y actualizados (un modelo entrenado con datos erróneos decide mal) |
| **Limitación del plazo** | no guardar los datos más tiempo del necesario |
| **Integridad y confidencialidad** | seguridad: cifrado, control de accesos, registros |
| **Responsabilidad proactiva** | poder **demostrar** que se cumple: documentación, evaluaciones, registro de actividades |

Tres herramientas clave para la IA:

- **{{< g "seudonimizacion" "Seudonimización" >}}**: sustituir el nombre o el DNI por un código. Reduce el riesgo, pero **sigue siendo dato personal**, porque quien tiene la tabla de correspondencia puede reidentificar.
- **{{< g "anonimizacion" "Anonimización" >}}**: hacer imposible la reidentificación por medios razonables (agregar, generalizar, añadir ruido). Es más difícil de lo que parece: se ha demostrado que la fecha de nacimiento, el código postal y el género bastan para identificar a una gran mayoría de la población.
- **Evaluación de impacto (EIPD)**: análisis obligatorio antes de tratamientos de alto riesgo, como el uso de tecnologías nuevas para evaluar o perfilar personas a gran escala.

El **artículo 22** del RGPD da derecho a **no ser objeto de una decisión basada únicamente en un tratamiento automatizado** que produzca efectos jurídicos o afecte significativamente a la persona (por ejemplo, denegar un crédito), salvo excepciones y siempre con garantías: intervención humana, posibilidad de expresar su punto de vista e impugnar la decisión.

> [!NOTE]
> La **Agencia Española de Protección de Datos** (AEPD) publica guías específicas sobre IA y protección de datos. Son la referencia práctica en España.

{{< practicas "3.2" >}}

## 3. El Reglamento europeo de inteligencia artificial

El **{{< g "aiact" "Reglamento europeo de IA" >}}** (Reglamento (UE) 2024/1689) es la primera ley general sobre IA del mundo. No regula la tecnología en sí, sino sus **usos**, con un enfoque **basado en el riesgo**: cuanto más daño puede hacer un uso, más obligaciones.

{{< animacion titulo="La pirámide de riesgos del Reglamento europeo de IA" alto="300" >}}
nodos:
  - {id: p1, x: 320, y: 45, t: "Riesgo inaceptable: prohibido", forma: caja, w: 220, h: 44, c: 4}
  - {id: p2, x: 320, y: 105, t: "Alto riesgo: obligaciones estrictas", forma: caja, w: 330, h: 44, c: 3}
  - {id: p3, x: 320, y: 165, t: "Riesgo de transparencia: avisar", forma: caja, w: 440, h: 44, c: 1}
  - {id: p4, x: 320, y: 225, t: "Riesgo mínimo: sin obligaciones nuevas", forma: caja, w: 550, h: 44, c: 2}
  - {id: m, x: 320, y: 280, t: "", forma: texto, w: 600, h: 20}
pasos:
  - texto: "En la base, la gran mayoría de sistemas: **riesgo mínimo**. Filtros de *spam*, recomendadores de canciones, videojuegos o la previsión de demanda de BiciTuria. Sin obligaciones nuevas más allá de la alfabetización en IA."
    mostrar: [p4, m]
    cambiar: {m: "Ejemplo BiciTuria: prever cuántas bicis hacen falta"}
  - texto: "**Riesgo de transparencia**: hay que **avisar**. Un asistente conversacional debe decir que es una máquina; un contenido generado o manipulado (texto, imagen, vídeo ultrafalso) debe estar marcado como tal."
    mostrar: [p3]
    cambiar: {m: "Ejemplo BiciTuria: el asistente de la app avisa de que es una IA"}
    resaltar: [p3]
  - texto: "**Alto riesgo**: sistemas que afectan a derechos, salud o seguridad (anexo III: selección de personal, educación, crédito, servicios públicos esenciales, justicia…, y componentes de seguridad de productos). Gestión de riesgos, datos de calidad, documentación, registro, supervisión humana, precisión y ciberseguridad."
    mostrar: [p2]
    cambiar: {m: "Ejemplo BiciTuria: un sistema que puntúa a las candidatas a un puesto del taller"}
    resaltar: [p2]
  - texto: "**Prohibido** (artículo 5): puntuación social, manipulación que cause daño, explotar vulnerabilidades, reconocer emociones en el trabajo o en clase, categorizar por datos biométricos para deducir orientación política o sexual, identificación biométrica remota en tiempo real en espacios públicos salvo excepciones tasadas…"
    mostrar: [p1]
    cambiar: {m: "Ejemplo BiciTuria: dar menos bicis a quien tenga peor «puntuación ciudadana»"}
    resaltar: [p1]
{{< /animacion >}}

Además, los **modelos de IA de uso general** (los grandes modelos de lenguaje y de imagen) tienen obligaciones propias de documentación, respeto a los derechos de autor y, si tienen riesgo sistémico, evaluación y mitigación de riesgos.

**Quién es quién.** El Reglamento distingue al **proveedor** (quien desarrolla el sistema y lo comercializa con su nombre) del **responsable del despliegue** (quien lo usa en su actividad profesional). Si BiciTuria compra un sistema de selección de personal, el fabricante es el proveedor y BiciTuria, la responsable del despliegue: debe usarlo según sus instrucciones, asegurar supervisión humana, vigilar su funcionamiento e informar a las personas candidatas.

**Calendario.** El Reglamento entró en vigor el 1 de agosto de 2024 y se aplica por fases:

| Desde | Qué se aplica |
|---|---|
| 2 feb 2025 | prohibiciones y obligación de **alfabetización en IA** del personal |
| 2 ago 2025 | modelos de uso general, gobernanza y sanciones |
| 2 ago 2026 | obligaciones de **transparencia** (artículo 50) y resto del Reglamento |
| 2 dic 2027 | sistemas de **alto riesgo del anexo III** (aplazado desde 2026 por el paquete «Ómnibus digital») |
| 2 ago 2028 | alto riesgo integrado en **productos regulados** (anexo I) |

> [!WARNING]
> Las fechas de aplicación ya se han modificado una vez y pueden volver a cambiar. Antes de tomar una decisión real, comprueba el estado en la web de la [AESIA](https://aesia.digital.gob.es/), la autoridad española de supervisión, o en el [texto consolidado en EUR-Lex](https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX:32024R1689).

Las sanciones pueden llegar a **35 millones de euros o el 7 % de la facturación mundial** para las prácticas prohibidas.

{{< ilustra id="ud03-piramide" alt="Los cuatro niveles del Reglamento europeo. Arriba, riesgo inaceptable, prohibido. Riesgo alto, con requisitos estrictos. Transparencia, hay que avisar de que es una IA. Y riesgo mínimo, sin obligaciones nuevas." pie="Cuanto más daño puede hacer, más obligaciones." >}}

{{< practicas "3.3" >}}

## 4. Sesgos: de dónde vienen

Un **{{< g "sesgo" "sesgo" >}}** es un error **sistemático** que perjudica a un grupo. El currículo pide reconocer cuatro tipos:

| Tipo | Ejemplo |
|---|---|
| **De género** | un traductor que pasa «the nurse» a «la enfermera» y «the doctor» a «el médico»; un generador de imágenes que dibuja siempre hombres cuando se le pide «una persona programando» |
| **Social** (origen, edad, renta, discapacidad) | un sistema de reconocimiento facial que falla mucho más con personas de piel oscura; un modelo de crédito que penaliza ciertos códigos postales |
| **Político** | un asistente que responde de forma sistemáticamente más favorable a una ideología; un recomendador que encierra a cada persona en contenidos de su burbuja |
| **Ético** (valores de quien diseña) | decidir qué es un «buen cliente» o un «barrio problemático» incorpora juicios de valor que el modelo convierte en reglas |

Y pueden entrar en cualquier fase del proyecto:

```mermaid
flowchart LR
    A[Mundo<br/>sesgo histórico:<br/>la desigualdad ya existe] --> B[Datos<br/>sesgo de muestreo:<br/>faltan grupos]
    B --> C[Etiquetas<br/>sesgo de etiquetado:<br/>prejuicios de quien etiqueta]
    C --> D[Modelo<br/>sesgo de agregación:<br/>un modelo para todos]
    D --> E[Uso<br/>sesgo de despliegue:<br/>se usa para otra cosa]
    E -- realimentación --> A
```

La **realimentación** es la más traicionera: si un modelo decide poner menos estaciones donde hubo menos viajes, habrá aún menos viajes allí, y el año siguiente el modelo lo «confirmará».

Quitar la variable sensible (género, origen) **no basta**: otras variables pueden funcionar como **{{< g "proxy" "variables proxy" >}}**. El código postal puede revelar el origen o la renta; el nombre puede revelar el género; el horario de uso puede revelar si alguien cuida de niños pequeños.

> [!TIP]
> **Pregunta quién falta en los datos.** Si solo hay viajes de quien usa la app, el modelo no sabrá nada de quien no la tiene.

{{< practicas "3.4" >}}

## 5. Medir la equidad

Para saber si un sistema es justo hay que **medir**, por grupos. Supón un modelo que decide a quién ofrecer un descuento:

| Grupo | Personas | Reciben descuento | Tasa |
|---|--:|--:|--:|
| Barrios del centro | 1 000 | 420 | 42 % |
| Barrios periféricos | 800 | 168 | 21 % |

Métricas sencillas:

- **{{< g "paridad" "Paridad demográfica" >}}**: compara las tasas de decisión favorable. Aquí, 21 % frente a 42 %.
- **Impacto dispar** (cociente de tasas): 21 / 42 = **0,5**. Una regla práctica muy usada (la «regla de los cuatro quintos» de la selección de personal en Estados Unidos) considera preocupante un cociente menor que **0,8**.
- **Igualdad de oportunidades**: entre las personas que **sí deberían** recibir el descuento (según la realidad), ¿qué proporción lo recibe en cada grupo? Compara la tasa de verdaderos positivos.
- **Igualdad de errores**: compara las tasas de falsos positivos y falsos negativos por grupo.

```python
import pandas as pd
df = pd.DataFrame({"grupo": grupos, "decision": predicciones, "real": etiquetas})
tasas = df.groupby("grupo")["decision"].mean()
print(tasas, "impacto dispar:", tasas.min() / tasas.max())
tpr = df[df.real == 1].groupby("grupo")["decision"].mean()    # igualdad de oportunidades
```

> [!NOTE]
> Las métricas de equidad **no se pueden cumplir todas a la vez** salvo en casos triviales: está demostrado matemáticamente. Elegir cuál priorizar es una **decisión ética**, no técnica, y hay que documentarla y justificarla.

Para **reducir** un sesgo hay técnicas en las tres fases: **antes** (recoger datos más representativos, reponderar), **durante** (entrenar con restricciones de equidad) y **después** (ajustar umbrales por grupo, revisión humana de los casos dudosos). La {{< g "explicabilidad" "explicabilidad" >}} ayuda a encontrar las variables que causan el sesgo.

{{< ilustra id="ud03-equidad" alt="Dos barrios piden una ayuda y el modelo aprueba a 60 de cada 100 en el barrio A y a 30 de cada 100 en el B. La diferencia es de 30 puntos y la proporción, 0,5, no llega al 0,8 que se suele pedir." pie="30 entre 60 da 0,5: por debajo de 0,8 hay que investigar." >}}

{{< practicas "3.5" >}}

## 6. Dilemas éticos y cómo decidir

Un **dilema** es una situación en la que cualquier decisión sacrifica algo valioso. No hay respuesta perfecta, pero sí respuestas **mejor razonadas**. Las directrices europeas para una IA fiable (Grupo de Expertos de Alto Nivel, 2019) proponen siete requisitos que sirven de lista de comprobación:

| Requisito | Pregunta |
|---|---|
| Acción y supervisión humanas | ¿puede una persona entender, vigilar y corregir el sistema? |
| Solidez técnica y seguridad | ¿funciona bien también en casos raros?, ¿resiste ataques? |
| Privacidad y gestión de datos | ¿respeta el RGPD y la calidad de los datos? |
| Transparencia | ¿se sabe que es una IA y por qué decide lo que decide? |
| Diversidad, no discriminación y equidad | ¿trata igual a todos los grupos?, ¿es accesible? |
| Bienestar social y ambiental | ¿qué impacto tiene en la sociedad y el medio ambiente? |
| Rendición de cuentas | ¿quién responde si falla?, ¿se puede auditar? |

Un método en cinco pasos para analizar un dilema:

1. **Hechos**: ¿qué se quiere hacer, con qué datos y qué decide el sistema?
2. **Personas afectadas**: ¿a quién beneficia y a quién puede perjudicar?, ¿quién no tiene voz?
3. **Valores en conflicto**: eficiencia frente a equidad, seguridad frente a privacidad, autonomía frente a protección…
4. **Opciones**: al menos tres, incluida «no hacerlo» y alguna intermedia (con supervisión humana, solo para algunos casos, con consentimiento…).
5. **Decisión y medidas**: elige y justifica con los siete requisitos; añade medidas para reducir el daño y cómo se comprobará.

> [!CAUTION]
> «Es legal» no significa «es ético», y «el modelo lo dice» no es una justificación. La responsabilidad de una decisión tomada con ayuda de una IA es siempre de las personas que la diseñaron y la usan.

{{< practicas "3.6" >}}

## Autoevaluación

{{< quiz >}}
- q: "BiciTuria sustituye el DNI de cada persona por un código aleatorio y guarda la tabla de correspondencia en otro servidor. ¿Cómo quedan los datos?"
  options: ["Anonimizados: ya no son datos personales", "Seudonimizados: siguen siendo datos personales", "Cifrados: no les aplica el RGPD", "Públicos"]
  answer: 1
  explain: "Mientras exista la tabla, se puede reidentificar: es seudonimización y el RGPD sigue aplicándose."
- q: "Un sistema que analiza las expresiones faciales del alumnado en clase para medir su atención es, según el Reglamento europeo de IA…"
  options: ["De riesgo mínimo", "De transparencia", "De alto riesgo", "Una práctica prohibida"]
  answer: 3
  explain: "El reconocimiento de emociones en centros educativos y en el trabajo está prohibido por el artículo 5, salvo por motivos médicos o de seguridad."
- q: "¿Qué obligación tiene el asistente conversacional de la app de BiciTuria según el Reglamento de IA?"
  options: ["Ninguna", "Informar de que la persona está hablando con una IA", "Registrarse como sistema de alto riesgo", "Pedir permiso a la AESIA"]
  answer: 1
  explain: "Es una obligación de transparencia del artículo 50."
- q: "Se elimina la columna «género» del conjunto de datos, pero el modelo sigue discriminando a las mujeres. ¿Cuál es la explicación más probable?"
  options: ["Un error de programación", "Otras variables actúan como proxy del género", "El modelo es demasiado simple", "Faltan datos"]
  answer: 1
  explain: "Variables correlacionadas con el género (nombre, horarios, tipo de abono…) permiten al modelo reconstruirlo."
- q: "Un modelo concede descuentos al 30 % de un grupo y al 50 % de otro. ¿Cuál es el impacto dispar?"
  options: ["0,2", "0,6", "0,8", "1,67"]
  answer: 1
  explain: "30 / 50 = 0,6, por debajo del umbral orientativo de 0,8."
- q: "¿Qué afirmación sobre las métricas de equidad es correcta?"
  options: ["Basta con cumplir una para que el sistema sea justo", "En general no se pueden cumplir todas a la vez y elegir es una decisión ética", "Solo se aplican a sistemas de alto riesgo", "Las calcula automáticamente el RGPD"]
  answer: 1
  explain: "Existen resultados de imposibilidad: hay que priorizar y justificar la elección."
{{< /quiz >}}

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud03-etica-y-ley/ud03-juego/): quiz, parejas y caza de errores.
