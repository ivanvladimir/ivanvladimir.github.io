---
name: "Resultados Alianza 2"
date: 2024-09-17
draft: false
---

<script type="text/javascript" src="https://assets.pyecharts.org/assets/v5/echarts.min.js"></script>


# Histogramas de edades por ronda

<center>
<div id="1b9a76dc2f564cd587b19d77a30edea8" class="chart-container" style="width:900px; height:500px; "></div>
</center>

# Porcentaje de géneros por ronda

<center>
    <div id="7603b59a7ef84b83b14893ac0f827c5e" class="chart-container" style="width:900px; height:500px; "></div>
</center>    

# Frecuencias de palabras por ronda


<center>
    <div id="9a4e357a6d9a4f84a0a2ed6eb8cabb25" class="chart-container" style="width:900px; height:500px; "></div>
</center>  

# Longitued de textos por ronda

<center>
    <div id="47b6088092b145edab3287be89011590" class="chart-container" style="width:900px; height:500px; "></div>
</center>


<center>
    <div id="be8e4af1258243389be9c8adc7f13a26" class="chart-container" style="width:900px; height:500px; "></div>
<center>

# Frecuencia de puntuación por ronda

<certer>
    <div id="7e48ccd9184041c5b7fb2af9b1130db6" class="chart-container" style="width:900px; height:500px; "></div>
</center>

<center>
    <div id="df06ba1e45f040f7a7ce0fdb19f311ba" class="chart-container" style="width:900px; height:500px; "></div>
</center>


# Frecuencia de puntuaciones por documento y ronda

<center>
    <div id="1bc29c36953840acb4d1c7685a0fa024" class="chart-container" style="width:900px; height:500px; "></div>
</center>

<center>
    <div id="9c00d692adea4cb790a223dab56fea98" class="chart-container" style="width:900px; height:500px; "></div>
</center> 

# Porcentaje de puntuaciones por grupo y ronda


<center>
    <div id="117ccd5c712d45dba25e76c68f25230c" class="chart-container" style="width:900px; height:500px; "></div>
</center>    

<center>
    <div id="2f6ed26df619400b91c3176e0aac415f" class="chart-container" style="width:900px; height:500px; "></div>
</center>    


  # Porcentaje de puntuaciones por grupo y nivel

<center >
    <div id="c92b67de4cce4251b3a14b90915e4a0b" class="chart-container" style="width:900px; height:500px; "></div>
</center>    

<center>
    <div id="c758adcd3af74cecb9564b5c5656b68c" class="chart-container" style="width:900px; height:500px; "></div>
</center>    


  # Promedio conectores por nivel y ronda

<center>
    <div id="9fd16479abc443b6b459c383993d24b2" class="chart-container" style="width:900px; height:500px; "></div>
</center>    

<center>
    <div id="3fbafbc4c76f418c9ec24078f2b8bce4" class="chart-container" style="width:900px; height:500px; "></div>
</center>

  # Promedio uso de elementos de argumentaciós y ronda

<center >
    <div id="8c9e252e6f86427fb97a2673c3a1d66b" class="chart-container" style="width:900px; height:500px; "></div>
</center>

<center>
    <div id="791a4fbd85254b1f85683c056d9c8e6d" class="chart-container" style="width:900px; height:500px; "></div>
</center>


# Mapa de transcición entre elementos de argumentación

<center>
    <div id="de0ad10c095f45e39f7f8a17251807fb" class="chart-container" style="width:900px; height:500px; "></div>
</center>

<center>
    <div id="d673bf86375d41e8b9e555f87d21c534" class="chart-container" style="width:900px; height:500px; "></div>
</center>

# Grafo de transición entre elementos de argumentación

<center>
    <div id="beb7619aa1ea4443aed052c6f3b9dfe9" class="chart-container" style="width:900px; height:500px; "></div>
</center>

<center >
    <div id="071f4806983247b39dd1135ccea81c73" class="chart-container" style="width:900px; height:500px; "></div>
</center>

<script>
        var chart_071f4806983247b39dd1135ccea81c73 = echarts.init(
            document.getElementById('071f4806983247b39dd1135ccea81c73'), 'light', {renderer: 'canvas'});
        var option_071f4806983247b39dd1135ccea81c73 = {
    "animation": true,
    "animationThreshold": 2000,
    "animationDuration": 1000,
    "animationEasing": "cubicOut",
    "animationDelay": 0,
    "animationDurationUpdate": 300,
    "animationEasingUpdate": "cubicOut",
    "animationDelayUpdate": 0,
    "aria": {
        "enabled": false
    },
    "series": [
        {
            "type": "graph",
            "layout": "force",
            "symbolSize": 10,
            "circular": {
                "rotateLabel": false
            },
            "force": {
                "repulsion": 8000,
                "gravity": 0.2,
                "edgeLength": 30,
                "friction": 0.6,
                "layoutAnimation": true
            },
            "label": {
                "show": true,
                "margin": 8
            },
            "lineStyle": {
                "show": true,
                "width": 1,
                "opacity": 1,
                "curveness": 0.3,
                "type": "solid"
            },
            "roam": true,
            "draggable": false,
            "focusNodeAdjacency": true,
            "data": [
                {
                    "name": "Inicio",
                    "symbolSize": 50
                },
                {
                    "name": "postura",
                    "symbolSize": 50
                },
                {
                    "name": "aseveraci\u00f3n",
                    "symbolSize": 50
                },
                {
                    "name": "argumento",
                    "symbolSize": 50
                },
                {
                    "name": "ejemplificaci\u00f3n",
                    "symbolSize": 50
                },
                {
                    "name": "sin-sentido",
                    "symbolSize": 50
                },
                {
                    "name": "conector-logico",
                    "symbolSize": 50
                },
                {
                    "name": "peritexto",
                    "symbolSize": 50
                },
                {
                    "name": "Copiado",
                    "symbolSize": 50
                },
                {
                    "name": "Sospecha-copia",
                    "symbolSize": 50
                },
                {
                    "name": "Sospecha uso IAG",
                    "symbolSize": 50
                },
                {
                    "name": "conclusion",
                    "symbolSize": 50
                },
                {
                    "name": "organizador",
                    "symbolSize": 50
                },
                {
                    "name": "par\u00e1frasis",
                    "symbolSize": 50
                },
                {
                    "name": "Propuesta",
                    "symbolSize": 50
                },
                {
                    "name": "contra-argumento",
                    "symbolSize": 50
                },
                {
                    "name": "pregunta-retorica",
                    "symbolSize": 50
                },
                {
                    "name": "especificaci\u00f3n",
                    "symbolSize": 50
                },
                {
                    "name": "Copia-compa\u00f1ere",
                    "symbolSize": 50
                },
                {
                    "name": "Referencias",
                    "symbolSize": 50
                },
                {
                    "name": "FIN",
                    "symbolSize": 50
                }
            ],
            "edgeLabel": {
                "show": true,
                "position": "middle",
                "color": "black",
                "margin": 8,
                "fontSize": 12,
                "formatter": "{c}"
            },
            "edgeSymbol": [
                "",
                "arrow"
            ],
            "edgeSymbolSize": 30,
            "links": [
                {
                    "source": "Inicio",
                    "target": "postura",
                    "value": 51,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 11
                    }
                },
                {
                    "source": "Inicio",
                    "target": "aseveraci\u00f3n",
                    "value": 36,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 8
                    }
                },
                {
                    "source": "Inicio",
                    "target": "argumento",
                    "value": 20,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 5
                    }
                },
                {
                    "source": "Inicio",
                    "target": "ejemplificaci\u00f3n",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Inicio",
                    "target": "sin-sentido",
                    "value": 36,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 8
                    }
                },
                {
                    "source": "Inicio",
                    "target": "conector-logico",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Inicio",
                    "target": "peritexto",
                    "value": 25,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 6
                    }
                },
                {
                    "source": "Inicio",
                    "target": "Copiado",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Inicio",
                    "target": "Sospecha-copia",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Inicio",
                    "target": "Sospecha uso IAG",
                    "value": 16,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 4
                    }
                },
                {
                    "source": "Inicio",
                    "target": "organizador",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Inicio",
                    "target": "par\u00e1frasis",
                    "value": 7,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "Inicio",
                    "target": "Propuesta",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Inicio",
                    "target": "contra-argumento",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Inicio",
                    "target": "Copia-compa\u00f1ere",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Inicio",
                    "target": "FIN",
                    "value": 11,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 3
                    }
                },
                {
                    "source": "postura",
                    "target": "postura",
                    "value": 148,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 30
                    }
                },
                {
                    "source": "postura",
                    "target": "aseveraci\u00f3n",
                    "value": 69,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 14
                    }
                },
                {
                    "source": "postura",
                    "target": "argumento",
                    "value": 54,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 11
                    }
                },
                {
                    "source": "postura",
                    "target": "ejemplificaci\u00f3n",
                    "value": 32,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 7
                    }
                },
                {
                    "source": "postura",
                    "target": "sin-sentido",
                    "value": 16,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 4
                    }
                },
                {
                    "source": "postura",
                    "target": "conector-logico",
                    "value": 21,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 5
                    }
                },
                {
                    "source": "postura",
                    "target": "peritexto",
                    "value": 11,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 3
                    }
                },
                {
                    "source": "postura",
                    "target": "Copiado",
                    "value": 7,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "postura",
                    "target": "Sospecha-copia",
                    "value": 7,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "postura",
                    "target": "Sospecha uso IAG",
                    "value": 12,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 3
                    }
                },
                {
                    "source": "postura",
                    "target": "conclusion",
                    "value": 4,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "postura",
                    "target": "organizador",
                    "value": 5,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "postura",
                    "target": "par\u00e1frasis",
                    "value": 6,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "postura",
                    "target": "Propuesta",
                    "value": 6,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "postura",
                    "target": "pregunta-retorica",
                    "value": 4,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "postura",
                    "target": "especificaci\u00f3n",
                    "value": 5,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "postura",
                    "target": "Referencias",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "postura",
                    "target": "FIN",
                    "value": 61,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 13
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "postura",
                    "value": 64,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 13
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "aseveraci\u00f3n",
                    "value": 70,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 15
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "argumento",
                    "value": 32,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 7
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "ejemplificaci\u00f3n",
                    "value": 32,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 7
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "sin-sentido",
                    "value": 6,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "conector-logico",
                    "value": 23,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 5
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "peritexto",
                    "value": 5,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "Copiado",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "Sospecha-copia",
                    "value": 5,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "Sospecha uso IAG",
                    "value": 9,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "conclusion",
                    "value": 8,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "organizador",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "par\u00e1frasis",
                    "value": 4,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "Propuesta",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "pregunta-retorica",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "FIN",
                    "value": 19,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 4
                    }
                },
                {
                    "source": "argumento",
                    "target": "postura",
                    "value": 49,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 10
                    }
                },
                {
                    "source": "argumento",
                    "target": "aseveraci\u00f3n",
                    "value": 24,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 5
                    }
                },
                {
                    "source": "argumento",
                    "target": "argumento",
                    "value": 39,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 8
                    }
                },
                {
                    "source": "argumento",
                    "target": "ejemplificaci\u00f3n",
                    "value": 13,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 3
                    }
                },
                {
                    "source": "argumento",
                    "target": "sin-sentido",
                    "value": 4,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "argumento",
                    "target": "conector-logico",
                    "value": 6,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "argumento",
                    "target": "peritexto",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "argumento",
                    "target": "Copiado",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "argumento",
                    "target": "Sospecha-copia",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "argumento",
                    "target": "Sospecha uso IAG",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "argumento",
                    "target": "conclusion",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "argumento",
                    "target": "organizador",
                    "value": 5,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "argumento",
                    "target": "par\u00e1frasis",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "argumento",
                    "target": "Propuesta",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "argumento",
                    "target": "contra-argumento",
                    "value": 4,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "argumento",
                    "target": "especificaci\u00f3n",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "argumento",
                    "target": "FIN",
                    "value": 34,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 7
                    }
                },
                {
                    "source": "ejemplificaci\u00f3n",
                    "target": "postura",
                    "value": 34,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 7
                    }
                },
                {
                    "source": "ejemplificaci\u00f3n",
                    "target": "aseveraci\u00f3n",
                    "value": 13,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 3
                    }
                },
                {
                    "source": "ejemplificaci\u00f3n",
                    "target": "argumento",
                    "value": 13,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 3
                    }
                },
                {
                    "source": "ejemplificaci\u00f3n",
                    "target": "ejemplificaci\u00f3n",
                    "value": 7,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "ejemplificaci\u00f3n",
                    "target": "conector-logico",
                    "value": 12,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 3
                    }
                },
                {
                    "source": "ejemplificaci\u00f3n",
                    "target": "Copiado",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "ejemplificaci\u00f3n",
                    "target": "Sospecha uso IAG",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "ejemplificaci\u00f3n",
                    "target": "conclusion",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "ejemplificaci\u00f3n",
                    "target": "organizador",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "ejemplificaci\u00f3n",
                    "target": "par\u00e1frasis",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "ejemplificaci\u00f3n",
                    "target": "contra-argumento",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "ejemplificaci\u00f3n",
                    "target": "FIN",
                    "value": 9,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "sin-sentido",
                    "target": "postura",
                    "value": 32,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 7
                    }
                },
                {
                    "source": "sin-sentido",
                    "target": "aseveraci\u00f3n",
                    "value": 10,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 3
                    }
                },
                {
                    "source": "sin-sentido",
                    "target": "argumento",
                    "value": 5,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "sin-sentido",
                    "target": "ejemplificaci\u00f3n",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "sin-sentido",
                    "target": "sin-sentido",
                    "value": 21,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 5
                    }
                },
                {
                    "source": "sin-sentido",
                    "target": "peritexto",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "sin-sentido",
                    "target": "Copiado",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "sin-sentido",
                    "target": "Sospecha uso IAG",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "sin-sentido",
                    "target": "Propuesta",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "sin-sentido",
                    "target": "FIN",
                    "value": 18,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 4
                    }
                },
                {
                    "source": "conector-logico",
                    "target": "postura",
                    "value": 30,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 7
                    }
                },
                {
                    "source": "conector-logico",
                    "target": "aseveraci\u00f3n",
                    "value": 24,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 5
                    }
                },
                {
                    "source": "conector-logico",
                    "target": "argumento",
                    "value": 6,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "conector-logico",
                    "target": "ejemplificaci\u00f3n",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conector-logico",
                    "target": "sin-sentido",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conector-logico",
                    "target": "conector-logico",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conector-logico",
                    "target": "peritexto",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conector-logico",
                    "target": "Propuesta",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conector-logico",
                    "target": "contra-argumento",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conector-logico",
                    "target": "pregunta-retorica",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conector-logico",
                    "target": "FIN",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "peritexto",
                    "target": "postura",
                    "value": 16,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 4
                    }
                },
                {
                    "source": "peritexto",
                    "target": "aseveraci\u00f3n",
                    "value": 9,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "peritexto",
                    "target": "argumento",
                    "value": 6,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "peritexto",
                    "target": "ejemplificaci\u00f3n",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "peritexto",
                    "target": "sin-sentido",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "peritexto",
                    "target": "peritexto",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "peritexto",
                    "target": "Copiado",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "peritexto",
                    "target": "Sospecha-copia",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "peritexto",
                    "target": "Sospecha uso IAG",
                    "value": 4,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "peritexto",
                    "target": "organizador",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "peritexto",
                    "target": "par\u00e1frasis",
                    "value": 6,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "peritexto",
                    "target": "Propuesta",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "peritexto",
                    "target": "FIN",
                    "value": 8,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "Copiado",
                    "target": "postura",
                    "value": 4,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Copiado",
                    "target": "aseveraci\u00f3n",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Copiado",
                    "target": "argumento",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Copiado",
                    "target": "sin-sentido",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Copiado",
                    "target": "conector-logico",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Copiado",
                    "target": "Copiado",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Copiado",
                    "target": "Sospecha-copia",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Copiado",
                    "target": "Sospecha uso IAG",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Copiado",
                    "target": "organizador",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Copiado",
                    "target": "FIN",
                    "value": 14,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 3
                    }
                },
                {
                    "source": "Sospecha-copia",
                    "target": "postura",
                    "value": 5,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "Sospecha-copia",
                    "target": "aseveraci\u00f3n",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Sospecha-copia",
                    "target": "argumento",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Sospecha-copia",
                    "target": "ejemplificaci\u00f3n",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Sospecha-copia",
                    "target": "sin-sentido",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Sospecha-copia",
                    "target": "peritexto",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Sospecha-copia",
                    "target": "Copiado",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Sospecha-copia",
                    "target": "Sospecha-copia",
                    "value": 9,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "Sospecha-copia",
                    "target": "Sospecha uso IAG",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Sospecha-copia",
                    "target": "par\u00e1frasis",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Sospecha-copia",
                    "target": "FIN",
                    "value": 7,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "Sospecha uso IAG",
                    "target": "postura",
                    "value": 8,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "Sospecha uso IAG",
                    "target": "aseveraci\u00f3n",
                    "value": 6,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "Sospecha uso IAG",
                    "target": "argumento",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Sospecha uso IAG",
                    "target": "ejemplificaci\u00f3n",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Sospecha uso IAG",
                    "target": "sin-sentido",
                    "value": 4,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Sospecha uso IAG",
                    "target": "conector-logico",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Sospecha uso IAG",
                    "target": "peritexto",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Sospecha uso IAG",
                    "target": "Copiado",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Sospecha uso IAG",
                    "target": "Sospecha-copia",
                    "value": 5,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "Sospecha uso IAG",
                    "target": "Sospecha uso IAG",
                    "value": 13,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 3
                    }
                },
                {
                    "source": "Sospecha uso IAG",
                    "target": "conclusion",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Sospecha uso IAG",
                    "target": "organizador",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Sospecha uso IAG",
                    "target": "par\u00e1frasis",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Sospecha uso IAG",
                    "target": "Copia-compa\u00f1ere",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Sospecha uso IAG",
                    "target": "FIN",
                    "value": 17,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 4
                    }
                },
                {
                    "source": "conclusion",
                    "target": "postura",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conclusion",
                    "target": "aseveraci\u00f3n",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conclusion",
                    "target": "argumento",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conclusion",
                    "target": "conector-logico",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conclusion",
                    "target": "peritexto",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conclusion",
                    "target": "conclusion",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conclusion",
                    "target": "par\u00e1frasis",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conclusion",
                    "target": "FIN",
                    "value": 10,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 3
                    }
                },
                {
                    "source": "organizador",
                    "target": "postura",
                    "value": 6,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "organizador",
                    "target": "aseveraci\u00f3n",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "organizador",
                    "target": "argumento",
                    "value": 9,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "organizador",
                    "target": "peritexto",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "organizador",
                    "target": "Sospecha uso IAG",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "organizador",
                    "target": "conclusion",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "organizador",
                    "target": "organizador",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "organizador",
                    "target": "Propuesta",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "par\u00e1frasis",
                    "target": "postura",
                    "value": 7,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "par\u00e1frasis",
                    "target": "aseveraci\u00f3n",
                    "value": 4,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "par\u00e1frasis",
                    "target": "ejemplificaci\u00f3n",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "par\u00e1frasis",
                    "target": "sin-sentido",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "par\u00e1frasis",
                    "target": "peritexto",
                    "value": 6,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "par\u00e1frasis",
                    "target": "Copiado",
                    "value": 4,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "par\u00e1frasis",
                    "target": "Sospecha-copia",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "par\u00e1frasis",
                    "target": "Sospecha uso IAG",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "par\u00e1frasis",
                    "target": "par\u00e1frasis",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "par\u00e1frasis",
                    "target": "Propuesta",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Propuesta",
                    "target": "postura",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Propuesta",
                    "target": "aseveraci\u00f3n",
                    "value": 5,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "Propuesta",
                    "target": "argumento",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Propuesta",
                    "target": "Copiado",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Propuesta",
                    "target": "Sospecha uso IAG",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Propuesta",
                    "target": "conclusion",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Propuesta",
                    "target": "Propuesta",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Propuesta",
                    "target": "FIN",
                    "value": 6,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "contra-argumento",
                    "target": "postura",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "contra-argumento",
                    "target": "aseveraci\u00f3n",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "contra-argumento",
                    "target": "Copiado",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "contra-argumento",
                    "target": "organizador",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "contra-argumento",
                    "target": "contra-argumento",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "contra-argumento",
                    "target": "FIN",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "pregunta-retorica",
                    "target": "postura",
                    "value": 5,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "pregunta-retorica",
                    "target": "aseveraci\u00f3n",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "pregunta-retorica",
                    "target": "ejemplificaci\u00f3n",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "pregunta-retorica",
                    "target": "pregunta-retorica",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "pregunta-retorica",
                    "target": "FIN",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "especificaci\u00f3n",
                    "target": "postura",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "especificaci\u00f3n",
                    "target": "aseveraci\u00f3n",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "especificaci\u00f3n",
                    "target": "ejemplificaci\u00f3n",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "especificaci\u00f3n",
                    "target": "Copiado",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Copia-compa\u00f1ere",
                    "target": "argumento",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Copia-compa\u00f1ere",
                    "target": "conector-logico",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Copia-compa\u00f1ere",
                    "target": "Copia-compa\u00f1ere",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Referencias",
                    "target": "postura",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Referencias",
                    "target": "Sospecha uso IAG",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                }
            ]
        }
    ],
    "legend": [
        {
            "data": [],
            "selected": {},
            "show": false,
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "itemWidth": 25,
            "itemHeight": 14,
            "backgroundColor": "transparent",
            "borderColor": "#ccc",
            "borderRadius": 0,
            "pageButtonItemGap": 5,
            "pageButtonPosition": "end",
            "pageFormatter": "{current}/{total}",
            "pageIconColor": "#2f4554",
            "pageIconInactiveColor": "#aaa",
            "pageIconSize": 15,
            "animationDurationUpdate": 800,
            "selector": false,
            "selectorPosition": "auto",
            "selectorItemGap": 7,
            "selectorButtonGap": 10
        }
    ],
    "tooltip": {
        "show": true,
        "trigger": "item",
        "triggerOn": "mousemove|click",
        "axisPointer": {
            "type": "line"
        },
        "showContent": true,
        "alwaysShowContent": false,
        "showDelay": 0,
        "hideDelay": 100,
        "enterable": false,
        "confine": false,
        "appendToBody": false,
        "transitionDuration": 0.4,
        "textStyle": {
            "fontSize": 14
        },
        "borderWidth": 0,
        "padding": 5,
        "order": "seriesAsc"
    },
    "title": [
        {
            "show": true,
            "text": "Grafo entre elementos de argumentaci\u00f3n Ronda 2",
            "target": "blank",
            "subtext": "Por elemento",
            "subtarget": "blank",
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "textAlign": "auto",
            "textVerticalAlign": "auto",
            "triggerEvent": false
        }
    ],
    "toolbox": {
        "show": true,
        "orient": "horizontal",
        "itemSize": 15,
        "itemGap": 10,
        "left": "80%",
        "top": "0%",
        "feature": {
            "saveAsImage": {
                "type": "png",
                "backgroundColor": "auto",
                "connectedBackgroundColor": "#fff",
                "show": true,
                "title": "Bajar imagen",
                "pixelRatio": 1
            },
            "restore": {
                "show": true,
                "title": "Restaurar"
            },
            "dataView": {
                "show": true,
                "title": "Ver datos",
                "readOnly": false,
                "lang": [
                    "Ver datos",
                    "Cerrar",
                    "Actualizar"
                ],
                "backgroundColor": "#fff",
                "textareaColor": "#fff",
                "textareaBorderColor": "#333",
                "textColor": "#000",
                "buttonColor": "#c23531",
                "buttonTextColor": "#fff"
            },
            "dataZoom": {
                "show": true,
                "title": {
                    "zoom": "Acercarse",
                    "back": "Alejarse"
                },
                "icon": {},
                "filterMode": "filter"
            },
            "magicType": {
                "show": true,
                "type": [],
                "title": {
                    "line": "Linea",
                    "bar": "barra",
                    "stack": "\u5207\u6362\u4e3a\u5806\u53e0",
                    "tiled": "\u5207\u6362\u4e3a\u5e73\u94fa"
                },
                "icon": {}
            }
        }
    }
};
        chart_071f4806983247b39dd1135ccea81c73.setOption(option_071f4806983247b39dd1135ccea81c73);
</script>

<script>
        var chart_beb7619aa1ea4443aed052c6f3b9dfe9 = echarts.init(
            document.getElementById('beb7619aa1ea4443aed052c6f3b9dfe9'), 'light', {renderer: 'canvas'});
        var option_beb7619aa1ea4443aed052c6f3b9dfe9 = {
    "animation": true,
    "animationThreshold": 2000,
    "animationDuration": 1000,
    "animationEasing": "cubicOut",
    "animationDelay": 0,
    "animationDurationUpdate": 300,
    "animationEasingUpdate": "cubicOut",
    "animationDelayUpdate": 0,
    "aria": {
        "enabled": false
    },
    "series": [
        {
            "type": "graph",
            "layout": "force",
            "symbolSize": 10,
            "circular": {
                "rotateLabel": false
            },
            "force": {
                "repulsion": 8000,
                "gravity": 0.2,
                "edgeLength": 30,
                "friction": 0.6,
                "layoutAnimation": true
            },
            "label": {
                "show": true,
                "margin": 8
            },
            "lineStyle": {
                "show": true,
                "width": 1,
                "opacity": 1,
                "curveness": 0.3,
                "type": "solid"
            },
            "roam": true,
            "draggable": false,
            "focusNodeAdjacency": true,
            "data": [
                {
                    "name": "Inicio",
                    "symbolSize": 50
                },
                {
                    "name": "postura",
                    "symbolSize": 50
                },
                {
                    "name": "aseveraci\u00f3n",
                    "symbolSize": 50
                },
                {
                    "name": "argumento",
                    "symbolSize": 50
                },
                {
                    "name": "ejemplificaci\u00f3n",
                    "symbolSize": 50
                },
                {
                    "name": "sin-sentido",
                    "symbolSize": 50
                },
                {
                    "name": "conector-logico",
                    "symbolSize": 50
                },
                {
                    "name": "peritexto",
                    "symbolSize": 50
                },
                {
                    "name": "Copiado",
                    "symbolSize": 50
                },
                {
                    "name": "Sospecha-copia",
                    "symbolSize": 50
                },
                {
                    "name": "Sospecha uso IAG",
                    "symbolSize": 50
                },
                {
                    "name": "conclusion",
                    "symbolSize": 50
                },
                {
                    "name": "organizador",
                    "symbolSize": 50
                },
                {
                    "name": "par\u00e1frasis",
                    "symbolSize": 50
                },
                {
                    "name": "Propuesta",
                    "symbolSize": 50
                },
                {
                    "name": "contra-argumento",
                    "symbolSize": 50
                },
                {
                    "name": "pregunta-retorica",
                    "symbolSize": 50
                },
                {
                    "name": "especificaci\u00f3n",
                    "symbolSize": 50
                },
                {
                    "name": "Copia-compa\u00f1ere",
                    "symbolSize": 50
                },
                {
                    "name": "Referencias",
                    "symbolSize": 50
                },
                {
                    "name": "FIN",
                    "symbolSize": 50
                }
            ],
            "edgeLabel": {
                "show": true,
                "position": "middle",
                "color": "black",
                "margin": 8,
                "fontSize": 12,
                "formatter": "{c}"
            },
            "edgeSymbol": [
                "",
                "arrow"
            ],
            "edgeSymbolSize": 30,
            "links": [
                {
                    "source": "Inicio",
                    "target": "postura",
                    "value": 40,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 9
                    }
                },
                {
                    "source": "Inicio",
                    "target": "aseveraci\u00f3n",
                    "value": 10,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 3
                    }
                },
                {
                    "source": "Inicio",
                    "target": "argumento",
                    "value": 14,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 3
                    }
                },
                {
                    "source": "Inicio",
                    "target": "ejemplificaci\u00f3n",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Inicio",
                    "target": "sin-sentido",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Inicio",
                    "target": "conector-logico",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Inicio",
                    "target": "peritexto",
                    "value": 8,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "Inicio",
                    "target": "Copiado",
                    "value": 15,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 4
                    }
                },
                {
                    "source": "Inicio",
                    "target": "Sospecha-copia",
                    "value": 5,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "Inicio",
                    "target": "conclusion",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Inicio",
                    "target": "par\u00e1frasis",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Inicio",
                    "target": "especificaci\u00f3n",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Inicio",
                    "target": "Copia-compa\u00f1ere",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Inicio",
                    "target": "FIN",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "postura",
                    "target": "postura",
                    "value": 88,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 18
                    }
                },
                {
                    "source": "postura",
                    "target": "aseveraci\u00f3n",
                    "value": 28,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 6
                    }
                },
                {
                    "source": "postura",
                    "target": "argumento",
                    "value": 44,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 9
                    }
                },
                {
                    "source": "postura",
                    "target": "ejemplificaci\u00f3n",
                    "value": 5,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "postura",
                    "target": "conector-logico",
                    "value": 4,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "postura",
                    "target": "peritexto",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "postura",
                    "target": "Copiado",
                    "value": 5,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "postura",
                    "target": "Sospecha-copia",
                    "value": 5,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "postura",
                    "target": "conclusion",
                    "value": 9,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "postura",
                    "target": "organizador",
                    "value": 10,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 3
                    }
                },
                {
                    "source": "postura",
                    "target": "par\u00e1frasis",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "postura",
                    "target": "contra-argumento",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "postura",
                    "target": "pregunta-retorica",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "postura",
                    "target": "Copia-compa\u00f1ere",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "postura",
                    "target": "FIN",
                    "value": 27,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 6
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "postura",
                    "value": 22,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 5
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "aseveraci\u00f3n",
                    "value": 32,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 7
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "argumento",
                    "value": 12,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 3
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "ejemplificaci\u00f3n",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "conector-logico",
                    "value": 5,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "peritexto",
                    "value": 4,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "Copiado",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "Sospecha-copia",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "conclusion",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "contra-argumento",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "pregunta-retorica",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "Copia-compa\u00f1ere",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "aseveraci\u00f3n",
                    "target": "FIN",
                    "value": 18,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 4
                    }
                },
                {
                    "source": "argumento",
                    "target": "postura",
                    "value": 33,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 7
                    }
                },
                {
                    "source": "argumento",
                    "target": "aseveraci\u00f3n",
                    "value": 13,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 3
                    }
                },
                {
                    "source": "argumento",
                    "target": "argumento",
                    "value": 31,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 7
                    }
                },
                {
                    "source": "argumento",
                    "target": "ejemplificaci\u00f3n",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "argumento",
                    "target": "sin-sentido",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "argumento",
                    "target": "conector-logico",
                    "value": 5,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "argumento",
                    "target": "peritexto",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "argumento",
                    "target": "Copiado",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "argumento",
                    "target": "Sospecha-copia",
                    "value": 4,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "argumento",
                    "target": "conclusion",
                    "value": 6,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "argumento",
                    "target": "organizador",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "argumento",
                    "target": "par\u00e1frasis",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "argumento",
                    "target": "contra-argumento",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "argumento",
                    "target": "pregunta-retorica",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "argumento",
                    "target": "especificaci\u00f3n",
                    "value": 4,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "argumento",
                    "target": "FIN",
                    "value": 18,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 4
                    }
                },
                {
                    "source": "ejemplificaci\u00f3n",
                    "target": "postura",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "ejemplificaci\u00f3n",
                    "target": "aseveraci\u00f3n",
                    "value": 5,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "ejemplificaci\u00f3n",
                    "target": "argumento",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "ejemplificaci\u00f3n",
                    "target": "ejemplificaci\u00f3n",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "ejemplificaci\u00f3n",
                    "target": "conector-logico",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "ejemplificaci\u00f3n",
                    "target": "peritexto",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "ejemplificaci\u00f3n",
                    "target": "FIN",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "sin-sentido",
                    "target": "FIN",
                    "value": 4,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conector-logico",
                    "target": "postura",
                    "value": 11,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 3
                    }
                },
                {
                    "source": "conector-logico",
                    "target": "aseveraci\u00f3n",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conector-logico",
                    "target": "argumento",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conector-logico",
                    "target": "conector-logico",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conector-logico",
                    "target": "peritexto",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conector-logico",
                    "target": "Copiado",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conector-logico",
                    "target": "conclusion",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conector-logico",
                    "target": "organizador",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conector-logico",
                    "target": "contra-argumento",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "peritexto",
                    "target": "postura",
                    "value": 9,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "peritexto",
                    "target": "aseveraci\u00f3n",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "peritexto",
                    "target": "argumento",
                    "value": 5,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "peritexto",
                    "target": "conector-logico",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "peritexto",
                    "target": "peritexto",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "peritexto",
                    "target": "Copiado",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "peritexto",
                    "target": "Sospecha-copia",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "peritexto",
                    "target": "FIN",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Copiado",
                    "target": "postura",
                    "value": 9,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "Copiado",
                    "target": "aseveraci\u00f3n",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Copiado",
                    "target": "argumento",
                    "value": 4,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Copiado",
                    "target": "ejemplificaci\u00f3n",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Copiado",
                    "target": "sin-sentido",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Copiado",
                    "target": "conector-logico",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Copiado",
                    "target": "peritexto",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Copiado",
                    "target": "Copiado",
                    "value": 17,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 4
                    }
                },
                {
                    "source": "Copiado",
                    "target": "Sospecha-copia",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Copiado",
                    "target": "FIN",
                    "value": 11,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 3
                    }
                },
                {
                    "source": "Sospecha-copia",
                    "target": "postura",
                    "value": 4,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Sospecha-copia",
                    "target": "aseveraci\u00f3n",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Sospecha-copia",
                    "target": "argumento",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Sospecha-copia",
                    "target": "peritexto",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Sospecha-copia",
                    "target": "Copiado",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Sospecha-copia",
                    "target": "Sospecha-copia",
                    "value": 11,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 3
                    }
                },
                {
                    "source": "Sospecha-copia",
                    "target": "conclusion",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Sospecha-copia",
                    "target": "organizador",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Sospecha-copia",
                    "target": "FIN",
                    "value": 8,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "conclusion",
                    "target": "postura",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conclusion",
                    "target": "aseveraci\u00f3n",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conclusion",
                    "target": "argumento",
                    "value": 4,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conclusion",
                    "target": "sin-sentido",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conclusion",
                    "target": "peritexto",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conclusion",
                    "target": "Sospecha-copia",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conclusion",
                    "target": "organizador",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "conclusion",
                    "target": "FIN",
                    "value": 5,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "organizador",
                    "target": "postura",
                    "value": 6,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 2
                    }
                },
                {
                    "source": "organizador",
                    "target": "aseveraci\u00f3n",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "organizador",
                    "target": "argumento",
                    "value": 4,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "organizador",
                    "target": "ejemplificaci\u00f3n",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "organizador",
                    "target": "conector-logico",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "organizador",
                    "target": "conclusion",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "organizador",
                    "target": "organizador",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "organizador",
                    "target": "especificaci\u00f3n",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "par\u00e1frasis",
                    "target": "postura",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "par\u00e1frasis",
                    "target": "aseveraci\u00f3n",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "par\u00e1frasis",
                    "target": "Copiado",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "par\u00e1frasis",
                    "target": "organizador",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "contra-argumento",
                    "target": "postura",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "contra-argumento",
                    "target": "argumento",
                    "value": 3,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "contra-argumento",
                    "target": "FIN",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "pregunta-retorica",
                    "target": "postura",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "pregunta-retorica",
                    "target": "aseveraci\u00f3n",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "pregunta-retorica",
                    "target": "argumento",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "pregunta-retorica",
                    "target": "Copiado",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "especificaci\u00f3n",
                    "target": "postura",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "especificaci\u00f3n",
                    "target": "argumento",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "especificaci\u00f3n",
                    "target": "conector-logico",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "especificaci\u00f3n",
                    "target": "par\u00e1frasis",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "especificaci\u00f3n",
                    "target": "FIN",
                    "value": 2,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Copia-compa\u00f1ere",
                    "target": "postura",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Copia-compa\u00f1ere",
                    "target": "ejemplificaci\u00f3n",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                },
                {
                    "source": "Copia-compa\u00f1ere",
                    "target": "Sospecha-copia",
                    "value": 1,
                    "symbol": [
                        "circle",
                        "arrow"
                    ],
                    "lineStyle": {
                        "width": 1
                    }
                }
            ]
        }
    ],
    "legend": [
        {
            "data": [],
            "selected": {},
            "show": false,
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "itemWidth": 25,
            "itemHeight": 14,
            "backgroundColor": "transparent",
            "borderColor": "#ccc",
            "borderRadius": 0,
            "pageButtonItemGap": 5,
            "pageButtonPosition": "end",
            "pageFormatter": "{current}/{total}",
            "pageIconColor": "#2f4554",
            "pageIconInactiveColor": "#aaa",
            "pageIconSize": 15,
            "animationDurationUpdate": 800,
            "selector": false,
            "selectorPosition": "auto",
            "selectorItemGap": 7,
            "selectorButtonGap": 10
        }
    ],
    "tooltip": {
        "show": true,
        "trigger": "item",
        "triggerOn": "mousemove|click",
        "axisPointer": {
            "type": "line"
        },
        "showContent": true,
        "alwaysShowContent": false,
        "showDelay": 0,
        "hideDelay": 100,
        "enterable": false,
        "confine": false,
        "appendToBody": false,
        "transitionDuration": 0.4,
        "textStyle": {
            "fontSize": 14
        },
        "borderWidth": 0,
        "padding": 5,
        "order": "seriesAsc"
    },
    "title": [
        {
            "show": true,
            "text": "Grafo entre elementos de argumentaci\u00f3n Ronda 1",
            "target": "blank",
            "subtext": "Por elemento",
            "subtarget": "blank",
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "textAlign": "auto",
            "textVerticalAlign": "auto",
            "triggerEvent": false
        }
    ],
    "toolbox": {
        "show": true,
        "orient": "horizontal",
        "itemSize": 15,
        "itemGap": 10,
        "left": "80%",
        "top": "0%",
        "feature": {
            "saveAsImage": {
                "type": "png",
                "backgroundColor": "auto",
                "connectedBackgroundColor": "#fff",
                "show": true,
                "title": "Bajar imagen",
                "pixelRatio": 1
            },
            "restore": {
                "show": true,
                "title": "Restaurar"
            },
            "dataView": {
                "show": true,
                "title": "Ver datos",
                "readOnly": false,
                "lang": [
                    "Ver datos",
                    "Cerrar",
                    "Actualizar"
                ],
                "backgroundColor": "#fff",
                "textareaColor": "#fff",
                "textareaBorderColor": "#333",
                "textColor": "#000",
                "buttonColor": "#c23531",
                "buttonTextColor": "#fff"
            },
            "dataZoom": {
                "show": true,
                "title": {
                    "zoom": "Acercarse",
                    "back": "Alejarse"
                },
                "icon": {},
                "filterMode": "filter"
            },
            "magicType": {
                "show": true,
                "type": [],
                "title": {
                    "line": "Linea",
                    "bar": "barra",
                    "stack": "\u5207\u6362\u4e3a\u5806\u53e0",
                    "tiled": "\u5207\u6362\u4e3a\u5e73\u94fa"
                },
                "icon": {}
            }
        }
    }
};
        chart_beb7619aa1ea4443aed052c6f3b9dfe9.setOption(option_beb7619aa1ea4443aed052c6f3b9dfe9);
</script>

<script>
        var chart_d673bf86375d41e8b9e555f87d21c534 = echarts.init(
            document.getElementById('d673bf86375d41e8b9e555f87d21c534'), 'white', {renderer: 'canvas'});
        var option_d673bf86375d41e8b9e555f87d21c534 = {
    "animation": true,
    "animationThreshold": 2000,
    "animationDuration": 1000,
    "animationEasing": "cubicOut",
    "animationDelay": 0,
    "animationDurationUpdate": 300,
    "animationEasingUpdate": "cubicOut",
    "animationDelayUpdate": 0,
    "aria": {
        "enabled": false
    },
    "color": [
        "#5470c6",
        "#91cc75",
        "#fac858",
        "#ee6666",
        "#73c0de",
        "#3ba272",
        "#fc8452",
        "#9a60b4",
        "#ea7ccc"
    ],
    "series": [
        {
            "type": "heatmap",
            "name": "Ronda 2",
            "coordinateSystem": "cartesian2d",
            "data": [
                [
                    0,
                    0,
                    0
                ],
                [
                    1,
                    0,
                    51
                ],
                [
                    2,
                    0,
                    36
                ],
                [
                    3,
                    0,
                    20
                ],
                [
                    4,
                    0,
                    2
                ],
                [
                    5,
                    0,
                    36
                ],
                [
                    6,
                    0,
                    1
                ],
                [
                    7,
                    0,
                    25
                ],
                [
                    8,
                    0,
                    2
                ],
                [
                    9,
                    0,
                    2
                ],
                [
                    10,
                    0,
                    16
                ],
                [
                    11,
                    0,
                    0
                ],
                [
                    12,
                    0,
                    3
                ],
                [
                    13,
                    0,
                    7
                ],
                [
                    14,
                    0,
                    3
                ],
                [
                    15,
                    0,
                    1
                ],
                [
                    16,
                    0,
                    0
                ],
                [
                    17,
                    0,
                    0
                ],
                [
                    18,
                    0,
                    1
                ],
                [
                    19,
                    0,
                    0
                ],
                [
                    20,
                    0,
                    11
                ],
                [
                    0,
                    1,
                    0
                ],
                [
                    1,
                    1,
                    148
                ],
                [
                    2,
                    1,
                    69
                ],
                [
                    3,
                    1,
                    54
                ],
                [
                    4,
                    1,
                    32
                ],
                [
                    5,
                    1,
                    16
                ],
                [
                    6,
                    1,
                    21
                ],
                [
                    7,
                    1,
                    11
                ],
                [
                    8,
                    1,
                    7
                ],
                [
                    9,
                    1,
                    7
                ],
                [
                    10,
                    1,
                    12
                ],
                [
                    11,
                    1,
                    4
                ],
                [
                    12,
                    1,
                    5
                ],
                [
                    13,
                    1,
                    6
                ],
                [
                    14,
                    1,
                    6
                ],
                [
                    15,
                    1,
                    0
                ],
                [
                    16,
                    1,
                    4
                ],
                [
                    17,
                    1,
                    5
                ],
                [
                    18,
                    1,
                    0
                ],
                [
                    19,
                    1,
                    2
                ],
                [
                    20,
                    1,
                    61
                ],
                [
                    0,
                    2,
                    0
                ],
                [
                    1,
                    2,
                    64
                ],
                [
                    2,
                    2,
                    70
                ],
                [
                    3,
                    2,
                    32
                ],
                [
                    4,
                    2,
                    32
                ],
                [
                    5,
                    2,
                    6
                ],
                [
                    6,
                    2,
                    23
                ],
                [
                    7,
                    2,
                    5
                ],
                [
                    8,
                    2,
                    1
                ],
                [
                    9,
                    2,
                    5
                ],
                [
                    10,
                    2,
                    9
                ],
                [
                    11,
                    2,
                    8
                ],
                [
                    12,
                    2,
                    3
                ],
                [
                    13,
                    2,
                    4
                ],
                [
                    14,
                    2,
                    1
                ],
                [
                    15,
                    2,
                    0
                ],
                [
                    16,
                    2,
                    3
                ],
                [
                    17,
                    2,
                    0
                ],
                [
                    18,
                    2,
                    0
                ],
                [
                    19,
                    2,
                    0
                ],
                [
                    20,
                    2,
                    19
                ],
                [
                    0,
                    3,
                    0
                ],
                [
                    1,
                    3,
                    49
                ],
                [
                    2,
                    3,
                    24
                ],
                [
                    3,
                    3,
                    39
                ],
                [
                    4,
                    3,
                    13
                ],
                [
                    5,
                    3,
                    4
                ],
                [
                    6,
                    3,
                    6
                ],
                [
                    7,
                    3,
                    1
                ],
                [
                    8,
                    3,
                    3
                ],
                [
                    9,
                    3,
                    2
                ],
                [
                    10,
                    3,
                    2
                ],
                [
                    11,
                    3,
                    3
                ],
                [
                    12,
                    3,
                    5
                ],
                [
                    13,
                    3,
                    1
                ],
                [
                    14,
                    3,
                    3
                ],
                [
                    15,
                    3,
                    4
                ],
                [
                    16,
                    3,
                    0
                ],
                [
                    17,
                    3,
                    1
                ],
                [
                    18,
                    3,
                    0
                ],
                [
                    19,
                    3,
                    0
                ],
                [
                    20,
                    3,
                    34
                ],
                [
                    0,
                    4,
                    0
                ],
                [
                    1,
                    4,
                    34
                ],
                [
                    2,
                    4,
                    13
                ],
                [
                    3,
                    4,
                    13
                ],
                [
                    4,
                    4,
                    7
                ],
                [
                    5,
                    4,
                    0
                ],
                [
                    6,
                    4,
                    12
                ],
                [
                    7,
                    4,
                    0
                ],
                [
                    8,
                    4,
                    3
                ],
                [
                    9,
                    4,
                    0
                ],
                [
                    10,
                    4,
                    1
                ],
                [
                    11,
                    4,
                    3
                ],
                [
                    12,
                    4,
                    1
                ],
                [
                    13,
                    4,
                    1
                ],
                [
                    14,
                    4,
                    0
                ],
                [
                    15,
                    4,
                    1
                ],
                [
                    16,
                    4,
                    0
                ],
                [
                    17,
                    4,
                    0
                ],
                [
                    18,
                    4,
                    0
                ],
                [
                    19,
                    4,
                    0
                ],
                [
                    20,
                    4,
                    9
                ],
                [
                    0,
                    5,
                    0
                ],
                [
                    1,
                    5,
                    32
                ],
                [
                    2,
                    5,
                    10
                ],
                [
                    3,
                    5,
                    5
                ],
                [
                    4,
                    5,
                    1
                ],
                [
                    5,
                    5,
                    21
                ],
                [
                    6,
                    5,
                    0
                ],
                [
                    7,
                    5,
                    2
                ],
                [
                    8,
                    5,
                    3
                ],
                [
                    9,
                    5,
                    0
                ],
                [
                    10,
                    5,
                    2
                ],
                [
                    11,
                    5,
                    0
                ],
                [
                    12,
                    5,
                    0
                ],
                [
                    13,
                    5,
                    0
                ],
                [
                    14,
                    5,
                    1
                ],
                [
                    15,
                    5,
                    0
                ],
                [
                    16,
                    5,
                    0
                ],
                [
                    17,
                    5,
                    0
                ],
                [
                    18,
                    5,
                    0
                ],
                [
                    19,
                    5,
                    0
                ],
                [
                    20,
                    5,
                    18
                ],
                [
                    0,
                    6,
                    0
                ],
                [
                    1,
                    6,
                    30
                ],
                [
                    2,
                    6,
                    24
                ],
                [
                    3,
                    6,
                    6
                ],
                [
                    4,
                    6,
                    3
                ],
                [
                    5,
                    6,
                    1
                ],
                [
                    6,
                    6,
                    1
                ],
                [
                    7,
                    6,
                    1
                ],
                [
                    8,
                    6,
                    0
                ],
                [
                    9,
                    6,
                    0
                ],
                [
                    10,
                    6,
                    0
                ],
                [
                    11,
                    6,
                    0
                ],
                [
                    12,
                    6,
                    0
                ],
                [
                    13,
                    6,
                    0
                ],
                [
                    14,
                    6,
                    1
                ],
                [
                    15,
                    6,
                    1
                ],
                [
                    16,
                    6,
                    1
                ],
                [
                    17,
                    6,
                    0
                ],
                [
                    18,
                    6,
                    0
                ],
                [
                    19,
                    6,
                    0
                ],
                [
                    20,
                    6,
                    1
                ],
                [
                    0,
                    7,
                    0
                ],
                [
                    1,
                    7,
                    16
                ],
                [
                    2,
                    7,
                    9
                ],
                [
                    3,
                    7,
                    6
                ],
                [
                    4,
                    7,
                    1
                ],
                [
                    5,
                    7,
                    1
                ],
                [
                    6,
                    7,
                    0
                ],
                [
                    7,
                    7,
                    1
                ],
                [
                    8,
                    7,
                    2
                ],
                [
                    9,
                    7,
                    2
                ],
                [
                    10,
                    7,
                    4
                ],
                [
                    11,
                    7,
                    0
                ],
                [
                    12,
                    7,
                    1
                ],
                [
                    13,
                    7,
                    6
                ],
                [
                    14,
                    7,
                    1
                ],
                [
                    15,
                    7,
                    0
                ],
                [
                    16,
                    7,
                    0
                ],
                [
                    17,
                    7,
                    0
                ],
                [
                    18,
                    7,
                    0
                ],
                [
                    19,
                    7,
                    0
                ],
                [
                    20,
                    7,
                    8
                ],
                [
                    0,
                    8,
                    0
                ],
                [
                    1,
                    8,
                    4
                ],
                [
                    2,
                    8,
                    2
                ],
                [
                    3,
                    8,
                    1
                ],
                [
                    4,
                    8,
                    0
                ],
                [
                    5,
                    8,
                    3
                ],
                [
                    6,
                    8,
                    1
                ],
                [
                    7,
                    8,
                    0
                ],
                [
                    8,
                    8,
                    2
                ],
                [
                    9,
                    8,
                    3
                ],
                [
                    10,
                    8,
                    2
                ],
                [
                    11,
                    8,
                    0
                ],
                [
                    12,
                    8,
                    1
                ],
                [
                    13,
                    8,
                    0
                ],
                [
                    14,
                    8,
                    0
                ],
                [
                    15,
                    8,
                    0
                ],
                [
                    16,
                    8,
                    0
                ],
                [
                    17,
                    8,
                    0
                ],
                [
                    18,
                    8,
                    0
                ],
                [
                    19,
                    8,
                    0
                ],
                [
                    20,
                    8,
                    14
                ],
                [
                    0,
                    9,
                    0
                ],
                [
                    1,
                    9,
                    5
                ],
                [
                    2,
                    9,
                    2
                ],
                [
                    3,
                    9,
                    3
                ],
                [
                    4,
                    9,
                    1
                ],
                [
                    5,
                    9,
                    2
                ],
                [
                    6,
                    9,
                    0
                ],
                [
                    7,
                    9,
                    3
                ],
                [
                    8,
                    9,
                    2
                ],
                [
                    9,
                    9,
                    9
                ],
                [
                    10,
                    9,
                    1
                ],
                [
                    11,
                    9,
                    0
                ],
                [
                    12,
                    9,
                    0
                ],
                [
                    13,
                    9,
                    2
                ],
                [
                    14,
                    9,
                    0
                ],
                [
                    15,
                    9,
                    0
                ],
                [
                    16,
                    9,
                    0
                ],
                [
                    17,
                    9,
                    0
                ],
                [
                    18,
                    9,
                    0
                ],
                [
                    19,
                    9,
                    0
                ],
                [
                    20,
                    9,
                    7
                ],
                [
                    0,
                    10,
                    0
                ],
                [
                    1,
                    10,
                    8
                ],
                [
                    2,
                    10,
                    6
                ],
                [
                    3,
                    10,
                    2
                ],
                [
                    4,
                    10,
                    2
                ],
                [
                    5,
                    10,
                    4
                ],
                [
                    6,
                    10,
                    2
                ],
                [
                    7,
                    10,
                    1
                ],
                [
                    8,
                    10,
                    1
                ],
                [
                    9,
                    10,
                    5
                ],
                [
                    10,
                    10,
                    13
                ],
                [
                    11,
                    10,
                    1
                ],
                [
                    12,
                    10,
                    2
                ],
                [
                    13,
                    10,
                    1
                ],
                [
                    14,
                    10,
                    0
                ],
                [
                    15,
                    10,
                    0
                ],
                [
                    16,
                    10,
                    0
                ],
                [
                    17,
                    10,
                    0
                ],
                [
                    18,
                    10,
                    1
                ],
                [
                    19,
                    10,
                    0
                ],
                [
                    20,
                    10,
                    17
                ],
                [
                    0,
                    11,
                    0
                ],
                [
                    1,
                    11,
                    3
                ],
                [
                    2,
                    11,
                    3
                ],
                [
                    3,
                    11,
                    2
                ],
                [
                    4,
                    11,
                    0
                ],
                [
                    5,
                    11,
                    0
                ],
                [
                    6,
                    11,
                    2
                ],
                [
                    7,
                    11,
                    1
                ],
                [
                    8,
                    11,
                    0
                ],
                [
                    9,
                    11,
                    0
                ],
                [
                    10,
                    11,
                    0
                ],
                [
                    11,
                    11,
                    1
                ],
                [
                    12,
                    11,
                    0
                ],
                [
                    13,
                    11,
                    1
                ],
                [
                    14,
                    11,
                    0
                ],
                [
                    15,
                    11,
                    0
                ],
                [
                    16,
                    11,
                    0
                ],
                [
                    17,
                    11,
                    0
                ],
                [
                    18,
                    11,
                    0
                ],
                [
                    19,
                    11,
                    0
                ],
                [
                    20,
                    11,
                    10
                ],
                [
                    0,
                    12,
                    0
                ],
                [
                    1,
                    12,
                    6
                ],
                [
                    2,
                    12,
                    3
                ],
                [
                    3,
                    12,
                    9
                ],
                [
                    4,
                    12,
                    0
                ],
                [
                    5,
                    12,
                    0
                ],
                [
                    6,
                    12,
                    0
                ],
                [
                    7,
                    12,
                    1
                ],
                [
                    8,
                    12,
                    0
                ],
                [
                    9,
                    12,
                    0
                ],
                [
                    10,
                    12,
                    1
                ],
                [
                    11,
                    12,
                    1
                ],
                [
                    12,
                    12,
                    1
                ],
                [
                    13,
                    12,
                    0
                ],
                [
                    14,
                    12,
                    1
                ],
                [
                    15,
                    12,
                    0
                ],
                [
                    16,
                    12,
                    0
                ],
                [
                    17,
                    12,
                    0
                ],
                [
                    18,
                    12,
                    0
                ],
                [
                    19,
                    12,
                    0
                ],
                [
                    20,
                    12,
                    0
                ],
                [
                    0,
                    13,
                    0
                ],
                [
                    1,
                    13,
                    7
                ],
                [
                    2,
                    13,
                    4
                ],
                [
                    3,
                    13,
                    0
                ],
                [
                    4,
                    13,
                    2
                ],
                [
                    5,
                    13,
                    1
                ],
                [
                    6,
                    13,
                    0
                ],
                [
                    7,
                    13,
                    6
                ],
                [
                    8,
                    13,
                    4
                ],
                [
                    9,
                    13,
                    2
                ],
                [
                    10,
                    13,
                    1
                ],
                [
                    11,
                    13,
                    0
                ],
                [
                    12,
                    13,
                    0
                ],
                [
                    13,
                    13,
                    2
                ],
                [
                    14,
                    13,
                    2
                ],
                [
                    15,
                    13,
                    0
                ],
                [
                    16,
                    13,
                    0
                ],
                [
                    17,
                    13,
                    0
                ],
                [
                    18,
                    13,
                    0
                ],
                [
                    19,
                    13,
                    0
                ],
                [
                    20,
                    13,
                    0
                ],
                [
                    0,
                    14,
                    0
                ],
                [
                    1,
                    14,
                    3
                ],
                [
                    2,
                    14,
                    5
                ],
                [
                    3,
                    14,
                    1
                ],
                [
                    4,
                    14,
                    0
                ],
                [
                    5,
                    14,
                    0
                ],
                [
                    6,
                    14,
                    0
                ],
                [
                    7,
                    14,
                    0
                ],
                [
                    8,
                    14,
                    1
                ],
                [
                    9,
                    14,
                    0
                ],
                [
                    10,
                    14,
                    1
                ],
                [
                    11,
                    14,
                    2
                ],
                [
                    12,
                    14,
                    0
                ],
                [
                    13,
                    14,
                    0
                ],
                [
                    14,
                    14,
                    1
                ],
                [
                    15,
                    14,
                    0
                ],
                [
                    16,
                    14,
                    0
                ],
                [
                    17,
                    14,
                    0
                ],
                [
                    18,
                    14,
                    0
                ],
                [
                    19,
                    14,
                    0
                ],
                [
                    20,
                    14,
                    6
                ],
                [
                    0,
                    15,
                    0
                ],
                [
                    1,
                    15,
                    1
                ],
                [
                    2,
                    15,
                    3
                ],
                [
                    3,
                    15,
                    0
                ],
                [
                    4,
                    15,
                    0
                ],
                [
                    5,
                    15,
                    0
                ],
                [
                    6,
                    15,
                    0
                ],
                [
                    7,
                    15,
                    0
                ],
                [
                    8,
                    15,
                    1
                ],
                [
                    9,
                    15,
                    0
                ],
                [
                    10,
                    15,
                    0
                ],
                [
                    11,
                    15,
                    0
                ],
                [
                    12,
                    15,
                    1
                ],
                [
                    13,
                    15,
                    0
                ],
                [
                    14,
                    15,
                    0
                ],
                [
                    15,
                    15,
                    1
                ],
                [
                    16,
                    15,
                    0
                ],
                [
                    17,
                    15,
                    0
                ],
                [
                    18,
                    15,
                    0
                ],
                [
                    19,
                    15,
                    0
                ],
                [
                    20,
                    15,
                    1
                ],
                [
                    0,
                    16,
                    0
                ],
                [
                    1,
                    16,
                    5
                ],
                [
                    2,
                    16,
                    1
                ],
                [
                    3,
                    16,
                    0
                ],
                [
                    4,
                    16,
                    1
                ],
                [
                    5,
                    16,
                    0
                ],
                [
                    6,
                    16,
                    0
                ],
                [
                    7,
                    16,
                    0
                ],
                [
                    8,
                    16,
                    0
                ],
                [
                    9,
                    16,
                    0
                ],
                [
                    10,
                    16,
                    0
                ],
                [
                    11,
                    16,
                    0
                ],
                [
                    12,
                    16,
                    0
                ],
                [
                    13,
                    16,
                    0
                ],
                [
                    14,
                    16,
                    0
                ],
                [
                    15,
                    16,
                    0
                ],
                [
                    16,
                    16,
                    1
                ],
                [
                    17,
                    16,
                    0
                ],
                [
                    18,
                    16,
                    0
                ],
                [
                    19,
                    16,
                    0
                ],
                [
                    20,
                    16,
                    1
                ],
                [
                    0,
                    17,
                    0
                ],
                [
                    1,
                    17,
                    3
                ],
                [
                    2,
                    17,
                    1
                ],
                [
                    3,
                    17,
                    0
                ],
                [
                    4,
                    17,
                    1
                ],
                [
                    5,
                    17,
                    0
                ],
                [
                    6,
                    17,
                    0
                ],
                [
                    7,
                    17,
                    0
                ],
                [
                    8,
                    17,
                    1
                ],
                [
                    9,
                    17,
                    0
                ],
                [
                    10,
                    17,
                    0
                ],
                [
                    11,
                    17,
                    0
                ],
                [
                    12,
                    17,
                    0
                ],
                [
                    13,
                    17,
                    0
                ],
                [
                    14,
                    17,
                    0
                ],
                [
                    15,
                    17,
                    0
                ],
                [
                    16,
                    17,
                    0
                ],
                [
                    17,
                    17,
                    0
                ],
                [
                    18,
                    17,
                    0
                ],
                [
                    19,
                    17,
                    0
                ],
                [
                    20,
                    17,
                    0
                ],
                [
                    0,
                    18,
                    0
                ],
                [
                    1,
                    18,
                    0
                ],
                [
                    2,
                    18,
                    0
                ],
                [
                    3,
                    18,
                    1
                ],
                [
                    4,
                    18,
                    0
                ],
                [
                    5,
                    18,
                    0
                ],
                [
                    6,
                    18,
                    1
                ],
                [
                    7,
                    18,
                    0
                ],
                [
                    8,
                    18,
                    0
                ],
                [
                    9,
                    18,
                    0
                ],
                [
                    10,
                    18,
                    0
                ],
                [
                    11,
                    18,
                    0
                ],
                [
                    12,
                    18,
                    0
                ],
                [
                    13,
                    18,
                    0
                ],
                [
                    14,
                    18,
                    0
                ],
                [
                    15,
                    18,
                    0
                ],
                [
                    16,
                    18,
                    0
                ],
                [
                    17,
                    18,
                    0
                ],
                [
                    18,
                    18,
                    1
                ],
                [
                    19,
                    18,
                    0
                ],
                [
                    20,
                    18,
                    0
                ],
                [
                    0,
                    19,
                    0
                ],
                [
                    1,
                    19,
                    1
                ],
                [
                    2,
                    19,
                    0
                ],
                [
                    3,
                    19,
                    0
                ],
                [
                    4,
                    19,
                    0
                ],
                [
                    5,
                    19,
                    0
                ],
                [
                    6,
                    19,
                    0
                ],
                [
                    7,
                    19,
                    0
                ],
                [
                    8,
                    19,
                    0
                ],
                [
                    9,
                    19,
                    0
                ],
                [
                    10,
                    19,
                    1
                ],
                [
                    11,
                    19,
                    0
                ],
                [
                    12,
                    19,
                    0
                ],
                [
                    13,
                    19,
                    0
                ],
                [
                    14,
                    19,
                    0
                ],
                [
                    15,
                    19,
                    0
                ],
                [
                    16,
                    19,
                    0
                ],
                [
                    17,
                    19,
                    0
                ],
                [
                    18,
                    19,
                    0
                ],
                [
                    19,
                    19,
                    0
                ],
                [
                    20,
                    19,
                    0
                ],
                [
                    0,
                    20,
                    0
                ],
                [
                    1,
                    20,
                    0
                ],
                [
                    2,
                    20,
                    0
                ],
                [
                    3,
                    20,
                    0
                ],
                [
                    4,
                    20,
                    0
                ],
                [
                    5,
                    20,
                    0
                ],
                [
                    6,
                    20,
                    0
                ],
                [
                    7,
                    20,
                    0
                ],
                [
                    8,
                    20,
                    0
                ],
                [
                    9,
                    20,
                    0
                ],
                [
                    10,
                    20,
                    0
                ],
                [
                    11,
                    20,
                    0
                ],
                [
                    12,
                    20,
                    0
                ],
                [
                    13,
                    20,
                    0
                ],
                [
                    14,
                    20,
                    0
                ],
                [
                    15,
                    20,
                    0
                ],
                [
                    16,
                    20,
                    0
                ],
                [
                    17,
                    20,
                    0
                ],
                [
                    18,
                    20,
                    0
                ],
                [
                    19,
                    20,
                    0
                ],
                [
                    20,
                    20,
                    0
                ]
            ],
            "label": {
                "show": true,
                "position": "inside",
                "margin": 8
            },
            "selectedMode": false,
            "zlevel": 0,
            "z": 2
        }
    ],
    "legend": [
        {
            "data": [
                "Ronda 2"
            ],
            "selected": {},
            "show": false,
            "padding": 5,
            "itemGap": 10,
            "itemWidth": 25,
            "itemHeight": 14,
            "backgroundColor": "transparent",
            "borderColor": "#ccc",
            "borderRadius": 0,
            "pageButtonItemGap": 5,
            "pageButtonPosition": "end",
            "pageFormatter": "{current}/{total}",
            "pageIconColor": "#2f4554",
            "pageIconInactiveColor": "#aaa",
            "pageIconSize": 15,
            "animationDurationUpdate": 800,
            "selector": false,
            "selectorPosition": "auto",
            "selectorItemGap": 7,
            "selectorButtonGap": 10,
            "top": "0%"
        }
    ],
    "tooltip": {
        "show": true,
        "trigger": "item",
        "triggerOn": "mousemove|click",
        "axisPointer": {
            "type": "line"
        },
        "showContent": true,
        "alwaysShowContent": false,
        "showDelay": 0,
        "hideDelay": 100,
        "enterable": false,
        "confine": false,
        "appendToBody": false,
        "transitionDuration": 0.4,
        "textStyle": {
            "fontSize": 14
        },
        "borderWidth": 0,
        "padding": 5,
        "order": "seriesAsc"
    },
    "xAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "axisTick": {
                "show": true,
                "alignWithLabel": true,
                "inside": false
            },
            "axisLabel": {
                "show": true,
                "rotate": -45,
                "margin": 8,
                "interval": 0
            },
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            },
            "data": [
                "Inicio",
                "postura",
                "aseveraci\u00f3n",
                "argumento",
                "ejemplificaci\u00f3n",
                "sin-sentido",
                "conector-logico",
                "peritexto",
                "Copiado",
                "Sospecha-copia",
                "Sospecha uso IAG",
                "conclusion",
                "organizador",
                "par\u00e1frasis",
                "Propuesta",
                "contra-argumento",
                "pregunta-retorica",
                "especificaci\u00f3n",
                "Copia-compa\u00f1ere",
                "Referencias",
                "FIN"
            ]
        }
    ],
    "yAxis": [
        {
            "type": "category",
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "axisTick": {
                "show": true,
                "alignWithLabel": true,
                "inside": false
            },
            "axisLabel": {
                "show": true,
                "rotate": 0,
                "margin": 8,
                "interval": 0
            },
            "inverse": true,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            },
            "data": [
                "Inicio",
                "postura",
                "aseveraci\u00f3n",
                "argumento",
                "ejemplificaci\u00f3n",
                "sin-sentido",
                "conector-logico",
                "peritexto",
                "Copiado",
                "Sospecha-copia",
                "Sospecha uso IAG",
                "conclusion",
                "organizador",
                "par\u00e1frasis",
                "Propuesta",
                "contra-argumento",
                "pregunta-retorica",
                "especificaci\u00f3n",
                "Copia-compa\u00f1ere",
                "Referencias",
                "FIN"
            ]
        }
    ],
    "title": [
        {
            "show": true,
            "text": "Transici\u00f3n entre elementos de argumentaci\u00f3n Ronda 2",
            "target": "blank",
            "subtext": "Por elemento",
            "subtarget": "blank",
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "textAlign": "auto",
            "textVerticalAlign": "auto",
            "triggerEvent": false
        }
    ],
    "toolbox": {
        "show": true,
        "orient": "horizontal",
        "itemSize": 15,
        "itemGap": 10,
        "left": "80%",
        "top": "0%",
        "feature": {
            "saveAsImage": {
                "type": "png",
                "backgroundColor": "auto",
                "connectedBackgroundColor": "#fff",
                "show": true,
                "title": "Bajar imagen",
                "pixelRatio": 1
            },
            "restore": {
                "show": true,
                "title": "Restaurar"
            },
            "dataView": {
                "show": true,
                "title": "Ver datos",
                "readOnly": false,
                "lang": [
                    "Ver datos",
                    "Cerrar",
                    "Actualizar"
                ],
                "backgroundColor": "#fff",
                "textareaColor": "#fff",
                "textareaBorderColor": "#333",
                "textColor": "#000",
                "buttonColor": "#c23531",
                "buttonTextColor": "#fff"
            },
            "dataZoom": {
                "show": true,
                "title": {
                    "zoom": "Acercarse",
                    "back": "Alejarse"
                },
                "icon": {},
                "filterMode": "filter"
            },
            "magicType": {
                "show": true,
                "type": [],
                "title": {
                    "line": "Linea",
                    "bar": "barra",
                    "stack": "\u5207\u6362\u4e3a\u5806\u53e0",
                    "tiled": "\u5207\u6362\u4e3a\u5e73\u94fa"
                },
                "icon": {}
            }
        }
    },
    "visualMap": {
        "show": false,
        "type": "continuous",
        "min": 0,
        "max": 100,
        "inRange": {
            "color": [
                "#50a3ba",
                "#eac763",
                "#d94e5d"
            ]
        },
        "calculable": true,
        "inverse": false,
        "splitNumber": 5,
        "hoverLink": true,
        "orient": "vertical",
        "padding": 5,
        "showLabel": true,
        "itemWidth": 20,
        "itemHeight": 140,
        "borderWidth": 0
    }
};
        chart_d673bf86375d41e8b9e555f87d21c534.setOption(option_d673bf86375d41e8b9e555f87d21c534);
</script>

<script>
        var chart_de0ad10c095f45e39f7f8a17251807fb = echarts.init(
            document.getElementById('de0ad10c095f45e39f7f8a17251807fb'), 'white', {renderer: 'canvas'});
        var option_de0ad10c095f45e39f7f8a17251807fb = {
    "animation": true,
    "animationThreshold": 2000,
    "animationDuration": 1000,
    "animationEasing": "cubicOut",
    "animationDelay": 0,
    "animationDurationUpdate": 300,
    "animationEasingUpdate": "cubicOut",
    "animationDelayUpdate": 0,
    "aria": {
        "enabled": false
    },
    "color": [
        "#5470c6",
        "#91cc75",
        "#fac858",
        "#ee6666",
        "#73c0de",
        "#3ba272",
        "#fc8452",
        "#9a60b4",
        "#ea7ccc"
    ],
    "series": [
        {
            "type": "heatmap",
            "name": "Ronda 1",
            "coordinateSystem": "cartesian2d",
            "data": [
                [
                    0,
                    0,
                    0
                ],
                [
                    1,
                    0,
                    40
                ],
                [
                    2,
                    0,
                    10
                ],
                [
                    3,
                    0,
                    14
                ],
                [
                    4,
                    0,
                    1
                ],
                [
                    5,
                    0,
                    1
                ],
                [
                    6,
                    0,
                    1
                ],
                [
                    7,
                    0,
                    8
                ],
                [
                    8,
                    0,
                    15
                ],
                [
                    9,
                    0,
                    5
                ],
                [
                    10,
                    0,
                    0
                ],
                [
                    11,
                    0,
                    2
                ],
                [
                    12,
                    0,
                    0
                ],
                [
                    13,
                    0,
                    1
                ],
                [
                    14,
                    0,
                    0
                ],
                [
                    15,
                    0,
                    0
                ],
                [
                    16,
                    0,
                    0
                ],
                [
                    17,
                    0,
                    1
                ],
                [
                    18,
                    0,
                    1
                ],
                [
                    19,
                    0,
                    0
                ],
                [
                    20,
                    0,
                    3
                ],
                [
                    0,
                    1,
                    0
                ],
                [
                    1,
                    1,
                    88
                ],
                [
                    2,
                    1,
                    28
                ],
                [
                    3,
                    1,
                    44
                ],
                [
                    4,
                    1,
                    5
                ],
                [
                    5,
                    1,
                    0
                ],
                [
                    6,
                    1,
                    4
                ],
                [
                    7,
                    1,
                    3
                ],
                [
                    8,
                    1,
                    5
                ],
                [
                    9,
                    1,
                    5
                ],
                [
                    10,
                    1,
                    0
                ],
                [
                    11,
                    1,
                    9
                ],
                [
                    12,
                    1,
                    10
                ],
                [
                    13,
                    1,
                    1
                ],
                [
                    14,
                    1,
                    0
                ],
                [
                    15,
                    1,
                    1
                ],
                [
                    16,
                    1,
                    3
                ],
                [
                    17,
                    1,
                    0
                ],
                [
                    18,
                    1,
                    1
                ],
                [
                    19,
                    1,
                    0
                ],
                [
                    20,
                    1,
                    27
                ],
                [
                    0,
                    2,
                    0
                ],
                [
                    1,
                    2,
                    22
                ],
                [
                    2,
                    2,
                    32
                ],
                [
                    3,
                    2,
                    12
                ],
                [
                    4,
                    2,
                    3
                ],
                [
                    5,
                    2,
                    0
                ],
                [
                    6,
                    2,
                    5
                ],
                [
                    7,
                    2,
                    4
                ],
                [
                    8,
                    2,
                    1
                ],
                [
                    9,
                    2,
                    3
                ],
                [
                    10,
                    2,
                    0
                ],
                [
                    11,
                    2,
                    1
                ],
                [
                    12,
                    2,
                    0
                ],
                [
                    13,
                    2,
                    0
                ],
                [
                    14,
                    2,
                    0
                ],
                [
                    15,
                    2,
                    1
                ],
                [
                    16,
                    2,
                    1
                ],
                [
                    17,
                    2,
                    0
                ],
                [
                    18,
                    2,
                    1
                ],
                [
                    19,
                    2,
                    0
                ],
                [
                    20,
                    2,
                    18
                ],
                [
                    0,
                    3,
                    0
                ],
                [
                    1,
                    3,
                    33
                ],
                [
                    2,
                    3,
                    13
                ],
                [
                    3,
                    3,
                    31
                ],
                [
                    4,
                    3,
                    3
                ],
                [
                    5,
                    3,
                    1
                ],
                [
                    6,
                    3,
                    5
                ],
                [
                    7,
                    3,
                    1
                ],
                [
                    8,
                    3,
                    2
                ],
                [
                    9,
                    3,
                    4
                ],
                [
                    10,
                    3,
                    0
                ],
                [
                    11,
                    3,
                    6
                ],
                [
                    12,
                    3,
                    1
                ],
                [
                    13,
                    3,
                    1
                ],
                [
                    14,
                    3,
                    0
                ],
                [
                    15,
                    3,
                    3
                ],
                [
                    16,
                    3,
                    1
                ],
                [
                    17,
                    3,
                    4
                ],
                [
                    18,
                    3,
                    0
                ],
                [
                    19,
                    3,
                    0
                ],
                [
                    20,
                    3,
                    18
                ],
                [
                    0,
                    4,
                    0
                ],
                [
                    1,
                    4,
                    3
                ],
                [
                    2,
                    4,
                    5
                ],
                [
                    3,
                    4,
                    1
                ],
                [
                    4,
                    4,
                    3
                ],
                [
                    5,
                    4,
                    0
                ],
                [
                    6,
                    4,
                    2
                ],
                [
                    7,
                    4,
                    1
                ],
                [
                    8,
                    4,
                    0
                ],
                [
                    9,
                    4,
                    0
                ],
                [
                    10,
                    4,
                    0
                ],
                [
                    11,
                    4,
                    0
                ],
                [
                    12,
                    4,
                    0
                ],
                [
                    13,
                    4,
                    0
                ],
                [
                    14,
                    4,
                    0
                ],
                [
                    15,
                    4,
                    0
                ],
                [
                    16,
                    4,
                    0
                ],
                [
                    17,
                    4,
                    0
                ],
                [
                    18,
                    4,
                    0
                ],
                [
                    19,
                    4,
                    0
                ],
                [
                    20,
                    4,
                    3
                ],
                [
                    0,
                    5,
                    0
                ],
                [
                    1,
                    5,
                    0
                ],
                [
                    2,
                    5,
                    0
                ],
                [
                    3,
                    5,
                    0
                ],
                [
                    4,
                    5,
                    0
                ],
                [
                    5,
                    5,
                    0
                ],
                [
                    6,
                    5,
                    0
                ],
                [
                    7,
                    5,
                    0
                ],
                [
                    8,
                    5,
                    0
                ],
                [
                    9,
                    5,
                    0
                ],
                [
                    10,
                    5,
                    0
                ],
                [
                    11,
                    5,
                    0
                ],
                [
                    12,
                    5,
                    0
                ],
                [
                    13,
                    5,
                    0
                ],
                [
                    14,
                    5,
                    0
                ],
                [
                    15,
                    5,
                    0
                ],
                [
                    16,
                    5,
                    0
                ],
                [
                    17,
                    5,
                    0
                ],
                [
                    18,
                    5,
                    0
                ],
                [
                    19,
                    5,
                    0
                ],
                [
                    20,
                    5,
                    4
                ],
                [
                    0,
                    6,
                    0
                ],
                [
                    1,
                    6,
                    11
                ],
                [
                    2,
                    6,
                    2
                ],
                [
                    3,
                    6,
                    2
                ],
                [
                    4,
                    6,
                    0
                ],
                [
                    5,
                    6,
                    0
                ],
                [
                    6,
                    6,
                    1
                ],
                [
                    7,
                    6,
                    1
                ],
                [
                    8,
                    6,
                    1
                ],
                [
                    9,
                    6,
                    0
                ],
                [
                    10,
                    6,
                    0
                ],
                [
                    11,
                    6,
                    1
                ],
                [
                    12,
                    6,
                    2
                ],
                [
                    13,
                    6,
                    0
                ],
                [
                    14,
                    6,
                    0
                ],
                [
                    15,
                    6,
                    1
                ],
                [
                    16,
                    6,
                    0
                ],
                [
                    17,
                    6,
                    0
                ],
                [
                    18,
                    6,
                    0
                ],
                [
                    19,
                    6,
                    0
                ],
                [
                    20,
                    6,
                    0
                ],
                [
                    0,
                    7,
                    0
                ],
                [
                    1,
                    7,
                    9
                ],
                [
                    2,
                    7,
                    2
                ],
                [
                    3,
                    7,
                    5
                ],
                [
                    4,
                    7,
                    0
                ],
                [
                    5,
                    7,
                    0
                ],
                [
                    6,
                    7,
                    1
                ],
                [
                    7,
                    7,
                    3
                ],
                [
                    8,
                    7,
                    2
                ],
                [
                    9,
                    7,
                    1
                ],
                [
                    10,
                    7,
                    0
                ],
                [
                    11,
                    7,
                    0
                ],
                [
                    12,
                    7,
                    0
                ],
                [
                    13,
                    7,
                    0
                ],
                [
                    14,
                    7,
                    0
                ],
                [
                    15,
                    7,
                    0
                ],
                [
                    16,
                    7,
                    0
                ],
                [
                    17,
                    7,
                    0
                ],
                [
                    18,
                    7,
                    0
                ],
                [
                    19,
                    7,
                    0
                ],
                [
                    20,
                    7,
                    2
                ],
                [
                    0,
                    8,
                    0
                ],
                [
                    1,
                    8,
                    9
                ],
                [
                    2,
                    8,
                    1
                ],
                [
                    3,
                    8,
                    4
                ],
                [
                    4,
                    8,
                    1
                ],
                [
                    5,
                    8,
                    1
                ],
                [
                    6,
                    8,
                    1
                ],
                [
                    7,
                    8,
                    1
                ],
                [
                    8,
                    8,
                    17
                ],
                [
                    9,
                    8,
                    2
                ],
                [
                    10,
                    8,
                    0
                ],
                [
                    11,
                    8,
                    0
                ],
                [
                    12,
                    8,
                    0
                ],
                [
                    13,
                    8,
                    0
                ],
                [
                    14,
                    8,
                    0
                ],
                [
                    15,
                    8,
                    0
                ],
                [
                    16,
                    8,
                    0
                ],
                [
                    17,
                    8,
                    0
                ],
                [
                    18,
                    8,
                    0
                ],
                [
                    19,
                    8,
                    0
                ],
                [
                    20,
                    8,
                    11
                ],
                [
                    0,
                    9,
                    0
                ],
                [
                    1,
                    9,
                    4
                ],
                [
                    2,
                    9,
                    3
                ],
                [
                    3,
                    9,
                    1
                ],
                [
                    4,
                    9,
                    0
                ],
                [
                    5,
                    9,
                    0
                ],
                [
                    6,
                    9,
                    0
                ],
                [
                    7,
                    9,
                    1
                ],
                [
                    8,
                    9,
                    3
                ],
                [
                    9,
                    9,
                    11
                ],
                [
                    10,
                    9,
                    0
                ],
                [
                    11,
                    9,
                    2
                ],
                [
                    12,
                    9,
                    1
                ],
                [
                    13,
                    9,
                    0
                ],
                [
                    14,
                    9,
                    0
                ],
                [
                    15,
                    9,
                    0
                ],
                [
                    16,
                    9,
                    0
                ],
                [
                    17,
                    9,
                    0
                ],
                [
                    18,
                    9,
                    0
                ],
                [
                    19,
                    9,
                    0
                ],
                [
                    20,
                    9,
                    8
                ],
                [
                    0,
                    10,
                    0
                ],
                [
                    1,
                    10,
                    0
                ],
                [
                    2,
                    10,
                    0
                ],
                [
                    3,
                    10,
                    0
                ],
                [
                    4,
                    10,
                    0
                ],
                [
                    5,
                    10,
                    0
                ],
                [
                    6,
                    10,
                    0
                ],
                [
                    7,
                    10,
                    0
                ],
                [
                    8,
                    10,
                    0
                ],
                [
                    9,
                    10,
                    0
                ],
                [
                    10,
                    10,
                    0
                ],
                [
                    11,
                    10,
                    0
                ],
                [
                    12,
                    10,
                    0
                ],
                [
                    13,
                    10,
                    0
                ],
                [
                    14,
                    10,
                    0
                ],
                [
                    15,
                    10,
                    0
                ],
                [
                    16,
                    10,
                    0
                ],
                [
                    17,
                    10,
                    0
                ],
                [
                    18,
                    10,
                    0
                ],
                [
                    19,
                    10,
                    0
                ],
                [
                    20,
                    10,
                    0
                ],
                [
                    0,
                    11,
                    0
                ],
                [
                    1,
                    11,
                    3
                ],
                [
                    2,
                    11,
                    3
                ],
                [
                    3,
                    11,
                    4
                ],
                [
                    4,
                    11,
                    0
                ],
                [
                    5,
                    11,
                    1
                ],
                [
                    6,
                    11,
                    0
                ],
                [
                    7,
                    11,
                    2
                ],
                [
                    8,
                    11,
                    0
                ],
                [
                    9,
                    11,
                    2
                ],
                [
                    10,
                    11,
                    0
                ],
                [
                    11,
                    11,
                    0
                ],
                [
                    12,
                    11,
                    2
                ],
                [
                    13,
                    11,
                    0
                ],
                [
                    14,
                    11,
                    0
                ],
                [
                    15,
                    11,
                    0
                ],
                [
                    16,
                    11,
                    0
                ],
                [
                    17,
                    11,
                    0
                ],
                [
                    18,
                    11,
                    0
                ],
                [
                    19,
                    11,
                    0
                ],
                [
                    20,
                    11,
                    5
                ],
                [
                    0,
                    12,
                    0
                ],
                [
                    1,
                    12,
                    6
                ],
                [
                    2,
                    12,
                    3
                ],
                [
                    3,
                    12,
                    4
                ],
                [
                    4,
                    12,
                    1
                ],
                [
                    5,
                    12,
                    0
                ],
                [
                    6,
                    12,
                    1
                ],
                [
                    7,
                    12,
                    0
                ],
                [
                    8,
                    12,
                    0
                ],
                [
                    9,
                    12,
                    0
                ],
                [
                    10,
                    12,
                    0
                ],
                [
                    11,
                    12,
                    1
                ],
                [
                    12,
                    12,
                    3
                ],
                [
                    13,
                    12,
                    0
                ],
                [
                    14,
                    12,
                    0
                ],
                [
                    15,
                    12,
                    0
                ],
                [
                    16,
                    12,
                    0
                ],
                [
                    17,
                    12,
                    1
                ],
                [
                    18,
                    12,
                    0
                ],
                [
                    19,
                    12,
                    0
                ],
                [
                    20,
                    12,
                    0
                ],
                [
                    0,
                    13,
                    0
                ],
                [
                    1,
                    13,
                    1
                ],
                [
                    2,
                    13,
                    1
                ],
                [
                    3,
                    13,
                    0
                ],
                [
                    4,
                    13,
                    0
                ],
                [
                    5,
                    13,
                    0
                ],
                [
                    6,
                    13,
                    0
                ],
                [
                    7,
                    13,
                    0
                ],
                [
                    8,
                    13,
                    1
                ],
                [
                    9,
                    13,
                    0
                ],
                [
                    10,
                    13,
                    0
                ],
                [
                    11,
                    13,
                    0
                ],
                [
                    12,
                    13,
                    1
                ],
                [
                    13,
                    13,
                    0
                ],
                [
                    14,
                    13,
                    0
                ],
                [
                    15,
                    13,
                    0
                ],
                [
                    16,
                    13,
                    0
                ],
                [
                    17,
                    13,
                    0
                ],
                [
                    18,
                    13,
                    0
                ],
                [
                    19,
                    13,
                    0
                ],
                [
                    20,
                    13,
                    0
                ],
                [
                    0,
                    14,
                    0
                ],
                [
                    1,
                    14,
                    0
                ],
                [
                    2,
                    14,
                    0
                ],
                [
                    3,
                    14,
                    0
                ],
                [
                    4,
                    14,
                    0
                ],
                [
                    5,
                    14,
                    0
                ],
                [
                    6,
                    14,
                    0
                ],
                [
                    7,
                    14,
                    0
                ],
                [
                    8,
                    14,
                    0
                ],
                [
                    9,
                    14,
                    0
                ],
                [
                    10,
                    14,
                    0
                ],
                [
                    11,
                    14,
                    0
                ],
                [
                    12,
                    14,
                    0
                ],
                [
                    13,
                    14,
                    0
                ],
                [
                    14,
                    14,
                    0
                ],
                [
                    15,
                    14,
                    0
                ],
                [
                    16,
                    14,
                    0
                ],
                [
                    17,
                    14,
                    0
                ],
                [
                    18,
                    14,
                    0
                ],
                [
                    19,
                    14,
                    0
                ],
                [
                    20,
                    14,
                    0
                ],
                [
                    0,
                    15,
                    0
                ],
                [
                    1,
                    15,
                    1
                ],
                [
                    2,
                    15,
                    0
                ],
                [
                    3,
                    15,
                    3
                ],
                [
                    4,
                    15,
                    0
                ],
                [
                    5,
                    15,
                    0
                ],
                [
                    6,
                    15,
                    0
                ],
                [
                    7,
                    15,
                    0
                ],
                [
                    8,
                    15,
                    0
                ],
                [
                    9,
                    15,
                    0
                ],
                [
                    10,
                    15,
                    0
                ],
                [
                    11,
                    15,
                    0
                ],
                [
                    12,
                    15,
                    0
                ],
                [
                    13,
                    15,
                    0
                ],
                [
                    14,
                    15,
                    0
                ],
                [
                    15,
                    15,
                    0
                ],
                [
                    16,
                    15,
                    0
                ],
                [
                    17,
                    15,
                    0
                ],
                [
                    18,
                    15,
                    0
                ],
                [
                    19,
                    15,
                    0
                ],
                [
                    20,
                    15,
                    2
                ],
                [
                    0,
                    16,
                    0
                ],
                [
                    1,
                    16,
                    2
                ],
                [
                    2,
                    16,
                    1
                ],
                [
                    3,
                    16,
                    1
                ],
                [
                    4,
                    16,
                    0
                ],
                [
                    5,
                    16,
                    0
                ],
                [
                    6,
                    16,
                    0
                ],
                [
                    7,
                    16,
                    0
                ],
                [
                    8,
                    16,
                    1
                ],
                [
                    9,
                    16,
                    0
                ],
                [
                    10,
                    16,
                    0
                ],
                [
                    11,
                    16,
                    0
                ],
                [
                    12,
                    16,
                    0
                ],
                [
                    13,
                    16,
                    0
                ],
                [
                    14,
                    16,
                    0
                ],
                [
                    15,
                    16,
                    0
                ],
                [
                    16,
                    16,
                    0
                ],
                [
                    17,
                    16,
                    0
                ],
                [
                    18,
                    16,
                    0
                ],
                [
                    19,
                    16,
                    0
                ],
                [
                    20,
                    16,
                    0
                ],
                [
                    0,
                    17,
                    0
                ],
                [
                    1,
                    17,
                    1
                ],
                [
                    2,
                    17,
                    0
                ],
                [
                    3,
                    17,
                    1
                ],
                [
                    4,
                    17,
                    0
                ],
                [
                    5,
                    17,
                    0
                ],
                [
                    6,
                    17,
                    1
                ],
                [
                    7,
                    17,
                    0
                ],
                [
                    8,
                    17,
                    0
                ],
                [
                    9,
                    17,
                    0
                ],
                [
                    10,
                    17,
                    0
                ],
                [
                    11,
                    17,
                    0
                ],
                [
                    12,
                    17,
                    0
                ],
                [
                    13,
                    17,
                    1
                ],
                [
                    14,
                    17,
                    0
                ],
                [
                    15,
                    17,
                    0
                ],
                [
                    16,
                    17,
                    0
                ],
                [
                    17,
                    17,
                    0
                ],
                [
                    18,
                    17,
                    0
                ],
                [
                    19,
                    17,
                    0
                ],
                [
                    20,
                    17,
                    2
                ],
                [
                    0,
                    18,
                    0
                ],
                [
                    1,
                    18,
                    1
                ],
                [
                    2,
                    18,
                    0
                ],
                [
                    3,
                    18,
                    0
                ],
                [
                    4,
                    18,
                    1
                ],
                [
                    5,
                    18,
                    0
                ],
                [
                    6,
                    18,
                    0
                ],
                [
                    7,
                    18,
                    0
                ],
                [
                    8,
                    18,
                    0
                ],
                [
                    9,
                    18,
                    1
                ],
                [
                    10,
                    18,
                    0
                ],
                [
                    11,
                    18,
                    0
                ],
                [
                    12,
                    18,
                    0
                ],
                [
                    13,
                    18,
                    0
                ],
                [
                    14,
                    18,
                    0
                ],
                [
                    15,
                    18,
                    0
                ],
                [
                    16,
                    18,
                    0
                ],
                [
                    17,
                    18,
                    0
                ],
                [
                    18,
                    18,
                    0
                ],
                [
                    19,
                    18,
                    0
                ],
                [
                    20,
                    18,
                    0
                ],
                [
                    0,
                    19,
                    0
                ],
                [
                    1,
                    19,
                    0
                ],
                [
                    2,
                    19,
                    0
                ],
                [
                    3,
                    19,
                    0
                ],
                [
                    4,
                    19,
                    0
                ],
                [
                    5,
                    19,
                    0
                ],
                [
                    6,
                    19,
                    0
                ],
                [
                    7,
                    19,
                    0
                ],
                [
                    8,
                    19,
                    0
                ],
                [
                    9,
                    19,
                    0
                ],
                [
                    10,
                    19,
                    0
                ],
                [
                    11,
                    19,
                    0
                ],
                [
                    12,
                    19,
                    0
                ],
                [
                    13,
                    19,
                    0
                ],
                [
                    14,
                    19,
                    0
                ],
                [
                    15,
                    19,
                    0
                ],
                [
                    16,
                    19,
                    0
                ],
                [
                    17,
                    19,
                    0
                ],
                [
                    18,
                    19,
                    0
                ],
                [
                    19,
                    19,
                    0
                ],
                [
                    20,
                    19,
                    0
                ],
                [
                    0,
                    20,
                    0
                ],
                [
                    1,
                    20,
                    0
                ],
                [
                    2,
                    20,
                    0
                ],
                [
                    3,
                    20,
                    0
                ],
                [
                    4,
                    20,
                    0
                ],
                [
                    5,
                    20,
                    0
                ],
                [
                    6,
                    20,
                    0
                ],
                [
                    7,
                    20,
                    0
                ],
                [
                    8,
                    20,
                    0
                ],
                [
                    9,
                    20,
                    0
                ],
                [
                    10,
                    20,
                    0
                ],
                [
                    11,
                    20,
                    0
                ],
                [
                    12,
                    20,
                    0
                ],
                [
                    13,
                    20,
                    0
                ],
                [
                    14,
                    20,
                    0
                ],
                [
                    15,
                    20,
                    0
                ],
                [
                    16,
                    20,
                    0
                ],
                [
                    17,
                    20,
                    0
                ],
                [
                    18,
                    20,
                    0
                ],
                [
                    19,
                    20,
                    0
                ],
                [
                    20,
                    20,
                    0
                ]
            ],
            "label": {
                "show": true,
                "position": "inside",
                "margin": 8
            },
            "selectedMode": false,
            "zlevel": 0,
            "z": 2
        }
    ],
    "legend": [
        {
            "data": [
                "Ronda 1"
            ],
            "selected": {},
            "show": false,
            "padding": 5,
            "itemGap": 10,
            "itemWidth": 25,
            "itemHeight": 14,
            "backgroundColor": "transparent",
            "borderColor": "#ccc",
            "borderRadius": 0,
            "pageButtonItemGap": 5,
            "pageButtonPosition": "end",
            "pageFormatter": "{current}/{total}",
            "pageIconColor": "#2f4554",
            "pageIconInactiveColor": "#aaa",
            "pageIconSize": 15,
            "animationDurationUpdate": 800,
            "selector": false,
            "selectorPosition": "auto",
            "selectorItemGap": 7,
            "selectorButtonGap": 10,
            "top": "0%"
        }
    ],
    "tooltip": {
        "show": true,
        "trigger": "item",
        "triggerOn": "mousemove|click",
        "axisPointer": {
            "type": "line"
        },
        "showContent": true,
        "alwaysShowContent": false,
        "showDelay": 0,
        "hideDelay": 100,
        "enterable": false,
        "confine": false,
        "appendToBody": false,
        "transitionDuration": 0.4,
        "textStyle": {
            "fontSize": 14
        },
        "borderWidth": 0,
        "padding": 5,
        "order": "seriesAsc"
    },
    "xAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "axisTick": {
                "show": true,
                "alignWithLabel": true,
                "inside": false
            },
            "axisLabel": {
                "show": true,
                "rotate": -45,
                "margin": 8,
                "interval": 0
            },
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            },
            "data": [
                "Inicio",
                "postura",
                "aseveraci\u00f3n",
                "argumento",
                "ejemplificaci\u00f3n",
                "sin-sentido",
                "conector-logico",
                "peritexto",
                "Copiado",
                "Sospecha-copia",
                "Sospecha uso IAG",
                "conclusion",
                "organizador",
                "par\u00e1frasis",
                "Propuesta",
                "contra-argumento",
                "pregunta-retorica",
                "especificaci\u00f3n",
                "Copia-compa\u00f1ere",
                "Referencias",
                "FIN"
            ]
        }
    ],
    "yAxis": [
        {
            "type": "category",
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "axisTick": {
                "show": true,
                "alignWithLabel": true,
                "inside": false
            },
            "axisLabel": {
                "show": true,
                "rotate": 0,
                "margin": 8,
                "interval": 0
            },
            "inverse": true,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            },
            "data": [
                "Inicio",
                "postura",
                "aseveraci\u00f3n",
                "argumento",
                "ejemplificaci\u00f3n",
                "sin-sentido",
                "conector-logico",
                "peritexto",
                "Copiado",
                "Sospecha-copia",
                "Sospecha uso IAG",
                "conclusion",
                "organizador",
                "par\u00e1frasis",
                "Propuesta",
                "contra-argumento",
                "pregunta-retorica",
                "especificaci\u00f3n",
                "Copia-compa\u00f1ere",
                "Referencias",
                "FIN"
            ]
        }
    ],
    "title": [
        {
            "show": true,
            "text": "Transici\u00f3n entre elementos de argumentaci\u00f3n Ronda 1",
            "target": "blank",
            "subtext": "Por elemento",
            "subtarget": "blank",
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "textAlign": "auto",
            "textVerticalAlign": "auto",
            "triggerEvent": false
        }
    ],
    "toolbox": {
        "show": true,
        "orient": "horizontal",
        "itemSize": 15,
        "itemGap": 10,
        "left": "80%",
        "top": "0%",
        "feature": {
            "saveAsImage": {
                "type": "png",
                "backgroundColor": "auto",
                "connectedBackgroundColor": "#fff",
                "show": true,
                "title": "Bajar imagen",
                "pixelRatio": 1
            },
            "restore": {
                "show": true,
                "title": "Restaurar"
            },
            "dataView": {
                "show": true,
                "title": "Ver datos",
                "readOnly": false,
                "lang": [
                    "Ver datos",
                    "Cerrar",
                    "Actualizar"
                ],
                "backgroundColor": "#fff",
                "textareaColor": "#fff",
                "textareaBorderColor": "#333",
                "textColor": "#000",
                "buttonColor": "#c23531",
                "buttonTextColor": "#fff"
            },
            "dataZoom": {
                "show": true,
                "title": {
                    "zoom": "Acercarse",
                    "back": "Alejarse"
                },
                "icon": {},
                "filterMode": "filter"
            },
            "magicType": {
                "show": true,
                "type": [],
                "title": {
                    "line": "Linea",
                    "bar": "barra",
                    "stack": "\u5207\u6362\u4e3a\u5806\u53e0",
                    "tiled": "\u5207\u6362\u4e3a\u5e73\u94fa"
                },
                "icon": {}
            }
        }
    },
    "visualMap": {
        "show": false,
        "type": "continuous",
        "min": 0,
        "max": 100,
        "inRange": {
            "color": [
                "#50a3ba",
                "#eac763",
                "#d94e5d"
            ]
        },
        "calculable": true,
        "inverse": false,
        "splitNumber": 5,
        "hoverLink": true,
        "orient": "vertical",
        "padding": 5,
        "showLabel": true,
        "itemWidth": 20,
        "itemHeight": 140,
        "borderWidth": 0
    }
};
        chart_de0ad10c095f45e39f7f8a17251807fb.setOption(option_de0ad10c095f45e39f7f8a17251807fb);
</script>


<script>
        var chart_791a4fbd85254b1f85683c056d9c8e6d = echarts.init(
            document.getElementById('791a4fbd85254b1f85683c056d9c8e6d'), 'light', {renderer: 'canvas'});
        var option_791a4fbd85254b1f85683c056d9c8e6d = {
    "animation": true,
    "animationThreshold": 2000,
    "animationDuration": 1000,
    "animationEasing": "cubicOut",
    "animationDelay": 0,
    "animationDurationUpdate": 300,
    "animationEasingUpdate": "cubicOut",
    "animationDelayUpdate": 0,
    "aria": {
        "enabled": false
    },
    "series": [
        {
            "type": "bar",
            "name": "postura",
            "legendHoverLink": true,
            "data": [
                1.8620689655172413,
                2.9767441860465116,
                2.242424242424242,
                1.7721518987341771
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "aseveraci\u00f3n",
            "legendHoverLink": true,
            "data": [
                1.2758620689655173,
                1.255813953488372,
                1.303030303030303,
                1.3670886075949367
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "argumento",
            "legendHoverLink": true,
            "data": [
                0.6896551724137931,
                0.3488372093023256,
                1.0454545454545454,
                1.139240506329114
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "ejemplificaci\u00f3n",
            "legendHoverLink": true,
            "data": [
                0.1724137931034483,
                0.8604651162790697,
                0.3939393939393939,
                0.379746835443038
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "sin-sentido",
            "legendHoverLink": true,
            "data": [
                0.4482758620689655,
                0.8372093023255814,
                0.42424242424242425,
                0.22784810126582278
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "conector-logico",
            "legendHoverLink": true,
            "data": [
                0.034482758620689655,
                0.7441860465116279,
                0.2727272727272727,
                0.24050632911392406
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "peritexto",
            "legendHoverLink": true,
            "data": [
                0.06896551724137931,
                0.3953488372093023,
                0.4393939393939394,
                0.12658227848101267
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "Copiado",
            "legendHoverLink": true,
            "data": [
                0.3103448275862069,
                0.3023255813953488,
                0.09090909090909091,
                0.06329113924050633
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "Sospecha-copia",
            "legendHoverLink": true,
            "data": [
                0.1724137931034483,
                0.11627906976744186,
                0.3484848484848485,
                0.05063291139240506
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "Sospecha uso IAG",
            "legendHoverLink": true,
            "data": [
                0.06896551724137931,
                0.4418604651162791,
                0.3181818181818182,
                0.3037974683544304
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "conclusion",
            "legendHoverLink": true,
            "data": [
                0.06896551724137931,
                0.046511627906976744,
                0.12121212121212122,
                0.13924050632911392
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "organizador",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.023255813953488372,
                0.15151515151515152,
                0.1518987341772152
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "par\u00e1frasis",
            "legendHoverLink": true,
            "data": [
                0.27586206896551724,
                0.09302325581395349,
                0.2727272727272727,
                0.012658227848101266
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "Propuesta",
            "legendHoverLink": true,
            "data": [
                0.10344827586206896,
                0.023255813953488372,
                0.12121212121212122,
                0.10126582278481013
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "contra-argumento",
            "legendHoverLink": true,
            "data": [
                0.034482758620689655,
                0.023255813953488372,
                0.045454545454545456,
                0.0379746835443038
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "pregunta-retorica",
            "legendHoverLink": true,
            "data": [
                0.034482758620689655,
                0.023255813953488372,
                0.015151515151515152,
                0.0759493670886076
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "especificaci\u00f3n",
            "legendHoverLink": true,
            "data": [
                0.034482758620689655,
                0.023255813953488372,
                0.06060606060606061,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "Copia-compa\u00f1ere",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.023255813953488372,
                0.030303030303030304,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "Referencias",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0.02531645569620253
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        }
    ],
    "legend": [
        {
            "data": [
                "postura",
                "aseveraci\u00f3n",
                "argumento",
                "ejemplificaci\u00f3n",
                "sin-sentido",
                "conector-logico",
                "peritexto",
                "Copiado",
                "Sospecha-copia",
                "Sospecha uso IAG",
                "conclusion",
                "organizador",
                "par\u00e1frasis",
                "Propuesta",
                "contra-argumento",
                "pregunta-retorica",
                "especificaci\u00f3n",
                "Copia-compa\u00f1ere",
                "Referencias"
            ],
            "selected": {},
            "show": false,
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "itemWidth": 25,
            "itemHeight": 14,
            "backgroundColor": "transparent",
            "borderColor": "#ccc",
            "borderRadius": 0,
            "pageButtonItemGap": 5,
            "pageButtonPosition": "end",
            "pageFormatter": "{current}/{total}",
            "pageIconColor": "#2f4554",
            "pageIconInactiveColor": "#aaa",
            "pageIconSize": 15,
            "animationDurationUpdate": 800,
            "selector": false,
            "selectorPosition": "auto",
            "selectorItemGap": 7,
            "selectorButtonGap": 10
        }
    ],
    "tooltip": {
        "show": true,
        "trigger": "item",
        "triggerOn": "mousemove|click",
        "axisPointer": {
            "type": "line"
        },
        "showContent": true,
        "alwaysShowContent": false,
        "showDelay": 0,
        "hideDelay": 100,
        "enterable": false,
        "confine": false,
        "appendToBody": false,
        "transitionDuration": 0.4,
        "textStyle": {
            "fontSize": 14
        },
        "borderWidth": 0,
        "padding": 5,
        "order": "seriesAsc"
    },
    "xAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "axisTick": {
                "show": true,
                "alignWithLabel": true,
                "inside": false
            },
            "axisLabel": {
                "show": true,
                "rotate": -45,
                "margin": 8,
                "interval": 0
            },
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            },
            "data": [
                "1",
                "2",
                "3",
                "6"
            ]
        }
    ],
    "yAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            }
        }
    ],
    "title": [
        {
            "show": true,
            "text": "Promedio uso de elementos de argumentaci\u00f3n Ronda 2",
            "target": "blank",
            "subtext": "Por nivel",
            "subtarget": "blank",
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "textAlign": "auto",
            "textVerticalAlign": "auto",
            "triggerEvent": false
        }
    ],
    "toolbox": {
        "show": true,
        "orient": "horizontal",
        "itemSize": 15,
        "itemGap": 10,
        "left": "80%",
        "top": "0%",
        "feature": {
            "saveAsImage": {
                "type": "png",
                "backgroundColor": "auto",
                "connectedBackgroundColor": "#fff",
                "show": true,
                "title": "Bajar imagen",
                "pixelRatio": 1
            },
            "restore": {
                "show": true,
                "title": "Restaurar"
            },
            "dataView": {
                "show": true,
                "title": "Ver datos",
                "readOnly": false,
                "lang": [
                    "Ver datos",
                    "Cerrar",
                    "Actualizar"
                ],
                "backgroundColor": "#fff",
                "textareaColor": "#fff",
                "textareaBorderColor": "#333",
                "textColor": "#000",
                "buttonColor": "#c23531",
                "buttonTextColor": "#fff"
            },
            "dataZoom": {
                "show": true,
                "title": {
                    "zoom": "Acercarse",
                    "back": "Alejarse"
                },
                "icon": {},
                "filterMode": "filter"
            },
            "magicType": {
                "show": true,
                "type": [
                    "line",
                    "bar",
                    "stack"
                ],
                "title": {
                    "line": "Linea",
                    "bar": "barra",
                    "stack": "Apilado",
                    "tiled": "\u5207\u6362\u4e3a\u5e73\u94fa"
                },
                "icon": {}
            }
        }
    }
};
        chart_791a4fbd85254b1f85683c056d9c8e6d.setOption(option_791a4fbd85254b1f85683c056d9c8e6d);
</script>


<script>
        var chart_8c9e252e6f86427fb97a2673c3a1d66b = echarts.init(
            document.getElementById('8c9e252e6f86427fb97a2673c3a1d66b'), 'light', {renderer: 'canvas'});
        var option_8c9e252e6f86427fb97a2673c3a1d66b = {
    "animation": true,
    "animationThreshold": 2000,
    "animationDuration": 1000,
    "animationEasing": "cubicOut",
    "animationDelay": 0,
    "animationDurationUpdate": 300,
    "animationEasingUpdate": "cubicOut",
    "animationDelayUpdate": 0,
    "aria": {
        "enabled": false
    },
    "series": [
        {
            "type": "bar",
            "name": "postura",
            "legendHoverLink": true,
            "data": [
                1.75,
                2.3,
                2.8,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "aseveraci\u00f3n",
            "legendHoverLink": true,
            "data": [
                0.84375,
                1.05,
                1.1666666666666667,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "argumento",
            "legendHoverLink": true,
            "data": [
                1.21875,
                0.725,
                1.9666666666666666,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "ejemplificaci\u00f3n",
            "legendHoverLink": true,
            "data": [
                0.0625,
                0.1,
                0.4,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "sin-sentido",
            "legendHoverLink": true,
            "data": [
                0.125,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "conector-logico",
            "legendHoverLink": true,
            "data": [
                0.09375,
                0.125,
                0.4,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "peritexto",
            "legendHoverLink": true,
            "data": [
                0.15625,
                0.15,
                0.43333333333333335,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "Copiado",
            "legendHoverLink": true,
            "data": [
                0.53125,
                0.45,
                0.2,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "Sospecha-copia",
            "legendHoverLink": true,
            "data": [
                0.25,
                0.425,
                0.3,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "Sospecha uso IAG",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "conclusion",
            "legendHoverLink": true,
            "data": [
                0.21875,
                0.15,
                0.3,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "organizador",
            "legendHoverLink": true,
            "data": [
                0.03125,
                0.2,
                0.36666666666666664,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "par\u00e1frasis",
            "legendHoverLink": true,
            "data": [
                0.03125,
                0.025,
                0.06666666666666667,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "Propuesta",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "contra-argumento",
            "legendHoverLink": true,
            "data": [
                0.03125,
                0.05,
                0.1,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "pregunta-retorica",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.025,
                0.13333333333333333,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "especificaci\u00f3n",
            "legendHoverLink": true,
            "data": [
                0.03125,
                0.025,
                0.13333333333333333,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "Copia-compa\u00f1ere",
            "legendHoverLink": true,
            "data": [
                0.03125,
                0.05,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "Referencias",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        }
    ],
    "legend": [
        {
            "data": [
                "postura",
                "aseveraci\u00f3n",
                "argumento",
                "ejemplificaci\u00f3n",
                "sin-sentido",
                "conector-logico",
                "peritexto",
                "Copiado",
                "Sospecha-copia",
                "Sospecha uso IAG",
                "conclusion",
                "organizador",
                "par\u00e1frasis",
                "Propuesta",
                "contra-argumento",
                "pregunta-retorica",
                "especificaci\u00f3n",
                "Copia-compa\u00f1ere",
                "Referencias"
            ],
            "selected": {},
            "show": false,
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "itemWidth": 25,
            "itemHeight": 14,
            "backgroundColor": "transparent",
            "borderColor": "#ccc",
            "borderRadius": 0,
            "pageButtonItemGap": 5,
            "pageButtonPosition": "end",
            "pageFormatter": "{current}/{total}",
            "pageIconColor": "#2f4554",
            "pageIconInactiveColor": "#aaa",
            "pageIconSize": 15,
            "animationDurationUpdate": 800,
            "selector": false,
            "selectorPosition": "auto",
            "selectorItemGap": 7,
            "selectorButtonGap": 10
        }
    ],
    "tooltip": {
        "show": true,
        "trigger": "item",
        "triggerOn": "mousemove|click",
        "axisPointer": {
            "type": "line"
        },
        "showContent": true,
        "alwaysShowContent": false,
        "showDelay": 0,
        "hideDelay": 100,
        "enterable": false,
        "confine": false,
        "appendToBody": false,
        "transitionDuration": 0.4,
        "textStyle": {
            "fontSize": 14
        },
        "borderWidth": 0,
        "padding": 5,
        "order": "seriesAsc"
    },
    "xAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "axisTick": {
                "show": true,
                "alignWithLabel": true,
                "inside": false
            },
            "axisLabel": {
                "show": true,
                "rotate": -45,
                "margin": 8,
                "interval": 0
            },
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            },
            "data": [
                "1",
                "2",
                "3",
                "6"
            ]
        }
    ],
    "yAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            }
        }
    ],
    "title": [
        {
            "show": true,
            "text": "Promedio uso de elementos de argumentaci\u00f3n Ronda 1",
            "target": "blank",
            "subtext": "Por nivel",
            "subtarget": "blank",
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "textAlign": "auto",
            "textVerticalAlign": "auto",
            "triggerEvent": false
        }
    ],
    "toolbox": {
        "show": true,
        "orient": "horizontal",
        "itemSize": 15,
        "itemGap": 10,
        "left": "80%",
        "top": "0%",
        "feature": {
            "saveAsImage": {
                "type": "png",
                "backgroundColor": "auto",
                "connectedBackgroundColor": "#fff",
                "show": true,
                "title": "Bajar imagen",
                "pixelRatio": 1
            },
            "restore": {
                "show": true,
                "title": "Restaurar"
            },
            "dataView": {
                "show": true,
                "title": "Ver datos",
                "readOnly": false,
                "lang": [
                    "Ver datos",
                    "Cerrar",
                    "Actualizar"
                ],
                "backgroundColor": "#fff",
                "textareaColor": "#fff",
                "textareaBorderColor": "#333",
                "textColor": "#000",
                "buttonColor": "#c23531",
                "buttonTextColor": "#fff"
            },
            "dataZoom": {
                "show": true,
                "title": {
                    "zoom": "Acercarse",
                    "back": "Alejarse"
                },
                "icon": {},
                "filterMode": "filter"
            },
            "magicType": {
                "show": true,
                "type": [
                    "line",
                    "bar",
                    "stack"
                ],
                "title": {
                    "line": "Linea",
                    "bar": "barra",
                    "stack": "Apilado",
                    "tiled": "\u5207\u6362\u4e3a\u5e73\u94fa"
                },
                "icon": {}
            }
        }
    }
};
        chart_8c9e252e6f86427fb97a2673c3a1d66b.setOption(option_8c9e252e6f86427fb97a2673c3a1d66b);
    </script>



    <script>
        var chart_3fbafbc4c76f418c9ec24078f2b8bce4 = echarts.init(
            document.getElementById('3fbafbc4c76f418c9ec24078f2b8bce4'), 'light', {renderer: 'canvas'});
        var option_3fbafbc4c76f418c9ec24078f2b8bce4 = {
    "animation": true,
    "animationThreshold": 2000,
    "animationDuration": 1000,
    "animationEasing": "cubicOut",
    "animationDelay": 0,
    "animationDurationUpdate": 300,
    "animationEasingUpdate": "cubicOut",
    "animationDelayUpdate": 0,
    "aria": {
        "enabled": false
    },
    "series": [
        {
            "type": "bar",
            "name": " ya que ",
            "legendHoverLink": true,
            "data": [
                1.2758620689655173,
                1.4186046511627908,
                1.4848484848484849,
                1.1139240506329113
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " pero ",
            "legendHoverLink": true,
            "data": [
                1.1379310344827587,
                1.4186046511627908,
                1.0909090909090908,
                1.1518987341772151
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " porque ",
            "legendHoverLink": true,
            "data": [
                0.5172413793103449,
                0.3023255813953488,
                0.5303030303030303,
                0.379746835443038
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " as\u00ed ",
            "legendHoverLink": true,
            "data": [
                0.20689655172413793,
                0.3023255813953488,
                0.3484848484848485,
                0.43037974683544306
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " por ejemplo ",
            "legendHoverLink": true,
            "data": [
                0.27586206896551724,
                0.18604651162790697,
                0.12121212121212122,
                0.12658227848101267
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " debido a ",
            "legendHoverLink": true,
            "data": [
                0.06896551724137931,
                0.023255813953488372,
                0.09090909090909091,
                0.13924050632911392
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "adem\u00e1s ",
            "legendHoverLink": true,
            "data": [
                0.13793103448275862,
                0.23255813953488372,
                0.06060606060606061,
                0.0759493670886076
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " sin embargo ",
            "legendHoverLink": true,
            "data": [
                0.06896551724137931,
                0.0,
                0.045454545454545456,
                0.1518987341772152
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " por eso ",
            "legendHoverLink": true,
            "data": [
                0.06896551724137931,
                0.046511627906976744,
                0.06060606060606061,
                0.11392405063291139
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " esto es ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.06976744186046512,
                0.12121212121212122,
                0.08860759493670886
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " entonces ",
            "legendHoverLink": true,
            "data": [
                0.06896551724137931,
                0.16279069767441862,
                0.07575757575757576,
                0.0379746835443038
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Pero ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.12121212121212122,
                0.05063291139240506
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " aparte ",
            "legendHoverLink": true,
            "data": [
                0.10344827586206896,
                0.09302325581395349,
                0.10606060606060606,
                0.012658227848101266
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " sobre todo ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.06976744186046512,
                0.030303030303030304,
                0.10126582278481013
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " a pesar de ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.06060606060606061,
                0.02531645569620253
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " en realidad ",
            "legendHoverLink": true,
            "data": [
                0.13793103448275862,
                0.0,
                0.0,
                0.0379746835443038
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " es m\u00e1s ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.045454545454545456,
                0.06329113924050633
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " de acuerdo con ",
            "legendHoverLink": true,
            "data": [
                0.034482758620689655,
                0.0,
                0.0,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " ya que",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.023255813953488372,
                0.06060606060606061,
                0.02531645569620253
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " m\u00e1s bien ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.030303030303030304,
                0.0379746835443038
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " por lo tanto ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.015151515151515152,
                0.0379746835443038
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " eso se ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.023255813953488372,
                0.0,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " es decir ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.023255813953488372,
                0.0,
                0.0379746835443038
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "Adem\u00e1s ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.046511627906976744,
                0.015151515151515152,
                0.012658227848101266
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " asi ",
            "legendHoverLink": true,
            "data": [
                0.034482758620689655,
                0.046511627906976744,
                0.015151515151515152,
                0.02531645569620253
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Ya que ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0.0759493670886076
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Esto es ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.023255813953488372,
                0.030303030303030304,
                0.012658227848101266
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " a causa de ",
            "legendHoverLink": true,
            "data": [
                0.034482758620689655,
                0.0,
                0.015151515151515152,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " en conclusi\u00f3n ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.023255813953488372,
                0.030303030303030304,
                0.02531645569620253
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " de hecho ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0.012658227848101266
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " en cambio ",
            "legendHoverLink": true,
            "data": [
                0.034482758620689655,
                0.0,
                0.0,
                0.012658227848101266
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Sin embargo ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.030303030303030304,
                0.02531645569620253
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " por ello ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.030303030303030304,
                0.02531645569620253
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " por un lado ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.015151515151515152,
                0.012658227848101266
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " por ende ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.023255813953488372,
                0.0,
                0.012658227848101266
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " al contrario ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.015151515151515152,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " En conclusi\u00f3n ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.023255813953488372,
                0.0,
                0.012658227848101266
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " por otro lado ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0.02531645569620253
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " finalmente ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.023255813953488372,
                0.015151515151515152,
                0.012658227848101266
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " ase ",
            "legendHoverLink": true,
            "data": [
                0.10344827586206896,
                0.0,
                0.0,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " a saber ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.023255813953488372,
                0.015151515151515152,
                0.012658227848101266
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " es mas ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.015151515151515152,
                0.02531645569620253
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " encima ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.015151515151515152,
                0.02531645569620253
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " por ultimo ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.015151515151515152,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " con todo ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0.012658227848101266
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Por otro lado ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.015151515151515152,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Debido a ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.023255813953488372,
                0.0,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "ademas ",
            "legendHoverLink": true,
            "data": [
                0.034482758620689655,
                0.0,
                0.0,
                0.012658227848101266
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " De acuerdo con ",
            "legendHoverLink": true,
            "data": [
                0.06896551724137931,
                0.0,
                0.0,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " a continuaci\u00f3n ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.015151515151515152,
                0.012658227848101266
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " por \u00faltimo ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0.02531645569620253
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " o sea ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Al fin y al cabo ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " mas bien ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " no obstante ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Asimismo ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Porque ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " aun as\u00ed ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " eso s\u00ed ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " consecuentemente ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Por ello ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " para terminar ",
            "legendHoverLink": true,
            "data": [
                0.034482758620689655,
                0.0,
                0.0,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " A pesar de ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.015151515151515152,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Aparte ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.015151515151515152,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " de este modo ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0.012658227848101266
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " por el contrario ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0.012658227848101266
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " en consecuencia ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0.012658227848101266
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " por esta raz\u00f3n ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0.012658227848101266
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Por \u00faltimo ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0.012658227848101266
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " a fin de cuentas ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0.012658227848101266
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Por eso ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.015151515151515152,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " eso si ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.015151515151515152,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " primeramente ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.015151515151515152,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " CON TODO ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.015151515151515152,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " en fin ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.023255813953488372,
                0.0,
                0.0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " As\u00ed ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0.012658227848101266
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Por ende ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0.012658227848101266
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        }
    ],
    "legend": [
        {
            "data": [
                " ya que ",
                " pero ",
                " porque ",
                " as\u00ed ",
                " por ejemplo ",
                " debido a ",
                "adem\u00e1s ",
                " sin embargo ",
                " por eso ",
                " esto es ",
                " entonces ",
                " Pero ",
                " aparte ",
                " sobre todo ",
                " a pesar de ",
                " en realidad ",
                " es m\u00e1s ",
                " de acuerdo con ",
                " ya que",
                " m\u00e1s bien ",
                " por lo tanto ",
                " eso se ",
                " es decir ",
                "Adem\u00e1s ",
                " asi ",
                " Ya que ",
                " Esto es ",
                " a causa de ",
                " en conclusi\u00f3n ",
                " de hecho ",
                " en cambio ",
                " Sin embargo ",
                " por ello ",
                " por un lado ",
                " por ende ",
                " al contrario ",
                " En conclusi\u00f3n ",
                " por otro lado ",
                " finalmente ",
                " ase ",
                " a saber ",
                " es mas ",
                " encima ",
                " por ultimo ",
                " con todo ",
                " Por otro lado ",
                " Debido a ",
                "ademas ",
                " De acuerdo con ",
                " a continuaci\u00f3n ",
                " por \u00faltimo ",
                " o sea ",
                " Al fin y al cabo ",
                " mas bien ",
                " no obstante ",
                " Asimismo ",
                " Porque ",
                " aun as\u00ed ",
                " eso s\u00ed ",
                " consecuentemente ",
                " Por ello ",
                " para terminar ",
                " A pesar de ",
                " Aparte ",
                " de este modo ",
                " por el contrario ",
                " en consecuencia ",
                " por esta raz\u00f3n ",
                " Por \u00faltimo ",
                " a fin de cuentas ",
                " Por eso ",
                " eso si ",
                " primeramente ",
                " CON TODO ",
                " en fin ",
                " As\u00ed ",
                " Por ende "
            ],
            "selected": {},
            "show": false,
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "itemWidth": 25,
            "itemHeight": 14,
            "backgroundColor": "transparent",
            "borderColor": "#ccc",
            "borderRadius": 0,
            "pageButtonItemGap": 5,
            "pageButtonPosition": "end",
            "pageFormatter": "{current}/{total}",
            "pageIconColor": "#2f4554",
            "pageIconInactiveColor": "#aaa",
            "pageIconSize": 15,
            "animationDurationUpdate": 800,
            "selector": false,
            "selectorPosition": "auto",
            "selectorItemGap": 7,
            "selectorButtonGap": 10
        }
    ],
    "tooltip": {
        "show": true,
        "trigger": "item",
        "triggerOn": "mousemove|click",
        "axisPointer": {
            "type": "line"
        },
        "showContent": true,
        "alwaysShowContent": false,
        "showDelay": 0,
        "hideDelay": 100,
        "enterable": false,
        "confine": false,
        "appendToBody": false,
        "transitionDuration": 0.4,
        "textStyle": {
            "fontSize": 14
        },
        "borderWidth": 0,
        "padding": 5,
        "order": "seriesAsc"
    },
    "xAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "axisTick": {
                "show": true,
                "alignWithLabel": true,
                "inside": false
            },
            "axisLabel": {
                "show": true,
                "rotate": -45,
                "margin": 8,
                "interval": 0
            },
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            },
            "data": [
                "1",
                "2",
                "3",
                "6"
            ]
        }
    ],
    "yAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            }
        }
    ],
    "title": [
        {
            "show": true,
            "text": "Promedio de conectores Ronda 2",
            "target": "blank",
            "subtext": "Por nivel",
            "subtarget": "blank",
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "textAlign": "auto",
            "textVerticalAlign": "auto",
            "triggerEvent": false
        }
    ],
    "toolbox": {
        "show": true,
        "orient": "horizontal",
        "itemSize": 15,
        "itemGap": 10,
        "left": "80%",
        "top": "0%",
        "feature": {
            "saveAsImage": {
                "type": "png",
                "backgroundColor": "auto",
                "connectedBackgroundColor": "#fff",
                "show": true,
                "title": "Bajar imagen",
                "pixelRatio": 1
            },
            "restore": {
                "show": true,
                "title": "Restaurar"
            },
            "dataView": {
                "show": true,
                "title": "Ver datos",
                "readOnly": false,
                "lang": [
                    "Ver datos",
                    "Cerrar",
                    "Actualizar"
                ],
                "backgroundColor": "#fff",
                "textareaColor": "#fff",
                "textareaBorderColor": "#333",
                "textColor": "#000",
                "buttonColor": "#c23531",
                "buttonTextColor": "#fff"
            },
            "dataZoom": {
                "show": true,
                "title": {
                    "zoom": "Acercarse",
                    "back": "Alejarse"
                },
                "icon": {},
                "filterMode": "filter"
            },
            "magicType": {
                "show": true,
                "type": [
                    "line",
                    "bar",
                    "stack"
                ],
                "title": {
                    "line": "Linea",
                    "bar": "barra",
                    "stack": "Apilado",
                    "tiled": "\u5207\u6362\u4e3a\u5e73\u94fa"
                },
                "icon": {}
            }
        }
    }
};
        chart_3fbafbc4c76f418c9ec24078f2b8bce4.setOption(option_3fbafbc4c76f418c9ec24078f2b8bce4);
    </script>
</center>
</html>



<script>
        var chart_9fd16479abc443b6b459c383993d24b2 = echarts.init(
            document.getElementById('9fd16479abc443b6b459c383993d24b2'), 'light', {renderer: 'canvas'});
        var option_9fd16479abc443b6b459c383993d24b2 = {
    "animation": true,
    "animationThreshold": 2000,
    "animationDuration": 1000,
    "animationEasing": "cubicOut",
    "animationDelay": 0,
    "animationDurationUpdate": 300,
    "animationEasingUpdate": "cubicOut",
    "animationDelayUpdate": 0,
    "aria": {
        "enabled": false
    },
    "series": [
        {
            "type": "bar",
            "name": " ya que ",
            "legendHoverLink": true,
            "data": [
                1.46875,
                1.15,
                2.6666666666666665,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " pero ",
            "legendHoverLink": true,
            "data": [
                0.75,
                1.0,
                1.5,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " porque ",
            "legendHoverLink": true,
            "data": [
                0.9375,
                0.575,
                0.7333333333333333,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " as\u00ed ",
            "legendHoverLink": true,
            "data": [
                0.34375,
                0.375,
                0.5666666666666667,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " por ejemplo ",
            "legendHoverLink": true,
            "data": [
                0.09375,
                0.05,
                0.03333333333333333,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " debido a ",
            "legendHoverLink": true,
            "data": [
                0.34375,
                0.05,
                0.13333333333333333,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "adem\u00e1s ",
            "legendHoverLink": true,
            "data": [
                0.21875,
                0.05,
                0.13333333333333333,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " sin embargo ",
            "legendHoverLink": true,
            "data": [
                0.0625,
                0.1,
                0.1,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " por eso ",
            "legendHoverLink": true,
            "data": [
                0.03125,
                0.05,
                0.13333333333333333,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " esto es ",
            "legendHoverLink": true,
            "data": [
                0.03125,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " entonces ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.05,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Pero ",
            "legendHoverLink": true,
            "data": [
                0.09375,
                0.025,
                0.03333333333333333,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " aparte ",
            "legendHoverLink": true,
            "data": [
                0.0625,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " sobre todo ",
            "legendHoverLink": true,
            "data": [
                0.03125,
                0.025,
                0.03333333333333333,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " a pesar de ",
            "legendHoverLink": true,
            "data": [
                0.0625,
                0.1,
                0.03333333333333333,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " en realidad ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.025,
                0.03333333333333333,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " es m\u00e1s ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.025,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " de acuerdo con ",
            "legendHoverLink": true,
            "data": [
                0.03125,
                0.05,
                0.1,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " ya que",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.03333333333333333,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " m\u00e1s bien ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.025,
                0.06666666666666667,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " por lo tanto ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.025,
                0.06666666666666667,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " eso se ",
            "legendHoverLink": true,
            "data": [
                0.09375,
                0.0,
                0.06666666666666667,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " es decir ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.025,
                0.03333333333333333,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "Adem\u00e1s ",
            "legendHoverLink": true,
            "data": [
                0.0625,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " asi ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Ya que ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Esto es ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.03333333333333333,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " a causa de ",
            "legendHoverLink": true,
            "data": [
                0.0625,
                0.0,
                0.03333333333333333,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " en conclusi\u00f3n ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " de hecho ",
            "legendHoverLink": true,
            "data": [
                0.03125,
                0.0,
                0.06666666666666667,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " en cambio ",
            "legendHoverLink": true,
            "data": [
                0.03125,
                0.0,
                0.03333333333333333,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Sin embargo ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " por ello ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " por un lado ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.03333333333333333,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " por ende ",
            "legendHoverLink": true,
            "data": [
                0.03125,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " al contrario ",
            "legendHoverLink": true,
            "data": [
                0.03125,
                0.025,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " En conclusi\u00f3n ",
            "legendHoverLink": true,
            "data": [
                0.03125,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " por otro lado ",
            "legendHoverLink": true,
            "data": [
                0.03125,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " finalmente ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " ase ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " a saber ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " es mas ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " encima ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " por ultimo ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.03333333333333333,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " con todo ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.03333333333333333,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Por otro lado ",
            "legendHoverLink": true,
            "data": [
                0.03125,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Debido a ",
            "legendHoverLink": true,
            "data": [
                0.03125,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "ademas ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " De acuerdo con ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " a continuaci\u00f3n ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " por \u00faltimo ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " o sea ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.03333333333333333,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Al fin y al cabo ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.03333333333333333,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " mas bien ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.03333333333333333,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " no obstante ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.03333333333333333,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Asimismo ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.03333333333333333,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Porque ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.025,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " aun as\u00ed ",
            "legendHoverLink": true,
            "data": [
                0.03125,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " eso s\u00ed ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.025,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " consecuentemente ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.025,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Por ello ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.025,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " para terminar ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " A pesar de ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Aparte ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " de este modo ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " por el contrario ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " en consecuencia ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " por esta raz\u00f3n ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Por \u00faltimo ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " a fin de cuentas ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Por eso ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " eso si ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " primeramente ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " CON TODO ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " en fin ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " As\u00ed ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": " Por ende ",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.0,
                0.0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        }
    ],
    "legend": [
        {
            "data": [
                " ya que ",
                " pero ",
                " porque ",
                " as\u00ed ",
                " por ejemplo ",
                " debido a ",
                "adem\u00e1s ",
                " sin embargo ",
                " por eso ",
                " esto es ",
                " entonces ",
                " Pero ",
                " aparte ",
                " sobre todo ",
                " a pesar de ",
                " en realidad ",
                " es m\u00e1s ",
                " de acuerdo con ",
                " ya que",
                " m\u00e1s bien ",
                " por lo tanto ",
                " eso se ",
                " es decir ",
                "Adem\u00e1s ",
                " asi ",
                " Ya que ",
                " Esto es ",
                " a causa de ",
                " en conclusi\u00f3n ",
                " de hecho ",
                " en cambio ",
                " Sin embargo ",
                " por ello ",
                " por un lado ",
                " por ende ",
                " al contrario ",
                " En conclusi\u00f3n ",
                " por otro lado ",
                " finalmente ",
                " ase ",
                " a saber ",
                " es mas ",
                " encima ",
                " por ultimo ",
                " con todo ",
                " Por otro lado ",
                " Debido a ",
                "ademas ",
                " De acuerdo con ",
                " a continuaci\u00f3n ",
                " por \u00faltimo ",
                " o sea ",
                " Al fin y al cabo ",
                " mas bien ",
                " no obstante ",
                " Asimismo ",
                " Porque ",
                " aun as\u00ed ",
                " eso s\u00ed ",
                " consecuentemente ",
                " Por ello ",
                " para terminar ",
                " A pesar de ",
                " Aparte ",
                " de este modo ",
                " por el contrario ",
                " en consecuencia ",
                " por esta raz\u00f3n ",
                " Por \u00faltimo ",
                " a fin de cuentas ",
                " Por eso ",
                " eso si ",
                " primeramente ",
                " CON TODO ",
                " en fin ",
                " As\u00ed ",
                " Por ende "
            ],
            "selected": {},
            "show": false,
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "itemWidth": 25,
            "itemHeight": 14,
            "backgroundColor": "transparent",
            "borderColor": "#ccc",
            "borderRadius": 0,
            "pageButtonItemGap": 5,
            "pageButtonPosition": "end",
            "pageFormatter": "{current}/{total}",
            "pageIconColor": "#2f4554",
            "pageIconInactiveColor": "#aaa",
            "pageIconSize": 15,
            "animationDurationUpdate": 800,
            "selector": false,
            "selectorPosition": "auto",
            "selectorItemGap": 7,
            "selectorButtonGap": 10
        }
    ],
    "tooltip": {
        "show": true,
        "trigger": "item",
        "triggerOn": "mousemove|click",
        "axisPointer": {
            "type": "line"
        },
        "showContent": true,
        "alwaysShowContent": false,
        "showDelay": 0,
        "hideDelay": 100,
        "enterable": false,
        "confine": false,
        "appendToBody": false,
        "transitionDuration": 0.4,
        "textStyle": {
            "fontSize": 14
        },
        "borderWidth": 0,
        "padding": 5,
        "order": "seriesAsc"
    },
    "xAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "axisTick": {
                "show": true,
                "alignWithLabel": true,
                "inside": false
            },
            "axisLabel": {
                "show": true,
                "rotate": -45,
                "margin": 8,
                "interval": 0
            },
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            },
            "data": [
                "1",
                "2",
                "3",
                "6"
            ]
        }
    ],
    "yAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            }
        }
    ],
    "title": [
        {
            "show": true,
            "text": "Promedio de conectores Ronda 1",
            "target": "blank",
            "subtext": "Por nivel",
            "subtarget": "blank",
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "textAlign": "auto",
            "textVerticalAlign": "auto",
            "triggerEvent": false
        }
    ],
    "toolbox": {
        "show": true,
        "orient": "horizontal",
        "itemSize": 15,
        "itemGap": 10,
        "left": "80%",
        "top": "0%",
        "feature": {
            "saveAsImage": {
                "type": "png",
                "backgroundColor": "auto",
                "connectedBackgroundColor": "#fff",
                "show": true,
                "title": "Bajar imagen",
                "pixelRatio": 1
            },
            "restore": {
                "show": true,
                "title": "Restaurar"
            },
            "dataView": {
                "show": true,
                "title": "Ver datos",
                "readOnly": false,
                "lang": [
                    "Ver datos",
                    "Cerrar",
                    "Actualizar"
                ],
                "backgroundColor": "#fff",
                "textareaColor": "#fff",
                "textareaBorderColor": "#333",
                "textColor": "#000",
                "buttonColor": "#c23531",
                "buttonTextColor": "#fff"
            },
            "dataZoom": {
                "show": true,
                "title": {
                    "zoom": "Acercarse",
                    "back": "Alejarse"
                },
                "icon": {},
                "filterMode": "filter"
            },
            "magicType": {
                "show": true,
                "type": [
                    "line",
                    "bar",
                    "stack"
                ],
                "title": {
                    "line": "Linea",
                    "bar": "barra",
                    "stack": "Apilado",
                    "tiled": "\u5207\u6362\u4e3a\u5e73\u94fa"
                },
                "icon": {}
            }
        }
    }
};
        chart_9fd16479abc443b6b459c383993d24b2.setOption(option_9fd16479abc443b6b459c383993d24b2);
    </script>
</center>
</html>


<script>
        var chart_c758adcd3af74cecb9564b5c5656b68c = echarts.init(
            document.getElementById('c758adcd3af74cecb9564b5c5656b68c'), 'light', {renderer: 'canvas'});
        var option_c758adcd3af74cecb9564b5c5656b68c = {
    "animation": true,
    "animationThreshold": 2000,
    "animationDuration": 1000,
    "animationEasing": "cubicOut",
    "animationDelay": 0,
    "animationDurationUpdate": 300,
    "animationEasingUpdate": "cubicOut",
    "animationDelayUpdate": 0,
    "aria": {
        "enabled": false
    },
    "series": [
        {
            "type": "bar",
            "name": ",",
            "legendHoverLink": true,
            "data": [
                10.793103448275861,
                10.581395348837209,
                13.575757575757576,
                16.518987341772153
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": ".",
            "legendHoverLink": true,
            "data": [
                4.551724137931035,
                8.325581395348838,
                7.636363636363637,
                7.455696202531645
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "?",
            "legendHoverLink": true,
            "data": [
                0.41379310344827586,
                1.2093023255813953,
                0.7575757575757576,
                0.45569620253164556
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "\u00bf",
            "legendHoverLink": true,
            "data": [
                0.41379310344827586,
                1.1162790697674418,
                0.7575757575757576,
                0.4177215189873418
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "-",
            "legendHoverLink": true,
            "data": [
                0.0,
                0.6046511627906976,
                0.18181818181818182,
                0.34177215189873417
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        }
    ],
    "legend": [
        {
            "data": [
                ",",
                ".",
                "?",
                "\u00bf",
                "-"
            ],
            "selected": {},
            "show": false,
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "itemWidth": 25,
            "itemHeight": 14,
            "backgroundColor": "transparent",
            "borderColor": "#ccc",
            "borderRadius": 0,
            "pageButtonItemGap": 5,
            "pageButtonPosition": "end",
            "pageFormatter": "{current}/{total}",
            "pageIconColor": "#2f4554",
            "pageIconInactiveColor": "#aaa",
            "pageIconSize": 15,
            "animationDurationUpdate": 800,
            "selector": false,
            "selectorPosition": "auto",
            "selectorItemGap": 7,
            "selectorButtonGap": 10
        }
    ],
    "tooltip": {
        "show": true,
        "trigger": "item",
        "triggerOn": "mousemove|click",
        "axisPointer": {
            "type": "line"
        },
        "showContent": true,
        "alwaysShowContent": false,
        "showDelay": 0,
        "hideDelay": 100,
        "enterable": false,
        "confine": false,
        "appendToBody": false,
        "transitionDuration": 0.4,
        "textStyle": {
            "fontSize": 14
        },
        "borderWidth": 0,
        "padding": 5,
        "order": "seriesAsc"
    },
    "xAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "axisTick": {
                "show": true,
                "alignWithLabel": true,
                "inside": false
            },
            "axisLabel": {
                "show": true,
                "rotate": -45,
                "margin": 8,
                "interval": 0
            },
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            },
            "data": [
                "1",
                "2",
                "3",
                "6"
            ]
        }
    ],
    "yAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            }
        }
    ],
    "title": [
        {
            "show": true,
            "text": "Promedio de puntuaciones Ronda 2",
            "target": "blank",
            "subtext": "Por nivel",
            "subtarget": "blank",
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "textAlign": "auto",
            "textVerticalAlign": "auto",
            "triggerEvent": false
        }
    ],
    "toolbox": {
        "show": true,
        "orient": "horizontal",
        "itemSize": 15,
        "itemGap": 10,
        "left": "80%",
        "top": "0%",
        "feature": {
            "saveAsImage": {
                "type": "png",
                "backgroundColor": "auto",
                "connectedBackgroundColor": "#fff",
                "show": true,
                "title": "Bajar imagen",
                "pixelRatio": 1
            },
            "restore": {
                "show": true,
                "title": "Restaurar"
            },
            "dataView": {
                "show": true,
                "title": "Ver datos",
                "readOnly": false,
                "lang": [
                    "Ver datos",
                    "Cerrar",
                    "Actualizar"
                ],
                "backgroundColor": "#fff",
                "textareaColor": "#fff",
                "textareaBorderColor": "#333",
                "textColor": "#000",
                "buttonColor": "#c23531",
                "buttonTextColor": "#fff"
            },
            "dataZoom": {
                "show": true,
                "title": {
                    "zoom": "Acercarse",
                    "back": "Alejarse"
                },
                "icon": {},
                "filterMode": "filter"
            },
            "magicType": {
                "show": true,
                "type": [
                    "line",
                    "bar",
                    "stack"
                ],
                "title": {
                    "line": "Linea",
                    "bar": "barra",
                    "stack": "Apilado",
                    "tiled": "\u5207\u6362\u4e3a\u5e73\u94fa"
                },
                "icon": {}
            }
        }
    }
};
        chart_c758adcd3af74cecb9564b5c5656b68c.setOption(option_c758adcd3af74cecb9564b5c5656b68c);
    </script>

<script>
        var chart_c92b67de4cce4251b3a14b90915e4a0b = echarts.init(
            document.getElementById('c92b67de4cce4251b3a14b90915e4a0b'), 'light', {renderer: 'canvas'});
        var option_c92b67de4cce4251b3a14b90915e4a0b = {
    "animation": true,
    "animationThreshold": 2000,
    "animationDuration": 1000,
    "animationEasing": "cubicOut",
    "animationDelay": 0,
    "animationDurationUpdate": 300,
    "animationEasingUpdate": "cubicOut",
    "animationDelayUpdate": 0,
    "aria": {
        "enabled": false
    },
    "series": [
        {
            "type": "bar",
            "name": ",",
            "legendHoverLink": true,
            "data": [
                17.4375,
                16.15,
                17.733333333333334,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": ".",
            "legendHoverLink": true,
            "data": [
                11.59375,
                8.925,
                8.466666666666667,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "?",
            "legendHoverLink": true,
            "data": [
                0.1875,
                0.45,
                0.3,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "\u00bf",
            "legendHoverLink": true,
            "data": [
                0.1875,
                0.45,
                0.3,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "-",
            "legendHoverLink": true,
            "data": [
                0.21875,
                0.175,
                0.13333333333333333,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        }
    ],
    "legend": [
        {
            "data": [
                ",",
                ".",
                "?",
                "\u00bf",
                "-"
            ],
            "selected": {},
            "show": false,
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "itemWidth": 25,
            "itemHeight": 14,
            "backgroundColor": "transparent",
            "borderColor": "#ccc",
            "borderRadius": 0,
            "pageButtonItemGap": 5,
            "pageButtonPosition": "end",
            "pageFormatter": "{current}/{total}",
            "pageIconColor": "#2f4554",
            "pageIconInactiveColor": "#aaa",
            "pageIconSize": 15,
            "animationDurationUpdate": 800,
            "selector": false,
            "selectorPosition": "auto",
            "selectorItemGap": 7,
            "selectorButtonGap": 10
        }
    ],
    "tooltip": {
        "show": true,
        "trigger": "item",
        "triggerOn": "mousemove|click",
        "axisPointer": {
            "type": "line"
        },
        "showContent": true,
        "alwaysShowContent": false,
        "showDelay": 0,
        "hideDelay": 100,
        "enterable": false,
        "confine": false,
        "appendToBody": false,
        "transitionDuration": 0.4,
        "textStyle": {
            "fontSize": 14
        },
        "borderWidth": 0,
        "padding": 5,
        "order": "seriesAsc"
    },
    "xAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "axisTick": {
                "show": true,
                "alignWithLabel": true,
                "inside": false
            },
            "axisLabel": {
                "show": true,
                "rotate": -45,
                "margin": 8,
                "interval": 0
            },
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            },
            "data": [
                "1",
                "2",
                "3",
                "6"
            ]
        }
    ],
    "yAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            }
        }
    ],
    "title": [
        {
            "show": true,
            "text": "Promedio de puntuaciones Ronda 1",
            "target": "blank",
            "subtext": "Por nivel",
            "subtarget": "blank",
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "textAlign": "auto",
            "textVerticalAlign": "auto",
            "triggerEvent": false
        }
    ],
    "toolbox": {
        "show": true,
        "orient": "horizontal",
        "itemSize": 15,
        "itemGap": 10,
        "left": "80%",
        "top": "0%",
        "feature": {
            "saveAsImage": {
                "type": "png",
                "backgroundColor": "auto",
                "connectedBackgroundColor": "#fff",
                "show": true,
                "title": "Bajar imagen",
                "pixelRatio": 1
            },
            "restore": {
                "show": true,
                "title": "Restaurar"
            },
            "dataView": {
                "show": true,
                "title": "Ver datos",
                "readOnly": false,
                "lang": [
                    "Ver datos",
                    "Cerrar",
                    "Actualizar"
                ],
                "backgroundColor": "#fff",
                "textareaColor": "#fff",
                "textareaBorderColor": "#333",
                "textColor": "#000",
                "buttonColor": "#c23531",
                "buttonTextColor": "#fff"
            },
            "dataZoom": {
                "show": true,
                "title": {
                    "zoom": "Acercarse",
                    "back": "Alejarse"
                },
                "icon": {},
                "filterMode": "filter"
            },
            "magicType": {
                "show": true,
                "type": [
                    "line",
                    "bar",
                    "stack"
                ],
                "title": {
                    "line": "Linea",
                    "bar": "barra",
                    "stack": "Apilado",
                    "tiled": "\u5207\u6362\u4e3a\u5e73\u94fa"
                },
                "icon": {}
            }
        }
    }
};
        chart_c92b67de4cce4251b3a14b90915e4a0b.setOption(option_c92b67de4cce4251b3a14b90915e4a0b);
</script>

<script>
        var chart_2f6ed26df619400b91c3176e0aac415f = echarts.init(
            document.getElementById('2f6ed26df619400b91c3176e0aac415f'), 'light', {renderer: 'canvas'});
        var option_2f6ed26df619400b91c3176e0aac415f = {
    "animation": true,
    "animationThreshold": 2000,
    "animationDuration": 1000,
    "animationEasing": "cubicOut",
    "animationDelay": 0,
    "animationDurationUpdate": 300,
    "animationEasingUpdate": "cubicOut",
    "animationDelayUpdate": 0,
    "aria": {
        "enabled": false
    },
    "series": [
        {
            "type": "bar",
            "name": ",",
            "legendHoverLink": true,
            "data": [
                0,
                0,
                11.789473684210526,
                3.0,
                9.555555555555555,
                11.0,
                12.166666666666666,
                0,
                8.444444444444445,
                0,
                12.84,
                14.024390243902438,
                16.294117647058822,
                15.75,
                18.09090909090909
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": ".",
            "legendHoverLink": true,
            "data": [
                0,
                0,
                4.947368421052632,
                9.0,
                3.2222222222222223,
                3.0,
                9.25,
                0,
                7.388888888888889,
                0,
                6.4,
                8.390243902439025,
                7.823529411764706,
                5.2,
                11.272727272727273
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "?",
            "legendHoverLink": true,
            "data": [
                0,
                0,
                0.631578947368421,
                0.0,
                0.0,
                0.0,
                1.1666666666666667,
                0,
                1.3333333333333333,
                0,
                0.2,
                1.0975609756097562,
                0.8823529411764706,
                0.125,
                0.7272727272727273
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "\u00bf",
            "legendHoverLink": true,
            "data": [
                0,
                0,
                0.631578947368421,
                0.0,
                0.0,
                0.0,
                1.125,
                0,
                1.1666666666666667,
                0,
                0.2,
                1.0975609756097562,
                0.8823529411764706,
                0.075,
                0.6818181818181818
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "-",
            "legendHoverLink": true,
            "data": [
                0,
                0,
                0.0,
                0.0,
                0.0,
                0.0,
                0.0,
                0,
                1.4444444444444444,
                0,
                0.36,
                0.07317073170731707,
                0.0,
                0.0,
                1.2272727272727273
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        }
    ],
    "legend": [
        {
            "data": [
                ",",
                ".",
                "?",
                "\u00bf",
                "-"
            ],
            "selected": {},
            "show": false,
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "itemWidth": 25,
            "itemHeight": 14,
            "backgroundColor": "transparent",
            "borderColor": "#ccc",
            "borderRadius": 0,
            "pageButtonItemGap": 5,
            "pageButtonPosition": "end",
            "pageFormatter": "{current}/{total}",
            "pageIconColor": "#2f4554",
            "pageIconInactiveColor": "#aaa",
            "pageIconSize": 15,
            "animationDurationUpdate": 800,
            "selector": false,
            "selectorPosition": "auto",
            "selectorItemGap": 7,
            "selectorButtonGap": 10
        }
    ],
    "tooltip": {
        "show": true,
        "trigger": "item",
        "triggerOn": "mousemove|click",
        "axisPointer": {
            "type": "line"
        },
        "showContent": true,
        "alwaysShowContent": false,
        "showDelay": 0,
        "hideDelay": 100,
        "enterable": false,
        "confine": false,
        "appendToBody": false,
        "transitionDuration": 0.4,
        "textStyle": {
            "fontSize": 14
        },
        "borderWidth": 0,
        "padding": 5,
        "order": "seriesAsc"
    },
    "xAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "axisTick": {
                "show": true,
                "alignWithLabel": true,
                "inside": false
            },
            "axisLabel": {
                "show": true,
                "rotate": -45,
                "margin": 8,
                "interval": 0
            },
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            },
            "data": [
                "101",
                "107",
                "151",
                "151 y 201",
                "162",
                "201y 151",
                "207",
                "213",
                "252",
                "256",
                "301",
                "304",
                "613",
                "620",
                "664"
            ]
        }
    ],
    "yAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            }
        }
    ],
    "title": [
        {
            "show": true,
            "text": "Promedio de puntuaciones por alumno Ronda 2",
            "target": "blank",
            "subtext": "Por grupo",
            "subtarget": "blank",
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "textAlign": "auto",
            "textVerticalAlign": "auto",
            "triggerEvent": false
        }
    ],
    "toolbox": {
        "show": true,
        "orient": "horizontal",
        "itemSize": 15,
        "itemGap": 10,
        "left": "80%",
        "top": "0%",
        "feature": {
            "saveAsImage": {
                "type": "png",
                "backgroundColor": "auto",
                "connectedBackgroundColor": "#fff",
                "show": true,
                "title": "Bajar imagen",
                "pixelRatio": 1
            },
            "restore": {
                "show": true,
                "title": "Restaurar"
            },
            "dataView": {
                "show": true,
                "title": "Ver datos",
                "readOnly": false,
                "lang": [
                    "Ver datos",
                    "Cerrar",
                    "Actualizar"
                ],
                "backgroundColor": "#fff",
                "textareaColor": "#fff",
                "textareaBorderColor": "#333",
                "textColor": "#000",
                "buttonColor": "#c23531",
                "buttonTextColor": "#fff"
            },
            "dataZoom": {
                "show": true,
                "title": {
                    "zoom": "Acercarse",
                    "back": "Alejarse"
                },
                "icon": {},
                "filterMode": "filter"
            },
            "magicType": {
                "show": true,
                "type": [
                    "line",
                    "bar",
                    "stack"
                ],
                "title": {
                    "line": "Linea",
                    "bar": "barra",
                    "stack": "Apilado",
                    "tiled": "\u5207\u6362\u4e3a\u5e73\u94fa"
                },
                "icon": {}
            }
        }
    }
};
        chart_2f6ed26df619400b91c3176e0aac415f.setOption(option_2f6ed26df619400b91c3176e0aac415f);
    </script>

<script>
        var chart_117ccd5c712d45dba25e76c68f25230c = echarts.init(
            document.getElementById('117ccd5c712d45dba25e76c68f25230c'), 'light', {renderer: 'canvas'});
        var option_117ccd5c712d45dba25e76c68f25230c = {
    "animation": true,
    "animationThreshold": 2000,
    "animationDuration": 1000,
    "animationEasing": "cubicOut",
    "animationDelay": 0,
    "animationDurationUpdate": 300,
    "animationEasingUpdate": "cubicOut",
    "animationDelayUpdate": 0,
    "aria": {
        "enabled": false
    },
    "series": [
        {
            "type": "bar",
            "name": ",",
            "legendHoverLink": true,
            "data": [
                16.041666666666668,
                21.625,
                0,
                0,
                0,
                0,
                0,
                16.966666666666665,
                0,
                13.7,
                17.733333333333334,
                0,
                0,
                0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": ".",
            "legendHoverLink": true,
            "data": [
                9.166666666666666,
                18.875,
                0,
                0,
                0,
                0,
                0,
                8.333333333333334,
                0,
                10.7,
                8.466666666666667,
                0,
                0,
                0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "?",
            "legendHoverLink": true,
            "data": [
                0.25,
                0.0,
                0,
                0,
                0,
                0,
                0,
                0.5333333333333333,
                0,
                0.2,
                0.3,
                0,
                0,
                0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "\u00bf",
            "legendHoverLink": true,
            "data": [
                0.25,
                0.0,
                0,
                0,
                0,
                0,
                0,
                0.5333333333333333,
                0,
                0.2,
                0.3,
                0,
                0,
                0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "-",
            "legendHoverLink": true,
            "data": [
                0.2916666666666667,
                0.0,
                0,
                0,
                0,
                0,
                0,
                0.1,
                0,
                0.4,
                0.13333333333333333,
                0,
                0,
                0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        }
    ],
    "legend": [
        {
            "data": [
                ",",
                ".",
                "?",
                "\u00bf",
                "-"
            ],
            "selected": {},
            "show": false,
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "itemWidth": 25,
            "itemHeight": 14,
            "backgroundColor": "transparent",
            "borderColor": "#ccc",
            "borderRadius": 0,
            "pageButtonItemGap": 5,
            "pageButtonPosition": "end",
            "pageFormatter": "{current}/{total}",
            "pageIconColor": "#2f4554",
            "pageIconInactiveColor": "#aaa",
            "pageIconSize": 15,
            "animationDurationUpdate": 800,
            "selector": false,
            "selectorPosition": "auto",
            "selectorItemGap": 7,
            "selectorButtonGap": 10
        }
    ],
    "tooltip": {
        "show": true,
        "trigger": "item",
        "triggerOn": "mousemove|click",
        "axisPointer": {
            "type": "line"
        },
        "showContent": true,
        "alwaysShowContent": false,
        "showDelay": 0,
        "hideDelay": 100,
        "enterable": false,
        "confine": false,
        "appendToBody": false,
        "transitionDuration": 0.4,
        "textStyle": {
            "fontSize": 14
        },
        "borderWidth": 0,
        "padding": 5,
        "order": "seriesAsc"
    },
    "xAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "axisTick": {
                "show": true,
                "alignWithLabel": true,
                "inside": false
            },
            "axisLabel": {
                "show": true,
                "rotate": -45,
                "margin": 8,
                "interval": 0
            },
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            },
            "data": [
                "101",
                "107",
                "151",
                "151 y 201",
                "162",
                "201y 151",
                "207",
                "213",
                "252",
                "256",
                "301",
                "304",
                "613",
                "620",
                "664"
            ]
        }
    ],
    "yAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            }
        }
    ],
    "title": [
        {
            "show": true,
            "text": "Promedio de puntuaciones por alumno Ronda 1",
            "target": "blank",
            "subtext": "Por grupo",
            "subtarget": "blank",
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "textAlign": "auto",
            "textVerticalAlign": "auto",
            "triggerEvent": false
        }
    ],
    "toolbox": {
        "show": true,
        "orient": "horizontal",
        "itemSize": 15,
        "itemGap": 10,
        "left": "80%",
        "top": "0%",
        "feature": {
            "saveAsImage": {
                "type": "png",
                "backgroundColor": "auto",
                "connectedBackgroundColor": "#fff",
                "show": true,
                "title": "Bajar imagen",
                "pixelRatio": 1
            },
            "restore": {
                "show": true,
                "title": "Restaurar"
            },
            "dataView": {
                "show": true,
                "title": "Ver datos",
                "readOnly": false,
                "lang": [
                    "Ver datos",
                    "Cerrar",
                    "Actualizar"
                ],
                "backgroundColor": "#fff",
                "textareaColor": "#fff",
                "textareaBorderColor": "#333",
                "textColor": "#000",
                "buttonColor": "#c23531",
                "buttonTextColor": "#fff"
            },
            "dataZoom": {
                "show": true,
                "title": {
                    "zoom": "Acercarse",
                    "back": "Alejarse"
                },
                "icon": {},
                "filterMode": "filter"
            },
            "magicType": {
                "show": true,
                "type": [
                    "line",
                    "bar",
                    "stack"
                ],
                "title": {
                    "line": "Linea",
                    "bar": "barra",
                    "stack": "Apilado",
                    "tiled": "\u5207\u6362\u4e3a\u5e73\u94fa"
                },
                "icon": {}
            }
        }
    }
};
        chart_117ccd5c712d45dba25e76c68f25230c.setOption(option_117ccd5c712d45dba25e76c68f25230c);
    </script>

  <script>
        var chart_9c00d692adea4cb790a223dab56fea98 = echarts.init(
            document.getElementById('9c00d692adea4cb790a223dab56fea98'), 'light', {renderer: 'canvas'});
        var option_9c00d692adea4cb790a223dab56fea98 = {
    "animation": true,
    "animationThreshold": 2000,
    "animationDuration": 1000,
    "animationEasing": "cubicOut",
    "animationDelay": 0,
    "animationDurationUpdate": 300,
    "animationEasingUpdate": "cubicOut",
    "animationDelayUpdate": 0,
    "aria": {
        "enabled": false
    },
    "series": [
        {
            "type": "bar",
            "name": ",",
            "legendHoverLink": true,
            "data": [
                3,
                16,
                4,
                11,
                9,
                4,
                7,
                19,
                9,
                4,
                7,
                7,
                0,
                6,
                4,
                18,
                5,
                19,
                16,
                19,
                3,
                12,
                7,
                12,
                18,
                11,
                9,
                5,
                15,
                21,
                24,
                11,
                3,
                13,
                6,
                19,
                0,
                4,
                10,
                5,
                20,
                17,
                7,
                33,
                9,
                4,
                20,
                3,
                8,
                8,
                7,
                38,
                10,
                0,
                17,
                8,
                12,
                12,
                5,
                17,
                21,
                11,
                19,
                10,
                23,
                12,
                19,
                8,
                20,
                12,
                12,
                5,
                4,
                17,
                4,
                8,
                17,
                28,
                13,
                16,
                59,
                13,
                12,
                28,
                9,
                17,
                12,
                12,
                21,
                19,
                64,
                22,
                35,
                7,
                11,
                14,
                14,
                21,
                10,
                27,
                45,
                15,
                16,
                17,
                23,
                16,
                13,
                12,
                21,
                16,
                8,
                19,
                4,
                19,
                10,
                13,
                12,
                10,
                4,
                11,
                13,
                1,
                12,
                10,
                8,
                3,
                13,
                5,
                20,
                9,
                24,
                3,
                13,
                17,
                14,
                2,
                16,
                14,
                15,
                9,
                28,
                14,
                25,
                10,
                10,
                6,
                6,
                22,
                7,
                15,
                18,
                15,
                13,
                14,
                16,
                12,
                9,
                15,
                10,
                8,
                0,
                10,
                11,
                14,
                2,
                24,
                11,
                14,
                6,
                23,
                15,
                10,
                2,
                5,
                3,
                4,
                13,
                26,
                19,
                32,
                28,
                24,
                0,
                16,
                14,
                15,
                26,
                20,
                11,
                20,
                2,
                4,
                11,
                14,
                19,
                23,
                38,
                15,
                17,
                11,
                27,
                15,
                18,
                13,
                10,
                6,
                22,
                8,
                14,
                4,
                24,
                18,
                15,
                11,
                25,
                10,
                3
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stack": "stack1",
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": ".",
            "legendHoverLink": true,
            "data": [
                7,
                5,
                0,
                7,
                24,
                4,
                6,
                5,
                8,
                7,
                12,
                6,
                12,
                1,
                4,
                10,
                6,
                9,
                7,
                8,
                9,
                4,
                1,
                6,
                11,
                3,
                4,
                2,
                9,
                0,
                7,
                9,
                4,
                4,
                4,
                4,
                1,
                9,
                0,
                10,
                19,
                2,
                11,
                8,
                7,
                0,
                6,
                7,
                3,
                4,
                1,
                7,
                6,
                7,
                4,
                1,
                6,
                5,
                6,
                8,
                4,
                13,
                10,
                5,
                16,
                9,
                8,
                4,
                12,
                7,
                8,
                0,
                5,
                10,
                3,
                7,
                20,
                6,
                7,
                7,
                4,
                13,
                9,
                43,
                5,
                14,
                8,
                7,
                11,
                3,
                30,
                7,
                10,
                6,
                4,
                9,
                6,
                7,
                9,
                7,
                10,
                13,
                7,
                6,
                9,
                8,
                12,
                7,
                15,
                11,
                5,
                5,
                3,
                8,
                7,
                8,
                14,
                19,
                4,
                14,
                10,
                4,
                10,
                11,
                13,
                4,
                5,
                2,
                13,
                7,
                5,
                11,
                4,
                7,
                7,
                4,
                14,
                14,
                7,
                10,
                2,
                16,
                4,
                8,
                8,
                8,
                15,
                10,
                3,
                11,
                14,
                3,
                7,
                13,
                11,
                19,
                2,
                20,
                1,
                8,
                8,
                6,
                16,
                6,
                6,
                5,
                10,
                0,
                3,
                19,
                10,
                5,
                3,
                0,
                2,
                1,
                10,
                6,
                4,
                1,
                6,
                4,
                4,
                6,
                12,
                7,
                2,
                4,
                8,
                3,
                2,
                2,
                5,
                3,
                5,
                10,
                3,
                4,
                9,
                7,
                6,
                7,
                8,
                0,
                3,
                6,
                9,
                7,
                6,
                3,
                2,
                4,
                5,
                12,
                2,
                5,
                1
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stack": "stack1",
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "?",
            "legendHoverLink": true,
            "data": [
                0,
                2,
                0,
                0,
                0,
                2,
                3,
                0,
                0,
                0,
                4,
                0,
                0,
                0,
                4,
                5,
                2,
                2,
                4,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                1,
                2,
                0,
                4,
                0,
                0,
                0,
                0,
                1,
                0,
                0,
                0,
                1,
                0,
                0,
                0,
                0,
                0,
                0,
                4,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                1,
                2,
                2,
                0,
                0,
                0,
                2,
                2,
                0,
                2,
                0,
                2,
                2,
                3,
                5,
                1,
                0,
                0,
                0,
                0,
                1,
                0,
                3,
                0,
                0,
                2,
                0,
                0,
                2,
                3,
                0,
                2,
                2,
                0,
                0,
                2,
                0,
                2,
                0,
                0,
                2,
                0,
                2,
                2,
                0,
                0,
                0,
                0,
                1,
                3,
                2,
                2,
                2,
                2,
                0,
                2,
                2,
                2,
                0,
                0,
                0,
                2,
                0,
                2,
                2,
                0,
                0,
                1,
                1,
                0,
                0,
                0,
                0,
                0,
                0,
                2,
                2,
                1,
                3,
                2,
                2,
                2,
                2,
                0,
                1,
                2,
                0,
                2,
                0,
                2,
                0,
                0,
                0,
                2,
                0,
                0,
                0,
                3,
                0,
                0,
                0,
                0,
                1,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                1,
                0,
                0,
                0,
                0,
                2,
                0,
                1,
                0,
                0,
                0,
                0,
                0,
                1,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stack": "stack1",
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "\u00bf",
            "legendHoverLink": true,
            "data": [
                0,
                2,
                0,
                0,
                0,
                2,
                2,
                0,
                0,
                0,
                4,
                0,
                0,
                0,
                1,
                6,
                2,
                2,
                4,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                1,
                2,
                0,
                4,
                0,
                0,
                0,
                0,
                1,
                0,
                0,
                0,
                1,
                0,
                0,
                0,
                0,
                0,
                0,
                4,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                1,
                2,
                2,
                0,
                0,
                0,
                2,
                2,
                0,
                2,
                0,
                2,
                2,
                3,
                5,
                0,
                0,
                0,
                0,
                0,
                1,
                0,
                3,
                0,
                0,
                2,
                0,
                0,
                2,
                3,
                0,
                2,
                2,
                0,
                0,
                2,
                0,
                2,
                0,
                0,
                2,
                0,
                2,
                2,
                0,
                0,
                0,
                0,
                1,
                3,
                2,
                2,
                2,
                2,
                0,
                2,
                2,
                2,
                0,
                0,
                0,
                2,
                0,
                2,
                2,
                0,
                0,
                1,
                1,
                0,
                0,
                0,
                0,
                0,
                0,
                2,
                2,
                1,
                3,
                2,
                1,
                2,
                2,
                0,
                1,
                2,
                0,
                2,
                0,
                2,
                0,
                0,
                0,
                2,
                0,
                0,
                0,
                3,
                0,
                0,
                0,
                0,
                1,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                2,
                0,
                1,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stack": "stack1",
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "-",
            "legendHoverLink": true,
            "data": [
                0,
                0,
                0,
                0,
                12,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                14,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                4,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                5,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                1,
                25,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                1,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                1,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                1,
                0,
                0,
                0,
                0,
                1,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stack": "stack1",
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        }
    ],
    "legend": [
        {
            "data": [
                ",",
                ".",
                "?",
                "\u00bf",
                "-"
            ],
            "selected": {},
            "show": true,
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "itemWidth": 25,
            "itemHeight": 14,
            "backgroundColor": "transparent",
            "borderColor": "#ccc",
            "borderRadius": 0,
            "pageButtonItemGap": 5,
            "pageButtonPosition": "end",
            "pageFormatter": "{current}/{total}",
            "pageIconColor": "#2f4554",
            "pageIconInactiveColor": "#aaa",
            "pageIconSize": 15,
            "animationDurationUpdate": 800,
            "selector": false,
            "selectorPosition": "auto",
            "selectorItemGap": 7,
            "selectorButtonGap": 10
        }
    ],
    "tooltip": {
        "show": true,
        "trigger": "item",
        "triggerOn": "mousemove|click",
        "axisPointer": {
            "type": "line"
        },
        "showContent": true,
        "alwaysShowContent": false,
        "showDelay": 0,
        "hideDelay": 100,
        "enterable": false,
        "confine": false,
        "appendToBody": false,
        "transitionDuration": 0.4,
        "textStyle": {
            "fontSize": 14
        },
        "borderWidth": 0,
        "padding": 5,
        "order": "seriesAsc"
    },
    "xAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "axisTick": {
                "show": true,
                "alignWithLabel": true,
                "inside": false
            },
            "axisLabel": {
                "show": false,
                "rotate": -45,
                "margin": 8,
                "interval": 0
            },
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            },
            "data": [
                "0",
                "1",
                "2",
                "3",
                "4",
                "5",
                "6",
                "7",
                "8",
                "9",
                "10",
                "11",
                "12",
                "13",
                "14",
                "15",
                "16",
                "17",
                "18",
                "19",
                "20",
                "21",
                "22",
                "23",
                "24",
                "25",
                "26",
                "27",
                "28",
                "29",
                "30",
                "31",
                "32",
                "33",
                "34",
                "35",
                "36",
                "37",
                "38",
                "39",
                "40",
                "41",
                "42",
                "43",
                "44",
                "45",
                "46",
                "47",
                "48",
                "49",
                "50",
                "51",
                "52",
                "53",
                "54",
                "55",
                "56",
                "57",
                "58",
                "59",
                "60",
                "61",
                "62",
                "63",
                "64",
                "65",
                "66",
                "67",
                "68",
                "69",
                "70",
                "71",
                "72",
                "73",
                "74",
                "75",
                "76",
                "77",
                "78",
                "79",
                "80",
                "81",
                "82",
                "83",
                "84",
                "85",
                "86",
                "87",
                "88",
                "89",
                "90",
                "91",
                "92",
                "93",
                "94",
                "95",
                "96",
                "97",
                "98",
                "99",
                "100",
                "101",
                "102",
                "103",
                "104",
                "105",
                "106",
                "107",
                "108",
                "109",
                "110",
                "111",
                "112",
                "113",
                "114",
                "115",
                "116",
                "117",
                "118",
                "119",
                "120",
                "121",
                "122",
                "123",
                "124",
                "125",
                "126",
                "127",
                "128",
                "129",
                "130",
                "131",
                "132",
                "133",
                "134",
                "135",
                "136",
                "137",
                "138",
                "139",
                "140",
                "141",
                "142",
                "143",
                "144",
                "145",
                "146",
                "147",
                "148",
                "149",
                "150",
                "151",
                "152",
                "153",
                "154",
                "155",
                "156",
                "157",
                "158",
                "159",
                "160",
                "161",
                "162",
                "163",
                "164",
                "165",
                "166",
                "167",
                "168",
                "169",
                "170",
                "171",
                "172",
                "173",
                "174",
                "175",
                "176",
                "177",
                "178",
                "179",
                "180",
                "181",
                "182",
                "183",
                "184",
                "185",
                "186",
                "187",
                "188",
                "189",
                "190",
                "191",
                "192",
                "193",
                "194",
                "195",
                "196",
                "197",
                "198",
                "199",
                "200",
                "201",
                "202",
                "203",
                "204",
                "205",
                "206",
                "207",
                "208",
                "209",
                "210",
                "211",
                "212",
                "213",
                "214",
                "215",
                "216"
            ]
        }
    ],
    "yAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            }
        }
    ],
    "title": [
        {
            "show": true,
            "text": "Frecuencia de puntuaciones Ronda 2",
            "target": "blank",
            "subtext": "Por documento y ronda de recolecci\u00f3n",
            "subtarget": "blank",
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "textAlign": "auto",
            "textVerticalAlign": "auto",
            "triggerEvent": false
        }
    ],
    "toolbox": {
        "show": true,
        "orient": "horizontal",
        "itemSize": 15,
        "itemGap": 10,
        "left": "80%",
        "top": "0%",
        "feature": {
            "saveAsImage": {
                "type": "png",
                "backgroundColor": "auto",
                "connectedBackgroundColor": "#fff",
                "show": true,
                "title": "Bajar imagen",
                "pixelRatio": 1
            },
            "restore": {
                "show": true,
                "title": "Restaurar"
            },
            "dataView": {
                "show": true,
                "title": "Ver datos",
                "readOnly": false,
                "lang": [
                    "Ver datos",
                    "Cerrar",
                    "Actualizar"
                ],
                "backgroundColor": "#fff",
                "textareaColor": "#fff",
                "textareaBorderColor": "#333",
                "textColor": "#000",
                "buttonColor": "#c23531",
                "buttonTextColor": "#fff"
            },
            "dataZoom": {
                "show": true,
                "title": {
                    "zoom": "Acercarse",
                    "back": "Alejarse"
                },
                "icon": {},
                "filterMode": "filter"
            },
            "magicType": {
                "show": true,
                "type": [
                    "line",
                    "bar"
                ],
                "title": {
                    "line": "Linea",
                    "bar": "barra",
                    "stack": "\u5207\u6362\u4e3a\u5806\u53e0",
                    "tiled": "\u5207\u6362\u4e3a\u5e73\u94fa"
                },
                "icon": {}
            }
        }
    }
};
        chart_9c00d692adea4cb790a223dab56fea98.setOption(option_9c00d692adea4cb790a223dab56fea98);
    </script>

<script>
        var chart_1bc29c36953840acb4d1c7685a0fa024 = echarts.init(
            document.getElementById('1bc29c36953840acb4d1c7685a0fa024'), 'light', {renderer: 'canvas'});
        var option_1bc29c36953840acb4d1c7685a0fa024 = {
    "animation": true,
    "animationThreshold": 2000,
    "animationDuration": 1000,
    "animationEasing": "cubicOut",
    "animationDelay": 0,
    "animationDurationUpdate": 300,
    "animationEasingUpdate": "cubicOut",
    "animationDelayUpdate": 0,
    "aria": {
        "enabled": false
    },
    "series": [
        {
            "type": "bar",
            "name": ",",
            "legendHoverLink": true,
            "data": [
                14,
                11,
                2,
                8,
                15,
                48,
                5,
                34,
                7,
                14,
                22,
                16,
                12,
                11,
                22,
                12,
                24,
                6,
                26,
                34,
                15,
                10,
                22,
                17,
                30,
                13,
                8,
                45,
                21,
                8,
                63,
                7,
                13,
                15,
                52,
                17,
                20,
                14,
                22,
                18,
                18,
                2,
                19,
                21,
                8,
                22,
                23,
                20,
                33,
                9,
                13,
                0,
                38,
                16,
                12,
                4,
                33,
                14,
                13,
                13,
                0,
                0,
                16,
                38,
                38,
                38,
                16,
                11,
                16,
                30,
                47,
                47,
                5,
                13,
                13,
                10,
                6,
                5,
                19,
                3,
                9,
                3,
                24,
                19,
                10,
                43,
                12,
                8,
                3,
                10,
                10,
                28,
                8,
                7,
                21,
                8,
                21,
                22,
                16,
                13,
                9,
                12,
                8
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stack": "stack0",
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": ".",
            "legendHoverLink": true,
            "data": [
                8,
                6,
                6,
                8,
                5,
                34,
                2,
                18,
                9,
                3,
                7,
                14,
                2,
                7,
                3,
                2,
                7,
                4,
                15,
                10,
                10,
                4,
                10,
                6,
                10,
                5,
                12,
                7,
                8,
                12,
                54,
                6,
                7,
                9,
                33,
                9,
                5,
                10,
                7,
                11,
                7,
                1,
                11,
                14,
                6,
                0,
                5,
                18,
                8,
                9,
                7,
                5,
                5,
                4,
                8,
                5,
                8,
                6,
                11,
                8,
                7,
                54,
                13,
                21,
                22,
                21,
                6,
                6,
                8,
                9,
                21,
                15,
                8,
                4,
                12,
                6,
                0,
                9,
                11,
                3,
                8,
                0,
                16,
                10,
                8,
                41,
                4,
                10,
                5,
                8,
                1,
                5,
                6,
                7,
                14,
                4,
                12,
                19,
                16,
                1,
                8,
                13,
                13
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stack": "stack0",
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "?",
            "legendHoverLink": true,
            "data": [
                0,
                0,
                0,
                2,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                7,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                5,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                2,
                0,
                0,
                0,
                2,
                0,
                0,
                2,
                0,
                2,
                2,
                0,
                2,
                0,
                0,
                0,
                2,
                0,
                2,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                1,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                2,
                0,
                0,
                0,
                0,
                0,
                1,
                0,
                2,
                0,
                2,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stack": "stack0",
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "\u00bf",
            "legendHoverLink": true,
            "data": [
                0,
                0,
                0,
                2,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                7,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                5,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                2,
                0,
                0,
                0,
                2,
                0,
                0,
                2,
                0,
                2,
                2,
                0,
                2,
                0,
                0,
                0,
                2,
                0,
                2,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                1,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                2,
                0,
                0,
                0,
                0,
                0,
                1,
                0,
                2,
                0,
                2,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stack": "stack0",
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "-",
            "legendHoverLink": true,
            "data": [
                0,
                0,
                0,
                4,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                82,
                0,
                0,
                0,
                2,
                0,
                0,
                0,
                0,
                0,
                1,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                1,
                0,
                3,
                3,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                0,
                4
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stack": "stack0",
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        }
    ],
    "legend": [
        {
            "data": [
                ",",
                ".",
                "?",
                "\u00bf",
                "-"
            ],
            "selected": {},
            "show": true,
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "itemWidth": 25,
            "itemHeight": 14,
            "backgroundColor": "transparent",
            "borderColor": "#ccc",
            "borderRadius": 0,
            "pageButtonItemGap": 5,
            "pageButtonPosition": "end",
            "pageFormatter": "{current}/{total}",
            "pageIconColor": "#2f4554",
            "pageIconInactiveColor": "#aaa",
            "pageIconSize": 15,
            "animationDurationUpdate": 800,
            "selector": false,
            "selectorPosition": "auto",
            "selectorItemGap": 7,
            "selectorButtonGap": 10
        }
    ],
    "tooltip": {
        "show": true,
        "trigger": "item",
        "triggerOn": "mousemove|click",
        "axisPointer": {
            "type": "line"
        },
        "showContent": true,
        "alwaysShowContent": false,
        "showDelay": 0,
        "hideDelay": 100,
        "enterable": false,
        "confine": false,
        "appendToBody": false,
        "transitionDuration": 0.4,
        "textStyle": {
            "fontSize": 14
        },
        "borderWidth": 0,
        "padding": 5,
        "order": "seriesAsc"
    },
    "xAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "axisTick": {
                "show": true,
                "alignWithLabel": true,
                "inside": false
            },
            "axisLabel": {
                "show": false,
                "rotate": -45,
                "margin": 8,
                "interval": 0
            },
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            },
            "data": [
                "1",
                "2",
                "3",
                "4",
                "5",
                "6",
                "7",
                "8",
                "9",
                "10",
                "11",
                "12",
                "13",
                "14",
                "15",
                "16",
                "17",
                "18",
                "19",
                "20",
                "21",
                "22",
                "23",
                "24",
                "25",
                "26",
                "27",
                "28",
                "29",
                "30",
                "31",
                "32",
                "33",
                "34",
                "35",
                "36",
                "37",
                "38",
                "39",
                "40",
                "41",
                "42",
                "43",
                "44",
                "45",
                "46",
                "47",
                "48",
                "49",
                "50",
                "51",
                "52",
                "53",
                "54",
                "55",
                "56",
                "57",
                "58",
                "59",
                "60",
                "61",
                "62",
                "63",
                "64",
                "65",
                "66",
                "67",
                "68",
                "69",
                "70",
                "71",
                "72",
                "73",
                "74",
                "75",
                "76",
                "77",
                "78",
                "79",
                "80",
                "81",
                "82",
                "83",
                "84",
                "85",
                "86",
                "87",
                "88",
                "89",
                "90",
                "91",
                "92",
                "93",
                "94",
                "95",
                "96",
                "97",
                "98",
                "99",
                "100",
                "101",
                "102",
                "103"
            ]
        }
    ],
    "yAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            }
        }
    ],
    "title": [
        {
            "show": true,
            "text": "Frecuencia de puntuaciones Ronda 1",
            "target": "blank",
            "subtext": "Por documento y ronda de recolecci\u00f3n",
            "subtarget": "blank",
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "textAlign": "auto",
            "textVerticalAlign": "auto",
            "triggerEvent": false
        }
    ],
    "toolbox": {
        "show": true,
        "orient": "horizontal",
        "itemSize": 15,
        "itemGap": 10,
        "left": "80%",
        "top": "0%",
        "feature": {
            "saveAsImage": {
                "type": "png",
                "backgroundColor": "auto",
                "connectedBackgroundColor": "#fff",
                "show": true,
                "title": "Bajar imagen",
                "pixelRatio": 1
            },
            "restore": {
                "show": true,
                "title": "Restaurar"
            },
            "dataView": {
                "show": true,
                "title": "Ver datos",
                "readOnly": false,
                "lang": [
                    "Ver datos",
                    "Cerrar",
                    "Actualizar"
                ],
                "backgroundColor": "#fff",
                "textareaColor": "#fff",
                "textareaBorderColor": "#333",
                "textColor": "#000",
                "buttonColor": "#c23531",
                "buttonTextColor": "#fff"
            },
            "dataZoom": {
                "show": true,
                "title": {
                    "zoom": "Acercarse",
                    "back": "Alejarse"
                },
                "icon": {},
                "filterMode": "filter"
            },
            "magicType": {
                "show": true,
                "type": [
                    "line",
                    "bar"
                ],
                "title": {
                    "line": "Linea",
                    "bar": "barra",
                    "stack": "\u5207\u6362\u4e3a\u5806\u53e0",
                    "tiled": "\u5207\u6362\u4e3a\u5e73\u94fa"
                },
                "icon": {}
            }
        }
    }
};
        chart_1bc29c36953840acb4d1c7685a0fa024.setOption(option_1bc29c36953840acb4d1c7685a0fa024);
    </script>

<script>
        var chart_df06ba1e45f040f7a7ce0fdb19f311ba = echarts.init(
            document.getElementById('df06ba1e45f040f7a7ce0fdb19f311ba'), 'light', {renderer: 'canvas'});
        var option_df06ba1e45f040f7a7ce0fdb19f311ba = {
    "animation": true,
    "animationThreshold": 2000,
    "animationDuration": 1000,
    "animationEasing": "cubicOut",
    "animationDelay": 0,
    "animationDurationUpdate": 300,
    "animationEasingUpdate": "cubicOut",
    "animationDelayUpdate": 0,
    "aria": {
        "enabled": false
    },
    "series": [
        {
            "type": "bar",
            "name": "Ronda 2",
            "legendHoverLink": true,
            "data": [
                2969,
                1583,
                150,
                107,
                143,
                65,
                118,
                118,
                47,
                48,
                32,
                52,
                34,
                26,
                4,
                18,
                14,
                11,
                8,
                10,
                10,
                6,
                6,
                8,
                6,
                0,
                0,
                2,
                2,
                2,
                2,
                2,
                2,
                0,
                0,
                2,
                0,
                0,
                0,
                1,
                1,
                1,
                1,
                1,
                1,
                1
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        }
    ],
    "legend": [
        {
            "data": [
                "Ronda 2"
            ],
            "selected": {},
            "show": true,
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "itemWidth": 25,
            "itemHeight": 14,
            "backgroundColor": "transparent",
            "borderColor": "#ccc",
            "borderRadius": 0,
            "pageButtonItemGap": 5,
            "pageButtonPosition": "end",
            "pageFormatter": "{current}/{total}",
            "pageIconColor": "#2f4554",
            "pageIconInactiveColor": "#aaa",
            "pageIconSize": 15,
            "animationDurationUpdate": 800,
            "selector": false,
            "selectorPosition": "auto",
            "selectorItemGap": 7,
            "selectorButtonGap": 10
        }
    ],
    "tooltip": {
        "show": true,
        "trigger": "item",
        "triggerOn": "mousemove|click",
        "axisPointer": {
            "type": "line"
        },
        "showContent": true,
        "alwaysShowContent": false,
        "showDelay": 0,
        "hideDelay": 100,
        "enterable": false,
        "confine": false,
        "appendToBody": false,
        "transitionDuration": 0.4,
        "textStyle": {
            "fontSize": 14
        },
        "borderWidth": 0,
        "padding": 5,
        "order": "seriesAsc"
    },
    "xAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "axisTick": {
                "show": true,
                "alignWithLabel": true,
                "inside": false
            },
            "axisLabel": {
                "show": true,
                "rotate": -45,
                "margin": 8,
                "interval": 0
            },
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            },
            "data": [
                ",",
                ".",
                "?",
                ":",
                "\u00bf",
                "-",
                "(",
                ")",
                "\u201d",
                "\u201c",
                "/",
                "\"",
                ";",
                "\u2022",
                "%",
                "*",
                "\u2026",
                "\u2019",
                "=",
                "\u2018",
                "\u00b4",
                "[",
                "]",
                "\uf0d8",
                "'",
                "\u00a1",
                "!",
                "@",
                "#",
                "\u00ab",
                "\u00bb",
                "|",
                "\u200b",
                "\u2014",
                "\u00a8",
                "\ud83d\ude01",
                "\u2013",
                "~",
                "\ud83d\udc65",
                "\ud83d\udcaf",
                "\ud83d\udcf1",
                "\\",
                "\ud83d\ude0a",
                "&",
                "\ud83d\ude3a",
                "+"
            ]
        }
    ],
    "yAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            }
        }
    ],
    "title": [
        {
            "show": true,
            "text": "Frecuencia de puntuaciones Ronda 2",
            "target": "blank",
            "subtext": "Por ronda de recolecci\u00f3n",
            "subtarget": "blank",
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "textAlign": "auto",
            "textVerticalAlign": "auto",
            "triggerEvent": false
        }
    ],
    "toolbox": {
        "show": true,
        "orient": "horizontal",
        "itemSize": 15,
        "itemGap": 10,
        "left": "80%",
        "top": "0%",
        "feature": {
            "saveAsImage": {
                "type": "png",
                "backgroundColor": "auto",
                "connectedBackgroundColor": "#fff",
                "show": true,
                "title": "Bajar imagen",
                "pixelRatio": 1
            },
            "restore": {
                "show": true,
                "title": "Restaurar"
            },
            "dataView": {
                "show": true,
                "title": "Ver datos",
                "readOnly": false,
                "lang": [
                    "Ver datos",
                    "Cerrar",
                    "Actualizar"
                ],
                "backgroundColor": "#fff",
                "textareaColor": "#fff",
                "textareaBorderColor": "#333",
                "textColor": "#000",
                "buttonColor": "#c23531",
                "buttonTextColor": "#fff"
            },
            "dataZoom": {
                "show": true,
                "title": {
                    "zoom": "Acercarse",
                    "back": "Alejarse"
                },
                "icon": {},
                "filterMode": "filter"
            },
            "magicType": {
                "show": true,
                "type": [
                    "line",
                    "bar"
                ],
                "title": {
                    "line": "Linea",
                    "bar": "barra",
                    "stack": "\u5207\u6362\u4e3a\u5806\u53e0",
                    "tiled": "\u5207\u6362\u4e3a\u5e73\u94fa"
                },
                "icon": {}
            }
        }
    }
};
        chart_df06ba1e45f040f7a7ce0fdb19f311ba.setOption(option_df06ba1e45f040f7a7ce0fdb19f311ba);
    </script>

  <script>
        var chart_7e48ccd9184041c5b7fb2af9b1130db6 = echarts.init(
            document.getElementById('7e48ccd9184041c5b7fb2af9b1130db6'), 'light', {renderer: 'canvas'});
        var option_7e48ccd9184041c5b7fb2af9b1130db6 = {
    "animation": true,
    "animationThreshold": 2000,
    "animationDuration": 1000,
    "animationEasing": "cubicOut",
    "animationDelay": 0,
    "animationDurationUpdate": 300,
    "animationEasingUpdate": "cubicOut",
    "animationDelayUpdate": 0,
    "aria": {
        "enabled": false
    },
    "series": [
        {
            "type": "bar",
            "name": "Ronda 2",
            "legendHoverLink": true,
            "data": [
                1799,
                1036,
                38,
                78,
                38,
                100,
                44,
                44,
                48,
                46,
                59,
                16,
                30,
                10,
                21,
                0,
                2,
                0,
                2,
                0,
                0,
                3,
                3,
                0,
                0,
                4,
                4,
                2,
                1,
                1,
                1,
                1,
                1,
                2,
                2,
                0,
                1,
                1,
                1,
                0,
                0,
                0,
                0,
                0,
                0,
                0
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": false,
                "margin": 8
            }
        }
    ],
    "legend": [
        {
            "data": [
                "Ronda 2"
            ],
            "selected": {},
            "show": true,
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "itemWidth": 25,
            "itemHeight": 14,
            "backgroundColor": "transparent",
            "borderColor": "#ccc",
            "borderRadius": 0,
            "pageButtonItemGap": 5,
            "pageButtonPosition": "end",
            "pageFormatter": "{current}/{total}",
            "pageIconColor": "#2f4554",
            "pageIconInactiveColor": "#aaa",
            "pageIconSize": 15,
            "animationDurationUpdate": 800,
            "selector": false,
            "selectorPosition": "auto",
            "selectorItemGap": 7,
            "selectorButtonGap": 10
        }
    ],
    "tooltip": {
        "show": true,
        "trigger": "item",
        "triggerOn": "mousemove|click",
        "axisPointer": {
            "type": "line"
        },
        "showContent": true,
        "alwaysShowContent": false,
        "showDelay": 0,
        "hideDelay": 100,
        "enterable": false,
        "confine": false,
        "appendToBody": false,
        "transitionDuration": 0.4,
        "textStyle": {
            "fontSize": 14
        },
        "borderWidth": 0,
        "padding": 5,
        "order": "seriesAsc"
    },
    "xAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "axisTick": {
                "show": true,
                "alignWithLabel": true,
                "inside": false
            },
            "axisLabel": {
                "show": true,
                "rotate": -45,
                "margin": 8,
                "interval": 0
            },
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            },
            "data": [
                ",",
                ".",
                "?",
                ":",
                "\u00bf",
                "-",
                "(",
                ")",
                "\u201d",
                "\u201c",
                "/",
                "\"",
                ";",
                "\u2022",
                "%",
                "*",
                "\u2026",
                "\u2019",
                "=",
                "\u2018",
                "\u00b4",
                "[",
                "]",
                "\uf0d8",
                "'",
                "\u00a1",
                "!",
                "@",
                "#",
                "\u00ab",
                "\u00bb",
                "|",
                "\u200b",
                "\u2014",
                "\u00a8",
                "\ud83d\ude01",
                "\u2013",
                "~",
                "\ud83d\udc65",
                "\ud83d\udcaf",
                "\ud83d\udcf1",
                "\\",
                "\ud83d\ude0a",
                "&",
                "\ud83d\ude3a",
                "+"
            ]
        }
    ],
    "yAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            }
        }
    ],
    "title": [
        {
            "show": true,
            "text": "Frecuencia de puntuaciones Ronda 1",
            "target": "blank",
            "subtext": "Por ronda de recolecci\u00f3n",
            "subtarget": "blank",
            "top": "0%",
            "padding": 5,
            "itemGap": 10,
            "textAlign": "auto",
            "textVerticalAlign": "auto",
            "triggerEvent": false
        }
    ],
    "toolbox": {
        "show": true,
        "orient": "horizontal",
        "itemSize": 15,
        "itemGap": 10,
        "left": "80%",
        "top": "0%",
        "feature": {
            "saveAsImage": {
                "type": "png",
                "backgroundColor": "auto",
                "connectedBackgroundColor": "#fff",
                "show": true,
                "title": "Bajar imagen",
                "pixelRatio": 1
            },
            "restore": {
                "show": true,
                "title": "Restaurar"
            },
            "dataView": {
                "show": true,
                "title": "Ver datos",
                "readOnly": false,
                "lang": [
                    "Ver datos",
                    "Cerrar",
                    "Actualizar"
                ],
                "backgroundColor": "#fff",
                "textareaColor": "#fff",
                "textareaBorderColor": "#333",
                "textColor": "#000",
                "buttonColor": "#c23531",
                "buttonTextColor": "#fff"
            },
            "dataZoom": {
                "show": true,
                "title": {
                    "zoom": "Acercarse",
                    "back": "Alejarse"
                },
                "icon": {},
                "filterMode": "filter"
            },
            "magicType": {
                "show": true,
                "type": [
                    "line",
                    "bar"
                ],
                "title": {
                    "line": "Linea",
                    "bar": "barra",
                    "stack": "\u5207\u6362\u4e3a\u5806\u53e0",
                    "tiled": "\u5207\u6362\u4e3a\u5e73\u94fa"
                },
                "icon": {}
            }
        }
    }
};
        chart_7e48ccd9184041c5b7fb2af9b1130db6.setOption(option_7e48ccd9184041c5b7fb2af9b1130db6);
    </script>

  <script>
        var chart_be8e4af1258243389be9c8adc7f13a26 = echarts.init(
            document.getElementById('be8e4af1258243389be9c8adc7f13a26'), 'white', {renderer: 'canvas'});
        var option_be8e4af1258243389be9c8adc7f13a26 = {
    "animation": true,
    "animationThreshold": 2000,
    "animationDuration": 1000,
    "animationEasing": "cubicOut",
    "animationDelay": 0,
    "animationDurationUpdate": 300,
    "animationEasingUpdate": "cubicOut",
    "animationDelayUpdate": 0,
    "aria": {
        "enabled": false
    },
    "color": [
        "#5470c6",
        "#91cc75",
        "#fac858",
        "#ee6666",
        "#73c0de",
        "#3ba272",
        "#fc8452",
        "#9a60b4",
        "#ea7ccc"
    ],
    "series": [
        {
            "type": "boxplot",
            "name": "1a. ronda",
            "legendHoverLink": true,
            "hoverAnimation": true,
            "boxWidth": [
                7,
                50
            ],
            "selectedMode": false,
            "data": [
                [
                    158,
                    304,
                    351,
                    471,
                    1303
                ],
                [
                    78,
                    294.0,
                    318,
                    361.5,
                    1356
                ]
            ],
            "label": {
                "show": true,
                "margin": 8
            },
            "markPoint": {
                "label": {
                    "show": true,
                    "position": "inside",
                    "color": "#fff",
                    "margin": 8
                }
            },
            "markLine": {
                "silent": false,
                "precision": 2,
                "label": {
                    "show": true,
                    "margin": 8
                }
            },
            "zlevel": 0,
            "z": 2
        }
    ],
    "legend": [
        {
            "data": [
                "1a. ronda"
            ],
            "selected": {},
            "show": false,
            "padding": 5,
            "itemGap": 10,
            "itemWidth": 25,
            "itemHeight": 14,
            "backgroundColor": "transparent",
            "borderColor": "#ccc",
            "borderRadius": 0,
            "pageButtonItemGap": 5,
            "pageButtonPosition": "end",
            "pageFormatter": "{current}/{total}",
            "pageIconColor": "#2f4554",
            "pageIconInactiveColor": "#aaa",
            "pageIconSize": 15,
            "animationDurationUpdate": 800,
            "selector": false,
            "selectorPosition": "auto",
            "selectorItemGap": 7,
            "selectorButtonGap": 10
        }
    ],
    "tooltip": {
        "show": true,
        "trigger": "item",
        "triggerOn": "mousemove|click",
        "axisPointer": {
            "type": "line"
        },
        "showContent": true,
        "alwaysShowContent": false,
        "showDelay": 0,
        "hideDelay": 100,
        "enterable": false,
        "confine": false,
        "appendToBody": false,
        "transitionDuration": 0.4,
        "textStyle": {
            "fontSize": 14
        },
        "borderWidth": 0,
        "padding": 5,
        "order": "seriesAsc"
    },
    "xAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            },
            "data": [
                "1a. ronda",
                "2a. ronda"
            ]
        }
    ],
    "yAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            }
        }
    ],
    "title": [
        {
            "show": true,
            "text": "Longitudes en 'tokens' los textos",
            "target": "blank",
            "subtext": "Por ronda de recolecci\u00f3n",
            "subtarget": "blank",
            "padding": 5,
            "itemGap": 10,
            "textAlign": "auto",
            "textVerticalAlign": "auto",
            "triggerEvent": false
        }
    ],
    "toolbox": {
        "show": true,
        "orient": "horizontal",
        "itemSize": 15,
        "itemGap": 10,
        "left": "80%",
        "top": "0%",
        "feature": {
            "saveAsImage": {
                "type": "png",
                "backgroundColor": "auto",
                "connectedBackgroundColor": "#fff",
                "show": true,
                "title": "Bajar imagen",
                "pixelRatio": 1
            },
            "restore": {
                "show": true,
                "title": "Restaurar"
            },
            "dataView": {
                "show": true,
                "title": "Ver datos",
                "readOnly": false,
                "lang": [
                    "Ver datos",
                    "Cerrar",
                    "Actualizar"
                ],
                "backgroundColor": "#fff",
                "textareaColor": "#fff",
                "textareaBorderColor": "#333",
                "textColor": "#000",
                "buttonColor": "#c23531",
                "buttonTextColor": "#fff"
            },
            "dataZoom": {
                "show": true,
                "title": {
                    "zoom": "Acercarse",
                    "back": "Alejarse"
                },
                "icon": {},
                "filterMode": "filter"
            },
            "magicType": {
                "show": true,
                "type": [],
                "title": {
                    "line": "Linea",
                    "bar": "barra",
                    "stack": "\u5207\u6362\u4e3a\u5806\u53e0",
                    "tiled": "\u5207\u6362\u4e3a\u5e73\u94fa"
                },
                "icon": {}
            }
        }
    }
};
        chart_be8e4af1258243389be9c8adc7f13a26.setOption(option_be8e4af1258243389be9c8adc7f13a26);
    </script>

<script>
        var chart_47b6088092b145edab3287be89011590 = echarts.init(
            document.getElementById('47b6088092b145edab3287be89011590'), 'white', {renderer: 'canvas'});
        var option_47b6088092b145edab3287be89011590 = {
    "animation": true,
    "animationThreshold": 2000,
    "animationDuration": 1000,
    "animationEasing": "cubicOut",
    "animationDelay": 0,
    "animationDurationUpdate": 300,
    "animationEasingUpdate": "cubicOut",
    "animationDelayUpdate": 0,
    "aria": {
        "enabled": false
    },
    "color": [
        "#5470c6",
        "#91cc75",
        "#fac858",
        "#ee6666",
        "#73c0de",
        "#3ba272",
        "#fc8452",
        "#9a60b4",
        "#ea7ccc"
    ],
    "series": [
        {
            "type": "boxplot",
            "name": "1a. ronda",
            "legendHoverLink": true,
            "hoverAnimation": true,
            "boxWidth": [
                7,
                50
            ],
            "selectedMode": false,
            "data": [
                [
                    910,
                    1575,
                    1866,
                    2423,
                    6983
                ],
                [
                    411,
                    1577.0,
                    1722,
                    1950.5,
                    7218
                ]
            ],
            "label": {
                "show": true,
                "margin": 8
            },
            "markPoint": {
                "label": {
                    "show": true,
                    "position": "inside",
                    "color": "#fff",
                    "margin": 8
                }
            },
            "markLine": {
                "silent": false,
                "precision": 2,
                "label": {
                    "show": true,
                    "margin": 8
                }
            },
            "zlevel": 0,
            "z": 2
        }
    ],
    "legend": [
        {
            "data": [
                "1a. ronda"
            ],
            "selected": {},
            "show": false,
            "padding": 5,
            "itemGap": 10,
            "itemWidth": 25,
            "itemHeight": 14,
            "backgroundColor": "transparent",
            "borderColor": "#ccc",
            "borderRadius": 0,
            "pageButtonItemGap": 5,
            "pageButtonPosition": "end",
            "pageFormatter": "{current}/{total}",
            "pageIconColor": "#2f4554",
            "pageIconInactiveColor": "#aaa",
            "pageIconSize": 15,
            "animationDurationUpdate": 800,
            "selector": false,
            "selectorPosition": "auto",
            "selectorItemGap": 7,
            "selectorButtonGap": 10
        }
    ],
    "tooltip": {
        "show": true,
        "trigger": "item",
        "triggerOn": "mousemove|click",
        "axisPointer": {
            "type": "line"
        },
        "showContent": true,
        "alwaysShowContent": false,
        "showDelay": 0,
        "hideDelay": 100,
        "enterable": false,
        "confine": false,
        "appendToBody": false,
        "transitionDuration": 0.4,
        "textStyle": {
            "fontSize": 14
        },
        "borderWidth": 0,
        "padding": 5,
        "order": "seriesAsc"
    },
    "xAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            },
            "data": [
                "1a. ronda",
                "2a. ronda"
            ]
        }
    ],
    "yAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            }
        }
    ],
    "title": [
        {
            "show": true,
            "text": "Longitudes en caractere\u015b los textos",
            "target": "blank",
            "subtext": "Por ronda de recolecci\u00f3n",
            "subtarget": "blank",
            "padding": 5,
            "itemGap": 10,
            "textAlign": "auto",
            "textVerticalAlign": "auto",
            "triggerEvent": false
        }
    ],
    "toolbox": {
        "show": true,
        "orient": "horizontal",
        "itemSize": 15,
        "itemGap": 10,
        "left": "80%",
        "top": "0%",
        "feature": {
            "saveAsImage": {
                "type": "png",
                "backgroundColor": "auto",
                "connectedBackgroundColor": "#fff",
                "show": true,
                "title": "Bajar imagen",
                "pixelRatio": 1
            },
            "restore": {
                "show": true,
                "title": "Restaurar"
            },
            "dataView": {
                "show": true,
                "title": "Ver datos",
                "readOnly": false,
                "lang": [
                    "Ver datos",
                    "Cerrar",
                    "Actualizar"
                ],
                "backgroundColor": "#fff",
                "textareaColor": "#fff",
                "textareaBorderColor": "#333",
                "textColor": "#000",
                "buttonColor": "#c23531",
                "buttonTextColor": "#fff"
            },
            "dataZoom": {
                "show": true,
                "title": {
                    "zoom": "Acercarse",
                    "back": "Alejarse"
                },
                "icon": {},
                "filterMode": "filter"
            },
            "magicType": {
                "show": true,
                "type": [],
                "title": {
                    "line": "Linea",
                    "bar": "barra",
                    "stack": "\u5207\u6362\u4e3a\u5806\u53e0",
                    "tiled": "\u5207\u6362\u4e3a\u5e73\u94fa"
                },
                "icon": {}
            }
        }
    }
};
        chart_47b6088092b145edab3287be89011590.setOption(option_47b6088092b145edab3287be89011590);
</script>



  <script>
        var chart_9a4e357a6d9a4f84a0a2ed6eb8cabb25 = echarts.init(
            document.getElementById('9a4e357a6d9a4f84a0a2ed6eb8cabb25'), 'light', {renderer: 'canvas'});
        var option_9a4e357a6d9a4f84a0a2ed6eb8cabb25 = {
    "animation": true,
    "animationThreshold": 2000,
    "animationDuration": 1000,
    "animationEasing": "cubicOut",
    "animationDelay": 0,
    "animationDurationUpdate": 300,
    "animationEasingUpdate": "cubicOut",
    "animationDelayUpdate": 0,
    "aria": {
        "enabled": false
    },
    "series": [
        {
            "type": "bar",
            "name": "1a. ronda",
            "legendHoverLink": true,
            "data": [
                1796,
                921,
                14,
                14,
                170,
                141,
                126,
                167,
                0,
                189,
                2,
                83,
                200,
                37,
                62,
                190,
                101,
                56,
                69,
                68
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stack": "stack1",
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": true,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "2a. ronda",
            "legendHoverLink": true,
            "data": [
                2962,
                1442,
                756,
                716,
                482,
                345,
                338,
                263,
                421,
                183,
                342,
                233,
                104,
                259,
                204,
                45,
                133,
                173,
                136,
                135
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stack": "stack2",
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": true,
                "margin": 8
            }
        }
    ],
    "legend": [
        {
            "data": [
                "1a. ronda",
                "2a. ronda"
            ],
            "selected": {},
            "show": true,
            "padding": 5,
            "itemGap": 10,
            "itemWidth": 25,
            "itemHeight": 14,
            "backgroundColor": "transparent",
            "borderColor": "#ccc",
            "borderRadius": 0,
            "pageButtonItemGap": 5,
            "pageButtonPosition": "end",
            "pageFormatter": "{current}/{total}",
            "pageIconColor": "#2f4554",
            "pageIconInactiveColor": "#aaa",
            "pageIconSize": 15,
            "animationDurationUpdate": 800,
            "selector": false,
            "selectorPosition": "auto",
            "selectorItemGap": 7,
            "selectorButtonGap": 10
        }
    ],
    "tooltip": {
        "show": true,
        "trigger": "item",
        "triggerOn": "mousemove|click",
        "axisPointer": {
            "type": "line"
        },
        "showContent": true,
        "alwaysShowContent": false,
        "showDelay": 0,
        "hideDelay": 100,
        "enterable": false,
        "confine": false,
        "appendToBody": false,
        "transitionDuration": 0.4,
        "textStyle": {
            "fontSize": 14
        },
        "borderWidth": 0,
        "padding": 5,
        "order": "seriesAsc"
    },
    "xAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "axisTick": {
                "show": true,
                "alignWithLabel": true,
                "inside": false
            },
            "axisLabel": {
                "show": true,
                "rotate": -45,
                "margin": 8,
                "interval": 0
            },
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "boundaryGap": false,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            },
            "data": [
                ",",
                ".",
                "inteligencia",
                "artificial",
                "puede",
                "ser",
                "personas",
                "si",
                "ia",
                "caso",
                "uso",
                "hacer",
                "violencia",
                "cosas",
                "pueden",
                "acoso",
                "persona",
                "mal",
                "opini\u00f3n",
                "tipo"
            ]
        }
    ],
    "yAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            }
        }
    ],
    "title": [
        {
            "show": true,
            "text": "Cuentas de palabras",
            "target": "blank",
            "subtext": "Por ronda de recolecci\u00f3n",
            "subtarget": "blank",
            "padding": 5,
            "itemGap": 10,
            "textAlign": "auto",
            "textVerticalAlign": "auto",
            "triggerEvent": false
        }
    ],
    "toolbox": {
        "show": true,
        "orient": "horizontal",
        "itemSize": 15,
        "itemGap": 10,
        "left": "80%",
        "top": "0%",
        "feature": {
            "saveAsImage": {
                "type": "png",
                "backgroundColor": "auto",
                "connectedBackgroundColor": "#fff",
                "show": true,
                "title": "Bajar imagen",
                "pixelRatio": 1
            },
            "restore": {
                "show": true,
                "title": "Restaurar"
            },
            "dataView": {
                "show": true,
                "title": "Ver datos",
                "readOnly": false,
                "lang": [
                    "Ver datos",
                    "Cerrar",
                    "Actualizar"
                ],
                "backgroundColor": "#fff",
                "textareaColor": "#fff",
                "textareaBorderColor": "#333",
                "textColor": "#000",
                "buttonColor": "#c23531",
                "buttonTextColor": "#fff"
            },
            "dataZoom": {
                "show": true,
                "title": {
                    "zoom": "Acercarse",
                    "back": "Alejarse"
                },
                "icon": {},
                "filterMode": "filter"
            },
            "magicType": {
                "show": true,
                "type": [
                    "line",
                    "bar",
                    "stack"
                ],
                "title": {
                    "line": "Linea",
                    "bar": "barra",
                    "stack": "Apilado",
                    "tiled": "\u5207\u6362\u4e3a\u5e73\u94fa"
                },
                "icon": {}
            }
        }
    }
};
        chart_9a4e357a6d9a4f84a0a2ed6eb8cabb25.setOption(option_9a4e357a6d9a4f84a0a2ed6eb8cabb25);
    </script>

<script>
        var chart_7603b59a7ef84b83b14893ac0f827c5e = echarts.init(
            document.getElementById('7603b59a7ef84b83b14893ac0f827c5e'), 'light', {renderer: 'canvas'});
        var option_7603b59a7ef84b83b14893ac0f827c5e = {
    "animation": true,
    "animationThreshold": 2000,
    "animationDuration": 1000,
    "animationEasing": "cubicOut",
    "animationDelay": 0,
    "animationDurationUpdate": 300,
    "animationEasingUpdate": "cubicOut",
    "animationDelayUpdate": 0,
    "aria": {
        "enabled": false
    },
    "series": [
        {
            "type": "bar",
            "name": "1a. ronda",
            "legendHoverLink": true,
            "data": [
                0.4368932038834951,
                0.47572815533980584,
                0.05825242718446602
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stack": "stack1",
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": true,
                "position": "right",
                "margin": 8,
                "formatter": function(x){return Number(x.data*100).toFixed() + '%';}
            },
            "rippleEffect": {
                "show": true,
                "brushType": "stroke",
                "scale": 2.5,
                "period": 4
            }
        },
        {
            "type": "bar",
            "name": "2a. ronda",
            "legendHoverLink": true,
            "data": [
                0.47465437788018433,
                0.42857142857142855,
                0.07373271889400922
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stack": "stack2",
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": true,
                "position": "right",
                "margin": 8,
                "formatter": function(x){return Number(x.data*100).toFixed() + '%';}
            },
            "rippleEffect": {
                "show": true,
                "brushType": "stroke",
                "scale": 2.5,
                "period": 4
            }
        }
    ],
    "legend": [
        {
            "data": [
                "1a. ronda",
                "2a. ronda"
            ],
            "selected": {},
            "show": true,
            "padding": 5,
            "itemGap": 10,
            "itemWidth": 25,
            "itemHeight": 14,
            "backgroundColor": "transparent",
            "borderColor": "#ccc",
            "borderRadius": 0,
            "pageButtonItemGap": 5,
            "pageButtonPosition": "end",
            "pageFormatter": "{current}/{total}",
            "pageIconColor": "#2f4554",
            "pageIconInactiveColor": "#aaa",
            "pageIconSize": 15,
            "animationDurationUpdate": 800,
            "selector": false,
            "selectorPosition": "auto",
            "selectorItemGap": 7,
            "selectorButtonGap": 10
        }
    ],
    "tooltip": {
        "show": true,
        "trigger": "item",
        "triggerOn": "mousemove|click",
        "axisPointer": {
            "type": "line"
        },
        "showContent": true,
        "alwaysShowContent": false,
        "showDelay": 0,
        "hideDelay": 100,
        "enterable": false,
        "confine": false,
        "appendToBody": false,
        "transitionDuration": 0.4,
        "textStyle": {
            "fontSize": 14
        },
        "borderWidth": 0,
        "padding": 5,
        "order": "seriesAsc"
    },
    "xAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "axisTick": {
                "show": true,
                "alignWithLabel": true,
                "inside": false
            },
            "axisLabel": {
                "show": true,
                "rotate": -15,
                "margin": 8,
                "interval": 0
            },
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            },
            "data": [
                "Hombre",
                "Mujer",
                "Prefiero no decirlo"
            ]
        }
    ],
    "yAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            }
        }
    ],
    "title": [
        {
            "show": true,
            "text": "Porcentage por g\u00e9nero",
            "target": "blank",
            "subtext": "Por ronda de recolecci\u00f3n",
            "subtarget": "blank",
            "padding": 5,
            "itemGap": 10,
            "textAlign": "auto",
            "textVerticalAlign": "auto",
            "triggerEvent": false
        }
    ],
    "toolbox": {
        "show": true,
        "orient": "horizontal",
        "itemSize": 15,
        "itemGap": 10,
        "left": "80%",
        "top": "0%",
        "feature": {
            "saveAsImage": {
                "type": "png",
                "backgroundColor": "auto",
                "connectedBackgroundColor": "#fff",
                "show": true,
                "title": "Bajar imagen",
                "pixelRatio": 1
            },
            "restore": {
                "show": true,
                "title": "Restaurar"
            },
            "dataView": {
                "show": true,
                "title": "Ver datos",
                "readOnly": false,
                "lang": [
                    "Ver datos",
                    "Cerrar",
                    "Actualizar"
                ],
                "backgroundColor": "#fff",
                "textareaColor": "#fff",
                "textareaBorderColor": "#333",
                "textColor": "#000",
                "buttonColor": "#c23531",
                "buttonTextColor": "#fff"
            },
            "dataZoom": {
                "show": true,
                "title": {
                    "zoom": "Acercarse",
                    "back": "Alejarse"
                },
                "icon": {},
                "filterMode": "filter"
            },
            "magicType": {
                "show": true,
                "type": [
                    "line",
                    "bar"
                ],
                "title": {
                    "line": "Linea",
                    "bar": "barra",
                    "stack": "\u5207\u6362\u4e3a\u5806\u53e0",
                    "tiled": "\u5207\u6362\u4e3a\u5e73\u94fa"
                },
                "icon": {}
            }
        }
    }
};
        chart_7603b59a7ef84b83b14893ac0f827c5e.setOption(option_7603b59a7ef84b83b14893ac0f827c5e);
</script>


<script>
        var chart_1b9a76dc2f564cd587b19d77a30edea8 = echarts.init(
            document.getElementById('1b9a76dc2f564cd587b19d77a30edea8'), 'light', {renderer: 'canvas'});
        var option_1b9a76dc2f564cd587b19d77a30edea8 = {
    "animation": true,
    "animationThreshold": 2000,
    "animationDuration": 1000,
    "animationEasing": "cubicOut",
    "animationDelay": 0,
    "animationDurationUpdate": 300,
    "animationEasingUpdate": "cubicOut",
    "animationDelayUpdate": 0,
    "aria": {
        "enabled": false
    },
    "series": [
        {
            "type": "bar",
            "name": "1a. ronda",
            "legendHoverLink": true,
            "data": [
                0,
                17,
                42,
                30,
                12,
                1,
                0,
                0,
                1
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stack": "stack1",
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": true,
                "margin": 8
            }
        },
        {
            "type": "bar",
            "name": "2a. ronda",
            "legendHoverLink": true,
            "data": [
                4,
                25,
                40,
                62,
                5,
                3,
                56,
                16,
                5
            ],
            "realtimeSort": false,
            "showBackground": false,
            "stack": "stack2",
            "stackStrategy": "samesign",
            "cursor": "pointer",
            "barMinHeight": 0,
            "barCategoryGap": "20%",
            "barGap": "30%",
            "large": false,
            "largeThreshold": 400,
            "seriesLayoutBy": "column",
            "datasetIndex": 0,
            "clip": true,
            "zlevel": 0,
            "z": 2,
            "label": {
                "show": true,
                "margin": 8
            }
        }
    ],
    "legend": [
        {
            "data": [
                "1a. ronda",
                "2a. ronda"
            ],
            "selected": {},
            "show": true,
            "padding": 5,
            "itemGap": 10,
            "itemWidth": 25,
            "itemHeight": 14,
            "backgroundColor": "transparent",
            "borderColor": "#ccc",
            "borderRadius": 0,
            "pageButtonItemGap": 5,
            "pageButtonPosition": "end",
            "pageFormatter": "{current}/{total}",
            "pageIconColor": "#2f4554",
            "pageIconInactiveColor": "#aaa",
            "pageIconSize": 15,
            "animationDurationUpdate": 800,
            "selector": false,
            "selectorPosition": "auto",
            "selectorItemGap": 7,
            "selectorButtonGap": 10
        }
    ],
    "tooltip": {
        "show": true,
        "trigger": "item",
        "triggerOn": "mousemove|click",
        "axisPointer": {
            "type": "line"
        },
        "showContent": true,
        "alwaysShowContent": false,
        "showDelay": 0,
        "hideDelay": 100,
        "enterable": false,
        "confine": false,
        "appendToBody": false,
        "transitionDuration": 0.4,
        "textStyle": {
            "fontSize": 14
        },
        "borderWidth": 0,
        "padding": 5,
        "order": "seriesAsc"
    },
    "xAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            },
            "data": [
                11.0,
                12.0,
                13.0,
                14.0,
                15.0,
                16.0,
                17.0,
                18.0,
                19.0
            ]
        }
    ],
    "yAxis": [
        {
            "show": true,
            "scale": false,
            "nameLocation": "end",
            "nameGap": 15,
            "gridIndex": 0,
            "inverse": false,
            "offset": 0,
            "splitNumber": 5,
            "minInterval": 0,
            "splitLine": {
                "show": true,
                "lineStyle": {
                    "show": true,
                    "width": 1,
                    "opacity": 1,
                    "curveness": 0,
                    "type": "solid"
                }
            }
        }
    ],
    "title": [
        {
            "show": true,
            "text": "Histograma de edades",
            "target": "blank",
            "subtext": "Por recolecci\u00f3n",
            "subtarget": "blank",
            "padding": 5,
            "itemGap": 10,
            "textAlign": "auto",
            "textVerticalAlign": "auto",
            "triggerEvent": false
        }
    ],
    "toolbox": {
        "show": true,
        "orient": "horizontal",
        "itemSize": 15,
        "itemGap": 10,
        "left": "80%",
        "top": "0%",
        "feature": {
            "saveAsImage": {
                "type": "png",
                "backgroundColor": "auto",
                "connectedBackgroundColor": "#fff",
                "show": true,
                "title": "Bajar imagen",
                "pixelRatio": 1
            },
            "restore": {
                "show": true,
                "title": "Restaurar"
            },
            "dataView": {
                "show": true,
                "title": "Ver datos",
                "readOnly": false,
                "lang": [
                    "Ver datos",
                    "Cerrar",
                    "Actualizar"
                ],
                "backgroundColor": "#fff",
                "textareaColor": "#fff",
                "textareaBorderColor": "#333",
                "textColor": "#000",
                "buttonColor": "#c23531",
                "buttonTextColor": "#fff"
            },
            "dataZoom": {
                "show": true,
                "title": {
                    "zoom": "Acercarse",
                    "back": "Alejarse"
                },
                "icon": {},
                "filterMode": "filter"
            },
            "magicType": {
                "show": true,
                "type": [
                    "line",
                    "bar",
                    "stack"
                ],
                "title": {
                    "line": "Linea",
                    "bar": "barra",
                    "stack": "Apilado",
                    "tiled": "\u5207\u6362\u4e3a\u5e73\u94fa"
                },
                "icon": {}
            }
        }
    }
};
        chart_1b9a76dc2f564cd587b19d77a30edea8.setOption(option_1b9a76dc2f564cd587b19d77a30edea8);
    </script>
