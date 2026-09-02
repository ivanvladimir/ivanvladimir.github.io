---
title: "¿Qué es un chatbot?"
date: 2017-07-19
page: True
type: info
author: Ivan Vladimir Meza Ruiz
license: ccbysa
---


Un _[chatbot](https://en.wikipedia.org/wiki/Chatbot)_ es un sistema computacional cuyo objetivo es sostener una conversación con un usuario humano usando lenguaje natural, es decir el lenguaje que usamos diario a diario cuando hablamos con otras personas. 

En los últimos años los _chatbots_ han adquerido relevancia con el resurgimiento de la [Inteligencia Artificial](https://es.wikipedia.org/wiki/Inteligencia_artificial). En general los _chatbots_ se centran en una interfaz textual donde tanto como _chatbot_ y usuario escriben sus peticiones y respuestas, sin embargo con el estado actual del reconocimiento de voz es posible pensar en usar la voz como modo de entrada en un _chatbot_ como en los asistentes vituales tales como: [Amazon Alexa](https://en.wikipedia.org/wiki/Amazon_Alexa) o [Siri](https://en.wikipedia.org/wiki/Siri).

Sistema de diálogo o agente conversacional son otros nombres por los que se conocen a los _chatbots_. 

<style>
/*https://leaverou.github.io/bubbly/ */
.speech-bubble-1 {
	position: relative;
	background: #847dc5;
	border-radius: .4em;
	padding:1em;
	width:60%;
	font-size:0.8em;
}
</style>
<style>
.speech-bubble-1:after {
	content: '';
	position: absolute;
	bottom: 0;
	left: 20%;
	width: 0;
	height: 0;
	border: 18px solid transparent;
	border-top-color: #847dc5;
	border-bottom: 0;
	margin-left: -18px;
	margin-bottom: -18px;
}
</style>
<style>
.speech-bubble-2 {
	position: relative;
	padding:1em;
	background: #7dc58e;
	border-radius: .4em;
	width:60%;
	font-size:0.8em;
}
</style>
<style>
.speech-bubble-2:after {
	content: '';
	position: absolute;
	top: 0;
	left: 80%;
	width: 0;
	height: 0;
	border: 18px solid transparent;
	border-bottom-color: #7dc58e;
	border-top: 0;
	margin-left: -18px;
	margin-top: -18px;
}
</style>

El siguiente es un ejemplo de conversación textual entre [Cleverbot](http://www.cleverbot.com) y un usuario anónimo de esa plataforma:

<hgroup class="speech-bubble-1"><p><b>¿Piensas?</b></p></hgroup>
</br>
<hgroup class="speech-bubble-2"><p style="text-align:right;"><b>Sí, pienso ¿tú piensas?</b></p></hgroup>
</br>
<hgroup class="speech-bubble-1"><p><b>Algunas veces</b></p></hgroup>
</br>
<hgroup class="speech-bubble-2"><p style="text-align:right;"><b>¿En qué te gusta pensar?</b></p></hgroup>
</br>
<hgroup class="speech-bubble-1"><p><b>Los sims 2</b></p></hgroup>
</br>
<hgroup class="speech-bubble-2"><p style="text-align:right;"><b>¿Cada cuánto juegas los Sims 2?</b></p></hgroup>
</br>
<hgroup class="speech-bubble-1"><p><b>No lo juego más porque lo gané</b><p></hgroup>
</br>
<hgroup class="speech-bubble-2"><p style="text-align:right;"><b>¿Como le ganas a los Sims?</b></p></hgroup>
</br>
<hgroup class="speech-bubble-1"><p><b>Saliendo afuera</b></p></hgroup>
<br/>

El hacer que un sistema computacional, es decir un programa, que sea capaz de platicar con un humano es un reto muy grande. La solución puede incluir requerir utilizar múltiples fuentes de conocimiento como por ejemplo:

* Conocimiento lingüístico para entender lo que escribió el usuario
* Sentido común para resolver inquietudes sencillas del usuario
* Conocimiento especializado para poder hablar de algún tema especializado
* Conocimiento discursivo y cultural para atender a las costumbres comunicativas cómo decir: _hola_, al inicio de una conversación, y _adios_, al final de esta.

Incorporar estos conocimientos en un sistema computacional son en si otros retos que hacen el problema de programar un _chatbot_ muy interesante.

#### Elementos del chatbot y otros conceptos

Durante el funcionamiento de un _chatbot_ existen los siguientes elementos:

* _Chatbot_ es el programa conversacional que en general realiz, a dos funciones: _Mantener la interfaz_ la interfaz es el mecanismo que permite al usuario mandar información comunicativa y al chatbot presentar su respuesta. Y segundo la _Inteligencia_ es la mecanismo que permite al _chatbot_ construir una respuesta al usuario
* _Usuario(s)_ es el humano con el que el _chatbot_ conversa
* _Servicios_ estos son otros programas auxiliares que nos ayudan a acceder a otros componentes como son: tocar música, presentar una imágen, agendar un boleto, etc.
* _La conversacion_ es el intercambio comunicativo entre _chatbot_ y usuario
* _La interacción_ sinónimo técnico de la conversación, generalmente implican que no sólo haya elementos comunicativos como el acceso a otros servicios como tocar una canción o tomar una foto.
* _Turno_ es la secuencia de intervenciones por parte de un mismo participante en la conversación
* _Oración/elocución/interacción_ es la unidad mínima de intervención del _chatbot_ o usuario
* _Historia del chat_ es la colección de elocuciones y turnos de la conversación, y muchas veces del uso de los servicios.
* _Inteción_ es el objetivo general de una oración o elocución.
* _Contexto_ es el estado de la conversación hasta cierto momento, lo que ha pasado hasta ese momento y que ha desembocado en lo que entienden las partes, y el estado de los servicios. 
* _Acuerdo_ es el conjunto de información para la cual el _chatbot_ cree que ambos, usuario y chatbot, concuerdan, por ejemplo las preferencias musicales del usuario.
* _Interpretación_ es el proceso que realizar el _chatbot_ para entender qué dijo el usuario.
* _Generación_ es el proceso que realiza el _chatbot_ para generar su respuesta. 

#### Metodologías de inteligencia

La función de la inteligencia del _chatbot_ es construir una interacción a la intervención del usuario durante la conversación. Para lograr esto hay diferentes metodologías posibles:

_Dada la fuente de la inteligencia_

- Basado en reglas: El programador codifica cómo responder en una serie de reglas, el _chatbot_ sólo sigue la codificación y construye la respuesta.
- Basado en datos: El _chatbot_ usa ejemplos de conversaciones para construir los datos.
	
_Dada la tecnología_

- [AIML](http://www.alicebot.org/aiml.html): Lenguaje de programación para _chatbots_ basado en _pattern matching_ de expresiones regulares y lo dicho por el usuario.
- [NLU, Natural Languaje Undersatenaing](https://en.wikipedia.org/wiki/Natural_language_understanding): Sistemas que recaen en el análisis de lo dicho por el usuario para entender qué dijo.
- [NLG, Natural Language Generarion](https://en.wikipedia.org/wiki/Natural_language_generation): Sistemas que generan una respuesta en lenguaje natural basada en una representación computacional de esta.
- Seq2seq: Modelos que aprenden a transformar una intervención del usuario en una respuesta por parte del _chatbot_ generalmente basado en modelos de aprendizaje profundo. Esta técnica es muy exitosa en modelos de [traducción automática](https://en.wikipedia.org/wiki/Machine_translation).


_Dada la estrategia interpretación-generación_

-  _Matching_ cada caso está representado por un patrón y la respuesta, cuando se da una coincidencia con lo dicho por el usuario se genera la respuesta.
- Por modelo de diálogo: Un programador codifica una secuencia de guiones que representan las posibles conversaciones entre chatbot y usuario.
-  Por recuperación:  El sistema  compara lo dicho por el usuario a conversaciones pasadas, la respuesta a la intervención más parecida es presentada como la respuesta del _chatbot_.
- Por refuerzo: Modelos que aprenden un _política_ de interacción a través de la simulación de  conversaciones; para una interpretación aprenden que 

_Dado como representan el contexto_

- Estados: Una forma natural es representar el contexto a través de un estado, podemos pensarlo como un momento durante la conversación, dado lo que haga el usuario o el _chatbot_ se desplazará a otro estado (ver [Sitlog: a programming language for service robot tasks](http://golem.iimas.unam.mx/pubs/SitLog-sobretiro.pdf)).
- Estado de información: En este caso el contexto se representa como un conjunto de variables y los valores de las variables determinan el contexto (ver [The information state approach to dialogue management](http://people.ict.usc.edu/~traum/Papers/traumlarsson.pdf)). 

#### Naturaleza de la interacción

De lo que podría hablar un humano con un _chatbot_ es de dimensiones infinitas. Lograr imitar las capacidades comunicativas y de inteligencia de un humano raya en lo imposible, y aunque existen investigación alrededor de esto, en este momento nos encontramos muy lejos de lograrlo. Con esto en mente, cómo es posible programar un _chatbot_ qué converse con el humano.  Para lograrlo controlamos varios aspectos de la interacción:

1. Los _chatbots_ son especialistas y sólo conversan en dominio (tema) específico. Esto tiene que ver que la Inteligencia Artificial que usan no es general sino especializada. Por ejemplo, pueden saber todo sobre nuestra colección de música.
2. En los _chatbots_ la conversación va dirigida a resolver una tarea y la interacción va estar dirigida a que ambos, usuario y _chatbot_, colaboran para lograr el objetivo de terminar con la tarea (leer [Towards Conversational Human-Computer Interaction](http://www.cs.rochester.edu/research/cisd/pubs/2001/allen-et-al-aimag2001.pdf) ). Sin embargo, en los últimos años ha habido interés en interacciones no colaborativas (leer [Non-Cooperative and Deceptive Virtual Agents](http://people.ict.usc.edu/~traum/Papers/IEEE2012.pdf)).
3. El control de la conversación lo tiene el _chatbot_ esto es para no permitir que el usuario cambie la conversación hacia un tema del cual el _chatbot_ no sabe. Esto se logra a través de qué el _chatbot_ haga las preguntas. Sin embargo, esta estrategia hay que saberla aplicar ya que hecha con exceso se siente como un _chatbot_ mandón o un _chatbot_ inseguro. 


### Chatbots notables

* [ELIZA, 1966](https://en.wikipedia.org/wiki/ELIZA) fue uno de los primeros _chatbos_. El dominio del chatbot era una sesión psicológica con un paciente, su forma de interactuar, que consistía en mantener hablando al usuario hizo posible su implementación aún cuando su entendimiento era muy limitado. Para un demo visitar [esta página](http://www.masswerk.at/elizabot/).
* [SHRDLU, 1970](https://en.wikipedia.org/wiki/SHRDLU) sistema que permitía manejar objetos en mundo de bloques. Para demos visitar [esta página](http://hci.stanford.edu/~winograd/shrdlu/)
* Lunar, 1973 sistema que permitía consular una base de datos con información geológica de muestras lunares.
* [Mitsuku, 2012](http://www.mitsuku.com/) chatbot actual ganador del premio [Loebner](http://www.loebner.net/Prizef/loebner-prize.html) que trata de cuantificar el avance con  la [prueba de Turing](https://en.wikipedia.org/wiki/Turing_test). Mitsuku es de inteligencia general.
* [Poncho, 2016](https://poncho.is/) chatbot para el pronostico del clima.
* [Swelly, 2016](https://www.messenger.com/t/swell.bot) chatbot en la plataforma facebook que ayuda a tomar decisiones.


Para una lista de chatbots más recientes consultar la lista de [Topbots](http://www.topbots.com/brands), para boots en la plataforma de Microsoft consular [esta lista](
https://bots.botframework.com/) o esta [otra lista](
http://ai.wikia.com/wiki/List_Of_Chat_Bots).
