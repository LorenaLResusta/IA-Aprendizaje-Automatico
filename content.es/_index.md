---
title: "Inteligencia artificial y aprendizaje automático"
weight: 1
bookToc: true
---

# Inteligencia artificial y aprendizaje automático

> [!NOTE]
> **Módulo común a dos cursos de especialización:** **Aprendizaje automático: gestión de datos y entrenamiento** ([RD 183/2026](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-5869)) y **Aprendizaje automático: instalación, despliegue y explotación de sistemas** ([RD 184/2026](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-5870)). Más abajo tienes [los tres cursos de especialización de IA](#los-cursos-de-especialización) y sus módulos.

Apuntes y prácticas del módulo **5144 · Inteligencia artificial y aprendizaje automático**, común a los dos cursos de especialización de grado superior de **Aprendizaje automático** (familia profesional Inteligencia Artificial y Data): *gestión de datos y entrenamiento* ([RD 183/2026](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-5869)) e *instalación, despliegue y explotación de sistemas* ([RD 184/2026](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-5870)). 45 horas, 5 ECTS. Curso **2026/27**.

Este es el módulo que da el mapa. Antes de limpiar datos, entrenar modelos o desplegar servicios, conviene saber **qué es y qué no es la inteligencia artificial**, de dónde viene, qué familias de técnicas existen, qué puede hacer hoy y qué no, y qué **límites legales y éticos** tiene. Aquí lo aprendes probando: programas un sistema experto, un controlador difuso, un clasificador de textos, una auditoría de sesgo y un algoritmo de cada tipo de aprendizaje, siempre con los datos de BiciTuria.

| Característica | Valor |
|---|---|
| **Duración** | **45 horas** · 18 h de teoría y 27 h de prácticas |
| **Resultados de aprendizaje** | 3 (RA1 a RA3). Consulta la [guía](/guia/ra-ce/) |
| **Acceso al curso** | Técnico Superior en ASIR, DAM o DAW |
| **Profesorado** | Informática o Sistemas y Aplicaciones Informáticas |
| **Lenguaje y herramientas** | Python 3.12 · uv · JupyterLab · scikit-learn · spaCy · Gymnasium |
| **Proyecto común** | [BiciTuria](/guia/proyecto/), un servicio ficticio de bicicleta compartida con datos sintéticos |

> [!NOTE]
> No hace falta saber nada de IA para empezar, pero sí programar: el curso da por sabido Python básico o, si vienes de DAM o DAW, Java o JavaScript con ganas de pasar a Python. El [entorno](/guia/entorno/) incluye un repaso exprés. El [portal de FP](https://lorenalresusta.github.io/FP/) reúne todas las asignaturas y cursos.

## El hilo del módulo

```mermaid
flowchart LR
    A[Sistemas inteligentes<br/>reglas, búsqueda<br/>y lógica difusa · UD01] --> B[Lenguaje natural<br/>tokens, TF-IDF<br/>y LLM · UD02]
    B --> C[Ética y ley<br/>RGPD, Reglamento IA<br/>y sesgos · UD03]
    C --> D[IA débil y fuerte<br/>ML frente a<br/>deep learning · UD04]
    D --> E[Tipos de aprendizaje<br/>supervisado, no supervisado,<br/>semi y refuerzo · UD05]
```

## Unidades didácticas

<div class="sad-cards">
  <div class="sad-card"><span class="sad-card-ra">RA1 · 10 h</span><h3>UD01 · Sistemas inteligentes</h3><p>Qué es un sistema inteligente, historia de la IA, búsqueda, sistemas basados en reglas, razonamiento impreciso (lógica difusa y probabilidad) y automatización de tareas.</p><div class="sad-card-links"><a href="ud01-sistemas-inteligentes/ud01-teoria/">Teoría</a> · <a href="ud01-sistemas-inteligentes/ud01-practicas/">Prácticas</a> · <a href="ud01-sistemas-inteligentes/ud01-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA1 · 7 h</span><h3>UD02 · Procesamiento del lenguaje natural</h3><p>Por qué el lenguaje es difícil para una máquina, tokens, lemas y entidades con spaCy, bolsa de palabras y TF-IDF, *embeddings*, modelos de lenguaje y sus límites.</p><div class="sad-card-links"><a href="ud02-lenguaje-natural/ud02-teoria/">Teoría</a> · <a href="ud02-lenguaje-natural/ud02-practicas/">Prácticas</a> · <a href="ud02-lenguaje-natural/ud02-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA2 · 9 h</span><h3>UD03 · Ética, ley y sesgos</h3><p>Riesgos de la IA, protección de datos (RGPD), Reglamento europeo de IA y sus niveles de riesgo, sesgos de género, sociales y políticos, cómo medirlos y dilemas éticos.</p><div class="sad-card-links"><a href="ud03-etica-y-ley/ud03-teoria/">Teoría</a> · <a href="ud03-etica-y-ley/ud03-practicas/">Prácticas</a> · <a href="ud03-etica-y-ley/ud03-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA3 · 8 h</span><h3>UD04 · IA débil, IA fuerte y aprendizaje automático</h3><p>IA estrecha y general, el test de Turing y la habitación china, qué puede hacer hoy la IA, el aprendizaje automático dentro de la IA y su diferencia con el aprendizaje profundo.</p><div class="sad-card-links"><a href="ud04-ia-debil-y-fuerte/ud04-teoria/">Teoría</a> · <a href="ud04-ia-debil-y-fuerte/ud04-practicas/">Prácticas</a> · <a href="ud04-ia-debil-y-fuerte/ud04-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">RA3 · 11 h</span><h3>UD05 · Técnicas y tipos de aprendizaje</h3><p>Fases de un proyecto de aprendizaje automático, aprendizaje supervisado, no supervisado, semisupervisado y por refuerzo, sus algoritmos más usados y las herramientas del ecosistema Python.</p><div class="sad-card-links"><a href="ud05-tipos-de-aprendizaje/ud05-teoria/">Teoría</a> · <a href="ud05-tipos-de-aprendizaje/ud05-practicas/">Prácticas</a> · <a href="ud05-tipos-de-aprendizaje/ud05-juego/">Juego</a></div></div>
</div>

## Tu progreso

Cada unidad tiene un **juego** con tres retos: quiz, parejas y caza de errores. Complétalos para ganar su medalla y subir de nivel. Las marcas se guardan solo en este navegador.

{{< progreso >}}

## Relación entre unidades y resultados de aprendizaje

| Unidad | RA1 | RA2 | RA3 | Horas |
|---|:-:|:-:|:-:|--:|
| UD01 · Sistemas inteligentes | ● |  |  | 10 |
| UD02 · Procesamiento del lenguaje natural | ● |  |  | 7 |
| UD03 · Ética, ley y sesgos |  | ● |  | 9 |
| UD04 · IA débil, IA fuerte y aprendizaje automático |  |  | ● | 8 |
| UD05 · Técnicas y tipos de aprendizaje |  |  | ● | 11 |

## Los cursos de especialización

Este módulo es la puerta de entrada de los **dos** cursos de especialización de Aprendizaje automático. Lo que aquí se presenta por encima (fuentes de datos, limpieza, modelos, despliegue, servicios) se estudia a fondo en el resto de módulos:

Hay **tres cursos de especialización** relacionados con la inteligencia artificial. Son títulos distintos, cada uno con su real decreto, y se pueden cursar por separado. Este sitio forma parte de una serie de apuntes que cubre **solo los módulos que imparte el profesorado de Informática**.

| Curso de especialización | Real decreto | Familia profesional | Horas | ¿Incluye este módulo? |
|---|---|---|--:|:-:|
| Aprendizaje automático: gestión de datos y entrenamiento | [RD 183/2026](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-5869) | Inteligencia Artificial y Data | 800 | **Sí** |
| Aprendizaje automático: instalación, despliegue y explotación de sistemas | [RD 184/2026](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-5870) | Inteligencia Artificial y Data | 540 | **Sí** |
| Inteligencia artificial y big data | [RD 279/2021](https://www.boe.es/buscar/act.php?id=BOE-A-2021-7686) | Informática y Comunicaciones | 600 | No |

Las horas son las del real decreto, con la formación en empresa incluida.

### Aprendizaje automático: gestión de datos y entrenamiento

[RD 183/2026](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-5869), 800 h en total.

| Código | Módulo | Horas | Apuntes |
|---|---|--:|---|
| 5144 | Inteligencia artificial y aprendizaje automático | 45 | **estás aquí** |
| 5104 | Extracción, transformación y carga de datos desde fuentes múltiples | 115 | [abrir](https://lorenalresusta.github.io/ETL-Datos/) |
| 5109 | Depuración, limpieza y clasificación de datos | 75 | [abrir](https://lorenalresusta.github.io/Depuracion-Datos/) |
| 5134 | Diseño y evaluación de modelos basados en aprendizaje automático | 75 | [abrir](https://lorenalresusta.github.io/Modelos-AA/) |
| 5149 | Desarrollo de componentes software para sistemas de aprendizaje automático | 90 | [abrir](https://lorenalresusta.github.io/Componentes-AA/) |

### Aprendizaje automático: instalación, despliegue y explotación de sistemas

[RD 184/2026](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-5870), 540 h en total.

| Código | Módulo | Horas | Apuntes |
|---|---|--:|---|
| 5144 | Inteligencia artificial y aprendizaje automático | 45 | **estás aquí** |
| 5170 | Instalación y mantenimiento de sistemas de aprendizaje automático | 65 | sin apuntes (Sistemas y Aplicaciones Informáticas) |
| 5171 | Despliegue de sistemas de aprendizaje automático | 70 | sin apuntes (Sistemas y Aplicaciones Informáticas) |
| 5172 | Explotación de servicios de procesamiento y analítica de datos | 90 | [abrir](https://lorenalresusta.github.io/Analitica-Datos/) |

### Inteligencia artificial y big data

[RD 279/2021](https://www.boe.es/buscar/act.php?id=BOE-A-2021-7686), 600 h en total (en la Comunitat Valenciana, el Decreto 95/2026 amplía los módulos a 90, 90, 210, 90 y 120 horas).

| Código | Módulo | Horas | Apuntes |
|---|---|--:|---|
| 5071 | Modelos de inteligencia artificial | 40 | [abrir](https://lorenalresusta.github.io/Modelos-IA/) |
| 5072 | Sistemas de aprendizaje automático | 50 | [abrir](https://lorenalresusta.github.io/Sistemas-AA/) |
| 5073 | Programación de inteligencia artificial | 110 | [abrir](https://lorenalresusta.github.io/Programacion-IA/) |
| 5074 | Sistemas de big data | 55 | sin apuntes (Sistemas y Aplicaciones Informáticas) |
| 5075 | Big data aplicado | 75 | sin apuntes (Sistemas y Aplicaciones Informáticas) |

