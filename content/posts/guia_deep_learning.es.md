---
title: "Aprendizaje profundo por tu cuenta"
title_en: "Deep Learning on Your Own"
date: 2018-01-12
publish: True
tags: [deep, machine-learning, deep-learning]
author: Ivan Vladimir Meza Ruiz
language: es
license: ccbysa
---

En la última década el aprendizaje profundo (*deep learning*, DL) se ha posicionado como una de las metodologías más robustas para la Inteligencia Artificial (*artificial intelligence*, AI). Se ha aplicado a tareas de: 

- [clasificación de imágenes](https://medium.com/@tifa2up/image-classification-using-deep-neural-networks-a-beginner-friendly-approach-using-tensorflow-94b0a090ccd4)
- [reconocimiento de voz](https://medium.com/@ageitgey/machine-learning-is-fun-part-6-how-to-do-speech-recognition-with-deep-learning-28293c162f7a)
- [vehículos autónomos](https://spectrum.ieee.org/cars-that-think/transportation/self-driving/how-driveai-is-mastering-autonomous-driving-with-deep-learning) 
- [traducción automática](https://research.google.com/pubs/pub45610.html)
- y [muchas más](https://www.deepmind.com/blog/alphago-zero-starting-from-scratch)
- además de [haber permeado la cultura popular](https://www.youtube.com/watch?v=gA-NDZb29I4)

Parte del avance y éxito del campo se debe a la apertura y accesibilidad de recursos que permiten entender, replicar, mejorar y aplicar los sistemas basados en *DL*. Aquí una pequeña guía de como comenzar a adentrarse en el *deep learning.*

### **Las malas noticias**

Aunque existe una gran apertura del campo existen tres obstáculos que se tienen que sortear para volverse experto en el campo 

- *DL* es un campo matemático-computacional. El modelo computacional recae en conceptos matemáticos como el algebra lineal y cálculo, y la implementación de este modelo se basa en aspectos algorítmicos. Aunque existe un nivel que se puede sobrevivir sin estas bases, para hacer cosas más interesantes o *ad hoc*  estas bases son esenciales.
- Aunque día con día surgen una gran cantidad de recursos para explicar y promover el campo la mayoría de estos están en idioma inglés. Así que se requiere de un dominio de este para poder tener acceso a este conocimiento (y bueno una vez comprendido el material se requiere generar versiones en español 😉) 
- Es un campo en constante evolución, en un extremo tenemos un par de técnicas muy entendidas y consolidadas y en el otro extremo tenemos avances científicos que establecen el estado del arte del campo. Si uno quiere ir más allá de lo establecido implica estar al tanto de estos avances y estar dispuestos a leer artículos científicos que reporten este avance.

### **La buena noticia**

Existen muchisimos recursos para aprender y acercarse al campo, aquí la lista, pero muchas veces basta con buscar en google, Quora, twitter y Stackoverflow 

**Para comenzar**

Para comenzar conviene enfocarse en las redes neuronales en su versión de multi-capa y las matemáticas detrás de ellas (no es necesario revisar todo el material, con revisar un par y con ganar intuición en el tema es suficiente para avanzar con contenidos más avanzados)

[Antes de comenzar una demo](https://teachablemachine.withgoogle.com/) por parte de Google

Fundamentos de matemática
  - Cualquier curso a nivel prepa o profesional de algebra lineal y calculo (intermedio y avanzado)

Videos sobre algebra lineal y su intuición
  - [Fundamentos de álgebra lineal](https://www.youtube.com/watch?v=0Ndnzx6AyaA&t=102s&index=1&list=PLIb_io8a5NB2DddFf-PwvZDCOUNT1GZoA) por 3B1B [en español]
  - [Essence of linear algebra](https://www.youtube.com/watch?v=kjBOesZCoqc&list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) por 3B1B

Videos sobre cálculo y su intuición
  - [Essence of calculus](https://www.youtube.com/watch?v=WUvTyaaNkzM&list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) por 3B1B

Videos sobre redes neuronales
  - [Neuronal networks](https://www.youtube.com/watch?v=aircAruvnKk&list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) por 3B1B
  - [10.1: Introduction to Neural Networks](https://www.youtube.com/watch?v=XJ7HLz9VYz0) por The Coding Train
  - [Neuronal networks](https://www.youtube.com/watch?v=h3l4qz76JhQ&list=PL2-dafEMk2A5BoX3KyKu6ti5_Pytp91sk) por el fast-paced Siraj

Textos introductorios
  - [Make Your Own Neural Network](https://www.amazon.com/Make-Your-Own-Neural-Network-ebook/dp/B01EER4Z4G) por Tariq Rashid
  - Post en Quora [What is the most intuitive explanation of artificial neural networks?](https://www.quora.com/What-is-the-most-intuitive-explanation-of-artificial-neural-networks/answer/Jordan-Bennett-9) por Jordan Bennet
  - [Ch. 10 Neuronal Networks](http://natureofcode.com/book/chapter-10-neural-networks/) por Daniel Shiffman [en inglés]
  - [A Neural Network in 11 lines in Python](https://iamtrask.github.io/2015/07/12/basic-python-network/) (part 1) por iamtrask
  - [How to build a simple neural network in 9 lines of Python code](https://medium.com/technology-invention-and-more/how-to-build-a-simple-neural-network-in-9-lines-of-python-code-cc8f23647ca1) por Milo Spencer-Harper 
  - [How to create a Neural Network in JavaScript in only 30 lines of code](https://medium.freecodecamp.org/how-to-create-a-neural-network-in-javascript-in-only-30-lines-of-code-343dafc50d49) por Harald Borgen
  - [Implementing a Neural Network from Scratch in Python – An Introduction](http://www.wildml.com/2015/09/implementing-a-neural-network-from-scratch/) por dennybritz

**La batalla de las plataformas**

En la sección anterior vimos algunos recursos para crear nuestras propias redes neuronales multi-capa, este modelo es la base para DL y conviene dominar muy bien los detalles para hacer DL. Sin embargo no es necesario re-escribir un librería de DL para comenzar hacer DL, ya que existen varias librerías/plataformas que nos permiten trabajar con DL. Aquí una lista:

- [Tensorflow](https://www.tensorflow.org/) hecha por google, la más popular y muy completa con herramientas de visualización y producción como servicio, además de incontable proyectos basadas en esta tecnología
- [Keras](https://keras.io/) de Francois Chollet, es un wrapper que depende de otras librerías (theano, tensorflow o CNTK) muy versátil con muchos componentes, siempre digo que es el lego de las plataformas ya que permite poner prototipos muy rápidamente
- [Caffe](http://caffe.berkeleyvision.org/) hecha en Berkeley es una de las primeras librerías, está siendo sustituida por [Caffe2](https://github.com/caffe2/caffe2), fue preferida mucho tiempo por su velocidad con redes Convolucionales dada que se basaba en el lenguaje C.
- [PyTorch](http://pytorch.org/) hecha por Facebook es la versión de python de Torch una de las primeras librerías para deep learning, ya que es reciente tiene muchas técnicas avanzadas para arquitecturas dinámicas. 
- [Theano](http://deeplearning.net/software/theano/) hecha por U. de Montreal, es también una de las primeras librerías, gano popularidad por estar basada en el lenguaje Python, desafortunadamente ya [no habrá mantenimiento](https://groups.google.com/forum/#!msg/theano-users/7Poq8BZutbY/rNCIfvAEAwAJ). 

Tambien destacan [CNTK](https://www.microsoft.com/en-us/cognitive-toolkit/) (MCT)  desarrollada por Microsoft, [Apache MXNet](https://mxnet.apache.org/) mantenida por la funcación Apache, [dynet](https://github.com/clab/dynet) de CMU es una plataforma con una orientación más científica

[Aquí una comparación de estas plataformas y otras más.](https://en.wikipedia.org/wiki/Comparison_of_deep_learning_software)

**Arquitecturas DL** 

Las plataformas permiten conectar a las redes neuronales en diferentes estilos que llamamos arquitecturas;

<center>
<img width="80%" alt="Catálogo de arquitecturas de redes neuronales" src="http://www.asimovinstitute.org/wp-content/uploads/2016/09/neuralnetworks.png"></img><br>
<em><a href="http://www.asimovinstitute.org/neural-network-zoo/">The Neural Network Zoo</a></em>
</center>

Las arquitecturas que debemos conocer son:

Redes convolucionales, muy populares para el procesamiento de imágenes
  - [Convolutional Neural Networks (CNNs / ConvNets)](https://cs231n.github.io/convolutional-networks/) curso en Stanford
  - [A Beginner's Guide To Understanding Convolutional Neural Networks](https://adeshpande3.github.io/adeshpande3.github.io/A-Beginner%27s-Guide-To-Understanding-Convolutional-Neural-Networks/) por Adit Deshpande
  - [Backpropagation In Convolutional Neural Networks](http://jefkine.com/general/2016/09/05/backpropagation-in-convolutional-neural-networks/) por Jefkine

Redes recurrentes, muy populares para secuencias en particular el lenguaje humano (texo)
  - [Understanding LSTM Networks](https://colah.github.io/posts/2015-08-Understanding-LSTMs/) por colah
  - [A Beginner’s Guide to Recurrent Networks and LSTM](https://deeplearning4j.org/lstm.html) por dl4j
  - [Understanding LSTM and its diagrams](https://medium.com/mlreview/understanding-lstm-and-its-diagrams-37e2f46f1714) por Shi Yah

**Los cursos avanzados**

Existen varios cursos en línea que profundizan en deep learning aquí algunos recursos que ayudan a identificar algunos:

* [Por supuesto alguien ya preguntó en Quora y hay varias respuestas](https://www.quora.com/What-is-the-best-course-on-deep-learning)
* Las plataformas de cursos en línea todas tienen varias opciones:  [udacity](https://www.udacity.com/courses/deep-learning),  [udemy](https://www.udemy.com/courses/search/?q=deep%20learning&src=sgp),  [coursea](https://www.coursera.org/courses?_facet_changed_=true&domains=computer-science&languages=en&query=deep+learning) y [edX](https://www.edx.org/course?search_query=deep+learning)
* [Aquí una lista más extensiva y actualizada de cursos](https://www.class-central.com/subject/deep-learning)

Algunos cursos destacados
  - [Neural Networks for Machine Learning](https://www.coursera.org/learn/neural-networks) por Geoffrey Hinton, uno de los fundadores del campo
  - [Practical Deep learning for Coders](http://course.fast.ai) por Jeremy Howard, ha sido descrito como muy accesible
  - [Neural Networks and deep Learning](https://www.coursera.org/learn/neural-networks-deep-learning) por deeplearning.ia, ha habido mucho hype por este curso
  - [Cursos](https://www.udemy.com/user/lazy-programmer/) por Lazy Programmer, muy accesibles y los cursos están muy bien divididos de tal forma que se aprende la intuición de varios cursos
  - [Deep Leraning in Python](https://www.datacamp.com/courses/deep-learning-in-python) por Dan Becker, un curso muy práctico
* [Por supuesto también existen cursos presenciales con gran material](https://github.com/prakhar1989/awesome-courses#machine-learning), otra lista [aquí](https://github.com/ChristosChristofidis/awesome-deep-learning#courses)

**Listas** ***Awesome***

No soy el único que ha estado recolectando lista de recursos, hace un par de años se hizo polular hacer listas usando la plataforma github, y muchas de estas listas se enfocan a deep learning

- [Awesome Deep Learning](https://github.com/ChristosChristofidis/awesome-deep-learning) por ChristosChristofidis
- [Awesome Deep Learning Resources](https://github.com/guillaume-chevalier/Awesome-Deep-Learning-Resources) por guillaume-chevalier
- [Awesome Deep Vision](https://github.com/kjw0612/awesome-deep-vision) por kjw0612
- [Awesome TensorFlow](https://github.com/jtoy/awesome-tensorflow) por jtoy
- [Awesome Recurrent Neural Networks](https://github.com/kjw0612/awesome-rnn) por myungsub 
- [Awesome Artificial Intelligence (AI)](https://github.com/owainlewis/awesome-artificial-intelligence) por owainlewis
- [Awesome DeepBio](https://github.com/gokceneraslan/awesome-deepbio) por gokceneraslan
- [Awesome Deep learning papers and other resources](https://github.com/endymecy/awesome-deeplearning-resources) por endymecy
- [Machine Learning & Deep Learning Tutoria](https://github.com/ujjwalkarn/Machine-Learning-Tutorials#deep)l por ujjwalkarn
- [Awesome - Most Cited Deep Learning Papers](https://github.com/terryum/awesome-deep-learning-papers) por terryum

**Código en github**

Por supuesto github no fue pensado para lista, sino para código aquí algunos ejemplos de tutoriales en la plataforma

- [Introduction to Deep Neural Networks with Keras and Tensorflow](https://github.com/leriomaggio/deep-learning-keras-tensorflow) por leriomaggio
- [Data science Python notebooks](https://github.com/donnemartin/data-science-ipython-notebooks) por donnemartin
- TensorFlow-Examples 
- [Ejemplos](https://github.com/keras-team/keras/tree/master/examples) en Keras
- [Ejemplos](https://github.com/tensorflow/tensorflow/tree/master/tensorflow/examples) en Tensorflow
- [30 Amazing Machine Learning Projects for the Past Year (v.2018)](https://medium.mybridge.co/30-amazing-machine-learning-projects-for-the-past-year-v-2018-b853b8621ac7)  en Mybridge

**Deep learning para investigación**

Ahora, si quieres ver los últimos avances en el campo estás son algunas fuentes de artículos científicos

- [Summaries and notes on Deep Learning research papers](https://github.com/dennybritz/deeplearning-papernotes) por dennybritz
- [Deep Learning Papers Reading Roadmap](https://github.com/songrotek/deep-learning-papers-reading-roadmap) por songrotek
- El sitio [arxiv](https://arxiv.org/list/stat.ML/recent) contiene los artículos más recientes en el campo, sin embargo su interface es algo difícil recomendamos [Arxiv Sanity Presenter](http://www.arxiv-sanity.com/)

**Links populares y pop**

- [Deep Learning Gallery](http://deeplearninggallery.com/)
- [THE NEURAL NETWORK ZOO](http://www.asimovinstitute.org/neural-network-zoo/)
- [Deep learning](http://deeplearning.net/) foro con links a diversa información (no actualizado)
- [Deep learning](https://www.pinterest.com.mx/explore/deep-learning/) en pinterest
- [Deep learning](https://www.reddit.com/r/deeplearning/) en reddit
- [Deep learning](https://medium.com/tag/deep-learning) en medium
- [Podcast: The Talking Machine](https://www.thetalkingmachines.com/)
- [Podcast: This Week in Machine Learning and IA](https://twimlai.com/)
- [Podcast: Adversarial Learning](http://adversariallearning.com/)
- [Podcast: The AI podcast](https://blogs.nvidia.com/ai-podcast/)
- Deep learing en el navegador: [ConvNetJS](http://cs.stanford.edu/people/karpathy/convnetjs/), [deeplearn.js](https://deeplearnjs.org/index.html), [Playground](http://playground.tensorflow.org/) 



**Donde encuentro más**

El campo avanza muy rápido mi recomendación es seguir a gente activa en el campo en la red social de twitter, recomiendo comenzar por [Deep Learning Hub](https://twitter.com/deeplearninghub?lang=en) que retuitea a expertos en el campo. Muchos de los links aquí incluyen blogs cuyos autores tienen una cuenta en esta plataforma. Si estás trabado con algún tema Quora puede tener [la misma pregunta que tienes](https://www.quora.com/search?q=deep%20learning&type=question), aun mejor alguien ya la pudo haber contestado 😉. De todas formass i tienes una duda o si quires sugerir algún recurso me puedes avisar via [twitter.](https://twitter.com/ivanvladimir)

