---
series: [maestrias-ia]
title: "Crítica a las maestrías de IA en instituciones públicas"
title_en: "Master's Programs to Study Artificial Intelligence (3)"
date: 2026-12-04
draft: true
tags: [maestría, posgrado, inteligencia artificial]
author: Ivan Vladimir Meza Ruiz
language: es
license: ccbysa
---

<script
src="https://cdnjs.cloudflare.com/ajax/libs/tablesort/5.2.1/tablesort.min.js"
crossorigin="anonymous" referrerpolicy="no-referrer"></script>
<script
src="https://cdnjs.cloudflare.com/ajax/libs/tablesort/5.2.1/sorts/tablesort.monthname.min.js"
crossorigin="anonymous" referrerpolicy="no-referrer"></script>
<script
src="https://cdnjs.cloudflare.com/ajax/libs/tablesort/5.2.1/sorts/tablesort.number.min.js"
crossorigin="anonymous" referrerpolicy="no-referrer"></script>


<br/>

Como sabemos, la IA está de moda :-) Las buenas noticias son que, en los últimos años, se ha consolidado una oferta de maestrías en instituciones públicas en México. A diferencia de hace <a href='{{< ref "convocatorias_maestrias_ia2" >}}'>un año</a> que resaltaba que un posgrado orientado a IA se podía hacer en <a href="#maestrías-generales-que-tienen-salidas-en-ia">un programa más general (ver tabla)</a>, ahora a finales de 2026 existen ya varios posgrados con una orientación <a href="#maestrías-de-inteligencia-artificial">más específica (ver tabla)</a>.

Algo que no ha cambiado en este último año es que me siguen preguntando _¿Cúal es la mejor maestría de IA en México?_ Como mencioné el <a href='{{< ref "convocatorias_maestrias_ia2" >}}'>año</a> pasado hay varios factores que determinan una buena experiencia en el posgrado, uno de ellos es si el programa está especializada o no en _IA_, con esto en mente este año podemos ver las diferencias entre programas generales y específicos.

## Programas de IA específicos vs generales

Para comparar estos dos enfoques, me puse a revisar los programas y, en particular, los cursos; esta tarea quedó codificada en la columna de curso de las tablas de maestría que se encuentran al final (ver <a href="#maestrías-de-inteligencia-artificial">específicas</a> y <a href="#maestrías-generales-que-tienen-salidas-en-ia">generales</a>). La metodología que seguí consistió en codificar ciertos cursos, el semestre en que se imparten y si son optativos o no. Para lograr esto, clasifiqué los cursos mencionados en los programas en cuatro categorías:

* *Cursos básicos* son aquellos que deberían estar presentes en una especialización moderna de IA: <strong>IA</strong> Inteligencia Artificial, <strong>ML</strong> Aprendizaje Automático, <strong>DL</strong> Aprendizaje Profundo, 
* *Cursos especializados* son aquellos en un área de especialización como lenguaje o visión:  <strong>VC</strong> Visión Computacional, <strong>PLN</strong> Procesamiento de Lenguaje Natural, <strong>R</strong> Robótica, <strong>IR</strong> Recuperación de Información, <strong>REC</strong> Sistemas de Recomendación, <strong>BI</strong> Inteligencia de Negocios
* *Cursos avanzados* son aquellos que requieren conocimientos complejos a desarrollar en el programa: <strong>RL</strong> Aprendizaje por Refuerzo, <strong>IAGen</strong> IA Generativa,<strong>GML</strong> Aprendizaje Automático en Grafos, <strong>GDL</strong> Aprendizaje Profundo Geométrico, <strong>E</strong> Energía, <strong>IoT</strong> Internet de las Cosas.
* *Cursos transversales* son aquellos cuya base trasciende el conocimiento de las áreas STEM: Ética, IA y sociedad, Marco legal y regulación, Propiedad intelectual, IA en educación y Responsabilidad social y desarrollo sostenible.

### Limitaciones de análisis

El haberme fijado solamente en esos cursos y categorías sesga el análisis y, por lo tanto, limita las conclusiones de las siguientes formas:

1. Los programas generalmente son documentos no actualizados que no mencionan muchos cursos, ya que los programas cuentan con mecanismos que hacen más flexible la oferta: temas selectos y optativas; este análisis es ciego a esos mecanismos.
2. Otras orientaciones de IA no se reflejan bien en esta categorización, por ejemplo, el cómputo evolutivo o una orientación de MBA. 

Por estas limitaciones, la recomendación es estudiar a fondo los programas, buscar platicar con personas que hayan cursado las maestrías recientemente o hacer preguntas sobre los cursos a través de los correos de contacto oficiales.


### Observaciones críticas cualitativas

Después de ver más de 50 programas, me quedo con esta impresión:

1. Los programas son teóricos en el sentido de que no abordan temas prácticos industriales como: recolección de datos, despliegue de modelos, consolidación de fuentes de datos, esquemas organizacionales, etc. 
2. Los programas son aplicados en el sentido de que buscan generar un impacto mediante la aplicación de métodos en áreas específicas.
3. Los nuevos programas incorporan transversalidad fuera de STEM, pero no abordan la interdisciplinariedad.


## Análisis cuantitativo

Para tener una idea general de la oferta, comparo los programas que llevan «Inteligencia Artificial» en el nombre con el resto de programas afines. Las gráficas se construyen a partir de las tablas que aparecen al final, en particular de la columna <em>Cursos</em>, por lo que heredan sus limitaciones.

<script src="https://cdn.jsdelivr.net/npm/vega@5"></script>
<script src="https://cdn.jsdelivr.net/npm/vega-lite@5"></script>
<script src="https://cdn.jsdelivr.net/npm/vega-embed@6"></script>

### ¿Qué temas se ofrecen?

Los programas con IA en el nombre incluyen con mayor frecuencia cursos de Aprendizaje Automático (80% contra 56%) y, sobre todo, de Visión Computacional (60% contra 26%). Temas más recientes, como IA Generativa, sólo aparecen en este grupo.

<div id="vis-temas" style="width:100%"></div>
<script>vegaEmbed("#vis-temas", {"config": {"view": {"continuousWidth": 300, "continuousHeight": 300}}, "data": {"name": "data-73c421a6fdb1e6eda2055857336e9ea2"}, "mark": {"type": "bar"}, "encoding": {"color": {"field": "grupo", "title": "Grupo", "type": "nominal"}, "tooltip": [{"field": "grupo", "type": "nominal"}, {"field": "tema", "type": "nominal"}, {"field": "programas", "type": "quantitative"}, {"field": "pct", "format": ".0%", "type": "quantitative"}], "x": {"axis": {"format": "%"}, "field": "pct", "title": "% de programas", "type": "quantitative"}, "y": {"field": "tema", "sort": "-x", "title": null, "type": "nominal"}, "yOffset": {"field": "grupo", "type": "nominal"}}, "title": "Temas ofrecidos por grupo", "width": "container", "$schema": "https://vega.github.io/schema/vega-lite/v6.4.1.json", "datasets": {"data-73c421a6fdb1e6eda2055857336e9ea2": [{"grupo": "Afín", "tema": "Aprendizaje Automático", "programas": 19, "n": 34, "pct": 0.5588235294117647}, {"grupo": "Afín", "tema": "Aprendizaje Automático en Grafos", "programas": 1, "n": 34, "pct": 0.029411764705882353}, {"grupo": "Afín", "tema": "Aprendizaje Profundo", "programas": 16, "n": 34, "pct": 0.47058823529411764}, {"grupo": "Afín", "tema": "Aprendizaje por Refuerzo", "programas": 1, "n": 34, "pct": 0.029411764705882353}, {"grupo": "Afín", "tema": "Inteligencia Artificial", "programas": 14, "n": 34, "pct": 0.4117647058823529}, {"grupo": "Afín", "tema": "Inteligencia de Negocios", "programas": 1, "n": 34, "pct": 0.029411764705882353}, {"grupo": "Afín", "tema": "Procesamiento de Lenguaje Natural", "programas": 12, "n": 34, "pct": 0.35294117647058826}, {"grupo": "Afín", "tema": "Recuperación de Información", "programas": 2, "n": 34, "pct": 0.058823529411764705}, {"grupo": "Afín", "tema": "Robótica", "programas": 7, "n": 34, "pct": 0.20588235294117646}, {"grupo": "Afín", "tema": "Visión Computacional", "programas": 9, "n": 34, "pct": 0.2647058823529412}, {"grupo": "IA en el nombre", "tema": "Aprendizaje Automático", "programas": 12, "n": 15, "pct": 0.8}, {"grupo": "IA en el nombre", "tema": "Aprendizaje Profundo", "programas": 8, "n": 15, "pct": 0.5333333333333333}, {"grupo": "IA en el nombre", "tema": "Aprendizaje Profundo Geométrico", "programas": 1, "n": 15, "pct": 0.06666666666666667}, {"grupo": "IA en el nombre", "tema": "Aprendizaje por Refuerzo", "programas": 1, "n": 15, "pct": 0.06666666666666667}, {"grupo": "IA en el nombre", "tema": "Energía", "programas": 1, "n": 15, "pct": 0.06666666666666667}, {"grupo": "IA en el nombre", "tema": "IA Generativa", "programas": 2, "n": 15, "pct": 0.13333333333333333}, {"grupo": "IA en el nombre", "tema": "Inteligencia Artificial", "programas": 9, "n": 15, "pct": 0.6}, {"grupo": "IA en el nombre", "tema": "Internet de las Cosas", "programas": 1, "n": 15, "pct": 0.06666666666666667}, {"grupo": "IA en el nombre", "tema": "Procesamiento de Lenguaje Natural", "programas": 7, "n": 15, "pct": 0.4666666666666667}, {"grupo": "IA en el nombre", "tema": "Propiedad Intelectual", "programas": 1, "n": 15, "pct": 0.06666666666666667}, {"grupo": "IA en el nombre", "tema": "Robótica", "programas": 5, "n": 15, "pct": 0.3333333333333333}, {"grupo": "IA en el nombre", "tema": "Sistemas de Recomendación", "programas": 1, "n": 15, "pct": 0.06666666666666667}, {"grupo": "IA en el nombre", "tema": "Visión Computacional", "programas": 9, "n": 15, "pct": 0.6}]}}, {"actions": false});</script>

### ¿Qué tan pronto se llega a la IA?

En los programas con IA en el nombre, el primer curso de IA, Aprendizaje Automático o Aprendizaje Profundo suele estar en el primer semestre; en los programas afines, en el segundo. No todos los programas indican el semestre, por lo que algunos no aparecen en esta gráfica.

<div id="vis-acceso-temprano" style="width:100%"></div>
<script>vegaEmbed("#vis-acceso-temprano", {"config": {"view": {"continuousWidth": 300, "continuousHeight": 300}}, "data": {"name": "data-fb386fb68b6a8046d8c7d8b42bce1807"}, "mark": {"type": "bar"}, "encoding": {"color": {"field": "grupo", "title": "Grupo", "type": "nominal"}, "tooltip": [{"field": "grupo", "type": "nominal"}, {"field": "semestre", "type": "quantitative"}, {"aggregate": "count", "type": "quantitative"}], "x": {"field": "semestre", "title": "Primer semestre con IA/ML/DL", "type": "ordinal"}, "xOffset": {"field": "grupo", "type": "nominal"}, "y": {"aggregate": "count", "title": "Programas", "type": "quantitative"}}, "title": "Acceso temprano a IA", "width": "container", "$schema": "https://vega.github.io/schema/vega-lite/v6.4.1.json", "datasets": {"data-fb386fb68b6a8046d8c7d8b42bce1807": [{"idx": 0, "grupo": "IA en el nombre", "semestre": 1.0}, {"idx": 1, "grupo": "IA en el nombre", "semestre": 1.0}, {"idx": 2, "grupo": "IA en el nombre", "semestre": 2.0}, {"idx": 3, "grupo": "IA en el nombre", "semestre": 1.0}, {"idx": 4, "grupo": "IA en el nombre", "semestre": 1.0}, {"idx": 6, "grupo": "IA en el nombre", "semestre": 1.0}, {"idx": 8, "grupo": "IA en el nombre", "semestre": 1.0}, {"idx": 9, "grupo": "IA en el nombre", "semestre": 1.0}, {"idx": 11, "grupo": "IA en el nombre", "semestre": 1.0}, {"idx": 12, "grupo": "IA en el nombre", "semestre": 4.0}, {"idx": 13, "grupo": "IA en el nombre", "semestre": 1.0}, {"idx": 14, "grupo": "IA en el nombre", "semestre": 2.0}, {"idx": 15, "grupo": "Afín", "semestre": 2.0}, {"idx": 16, "grupo": "Afín", "semestre": 3.0}, {"idx": 19, "grupo": "Afín", "semestre": 2.0}, {"idx": 20, "grupo": "Afín", "semestre": 2.0}, {"idx": 21, "grupo": "Afín", "semestre": 2.0}, {"idx": 22, "grupo": "Afín", "semestre": 2.0}, {"idx": 23, "grupo": "Afín", "semestre": 3.0}, {"idx": 24, "grupo": "Afín", "semestre": 2.0}, {"idx": 25, "grupo": "Afín", "semestre": 1.0}, {"idx": 26, "grupo": "Afín", "semestre": 1.0}, {"idx": 28, "grupo": "Afín", "semestre": 1.0}, {"idx": 30, "grupo": "Afín", "semestre": 2.0}, {"idx": 31, "grupo": "Afín", "semestre": 1.0}, {"idx": 32, "grupo": "Afín", "semestre": 1.0}, {"idx": 33, "grupo": "Afín", "semestre": 2.0}, {"idx": 34, "grupo": "Afín", "semestre": 2.0}, {"idx": 35, "grupo": "Afín", "semestre": 2.0}, {"idx": 40, "grupo": "Afín", "semestre": 1.0}, {"idx": 45, "grupo": "Afín", "semestre": 2.0}, {"idx": 46, "grupo": "Afín", "semestre": 1.0}, {"idx": 47, "grupo": "Afín", "semestre": 1.0}, {"idx": 48, "grupo": "Afín", "semestre": 1.0}]}}, {"actions": false});</script>

### Cursos obligatorios y optativos

En los programas afines la mayoría de los cursos de IA son optativos (61%), mientras que en los programas con IA en el nombre la mayoría son obligatorios (59%).

<div id="vis-optativas" style="width:100%"></div>
<script>vegaEmbed("#vis-optativas", {"config": {"view": {"continuousWidth": 300, "continuousHeight": 300}}, "data": {"name": "data-e9ecec1227005abb64b170839f013b73"}, "mark": {"type": "bar"}, "encoding": {"color": {"field": "tipo", "title": null, "type": "nominal"}, "tooltip": [{"field": "grupo", "type": "nominal"}, {"field": "tipo", "type": "nominal"}, {"aggregate": "count", "type": "quantitative"}], "x": {"aggregate": "count", "axis": {"format": "%"}, "stack": "normalize", "title": "% de cursos", "type": "quantitative"}, "y": {"field": "grupo", "title": null, "type": "nominal"}}, "title": "Cursos de IA obligatorios vs optativos", "width": "container", "$schema": "https://vega.github.io/schema/vega-lite/v6.4.1.json", "datasets": {"data-e9ecec1227005abb64b170839f013b73": [{"idx": 0, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "DL", "tema": "Aprendizaje Profundo", "semestre": 1.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 0, "grupo": "IA en el nombre", "nivel": "Especializados", "sigla": "VC", "tema": "Visión Computacional", "semestre": 1.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 0, "grupo": "IA en el nombre", "nivel": "Especializados", "sigla": "PLN", "tema": "Procesamiento de Lenguaje Natural", "semestre": 1.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 0, "grupo": "IA en el nombre", "nivel": "Especializados", "sigla": "R", "tema": "Robótica", "semestre": 1.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 0, "grupo": "IA en el nombre", "nivel": "Avanzados", "sigla": "GDL", "tema": "Aprendizaje Profundo Geométrico", "semestre": 1.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 0, "grupo": "IA en el nombre", "nivel": "Transversales", "sigla": "PI", "tema": "Propiedad Intelectual", "semestre": null, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 1, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 1.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 1, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "DL", "tema": "Aprendizaje Profundo", "semestre": 1.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 1, "grupo": "IA en el nombre", "nivel": "Especializados", "sigla": "PLN", "tema": "Procesamiento de Lenguaje Natural", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 1, "grupo": "IA en el nombre", "nivel": "Especializados", "sigla": "VC", "tema": "Visión Computacional", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 1, "grupo": "IA en el nombre", "nivel": "Avanzados", "sigla": "RL", "tema": "Aprendizaje por Refuerzo", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 2, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 2, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "DL", "tema": "Aprendizaje Profundo", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 2, "grupo": "IA en el nombre", "nivel": "Especializados", "sigla": "R", "tema": "Robótica", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 2, "grupo": "IA en el nombre", "nivel": "Especializados", "sigla": "VC", "tema": "Visión Computacional", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 3, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 1.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 3, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "IA", "tema": "Inteligencia Artificial", "semestre": 1.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 3, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "DL", "tema": "Aprendizaje Profundo", "semestre": 2.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 4, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 1.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 4, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "DL", "tema": "Aprendizaje Profundo", "semestre": 2.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 5, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "IA", "tema": "Inteligencia Artificial", "semestre": 1.0, "optativa": false, "no_semestre": true, "tipo": "Obligatoria"}, {"idx": 5, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 2.0, "optativa": false, "no_semestre": true, "tipo": "Obligatoria"}, {"idx": 5, "grupo": "IA en el nombre", "nivel": "Especializados", "sigla": "PLN", "tema": "Procesamiento de Lenguaje Natural", "semestre": 3.0, "optativa": false, "no_semestre": true, "tipo": "Obligatoria"}, {"idx": 5, "grupo": "IA en el nombre", "nivel": "Especializados", "sigla": "VC", "tema": "Visión Computacional", "semestre": 4.0, "optativa": true, "no_semestre": true, "tipo": "Optativa"}, {"idx": 5, "grupo": "IA en el nombre", "nivel": "Avanzados", "sigla": "IAGen", "tema": "IA Generativa", "semestre": 3.0, "optativa": false, "no_semestre": true, "tipo": "Obligatoria"}, {"idx": 6, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "IA", "tema": "Inteligencia Artificial", "semestre": 1.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 6, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 1.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 6, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "DL", "tema": "Aprendizaje Profundo", "semestre": 2.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 6, "grupo": "IA en el nombre", "nivel": "Especializados", "sigla": "PLN", "tema": "Procesamiento de Lenguaje Natural", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 6, "grupo": "IA en el nombre", "nivel": "Especializados", "sigla": "VC", "tema": "Visión Computacional", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 7, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "IA", "tema": "Inteligencia Artificial", "semestre": 1.0, "optativa": false, "no_semestre": true, "tipo": "Obligatoria"}, {"idx": 7, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 2.0, "optativa": false, "no_semestre": true, "tipo": "Obligatoria"}, {"idx": 7, "grupo": "IA en el nombre", "nivel": "Especializados", "sigla": "PLN", "tema": "Procesamiento de Lenguaje Natural", "semestre": 3.0, "optativa": false, "no_semestre": true, "tipo": "Obligatoria"}, {"idx": 7, "grupo": "IA en el nombre", "nivel": "Especializados", "sigla": "VC", "tema": "Visión Computacional", "semestre": 5.0, "optativa": false, "no_semestre": true, "tipo": "Obligatoria"}, {"idx": 7, "grupo": "IA en el nombre", "nivel": "Avanzados", "sigla": "IAGen", "tema": "IA Generativa", "semestre": 3.0, "optativa": false, "no_semestre": true, "tipo": "Obligatoria"}, {"idx": 8, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "IA", "tema": "Inteligencia Artificial", "semestre": 1.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 8, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 2.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 8, "grupo": "IA en el nombre", "nivel": "Especializados", "sigla": "R", "tema": "Robótica", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 9, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "IA", "tema": "Inteligencia Artificial", "semestre": 1.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 10, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "IA", "tema": "Inteligencia Artificial", "semestre": 1.0, "optativa": false, "no_semestre": true, "tipo": "Obligatoria"}, {"idx": 10, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 1.0, "optativa": false, "no_semestre": true, "tipo": "Obligatoria"}, {"idx": 11, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "IA", "tema": "Inteligencia Artificial", "semestre": 1.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 11, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 1.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 11, "grupo": "IA en el nombre", "nivel": "Especializados", "sigla": "PLN", "tema": "Procesamiento de Lenguaje Natural", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 11, "grupo": "IA en el nombre", "nivel": "Especializados", "sigla": "VC", "tema": "Visión Computacional", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 11, "grupo": "IA en el nombre", "nivel": "Avanzados", "sigla": "IoT", "tema": "Internet de las Cosas", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 11, "grupo": "IA en el nombre", "nivel": "Avanzados", "sigla": "E", "tema": "Energía", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 12, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "DL", "tema": "Aprendizaje Profundo", "semestre": 4.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 12, "grupo": "IA en el nombre", "nivel": "Especializados", "sigla": "PLN", "tema": "Procesamiento de Lenguaje Natural", "semestre": 2.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 12, "grupo": "IA en el nombre", "nivel": "Especializados", "sigla": "REC", "tema": "Sistemas de Recomendación", "semestre": 2.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 13, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "IA", "tema": "Inteligencia Artificial", "semestre": 1.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 13, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 2.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 13, "grupo": "IA en el nombre", "nivel": "Especializados", "sigla": "R", "tema": "Robótica", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 13, "grupo": "IA en el nombre", "nivel": "Especializados", "sigla": "VC", "tema": "Visión Computacional", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 14, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 2.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 14, "grupo": "IA en el nombre", "nivel": "Básicos", "sigla": "DL", "tema": "Aprendizaje Profundo", "semestre": 2.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 14, "grupo": "IA en el nombre", "nivel": "Especializados", "sigla": "R", "tema": "Robótica", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 14, "grupo": "IA en el nombre", "nivel": "Especializados", "sigla": "VC", "tema": "Visión Computacional", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 15, "grupo": "Afín", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 15, "grupo": "Afín", "nivel": "Básicos", "sigla": "DL", "tema": "Aprendizaje Profundo", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 16, "grupo": "Afín", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 3.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 16, "grupo": "Afín", "nivel": "Básicos", "sigla": "DL", "tema": "Aprendizaje Profundo", "semestre": 3.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 17, "grupo": "Afín", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 2.0, "optativa": false, "no_semestre": true, "tipo": "Obligatoria"}, {"idx": 17, "grupo": "Afín", "nivel": "Básicos", "sigla": "DL", "tema": "Aprendizaje Profundo", "semestre": 3.0, "optativa": true, "no_semestre": true, "tipo": "Optativa"}, {"idx": 18, "grupo": "Afín", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 2.0, "optativa": false, "no_semestre": true, "tipo": "Obligatoria"}, {"idx": 19, "grupo": "Afín", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 2.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 19, "grupo": "Afín", "nivel": "Básicos", "sigla": "DL", "tema": "Aprendizaje Profundo", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 19, "grupo": "Afín", "nivel": "Especializados", "sigla": "PLN", "tema": "Procesamiento de Lenguaje Natural", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 19, "grupo": "Afín", "nivel": "Especializados", "sigla": "BI", "tema": "Inteligencia de Negocios", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 20, "grupo": "Afín", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 2.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 21, "grupo": "Afín", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 2.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 21, "grupo": "Afín", "nivel": "Especializados", "sigla": "PLN", "tema": "Procesamiento de Lenguaje Natural", "semestre": 3.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 22, "grupo": "Afín", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 2.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 22, "grupo": "Afín", "nivel": "Especializados", "sigla": "PLN", "tema": "Procesamiento de Lenguaje Natural", "semestre": 3.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 23, "grupo": "Afín", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 3.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 24, "grupo": "Afín", "nivel": "Básicos", "sigla": "IA", "tema": "Inteligencia Artificial", "semestre": 2.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 25, "grupo": "Afín", "nivel": "Básicos", "sigla": "IA", "tema": "Inteligencia Artificial", "semestre": 1.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 25, "grupo": "Afín", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 25, "grupo": "Afín", "nivel": "Básicos", "sigla": "DL", "tema": "Aprendizaje Profundo", "semestre": 3.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 26, "grupo": "Afín", "nivel": "Básicos", "sigla": "IA", "tema": "Inteligencia Artificial", "semestre": 1.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 26, "grupo": "Afín", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 26, "grupo": "Afín", "nivel": "Básicos", "sigla": "DL", "tema": "Aprendizaje Profundo", "semestre": 3.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 28, "grupo": "Afín", "nivel": "Básicos", "sigla": "IA", "tema": "Inteligencia Artificial", "semestre": 1.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 28, "grupo": "Afín", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 28, "grupo": "Afín", "nivel": "Básicos", "sigla": "DL", "tema": "Aprendizaje Profundo", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 28, "grupo": "Afín", "nivel": "Especializados", "sigla": "VC", "tema": "Visión Computacional", "semestre": 1.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 29, "grupo": "Afín", "nivel": "Básicos", "sigla": "IA", "tema": "Inteligencia Artificial", "semestre": 2.0, "optativa": false, "no_semestre": true, "tipo": "Obligatoria"}, {"idx": 29, "grupo": "Afín", "nivel": "Especializados", "sigla": "PLN", "tema": "Procesamiento de Lenguaje Natural", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 29, "grupo": "Afín", "nivel": "Especializados", "sigla": "VC", "tema": "Visión Computacional", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 30, "grupo": "Afín", "nivel": "Básicos", "sigla": "IA", "tema": "Inteligencia Artificial", "semestre": 2.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 30, "grupo": "Afín", "nivel": "Especializados", "sigla": "PLN", "tema": "Procesamiento de Lenguaje Natural", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 31, "grupo": "Afín", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 1.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 31, "grupo": "Afín", "nivel": "Básicos", "sigla": "DL", "tema": "Aprendizaje Profundo", "semestre": 1.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 31, "grupo": "Afín", "nivel": "Básicos", "sigla": "IA", "tema": "Inteligencia Artificial", "semestre": 1.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 31, "grupo": "Afín", "nivel": "Especializados", "sigla": "IR", "tema": "Recuperación de Información", "semestre": 1.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 31, "grupo": "Afín", "nivel": "Especializados", "sigla": "R", "tema": "Robótica", "semestre": 1.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 31, "grupo": "Afín", "nivel": "Especializados", "sigla": "VC", "tema": "Visión Computacional", "semestre": 1.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 32, "grupo": "Afín", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 1.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 32, "grupo": "Afín", "nivel": "Básicos", "sigla": "DL", "tema": "Aprendizaje Profundo", "semestre": 1.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 32, "grupo": "Afín", "nivel": "Especializados", "sigla": "R", "tema": "Robótica", "semestre": 1.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 32, "grupo": "Afín", "nivel": "Especializados", "sigla": "PLN", "tema": "Procesamiento de Lenguaje Natural", "semestre": 1.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 32, "grupo": "Afín", "nivel": "Especializados", "sigla": "IR", "tema": "Recuperación de Información", "semestre": 1.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 32, "grupo": "Afín", "nivel": "Avanzados", "sigla": "GML", "tema": "Aprendizaje Automático en Grafos", "semestre": 1.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 33, "grupo": "Afín", "nivel": "Básicos", "sigla": "IA", "tema": "Inteligencia Artificial", "semestre": 2.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 33, "grupo": "Afín", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 2.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 33, "grupo": "Afín", "nivel": "Especializados", "sigla": "R", "tema": "Robótica", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 33, "grupo": "Afín", "nivel": "Especializados", "sigla": "VC", "tema": "Visión Computacional", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 33, "grupo": "Afín", "nivel": "Especializados", "sigla": "PLN", "tema": "Procesamiento de Lenguaje Natural", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 34, "grupo": "Afín", "nivel": "Básicos", "sigla": "DL", "tema": "Aprendizaje Profundo", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 34, "grupo": "Afín", "nivel": "Especializados", "sigla": "PLN", "tema": "Procesamiento de Lenguaje Natural", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 34, "grupo": "Afín", "nivel": "Especializados", "sigla": "R", "tema": "Robótica", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 34, "grupo": "Afín", "nivel": "Especializados", "sigla": "VC", "tema": "Visión Computacional", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 35, "grupo": "Afín", "nivel": "Básicos", "sigla": "IA", "tema": "Inteligencia Artificial", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 35, "grupo": "Afín", "nivel": "Especializados", "sigla": "R", "tema": "Robótica", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 36, "grupo": "Afín", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 2.0, "optativa": true, "no_semestre": true, "tipo": "Optativa"}, {"idx": 36, "grupo": "Afín", "nivel": "Básicos", "sigla": "DL", "tema": "Aprendizaje Profundo", "semestre": 2.0, "optativa": true, "no_semestre": true, "tipo": "Optativa"}, {"idx": 36, "grupo": "Afín", "nivel": "Especializados", "sigla": "PLN", "tema": "Procesamiento de Lenguaje Natural", "semestre": 2.0, "optativa": true, "no_semestre": true, "tipo": "Optativa"}, {"idx": 36, "grupo": "Afín", "nivel": "Especializados", "sigla": "VC", "tema": "Visión Computacional", "semestre": 2.0, "optativa": true, "no_semestre": true, "tipo": "Optativa"}, {"idx": 37, "grupo": "Afín", "nivel": "Básicos", "sigla": "IA", "tema": "Inteligencia Artificial", "semestre": 1.0, "optativa": false, "no_semestre": true, "tipo": "Obligatoria"}, {"idx": 37, "grupo": "Afín", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 2.0, "optativa": false, "no_semestre": true, "tipo": "Obligatoria"}, {"idx": 37, "grupo": "Afín", "nivel": "Básicos", "sigla": "DL", "tema": "Aprendizaje Profundo", "semestre": 2.0, "optativa": false, "no_semestre": true, "tipo": "Obligatoria"}, {"idx": 37, "grupo": "Afín", "nivel": "Especializados", "sigla": "PLN", "tema": "Procesamiento de Lenguaje Natural", "semestre": 2.0, "optativa": false, "no_semestre": true, "tipo": "Obligatoria"}, {"idx": 38, "grupo": "Afín", "nivel": "Básicos", "sigla": "IA", "tema": "Inteligencia Artificial", "semestre": 1.0, "optativa": false, "no_semestre": true, "tipo": "Obligatoria"}, {"idx": 38, "grupo": "Afín", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 1.0, "optativa": true, "no_semestre": true, "tipo": "Optativa"}, {"idx": 38, "grupo": "Afín", "nivel": "Básicos", "sigla": "DL", "tema": "Aprendizaje Profundo", "semestre": 1.0, "optativa": true, "no_semestre": true, "tipo": "Optativa"}, {"idx": 38, "grupo": "Afín", "nivel": "Especializados", "sigla": "PLN", "tema": "Procesamiento de Lenguaje Natural", "semestre": 1.0, "optativa": false, "no_semestre": true, "tipo": "Obligatoria"}, {"idx": 38, "grupo": "Afín", "nivel": "Especializados", "sigla": "VC", "tema": "Visión Computacional", "semestre": 1.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 40, "grupo": "Afín", "nivel": "Básicos", "sigla": "IA", "tema": "Inteligencia Artificial", "semestre": 1.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 45, "grupo": "Afín", "nivel": "Básicos", "sigla": "ML", "tema": "Aprendizaje Automático", "semestre": 2.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 45, "grupo": "Afín", "nivel": "Básicos", "sigla": "DL", "tema": "Aprendizaje Profundo", "semestre": 3.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 45, "grupo": "Afín", "nivel": "Avanzados", "sigla": "RL", "tema": "Aprendizaje por Refuerzo", "semestre": null, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 46, "grupo": "Afín", "nivel": "Básicos", "sigla": "IA", "tema": "Inteligencia Artificial", "semestre": 1.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 46, "grupo": "Afín", "nivel": "Básicos", "sigla": "DL", "tema": "Aprendizaje Profundo", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 46, "grupo": "Afín", "nivel": "Especializados", "sigla": "R", "tema": "Robótica", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 46, "grupo": "Afín", "nivel": "Especializados", "sigla": "PLN", "tema": "Procesamiento de Lenguaje Natural", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 46, "grupo": "Afín", "nivel": "Especializados", "sigla": "VC", "tema": "Visión Computacional", "semestre": 2.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 47, "grupo": "Afín", "nivel": "Básicos", "sigla": "IA", "tema": "Inteligencia Artificial", "semestre": 1.0, "optativa": false, "no_semestre": false, "tipo": "Obligatoria"}, {"idx": 48, "grupo": "Afín", "nivel": "Básicos", "sigla": "DL", "tema": "Aprendizaje Profundo", "semestre": 1.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 48, "grupo": "Afín", "nivel": "Especializados", "sigla": "VC", "tema": "Visión Computacional", "semestre": 1.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}, {"idx": 48, "grupo": "Afín", "nivel": "Especializados", "sigla": "R", "tema": "Robótica", "semestre": 1.0, "optativa": true, "no_semestre": false, "tipo": "Optativa"}]}}, {"actions": false});</script>

### ¿Dónde están?

<div id="vis-por-estado" style="width:100%"></div>
<script>vegaEmbed("#vis-por-estado", {"config": {"view": {"continuousWidth": 300, "continuousHeight": 300}}, "data": {"name": "data-fae672fb2920013b0b52109ed5879964"}, "mark": {"type": "bar"}, "encoding": {"color": {"field": "grupo", "title": "Grupo", "type": "nominal"}, "tooltip": [{"field": "estado", "type": "nominal"}, {"field": "grupo", "type": "nominal"}, {"aggregate": "count", "type": "quantitative"}], "x": {"aggregate": "count", "title": "Programas", "type": "quantitative"}, "y": {"field": "estado", "sort": "-x", "title": null, "type": "nominal"}}, "title": "Programas por estado", "width": "container", "$schema": "https://vega.github.io/schema/vega-lite/v6.4.1.json", "datasets": {"data-fae672fb2920013b0b52109ed5879964": [{"grupo": "IA en el nombre", "nombre": "Ciencia y Tecnología de Inteligencia Artificial y Ciencia de Datos", "institucion": "Instituto Politécnico Nacional (IPN – CIC, CIDETEC, ESCOM, ESFM, UPIITA)", "lugar": "Ciudad de México", "estado": "Ciudad de México", "ciclo": "Semestral", "nueva": false, "convocatoria_2027": true, "cursos_básicos": "ML1~, DL1o,", "cursos_especializados": "VC1o, PLN1o, R1o", "cursos_avanzados": "GDL1o", "cursos_transversales": "marco legal y ética, PI", "en_linea": false}, {"grupo": "IA en el nombre", "nombre": "Ciencias en Inteligencia Artificial", "institucion": "Campus Aeropuerto, Universidad Autónoma de Querétaro (UAQ)", "lugar": "Santiago de Querétaro", "estado": "Querétaro", "ciclo": "Semestral", "nueva": false, "convocatoria_2027": true, "cursos_básicos": "ML1, DL1,", "cursos_especializados": "PLN2o, VC2o", "cursos_avanzados": "RL2o", "cursos_transversales": "", "en_linea": false}, {"grupo": "IA en el nombre", "nombre": "Inteligencia Artificial", "institucion": "Instituto Potosino de Investigación Científica y Tecnológica (IPICYT)", "lugar": "San Luis Potosí", "estado": "San Luis Potosí", "ciclo": "Anual", "nueva": true, "convocatoria_2027": false, "cursos_básicos": "ML2o, DL2o", "cursos_especializados": "R2o, VC2o,", "cursos_avanzados": "Privacidad", "cursos_transversales": "", "en_linea": false}, {"grupo": "IA en el nombre", "nombre": "Inteligencia Artificial", "institucion": "Tecnológico Nacional de México (TecNM)", "lugar": "En línea", "estado": "En línea", "ciclo": "Semestral", "nueva": false, "convocatoria_2027": true, "cursos_básicos": "ML1, IA1, DL2", "cursos_especializados": "", "cursos_avanzados": "", "cursos_transversales": "IA y ética", "en_linea": true}, {"grupo": "IA en el nombre", "nombre": "Inteligencia Artificial", "institucion": "Facultad de Matemáticas, Universidad Autónoma de Yucatán (UADY)", "lugar": "Mérida", "estado": "Yucatán", "ciclo": "Anual", "nueva": true, "convocatoria_2027": false, "cursos_básicos": "ML1, DL2", "cursos_especializados": "", "cursos_avanzados": "", "cursos_transversales": "Insignia (Res. social, cultura de paz, interculturidad, desarrollo sostenible)", "en_linea": false}, {"grupo": "IA en el nombre", "nombre": "Inteligencia Artificial", "institucion": "Universidad Politécnica Metropolitana de Hidalgo (UPMH)", "lugar": "San Javier, Tolcayuca", "estado": "Hidalgo", "ciclo": "Anual", "nueva": false, "convocatoria_2027": false, "cursos_básicos": "IA1*, ML2*", "cursos_especializados": "PLN3*, VC4*o", "cursos_avanzados": "IAGen3*", "cursos_transversales": "Ética", "en_linea": false}, {"grupo": "IA en el nombre", "nombre": "Inteligencia Artificial", "institucion": "Universidad Tecnológica de la Mixteca (UTM)", "lugar": "Huajuapan de León", "estado": "Oaxaca", "ciclo": "Anual", "nueva": true, "convocatoria_2027": false, "cursos_básicos": "IA1, ML1, DL2", "cursos_especializados": "PLN2o, VC2o", "cursos_avanzados": "Razonamiento", "cursos_transversales": "", "en_linea": false}, {"grupo": "IA en el nombre", "nombre": "Inteligencia Artificial", "institucion": "Universidad Tecnológica de Puebla (UTPuebla)", "lugar": "Puebla", "estado": "Puebla", "ciclo": "Anual", "nueva": true, "convocatoria_2027": false, "cursos_básicos": "IA1*, ML2*,", "cursos_especializados": "PLN3*, VC5*", "cursos_avanzados": "IAGen3*", "cursos_transversales": "Etica profesional", "en_linea": false}, {"grupo": "IA en el nombre", "nombre": "Inteligencia Artificial", "institucion": "Universidad Veracruzana (UV)", "lugar": "Xalapa", "estado": "Veracruz", "ciclo": "Anual", "nueva": false, "convocatoria_2027": false, "cursos_básicos": "IA1, ML2", "cursos_especializados": "R2o", "cursos_avanzados": "Geometria computacional", "cursos_transversales": "", "en_linea": false}, {"grupo": "IA en el nombre", "nombre": "Inteligencia Artificial Aplicada", "institucion": "Facultad de Ingeniería, Universidad Autónoma del Estado de México (UAEMéx)", "lugar": "Toluca", "estado": "Estado de México", "ciclo": "Semestral", "nueva": true, "convocatoria_2027": true, "cursos_básicos": "IA1", "cursos_especializados": "", "cursos_avanzados": "", "cursos_transversales": "Ética de IA", "en_linea": false}, {"grupo": "IA en el nombre", "nombre": "Inteligencia Artificial Centrada en la Sociedad", "institucion": "Instituto Tecnológico de Sonora (ITSON)", "lugar": "Ciudad Obregón", "estado": "Sonora", "ciclo": "Anual", "nueva": false, "convocatoria_2027": false, "cursos_básicos": "IA1*, ML1*", "cursos_especializados": "", "cursos_avanzados": "", "cursos_transversales": "IA centrada en sociedad", "en_linea": false}, {"grupo": "IA en el nombre", "nombre": "Inteligencia Artificial Plus Aplicada al Desarrollo Regional", "institucion": "Benemérita Universidad Autónoma de Chiapas (UNACH)", "lugar": "Tuxtla Gutiérrez", "estado": "Chiapas", "ciclo": "Semestral", "nueva": true, "convocatoria_2027": true, "cursos_básicos": "IA1, ML1", "cursos_especializados": "PLN2o,VC2o", "cursos_avanzados": "IoT2o, E2o", "cursos_transversales": "Ética y regulación, IA Educación", "en_linea": false}, {"grupo": "IA en el nombre", "nombre": "Inteligencia Artificial y Analítica de Datos", "institucion": "Universidad Autónoma de Ciudad Juárez (UACJ)", "lugar": "Ciudad Juárez", "estado": "Chihuahua", "ciclo": "Anual", "nueva": false, "convocatoria_2027": true, "cursos_básicos": "DL4", "cursos_especializados": "PLN2, REC2", "cursos_avanzados": "", "cursos_transversales": "Ética en IA", "en_linea": false}, {"grupo": "IA en el nombre", "nombre": "Inteligencia Artificial y Optimización", "institucion": "FIME, Universidad Autónoma de Nuevo León (UANL)", "lugar": "San Nicolás de los Garza", "estado": "Nuevo León", "ciclo": "Semestral", "nueva": false, "convocatoria_2027": false, "cursos_básicos": "IA1, ML2", "cursos_especializados": "R2o, VC2o", "cursos_avanzados": "Agentes", "cursos_transversales": "", "en_linea": false}, {"grupo": "IA en el nombre", "nombre": "Robótica e Inteligencia Artificial", "institucion": "CUCEI, Universidad de Guadalajara (UDG)", "lugar": "Guadalajara", "estado": "Jalisco", "ciclo": "Semestral", "nueva": false, "convocatoria_2027": false, "cursos_básicos": "ML2, DL2", "cursos_especializados": "R2o, VC2o", "cursos_avanzados": "Agentes", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Ciencia de Datos", "institucion": "Tecnológico Nacional de México (TecNM)", "lugar": "En línea", "estado": "En línea", "ciclo": "Semestral", "nueva": true, "convocatoria_2027": true, "cursos_básicos": "ML2o, DL2o", "cursos_especializados": "", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": true}, {"grupo": "Afín", "nombre": "Ciencia de Datos", "institucion": "Facultad de Ciencias, Universidad Autónoma del Estado de México (UAEMéx)", "lugar": "Toluca", "estado": "Estado de México", "ciclo": "Semestral", "nueva": true, "convocatoria_2027": true, "cursos_básicos": "ML3, DL3", "cursos_especializados": "", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Ciencia de Datos", "institucion": "Facultad de Ciencias Físico Matemáticas (FCFM), Universidad Autónoma de Nuevo León (UANL)", "lugar": "San Nicolás de los Garza", "estado": "Nuevo León", "ciclo": "Tetramestral", "nueva": true, "convocatoria_2027": false, "cursos_básicos": "ML2*, DL3*o", "cursos_especializados": "Aprendizaje Automático y optativas", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Ciencia de Datos", "institucion": "Facultad de Informática, Universidad Autónoma de Querétaro (UAQ)", "lugar": "Juriquilla, Querétaro", "estado": "Querétaro", "ciclo": "Semestral", "nueva": true, "convocatoria_2027": false, "cursos_básicos": "ML*2", "cursos_especializados": "", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Ciencia de Datos", "institucion": "Universidad de Sonora (UNISON)", "lugar": "Hermosillo", "estado": "Sonora", "ciclo": "Anual", "nueva": false, "convocatoria_2027": false, "cursos_básicos": "ML2,DL2o", "cursos_especializados": "PLN2o, BI2o", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Ciencia de Datos (Virtual)", "institucion": "Universidad Tecnológica de la Mixteca (UTM)", "lugar": "En línea", "estado": "En línea", "ciclo": "Anual", "nueva": true, "convocatoria_2027": false, "cursos_básicos": "ML2", "cursos_especializados": "", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": true}, {"grupo": "Afín", "nombre": "Ciencia de Datos e Información", "institucion": "Centro de Investigación e Innovación en Tecnologías de la Información y Comunicación (INFOTEC Ciudad de México)", "lugar": "Tlalpan", "estado": "Ciudad de México", "ciclo": "Semestral", "nueva": false, "convocatoria_2027": true, "cursos_básicos": "ML2", "cursos_especializados": "PLN3", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Ciencia de Datos e Información", "institucion": "Centro de Investigación e Innovación en Tecnologías de la Información y Comunicación (INFOTEC Aguascalientes)", "lugar": "Aguascalientes", "estado": "Aguascalientes", "ciclo": "Semestral", "nueva": false, "convocatoria_2027": true, "cursos_básicos": "ML2", "cursos_especializados": "PLN3", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Ciencia de Datos y Optimización", "institucion": "Centro de Investigación en Matemáticas Aplicadas (CIMA), Universidad Autónoma de Coahuila (UAdeC)", "lugar": "Saltillo", "estado": "Coahuila", "ciclo": "Anual", "nueva": true, "convocatoria_2027": false, "cursos_básicos": "ML3", "cursos_especializados": "", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Ciencia de Datos y Sistemas Inteligentes", "institucion": "Universidad Autónoma de Guerrero (UAGro)", "lugar": "Acapulco de Juárez", "estado": "Guerrero", "ciclo": "Anual", "nueva": true, "convocatoria_2027": false, "cursos_básicos": "IA2", "cursos_especializados": "", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Ciencia e Ingeniería de la Computación", "institucion": "Universidad Nacional Autónoma de México (UNAM)", "lugar": "Ciudad de México", "estado": "Ciudad de México", "ciclo": "Semestral", "nueva": false, "convocatoria_2027": true, "cursos_básicos": "IA1, ML2o, DL3o", "cursos_especializados": "", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Ciencia e Ingeniería de la Computación", "institucion": "Universidad Nacional Autónoma de México (UNAM)", "lugar": "Mérida", "estado": "Yucatán", "ciclo": "Semestral", "nueva": false, "convocatoria_2027": true, "cursos_básicos": "IA1, ML2o, DL3o", "cursos_especializados": "", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Ciencias Computacionales", "institucion": "Instituto Nacional de Astrofísica, Óptica y Electrónica (INAOE)", "lugar": "Tonantzintla", "estado": "Puebla", "ciclo": "Anual", "nueva": false, "convocatoria_2027": false, "cursos_básicos": "", "cursos_especializados": "", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Ciencias Computacionales", "institucion": "Facultad de Informática Mazatlán, Universidad Autónoma de Sinaloa (UAS)", "lugar": "Mazatlán", "estado": "Sinaloa", "ciclo": "Anual", "nueva": true, "convocatoria_2027": false, "cursos_básicos": "IA1, ML2o, DL2o", "cursos_especializados": "VC1o", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Ciencias de Información Geoespacial", "institucion": "Centro de Investigación en Ciencias de Información Geoespacial (CentroGeo)", "lugar": "Tlalpan", "estado": "Ciudad de México", "ciclo": "Anual", "nueva": true, "convocatoria_2027": false, "cursos_básicos": "IA2*", "cursos_especializados": "PLN2o,VC2o", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Ciencias de la Computación", "institucion": "Benemérita Universidad Autónoma de Puebla (BUAP)", "lugar": "Puebla", "estado": "Puebla", "ciclo": "Anual", "nueva": false, "convocatoria_2027": false, "cursos_básicos": "IA2,", "cursos_especializados": "PLN2o", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Ciencias de la Computación", "institucion": "Centro de Investigación Científica y de Educación Superior de Ensenada (CICESE)", "lugar": "Ensenada", "estado": "Baja California", "ciclo": "Anual", "nueva": false, "convocatoria_2027": false, "cursos_básicos": "ML1o, DL1o, IA1o", "cursos_especializados": "IR1o, R1o, VC1o", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Ciencias de la Computación", "institucion": "Centro de Investigación en Computación (CIC), Instituto Politécnico Nacional (IPN)", "lugar": "Ciudad de México", "estado": "Ciudad de México", "ciclo": "Semestral", "nueva": false, "convocatoria_2027": true, "cursos_básicos": "ML1o, DL1o,", "cursos_especializados": "R1o, PLN1o, IR1o", "cursos_avanzados": "GML1o", "cursos_transversales": "IA y sociedad", "en_linea": false}, {"grupo": "Afín", "nombre": "Ciencias de la Computación", "institucion": "Centro de Investigación en Matemáticas, A.C. (CIMAT)", "lugar": "Guanajuato", "estado": "Guanajuato", "ciclo": "Anual", "nueva": false, "convocatoria_2027": true, "cursos_básicos": "IA2, ML2", "cursos_especializados": "R2o, VC2o, PLN2o", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Ciencias de la Computación", "institucion": "Centro Nacional de Investigación y Desarrollo Tecnológico (CENIDET), Tecnológico Nacional de México", "lugar": "Cuernavaca", "estado": "Morelos", "ciclo": "Semestral", "nueva": false, "convocatoria_2027": true, "cursos_básicos": "DL2o", "cursos_especializados": "PLN2o, R2o, VC2o", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Ciencias de la Computación", "institucion": "Unidad Azcapotzalco, Universidad Autónoma Metropolitana (UAM)", "lugar": "Azcapotzalco", "estado": "Ciudad de México", "ciclo": "Anual", "nueva": false, "convocatoria_2027": false, "cursos_básicos": "IA2o", "cursos_especializados": "R2o", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Ciencias de la Computación", "institucion": "Facultad de Matemáticas, Universidad Autónoma de Yucatán (UADY)", "lugar": "Mérida", "estado": "Yucatán", "ciclo": "Anual", "nueva": false, "convocatoria_2027": false, "cursos_básicos": "ML2*o, DL2*o", "cursos_especializados": "PLN2*o, VC2*o", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Ciencias e Ingeniería de Datos", "institucion": "Universidad Autónoma de Tamaulipas (UAT)", "lugar": "Ciudad Victoria", "estado": "Tamaulipas", "ciclo": "Anual", "nueva": false, "convocatoria_2027": false, "cursos_básicos": "IA1*, ML2*, DL2*", "cursos_especializados": "PLN2*", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Ciencias en Computación", "institucion": "CINVESTAV Unidad Zacatenco", "lugar": "Ciudad de México", "estado": "Ciudad de México", "ciclo": "Anual", "nueva": true, "convocatoria_2027": false, "cursos_básicos": "IA1*, ML1*o, DL1*o", "cursos_especializados": "PLN1*, VC1", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Ciencias en Ingeniería y Tecnologías Computacionales", "institucion": "CINVESTAV Unidad Tamaulipas", "lugar": "Ciudad Victoria", "estado": "Tamaulipas", "ciclo": "Anual", "nueva": true, "convocatoria_2027": false, "cursos_básicos": "", "cursos_especializados": "", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Ciencias y Tecnologías de la Información (PCyTI)", "institucion": "Unidad Iztapalapa, Universidad Autónoma Metropolitana (UAM)", "lugar": "Iztapalapa", "estado": "Ciudad de México", "ciclo": "Anual", "nueva": true, "convocatoria_2027": false, "cursos_básicos": "IA1", "cursos_especializados": "", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Cómputo Estadístico", "institucion": "Centro de Investigación en Matemáticas, A.C. (CIMAT)", "lugar": "Monterrey", "estado": "Nuevo León", "ciclo": "Anual", "nueva": false, "convocatoria_2027": false, "cursos_básicos": "", "cursos_especializados": "", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Diseño, Información y Comunicación (MADIC)", "institucion": "Unidad Cuajimalpa, Universidad Autónoma Metropolitana (UAM)", "lugar": "Cuajimalpa", "estado": "Ciudad de México", "ciclo": "Anual", "nueva": false, "convocatoria_2027": false, "cursos_básicos": "", "cursos_especializados": "", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Ingeniería de la Computación", "institucion": "Facultad de Ingeniería (CIEP), Universidad Autónoma de San Luis Potosí (UASLP)", "lugar": "San Luis Potosí", "estado": "San Luis Potosí", "ciclo": "Anual", "nueva": true, "convocatoria_2027": false, "cursos_básicos": "", "cursos_especializados": "", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Ingeniería y Ciencia de Datos (MICID)", "institucion": "CUCEI, Universidad de Guadalajara (UDG)", "lugar": "Guadalajara", "estado": "Jalisco", "ciclo": "Semestral", "nueva": true, "convocatoria_2027": true, "cursos_básicos": "", "cursos_especializados": "", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Investigación en Ciencia de Datos", "institucion": "Facultad de Ciencias Físico Matemáticas (FCFM), Benemérita Universidad Autónoma de Puebla (BUAP)", "lugar": "Puebla", "estado": "Puebla", "ciclo": "Anual", "nueva": true, "convocatoria_2027": true, "cursos_básicos": "ML2, DL3", "cursos_especializados": "", "cursos_avanzados": "Cuantica e IA, RL", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Sistemas Computacionales", "institucion": "Instituto Tecnológico de Nogales (TecNM)", "lugar": "Nogales", "estado": "Sonora", "ciclo": "Anual", "nueva": false, "convocatoria_2027": false, "cursos_básicos": "IA1, DL2o,", "cursos_especializados": "R2o, PLN2o, VC2o", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Sistemas Computacionales", "institucion": "Instituto Tecnológico Superior de Misantla (TecNM)", "lugar": "Misantla", "estado": "Veracruz", "ciclo": "Anual", "nueva": false, "convocatoria_2027": true, "cursos_básicos": "IA1", "cursos_especializados": "", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}, {"grupo": "Afín", "nombre": "Tecnología de Cómputo", "institucion": "Centro de Innovación y Desarrollo Tecnológico en Cómputo (CIDETEC), Instituto Politécnico Nacional (IPN)", "lugar": "Ciudad de México", "estado": "Ciudad de México", "ciclo": "Semestral", "nueva": false, "convocatoria_2027": true, "cursos_básicos": "DL1o,", "cursos_especializados": "VC1o, R1o", "cursos_avanzados": "", "cursos_transversales": "", "en_linea": false}]}}, {"actions": false});</script>


## Lista de programas para IA

A continuación se enlistan programas de maestría en instituciones públicas mexicanas en los cuales es posible especializarse en Inteligencia Artificial.

<div class="notification">
<p><strong>Antes de decidir, revisa la convocatoria oficial.</strong> La información aquí no necesariamente corresponde con los procesos vigentes de cada institución; revisa las convocatorias y las páginas oficiales para entender bien los requisitos, costos y fechas asociadas.</p>
<p>Estaré actualizando la información periódicamente; si ves un error o quieres agregar información puedes <a href="mailto:ivanvladimir+maestria@gmail.com">escribirme</a>. Si tienes dudas generales sobre por qué estudiar una maestría en IA, cómo elegir programa o cómo transicionar desde una carrera alterna, puedes consultar <a href='{{< ref "convocatorias_maestrias_ia2" >}}'>la publicación anterior</a>.</p>
<p>En las tablas, <span class="tag is-info is-light">Nueva</span> marca un programa que no aparecía en las listas anteriores y <span class="tag is-success is-light">2027</span> uno con convocatoria abierta o anunciada para 2027.</p>
</div>

### Maestrías de Inteligencia Artificial

<table id="table-maestrias-publicas-ia" class="table is-size-6">
	<thead>
    <tr>
        <th>Nombre</th>
        <th>Institución</th>
        <th>Cursos</th>
        <th>Lugar</th>
        <th>Estado</th>
        <th>Convocatoria reciente</th>
        <th>Ciclo</th>
        <th>Observaciones</th>
    </tr>
	</thead>
	<tbody>
    <tr>
        <td><a href="https://www.cic.ipn.mx/index.php/posgradomctiaycd/presentacion-mctiaycd" target="_blank">Ciencia y Tecnología de Inteligencia Artificial y Ciencia de Datos</a></td>
        <td>Instituto Politécnico Nacional (IPN – CIC, CIDETEC, ESCOM, ESFM, UPIITA)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>ML1~, DL1o,   </strong></p><p>Especializados: <strong>VC1o, PLN1o, R1o</strong></p><p>Avanzados: <strong>GDL1o </strong></p><p>Transversales: <strong>marco legal y ética, PI</strong></p></div></div></td>
        <td>Ciudad de México</td>
        <td>Ciudad de México</td>
        <td><a href="https://www.cic.ipn.mx/views/admission/admission_pos.php" target="_blank">Convocatoria</a></td>
        <td>Semestral</td>
        <td><span class="tag is-success is-light">2027</span> Convocatoria B27 abierta hasta abril 2027; tener presentado examen GRE y EXANI-III.</td>
    </tr>
    <tr>
        <td><a href="https://ingenieria.uaq.mx/index.php/oferta-educativa/maestrias/maestria-en-ciencias-en-inteligencia-artificial" target="_blank">Ciencias en Inteligencia Artificial</a></td>
        <td>Campus Aeropuerto, Universidad Autónoma de Querétaro (UAQ)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>ML1, DL1,  </strong></p><p>Especializados: <strong>PLN2o, VC2o </strong></p><p>Avanzados: <strong>RL2o</strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Santiago de Querétaro</td>
        <td>Querétaro</td>
        <td><a href="https://ingenieria.uaq.mx/docs/2026/08/Convocatoria_Maestrias_Presenciales_2027-1.pdf" target="_blank">Convocatoria</a></td>
        <td>Semestral</td>
        <td><span class="tag is-success is-light">2027</span> Convocatoria 2027-1.</td>
    </tr>
    <tr>
        <td><a href="https://www.ipicyt.edu.mx/posgrado/programas-posgrado/maestria-inteligencia-artificial" target="_blank">Inteligencia Artificial</a></td>
        <td>Instituto Potosino de Investigación Científica y Tecnológica (IPICYT)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>ML2o, DL2o </strong></p><p>Especializados: <strong>R2o, VC2o,  </strong></p><p>Avanzados: <strong>Privacidad</strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>San Luis Potosí</td>
        <td>San Luis Potosí</td>
        <td><a href="https://www.ipicyt.edu.mx/posgrado/programas-posgrado/maestria-inteligencia-artificial" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td><span class="tag is-info is-light">Nueva</span> Programa transdisciplinario; convocatoria anual a partir de febrero.</td>
    </tr>
    <tr>
        <td><a href="https://nlaredo.tecnm.mx/tecnmvirtual/ofertaMaestriaIA" target="_blank">Inteligencia Artificial</a></td>
        <td>Tecnológico Nacional de México (TecNM)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>ML1, IA1, DL2 </strong></p><p>Especializados: <strong></strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong>IA y ética </strong></p></div></div></td>
        <td>En línea</td>
        <td>En línea</td>
        <td><a href="https://www.tecnm.mx/dir_escolares/convocatorias_ingreso/133/convocatoria_ene27_mia.pdf" target="_blank">Convocatoria</a></td>
        <td>Semestral</td>
        <td><span class="tag is-success is-light">2027</span> Profesionalizante, modalidad en línea; visitar <a href="https://www.tecnm.mx/?vista=Posgrados" target="_blank">aquí</a> para buscar. Disponible en los tecnológicos de: Aguascalientes, El Llano Aguascalientes, Tijuana, Los Cabos, Ciudad Constitución, Calkiní, Coatzacoalcos, Tapachula, Tláhuac, Gustavo A. Madero, Jocotitlán, San Felipe del Progreso, León, Ciudad Altamirano, Lázaro Cárdenas, Zacatepec, Linares, Atlixco, Teziutlán, Zacapoaxtla, Ciudad Valles, Nogales, Nuevo Laredo, Orizaba, Veracruz, entre otros.</td>
    </tr>
    <tr>
        <td><a href="https://matematicas.uady.mx/fmat-oferta-educativa/maestria-en-inteligencia-artificial" target="_blank">Inteligencia Artificial</a></td>
        <td>Facultad de Matemáticas, Universidad Autónoma de Yucatán (UADY)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>ML1, DL2 </strong></p><p>Especializados: <strong></strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong>Insignia (Res. social, cultura de paz, interculturidad, desarrollo sostenible) </strong></p></div></div></td>
        <td>Mérida</td>
        <td>Yucatán</td>
        <td><a href="https://portalinsitucionalsa.blob.core.windows.net/cms/convocatoria/documentos/20260227-142400-FMAT-CONVOCATORIA-mia-proceso-seleccion-2026-2027-primer-periodo.pdf" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td><span class="tag is-info is-light">Nueva</span> Modalidad mixta, 3 semestres; 1ra generación agosto 2026.</td>
    </tr>
    <tr>
        <td><a href="https://www.upmetropolitana.edu.mx/oferta-educativa/MART" target="_blank">Inteligencia Artificial</a></td>
        <td>Universidad Politécnica Metropolitana de Hidalgo (UPMH)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>IA1*, ML2* </strong></p><p>Especializados: <strong>PLN3*, VC4*o </strong></p><p>Avanzados: <strong>IAGen3* </strong></p><p>Transversales: <strong>Ética </strong></p></div></div></td>
        <td>San Javier, Tolcayuca</td>
        <td>Hidalgo</td>
        <td><a href="https://www.upmetropolitana.edu.mx/assets/uploads/banners/1423/1772419788.pdf" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td>Cutrimestre. Modalidad híbrida (modelo BIS).</td>
    </tr>
    <tr>
        <td><a href="https://www.utm.mx/m_inteligencia_artificial.html" target="_blank">Inteligencia Artificial</a></td>
        <td>Universidad Tecnológica de la Mixteca (UTM)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>IA1, ML1, DL2  </strong></p><p>Especializados: <strong>PLN2o, VC2o </strong></p><p>Avanzados: <strong>Razonamiento </strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Huajuapan de León</td>
        <td>Oaxaca</td>
        <td><a href="https://www.utm.mx/m_inteligencia_artificial.html" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td><span class="tag is-info is-light">Nueva</span> Orientación a investigación, SNP.</td>
    </tr>
    <tr>
        <td><a href="https://www.utpuebla.edu.mx/maestria-ia-nme.html" target="_blank">Inteligencia Artificial</a></td>
        <td>Universidad Tecnológica de Puebla (UTPuebla)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>IA1*, ML2*,  </strong></p><p>Especializados: <strong>PLN3*, VC5* </strong></p><p>Avanzados: <strong>IAGen3* </strong></p><p>Transversales: <strong>Etica profesional  </strong></p></div></div></td>
        <td>Puebla</td>
        <td>Puebla</td>
        <td><a href="https://www.utpuebla.edu.mx/maestria-ia-nme.html" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td><span class="tag is-info is-light">Nueva</span>Cuatrimestre. Línea en análisis de datos e inteligencia de negocios.</td>
    </tr>
    <tr>
        <td><a href="https://www.uv.mx/mia/" target="_blank">Inteligencia Artificial</a></td>
        <td>Universidad Veracruzana (UV)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>IA1, ML2 </strong></p><p>Especializados: <strong>R2o</strong></p><p>Avanzados: <strong>Geometria computacional </strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Xalapa</td>
        <td>Veracruz</td>
        <td><a href="https://www.uv.mx/escolar/" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td>Instituto de Investigaciones en Inteligencia Artificial (IIIA); requiere EXANI-III.</td>
    </tr>
    <tr>
        <td><a href="https://ciencia.uaemex.mx/en/event/maestria-en-inteligencia-artificial-aplicada-2027-a-2/" target="_blank">Inteligencia Artificial Aplicada</a></td>
        <td>Facultad de Ingeniería, Universidad Autónoma del Estado de México (UAEMéx)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>IA1 </strong></p><p>Especializados: <strong></strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong>Ética de IA</strong></p></div></div></td>
        <td>Toluca</td>
        <td>Estado de México</td>
        <td><a href="https://ciencia.uaemex.mx/en/event/maestria-en-inteligencia-artificial-aplicada-2027-a-2/" target="_blank">Convocatoria</a></td>
        <td>Semestral</td>
        <td><span class="tag is-info is-light">Nueva</span> <span class="tag is-success is-light">2027</span> Ciclo 2027-A.</td>
    </tr>
    <tr>
        <td><a href="https://www.itson.mx/portalinstitucional/sitios/cXL0S_9Lfhx7o-gtAgTzjQ" target="_blank">Inteligencia Artificial Centrada en la Sociedad</a></td>
        <td>Instituto Tecnológico de Sonora (ITSON)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>IA1*, ML1* </strong></p><p>Especializados: <strong></strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong>IA centrada en sociedad</strong></p></div></div></td>
        <td>Ciudad Obregón</td>
        <td>Sonora</td>
        <td><a href="https://itson.mx/aspirantes/posgrados/Paginas/posgrados.aspx" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td>Tetramestres. Con examen EXANI-III.</td>
    </tr>
    <tr>
        <td><a href="https://mia.maestria.unach.mx/" target="_blank">Inteligencia Artificial Plus Aplicada al Desarrollo Regional</a></td>
        <td>Benemérita Universidad Autónoma de Chiapas (UNACH)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>IA1, ML1</strong></p><p>Especializados: <strong>PLN2o,VC2o</strong></p><p>Avanzados:<strong>IoT2o, E2o</strong></p><p>Transversales: <strong>Ética y regulación, IA Educación</strong></p></div></div></td>
        <td>Tuxtla Gutiérrez</td>
        <td>Chiapas</td>
        <td><a href="https://mia.maestria.unach.mx/" target="_blank">Convocatoria</a></td>
        <td>Semestral</td>
        <td><span class="tag is-info is-light">Nueva</span> <span class="tag is-success is-light">2027</span> Ingreso enero 2027; modalidad escolarizada y mixta.</td>
    </tr>
    <tr>
        <td><a href="https://www.uacj.mx/oferta/programas.html?programa=45210&277&email=miaad@uacj.mx" target="_blank">Inteligencia Artificial y Analítica de Datos</a></td>
        <td>Universidad Autónoma de Ciudad Juárez (UACJ)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos:<strong>DL4 </strong></p><p>Especializados: <strong>PLN2, REC2</strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong>Ética en IA</strong></p></div></div></td>
        <td>Ciudad Juárez</td>
        <td>Chihuahua</td>
        <td><a href="https://www.uacj.mx/oferta/convocatorias/miaad.html" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td><span class="tag is-success is-light">2027</span> Generación 2027–2028; profesionalizante, en línea.</td>
    </tr>
    <tr>
        <td><a href="https://posgrado.uanl.mx/ofertas_educativas/maestria-en-ciencias-en-inteligencia-artificial-y-optimizacion/" target="_blank">Inteligencia Artificial y Optimización</a></td>
        <td>FIME, Universidad Autónoma de Nuevo León (UANL)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>IA1, ML2</strong></p><p>Especializados: <strong>R2o, VC2o</strong></p><p>Avanzados: <strong>Agentes</strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>San Nicolás de los Garza</td>
        <td>Nuevo León</td>
        <td><a href="https://www.uanl.mx/tramites/concurso-de-ingreso-a-posgrado/" target="_blank">Convocatoria</a></td>
        <td>Semestral</td>
        <td>Modalidad mixta en línea; requiere EXANI-III.</td>
    </tr>
    <tr>
        <td><a href="https://www.cucei.udg.mx/maestrias/roboticintart/" target="_blank">Robótica e Inteligencia Artificial</a></td>
        <td>CUCEI, Universidad de Guadalajara (UDG)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>ML2, DL2</strong></p><p>Especializados: <strong>R2o, VC2o</strong></p><p>Avanzados:Geométrica e IA <strong>Agentes</strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Guadalajara</td>
        <td>Jalisco</td>
        <td><a href="https://www.cucei.udg.mx/maestrias/roboticintart/" target="_blank">Convocatoria</a></td>
        <td>Semestral</td>
        <td>Presencial.</td>
    </tr>
	</tbody>
</table>

### Maestrías generales que tienen salidas en IA

<table id="table-maestrias-publicas-otras" class="table is-size-6">
	<thead>
    <tr>
        <th>Nombre</th>
        <th>Institución</th>
        <th>Cursos</th>
        <th>Lugar</th>
        <th>Estado</th>
        <th>Convocatoria reciente</th>
        <th>Ciclo</th>
        <th>Observaciones</th>
    </tr>
	</thead>
	<tbody>
    <tr>
        <td><a href="https://www.itesco.edu.mx/paginas/maestria-en-ciencia-de-datos" target="_blank">Ciencia de Datos</a></td>
        <td>Tecnológico Nacional de México (TecNM)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>ML2o, DL2o </strong></p><p>Especializados: <strong></strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>En línea</td>
        <td>En línea</td>
        <td><a href="https://www.tecnm.mx/dir_escolares/convocatorias_ingreso/169/maestria_en_ciencia_de_datos.pdf" target="_blank">Convocatoria</a></td>
        <td>Semestral</td>
        <td><span class="tag is-info is-light">Nueva</span> <span class="tag is-success is-light">2027</span> Profesionalizante, con salida a Sistemas Inteligentes,  1ra generación enero 2027 (disponible en planteles como ITESCO Coatzacoalcos e IT Comitán)</td>
    </tr>
    <tr>
        <td><a href="https://ciencia.uaemex.mx/en/event/maestria-en-ciencia-de-datos-2027-a/" target="_blank">Ciencia de Datos</a></td>
        <td>Facultad de Ciencias, Universidad Autónoma del Estado de México (UAEMéx)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>ML3, DL3 </strong></p><p>Especializados: <strong></strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Toluca</td>
        <td>Estado de México</td>
        <td><a href="https://ciencia.uaemex.mx/en/event/maestria-en-ciencia-de-datos-2027-a/" target="_blank">Convocatoria</a></td>
        <td>Semestral</td>
        <td><span class="tag is-info is-light">Nueva</span> <span class="tag is-success is-light">2027</span> Ciclo 2027-A.</td>
    </tr>
    <tr>
        <td><a href="https://posgrado.uanl.mx/ofertas_educativas/maestria-en-ciencia-de-datos/" target="_blank">Ciencia de Datos</a></td>
        <td>Facultad de Ciencias Físico Matemáticas (FCFM), Universidad Autónoma de Nuevo León (UANL)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>ML2*, DL3*o </strong></p><p>Especializados: <strong>Aprendizaje Automático y optativas</strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>San Nicolás de los Garza</td>
        <td>Nuevo León</td>
        <td><a href="https://www.uanl.mx/tramites/concurso-de-ingreso-a-posgrado/" target="_blank">Convocatoria</a></td>
        <td>Tetramestral</td>
        <td><span class="tag is-info is-light">Nueva</span> Tetramestral, Requiere exámenes EXANI-III y EXCI.</td>
    </tr>
    <tr>
        <td><a href="https://www.uaq.mx/index.php/nivel-posgrados/maestrias/fin/maestria-en-ciencia-de-datos" target="_blank">Ciencia de Datos</a></td>
        <td>Facultad de Informática, Universidad Autónoma de Querétaro (UAQ)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>ML*2 </strong></p><p>Especializados: <strong></strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Juriquilla, Querétaro</td>
        <td>Querétaro</td>
        <td><a href="https://posgradofif.uaq.mx/index.php/mtria/mcd/inicio" target="_blank">Convocatoria</a></td>
        <td>Semestral</td>
        <td><span class="tag is-info is-light">Nueva</span> Modalidad mixta.</td>
    </tr>
    <tr>
        <td><a href="https://mcd.unison.mx/" target="_blank">Ciencia de Datos</a></td>
        <td>Universidad de Sonora (UNISON)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>ML2,DL2o </strong></p><p>Especializados: <strong>PLN2o, BI2o </strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Hermosillo</td>
        <td>Sonora</td>
        <td><a href="https://mcd.unison.mx/convocatoria/" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td>Profesionalizante; existe una colegiatura.</td>
    </tr>
    <tr>
        <td><a href="https://virtual.utm.mx/Maestria-En-Ciencia-De-Datos" target="_blank">Ciencia de Datos (Virtual)</a></td>
        <td>Universidad Tecnológica de la Mixteca (UTM)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>ML2 </strong></p><p>Especializados: <strong></strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>En línea</td>
        <td>En línea</td>
        <td><a href="https://virtual.utm.mx/Maestria-En-Ciencia-De-Datos" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td><span class="tag is-info is-light">Nueva</span> Modalidad 100% en línea (SUNEO).</td>
    </tr>
    <tr>
        <td><a href="https://www.infotec.mx/tsu_cursos/maestria-en-ciencia-de-datos-e-informacion/" target="_blank">Ciencia de Datos e Información</a></td>
        <td>Centro de Investigación e Innovación en Tecnologías de la Información y Comunicación (INFOTEC Ciudad de México)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>ML2 </strong></p><p>Especializados: <strong>PLN3</strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Tlalpan</td>
        <td>Ciudad de México</td>
        <td><a href="https://posgrados.infotec.mx/portal/admision/proceso" target="_blank">Convocatoria</a></td>
        <td>Semestral</td>
        <td><span class="tag is-success is-light">2027</span> Modalidad a distancia; dos sedes: Ciudad de México y Aguascalientes.</td>
    </tr>
    <tr>
        <td><a href="https://www.infotec.mx/tsu_cursos/maestria-en-ciencia-de-datos-e-informacion/" target="_blank">Ciencia de Datos e Información</a></td>
        <td>Centro de Investigación e Innovación en Tecnologías de la Información y Comunicación (INFOTEC Aguascalientes)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>ML2 </strong></p><p>Especializados: <strong>PLN3</strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Aguascalientes</td>
        <td>Aguascalientes</td>
        <td><a href="https://posgrados.infotec.mx/portal/admision/proceso" target="_blank">Convocatoria</a></td>
        <td>Semestral</td>
        <td><span class="tag is-success is-light">2027</span> Modalidad a distancia; dos sedes: Ciudad de México y Aguascalientes.</td>
    </tr>
    <tr>
        <td><a href="https://mcdo-cima.uadec.mx/" target="_blank">Ciencia de Datos y Optimización</a></td>
        <td>Centro de Investigación en Matemáticas Aplicadas (CIMA), Universidad Autónoma de Coahuila (UAdeC)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>ML3 </strong></p><p>Especializados: <strong></strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Saltillo</td>
        <td>Coahuila</td>
        <td><a href="https://mcdo-cima.uadec.mx/informacion" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td><span class="tag is-info is-light">Nueva</span> Presencial vespertina; reconocida en SNP.</td>
    </tr>
    <tr>
        <td><a href="https://mcdsi.uagro.mx/" target="_blank">Ciencia de Datos y Sistemas Inteligentes</a></td>
        <td>Universidad Autónoma de Guerrero (UAGro)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>IA2 </strong></p><p>Especializados: <strong></strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Acapulco de Juárez</td>
        <td>Guerrero</td>
        <td><a href="https://mcdsi.uagro.mx/" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td><span class="tag is-info is-light">Nueva</span> Profesionalizante; líneas en ciencias de la salud y ambientales.</td>
    </tr>
    <tr>
        <td><a href="https://www.pcic.unam.mx/" target="_blank">Ciencia e Ingeniería de la Computación</a></td>
        <td>Universidad Nacional Autónoma de México (UNAM)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>IA1, ML2o, DL3o</strong></p><p>Especializados: <strong></strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Ciudad de México</td>
        <td>Ciudad de México</td>
        <td><a href="https://repositorio.dgae.unam.mx/pdfs/posgrado_convocatoria_2027-2.pdf" target="_blank">Convocatoria</a></td>
        <td>Semestral</td>
        <td><span class="tag is-success is-light">2027</span> Convocatoria 2027-2; dos sedes: Ciudad de México y Mérida.</td>
    </tr>
    <tr>
        <td><a href="https://www.pcic.unam.mx/" target="_blank">Ciencia e Ingeniería de la Computación</a></td>
        <td>Universidad Nacional Autónoma de México (UNAM)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>IA1, ML2o, DL3o</strong></p><p>Especializados: <strong></strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Mérida</td>
        <td>Yucatán</td>
        <td><a href="https://repositorio.dgae.unam.mx/pdfs/posgrado_convocatoria_2027-2.pdf" target="_blank">Convocatoria</a></td>
        <td>Semestral</td>
        <td><span class="tag is-success is-light">2027</span> Convocatoria 2027-2; dos sedes: Ciudad de México y Mérida.</td>
    </tr>
    <tr>
        <td><a href="https://posgrados.inaoep.mx/oferta-academica/posgrado-en-ciencias-computacionales/maestria" target="_blank">Ciencias Computacionales</a></td>
        <td>Instituto Nacional de Astrofísica, Óptica y Electrónica (INAOE)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong></strong></p><p>Especializados: <strong></strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Tonantzintla</td>
        <td>Puebla</td>
        <td><a href="https://posgrados.inaoep.mx/" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td>Registro anual febrero–abril; SNP.</td>
    </tr>
    <tr>
        <td><a href="https://pcc.uas.edu.mx/" target="_blank">Ciencias Computacionales</a></td>
        <td>Facultad de Informática Mazatlán, Universidad Autónoma de Sinaloa (UAS)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>IA1, ML2o, DL2o  </strong></p><p>Especializados: <strong>VC1o</strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Mazatlán</td>
        <td>Sinaloa</td>
        <td><a href="https://pcc.uas.edu.mx/WebMaestria/downloads/convocatoria2026.pdf" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td><span class="tag is-info is-light">Nueva</span> Línea de investigación en IA; requiere EXANI-III; SNP.</td>
    </tr>
    <tr>
        <td><a href="https://web.centrogeo.org.mx/posgrado" target="_blank">Ciencias de Información Geoespacial</a></td>
        <td>Centro de Investigación en Ciencias de Información Geoespacial (CentroGeo)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>IA2* </strong></p><p>Especializados: <strong>PLN2o,VC2o </strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Tlalpan</td>
        <td>Ciudad de México</td>
        <td><a href="https://web.centrogeo.org.mx/posgrado" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td><span class="tag is-info is-light">Nueva</span> Cuatrimestres. Líneas en Ciencia de Datos Geoespaciales, Geointeligencia e IA; SNP.</td>
    </tr>
    <tr>
        <td><a href="https://maestriafcc.cs.buap.mx/" target="_blank">Ciencias de la Computación</a></td>
        <td>Benemérita Universidad Autónoma de Puebla (BUAP)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>IA2,  </strong></p><p>Especializados: <strong>PLN2o </strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Puebla</td>
        <td>Puebla</td>
        <td><a href="https://posgrado.cs.buap.mx/" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td>Presencial; SNP.</td>
    </tr>
    <tr>
        <td><a href="https://posgrados.cicese.mx/cienciasdelacomputacion" target="_blank">Ciencias de la Computación</a></td>
        <td>Centro de Investigación Científica y de Educación Superior de Ensenada (CICESE)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>ML1o, DL1o, IA1o </strong></p><p>Especializados: <strong>IR1o, R1o, VC1o </strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Ensenada</td>
        <td>Baja California</td>
        <td><a href="https://posgrados.cicese.mx/aspirantes/convocatorias" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td>Cuatrimestres. Líneas en IA y Ciencia de Datos; SNP.</td>
    </tr>
    <tr>
        <td><a href="https://www.cic.ipn.mx/index.php/posgradomcc/planmcc" target="_blank">Ciencias de la Computación</a></td>
        <td>Centro de Investigación en Computación (CIC), Instituto Politécnico Nacional (IPN)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>ML1o, DL1o,   </strong></p><p>Especializados: <strong> R1o, PLN1o, IR1o </strong></p><p>Avanzados: <strong>GML1o  </strong></p><p>Transversales: <strong>IA y sociedad </strong></p></div></div></td>
        <td>Ciudad de México</td>
        <td>Ciudad de México</td>
        <td><a href="https://www.cic.ipn.mx/views/admission/admission_pos.php" target="_blank">Convocatoria</a></td>
        <td>Semestral</td>
        <td><span class="tag is-success is-light">2027</span> Convocatoria B27 abierta hasta abril 2027; tener presentado examen GRE y EXANI-III.</td>
    </tr>
    <tr>
        <td><a href="https://pcc.cimat.mx/" target="_blank">Ciencias de la Computación</a></td>
        <td>Centro de Investigación en Matemáticas, A.C. (CIMAT)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>IA2, ML2  </strong></p><p>Especializados: <strong>R2o, VC2o, PLN2o </strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Guanajuato</td>
        <td>Guanajuato</td>
        <td><a href="https://pcc.cimat.mx/es/maestria-pcc/admision" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td><span class="tag is-success is-light">2027</span> Publicación prevista en febrero 2027; SNP.</td>
    </tr>
    <tr>
        <td><a href="https://cenidet.tecnm.mx/maestria_cc_plan-estudios.php" target="_blank">Ciencias de la Computación</a></td>
        <td>Centro Nacional de Investigación y Desarrollo Tecnológico (CENIDET), Tecnológico Nacional de México</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>DL2o </strong></p><p>Especializados: <strong>PLN2o, R2o, VC2o </strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Cuernavaca</td>
        <td>Morelos</td>
        <td><a href="https://cenidet.tecnm.mx/docs/convocatorias/2026/Convocatoria%20enero-2027%20Maestr%C3%ADa-Especialidad.pdf" target="_blank">Convocatoria</a></td>
        <td>Semestral</td>
        <td><span class="tag is-success is-light">2027</span> Convocatoria enero 2027; líneas en IA y cómputo inteligente; SNP.</td>
    </tr>
    <tr>
        <td><a href="https://posgradoscbi.azc.uam.mx/maestria-en-ciencias-de-la-computacion/" target="_blank">Ciencias de la Computación</a></td>
        <td>Unidad Azcapotzalco, Universidad Autónoma Metropolitana (UAM)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>IA2o </strong></p><p>Especializados: <strong>R2o </strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Azcapotzalco</td>
        <td>Ciudad de México</td>
        <td><a href="https://posgradoscbi.azc.uam.mx/maestria-en-ciencias-de-la-computacion/" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td>Trimestre. Líneas en IA y Ciencia de Datos; distingue mexicanos/extranjeros.</td>
    </tr>
    <tr>
        <td><a href="https://matematicas.uady.mx/fmat-oferta-educativa/maestria-en-ciencias-de-la-computacion" target="_blank">Ciencias de la Computación</a></td>
        <td>Facultad de Matemáticas, Universidad Autónoma de Yucatán (UADY)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>ML2*o, DL2*o </strong></p><p>Especializados: <strong>PLN2*o, VC2*o </strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Mérida</td>
        <td>Yucatán</td>
        <td><a href="https://ingreso.uady.mx/posgrado/" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td>Presencial.</td>
    </tr>
    <tr>
        <td><a href="https://fic.uat.edu.mx/FIC/maestriasMCID" target="_blank">Ciencias e Ingeniería de Datos</a></td>
        <td>Universidad Autónoma de Tamaulipas (UAT)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>IA1*, ML2*, DL2* </strong></p><p>Especializados: <strong>PLN2* </strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Ciudad Victoria</td>
        <td>Tamaulipas</td>
        <td><a href="https://fic.uat.edu.mx/" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td>Cuatrimestres. Verificar convocatoria vigente en portal FIC UAT.</td>
    </tr>
    <tr>
        <td><a href="https://www.cinvestav.mx/zacatenco/computacion/academia/posgrados/maestria-computacion" target="_blank">Ciencias en Computación</a></td>
        <td>CINVESTAV Unidad Zacatenco</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>IA1*, ML1*o, DL1*o </strong></p><p>Especializados: <strong>PLN1*, VC1 </strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Ciudad de México</td>
        <td>Ciudad de México</td>
        <td><a href="https://www.cinvestav.mx/academia/posgrados/maestria-computacion" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td><span class="tag is-info is-light">Nueva</span> Cuatrimestres. Líneas en IA y aprendizaje automático; tiempo completo, SNP.</td>
    </tr>
    <tr>
        <td><a href="https://www.cinvestav.mx/tamaulipas" target="_blank">Ciencias en Ingeniería y Tecnologías Computacionales</a></td>
        <td>CINVESTAV Unidad Tamaulipas</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong></strong></p><p>Especializados: <strong></strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Ciudad Victoria</td>
        <td>Tamaulipas</td>
        <td><a href="https://cinvestav.mx/tamps/academia/convocatorias/convocatoria-del-programa-de-maestr237a-en-ciencias-en-ingenier237a-y-tecnolog237as-computacionales-2026" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td><span class="tag is-info is-light">Nueva</span> Cuatrimestre. Tiempo completo, SNP.</td>
    </tr>
    <tr>
        <td><a href="https://pcyti.izt.uam.mx/" target="_blank">Ciencias y Tecnologías de la Información (PCyTI)</a></td>
        <td>Unidad Iztapalapa, Universidad Autónoma Metropolitana (UAM)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>IA1 </strong></p><p>Especializados: <strong></strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Iztapalapa</td>
        <td>Ciudad de México</td>
        <td><a href="https://pcyti.izt.uam.mx/" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td><span class="tag is-info is-light">Nueva</span> Trimestre. Incluye línea y asignaturas de IA; SNP.</td>
    </tr>
    <tr>
        <td><a href="https://mce.cimat.mx/es/Inicio_MCE" target="_blank">Cómputo Estadístico</a></td>
        <td>Centro de Investigación en Matemáticas, A.C. (CIMAT)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong></strong></p><p>Especializados: <strong></strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Monterrey</td>
        <td>Nuevo León</td>
        <td><a href="https://mce.cimat.mx/es/Inicio_MCE" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td>Profesionalizante en Ciencia de Datos y estadística; SNP.</td>
    </tr>
    <tr>
        <td><a href="http://madic.cua.uam.mx/inicio" target="_blank">Diseño, Información y Comunicación (MADIC)</a></td>
        <td>Unidad Cuajimalpa, Universidad Autónoma Metropolitana (UAM)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong></strong></p><p>Especializados: <strong></strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Cuajimalpa</td>
        <td>Ciudad de México</td>
        <td><a href="https://www.cua.uam.mx/news/Convocatorias/convocatoria-para-la-maestria-en-diseno-informacion-y-comunicacion-madic-2026" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td>Interdisciplinaria.</td>
    </tr>
    <tr>
        <td><a href="https://ciep.ing.uaslp.mx/info/admision/maestrias.php" target="_blank">Ingeniería de la Computación</a></td>
        <td>Facultad de Ingeniería (CIEP), Universidad Autónoma de San Luis Potosí (UASLP)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong></strong></p><p>Especializados: <strong></strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>San Luis Potosí</td>
        <td>San Luis Potosí</td>
        <td><a href="https://ciep.ing.uaslp.mx/info/admision/maestrias.php" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td><span class="tag is-info is-light">Nueva</span> Línea en IA y ciberseguridad; requiere EXANI-III; opción de doble titulación.</td>
    </tr>
    <tr>
        <td><a href="https://www.cucei.udg.mx/maestrias/cienciadatos/" target="_blank">Ingeniería y Ciencia de Datos (MICID)</a></td>
        <td>CUCEI, Universidad de Guadalajara (UDG)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong></strong></p><p>Especializados: <strong></strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Guadalajara</td>
        <td>Jalisco</td>
        <td><a href="https://www.cucei.udg.mx/maestrias/cienciadatos/convocatorias" target="_blank">Convocatoria</a></td>
        <td>Semestral</td>
        <td><span class="tag is-info is-light">Nueva</span> <span class="tag is-success is-light">2027</span> Convocatoria 2027-A; orientación a investigación, SNP.</td>
    </tr>
    <tr>
        <td><a href="https://www.fcfm.buap.mx/posgrados/oferta-educativa/micd" target="_blank">Investigación en Ciencia de Datos</a></td>
        <td>Facultad de Ciencias Físico Matemáticas (FCFM), Benemérita Universidad Autónoma de Puebla (BUAP)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>ML2, DL3</strong></p><p>Especializados: <strong></strong></p><p>Avanzados: <strong>Cuantica e IA, RL</strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Puebla</td>
        <td>Puebla</td>
        <td><a href="https://www.fcfm.buap.mx/posgrados/assets/docs/oferta-educativa/micd/Convocatoria-MICD-2027.pdf" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td><span class="tag is-info is-light">Nueva</span> <span class="tag is-success is-light">2027</span> Recepción ene–may 2027; sin colegiatura.</td>
    </tr>
    <tr>
        <td><a href="http://nogales.tecnm.mx/oferta-educativa/MSC.asp" target="_blank">Sistemas Computacionales</a></td>
        <td>Instituto Tecnológico de Nogales (TecNM)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>IA1, DL2o, </strong></p><p>Especializados: <strong>R2o, PLN2o, VC2o</strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Nogales</td>
        <td>Sonora</td>
        <td><a href="http://nogales.tecnm.mx/oferta-educativa/MSC.asp" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td></td>
    </tr>
    <tr>
        <td><a href="https://posgrados.misantla.tecnm.mx/msc_inicio.html" target="_blank">Sistemas Computacionales</a></td>
        <td>Instituto Tecnológico Superior de Misantla (TecNM)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>IA1</strong></p><p>Especializados: <strong></strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Misantla</td>
        <td>Veracruz</td>
        <td><a href="https://posgrados.misantla.tecnm.mx/msc_inicio.html" target="_blank">Convocatoria</a></td>
        <td>Anual</td>
        <td><span class="tag is-success is-light">2027</span> Procesos enero 2027; requiere EXANI-III.</td>
    </tr>
    <tr>
        <td><a href="https://www.cidetec.ipn.mx/oferta-educativa/maestria-tc/programa.html" target="_blank">Tecnología de Cómputo</a></td>
        <td>Centro de Innovación y Desarrollo Tecnológico en Cómputo (CIDETEC), Instituto Politécnico Nacional (IPN)</td>
        <td><div class="card"><div class="card-content p-2 is-size-7"><p>Básicos: <strong>DL1o, </strong></p><p>Especializados: <strong>VC1o, R1o</strong></p><p>Avanzados: <strong></strong></p><p>Transversales: <strong></strong></p></div></div></td>
        <td>Ciudad de México</td>
        <td>Ciudad de México</td>
        <td><a href="https://virtual.cidetec.ipn.mx/" target="_blank">Convocatoria</a></td>
        <td>Semestral</td>
        <td><span class="tag is-success is-light">2027</span> Convocatoria B27 abierta hasta abril 2027.</td>
    </tr>
	</tbody>
</table>

<script>
  new Tablesort(document.getElementById('table-maestrias-publicas-ia'));
  new Tablesort(document.getElementById('table-maestrias-publicas-otras'));
</script>
