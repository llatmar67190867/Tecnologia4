# Electrónica básica
Bienvenidos a este segundo proyecto de la asignatura, Electrónica básica. Aquí vamos a ver y analizar los distintos componentes que podemos utilizar en un circuito. Vamos a dividir este README en varios apartados en referencia a cada componente. Nos vamos a centrar en qué son, para qué sirven, su funcionamiento interno, su símbolo eléctrico, una imagen real, algunas aplicaciones o usos que les podamos dar y las distintas variedades que tienen. **Quiero aclarar que para la realización de la documentación de los diferentes componentes he utilizado la IA de Google, Gemini, que me ha aportado ayuda en base a la búsqueda de alguna información que no conocía o fuentes donde buscar información relevante. A medida que me aportaba la información, yo he ido redactando con mis palabras para posteriormente aplicar y reflejar en el cuaderno mis conocimientos.**

## Resistencias fijas
Las resistencias fijas son un componente electrónico y su función principal es oponerse al paso de la corriente eléctrica con un valor de resistencia único y constante que no se puede cambiar. Esta, transforma parte de la energía en calor y provoca una caída de tensión en sus extremos. Este valor ya viene de fábrica, y no se puede modificar. Para eso ya tenemos las resistencias variables, que veremos ahora. Por dentro están compuestas por un núcleo aislante de cerámica cubierto por una capa de material resistivo, como el carbono o alguna aleación metálica, conectado a las dos patillas y protegido finalmente por una capa de pintura o resina. Justo debajo podemos ver una imagen de una resistencia fija, en la que nos podemos fijar que tiene dos patillas y diferentes líneas de color, las cuales veremos posteriormente. También podemos observar una imagen con su símbolo eléctrico:

<p align="center">
<img src="Imágenes/Dominio Público/RESISTENCIAA.jpg" width="300" height="300" />
</p>

<p align="center">
Lorenzo Manuel Latorre Martínez-Dominio Público
</p>

<p align="center">
<img src="Imágenes/Símbolos eléctricos/RESISTENCIA.jpeg" width="300" height="300" />
</p>

<p align="center">
Lorenzo Manuel Latorre Martínez-Dominio Público
</p>

---

Al contrario que otros componentes, estas no tienen polaridad, esto quiere decir que da igual en que sentido pongas sus dos patillas que tiene, puedes conectarlas al positivo y negativo o al revés. Su unidad de medida son los ohmios (Ω), que miden la cantidad de resistencia, como su nombre indica, que se opone a la corriente. Podemos identificar cuantos ohmios tiene según las bandas de color que he mencionado antes. Según el color, obtienen un valor u otro. Para eso, podemos fijarnos en una tabla de referencia con la que identificamos los valores fácilmente, con los distintos códigos de color y la tolerancia, que explicaré ahora. Podemos ver una imagen justo debajo:

<p align="center">
<img src="Imágenes/Dominio Público/fresistencais.jpg" width="600" height="600" />
</p>

<p align="center">
Alejandro Reyes Delgado-Dominio Público
</p>

---

Las resistencias fijas suelen tener 4 bandas, pero hay algunas que tienen 5. Estas bandas, como podemos observar en la imagen, sirven para indicar el valor de la resistencia:

**·1ª banda: Cifra de valor**

**·2ª banda: Cifra de valor**

**·3ª banda: Multiplicador de cifras según el color (se añaden tantos ceros como indique el color). En el caso de que se trate de una resistencia de 5 bandas, esta 3ª banda se utilizaría también como cifra de valor.**

**·4ª banda: Indica la tolerancia (error que puede cometer el valor de la resistencia en cuanto al valor supuesto). En el caso de que se trate de una resistencia de 5 bandas, esta 4ª banda se utilizaría como multiplicador.**

**·5ª banda (en el caso de que exista una quinta banda): Indica la tolerancia.**

---

Después de toda la explicación que nos dio Antonio, nos dio una resistencia a cada uno y nos dijo que averiguáramos el valor de esta, y comprobáramos si su tolerancia se cumplía. En mi caso, me tocó una resistencia con las siguientes bandas de color: ROJO-ROJO-MARRÓN-DORADO. Siguiendo el código de colores, tenemos que la primera banda roja (valor significativo) corresponde al número 2; la segunda banda, roja también (valor significativo), toma el número 2 al igual que la otra; la tercera banda, de color marrón, indica el número de ceros que tenemos que incluir al valor, siendo marrón incluye solo uno; por último, la cuarta banda indica la tolerancia, que en este caso es dorada, con una tolerancia del ±5%. 

El supuesto valor de la resistencia era de 220Ω, pero cuando medí sus valores con el polímetro me dio 218Ω. Podemos comprobar comprobamos la tolerancia de la resistencia, debemos seguir el proceso matemático siguiente: 5% de X= (X*5)/100. Este valor es el error que se puede cometer en cuanto al valor total de la resistencia, por arriba o por abajo. Vamos a calcular lo que puede variar el valor de la resistencia en mi caso: 5% de 220=(200*5)/100=11Ω. Este valor que nos da, como he mencionado antes, puede variar por encima o por debajo, es decir, que la resistencia puede estar entre los 231Ω y los 209Ω, si sumamos o restamos 11 al valor que nos indica la resistencia. Como el valor medido con el polímetro es de 218Ω, la tolerancia se cumple correctamente.

---

En los circuitos eléctricos, los diferentes componentes tienen su correspondiente símbolo eléctrico cuando se representan en papel, programa informático, etc. Aquí debajo podemos ver los dos que puede tener la resistencia fija: 

Existen distintos tipos de resistencias según el material interno del que está hecha y según el encapsulado y montaje:

**Según material del que está hecha:** De película de carbono, película metálica, óxido metálico, bobinas de hilo, película gruesa y delgada o de composición de carbono.

**Según encapsulado y montaje:** Axiales (las que utilizamos nosotros), SMD (pequeños bloques con códigos numéricos que se sueldan directamente a una placa) o redes de resistencias (varias resistencias fijas dentro de un mismo encapsulado para ahorrar espacio en los circuitos).

---

Las resitencias fijas tienen varias y bastantes aplicaciones, pero las que nosotros hemos trabajado principalmente son para la protección de componentes, es decir, limitar el paso de la corriente para que los elementos no de rompan o dejen de funcionar, y como divisores de tensión, que es básicamente la conexión de resistencias en serie para convertir un voltaje más grande en otro más pequeño. 

## Resistencias variables (Potenciómetro, NTC, PTC, y LDR)
Las resistencias variables, como dice su nombre, pueden variar su resistencia en función de diferentes situaciones o dentro de sus capacidades. Existen distintos tipos de resistencias variables que cambian su valor de diferentes formas, las cuales tenemos debajo: 

### Potenciómetro
---
Un potenciómetro es una resistencia variable que tiene tres terminales. Este permite variar su resistencia de forma manual girando un eje o deslizando una palanca. Interiormente está hecho de un material resistivo, como los que hemos visto antes con las resistencias fijas, que entre sus dos extremos si que tiene un valor fijo. Los dos extremos del arco están conectados a los terminales 1 y 3. El terminal 2 es un contacto metálico que al girar el eje o deslizar una palanca se mueve y roza por la pista resistiva. Al moverse el cursor, la pista se divide en dos tramos, cada uno con un valor correspondiente. Cuantos más cerca esté el cursor de un extremo, un tramo va a ir teniendo menos resistencia (el que se acerca más al extremo en cuestión) y el otro va a ir aumentando (el tramo del extremo del que se está alejando el cursor). Aunque los dos tramos nos den valores de resistencia diferentes, si sumamos los dos tramos, nos tiene que dar obligatoriamente el valor total de resistencia que tenga el potenciómetro. Estos potenciómetros se usan en su mayoría para regular el volumen y tono en equipos de sonido, controlar valores o diferentes aparatos conectados a placas de Arduino o ESP 32, por ejemplo, o como calibración interna de los componentes internos de los aparatos que utilizamos hoy en día. 

---

Debajo podemos ver una imagen del potenciómetro, como los que tenemos en el instituto, y también su símbolo eléctrico en un circuito:

<p align="center">
<img src="Imágenes/Dominio Público/POTENCIÓMETRO.jpg" width="300" height="300" />
</p>

<p align="center">
Lorenzo Manuel Latorre Martínez-Dominio Público
</p>

<p align="center">
<img src="Imágenes/Símbolos eléctricos/POTEN.jpeg" width="300" height="300" />
</p>

<p align="center">
Lorenzo Manuel Latorre Martínez-Dominio Público
</p>

---

Hicimos una práctica con una práctica con el potenciómetro que consistía en comprobar lo que he explicado antes, comprobar que los dos tramos del potenciómetro marcados por la posición de la patilla que pusimos de forma aleatoria nos diera con las suma de estos el valor total de la resistencia del potenciómetro. Pusimos la patilla en una posición aleatoria, como he dicho antes. Para realizar las mediciones, necesitamos un polímetro. Conectamos la punta positiva a uno de los terminales del arco resistivo (1 o 3) y la punta negativa al terminal 2, el cursor (aunque da igual cual punta conectemos a cada terminal porque no tiene polaridad, pero nosotros lo hicimos así). Primero, conectando en la patilla 1, nos dio un valor de 240KΩ. Posteriormente, en la patilla 3, 103KΩ. Si sumamos estos dos valores, nos da 303KΩ, y comparando con el valor total del potenciómetro, que era de 435KΩ, observamos como no concuerda con el valor total. Esto, básicamente, la única explicación que tiene es que el potenciómetro estaba desgastado o estropeado por tanto uso que se le había dado.

---

Básicamente, sus aplicaciones de uso ya las he mencionado antes con sus utilidades, es decir, para que sirve. 

---

Los potenciómetros tienen distintas variedades según su accionamiento mecánico (rotatorios, deslizantes o multivuelta), según su formato de uso y tamaño (mando, de ajuste interno, dobles o estéreos y con interruptor integrado), según su curva de variación (logarítmicos, lineales o antilogarítmicos) y según su material (de pista de carbón, cerámica más metal, bobinados y potenciómetros digitales).


### LDR
---
Una LDR o fotorresistencia es una resistencia variable cuyo valor de resistencia aumenta o disminuye según la cantidad de luz que incide en ella. Está fabricada con una pista fina en zigzag de un material semiconductor de alta resistencia, normalmente sulfuro de cadmio o selenuro de cadmio, sobre una base de cerámica aislante, protegida por una cápsula transparente. Estas LDR funcionan gracias al efecto fotoconductor. Cuando se encuentra a oscuras, apenas hay electrones libres en el material, por lo tanto su resistencia es altísima. Cuando hay luz, los fotones golpean el material semiconductor y libera electrones, aumentando drásticamente su conductividad, y haciendo que su resistencia caiga. Tiene dos patillas, las cuales no tienen polaridad, por lo tanto, podemos conectar cualquiera al positivo y cualquiera al negativo. Estas LDR sirven principalmente como sensores económicos para saber si es de día o de noche, activar dispositivos según la iluminación o saber si un objeto interrumpe la luz que se emite hacia un sensor de este tipo. 

---

Aquí podemos ver una imagen real y su símbolo eléctrico:

<p align="center">
<img src="Imágenes/Dominio Público/LDR.jpg" width="300" height="300" />
</p>

<p align="center">
Lorenzo Manuel Latorre Martínez-Dominio Público
</p>

<p align="center">
<img src="Imágenes/Símbolos eléctricos/LDR.jpeg" width="300" height="300" />
</p>

<p align="center">
Lorenzo Manuel Latorre Martínez-Dominio Público
</p>

---

Tuvimos que realizar una práctica para ver cuanto valor de resistencia nos daba una LDR en dos situaciones, en luz ambiental y a oscuras, midiendo lógicamente con el polímetro. Fue simplemente conocer posibles valores. En nuestro caso, con luz ambiental, nos dio 830Ω, porque como ya sabemos, cuanta más luz detecte, menos resistencia habrá. Con la luz tapada, nos dio 3450Ω, ya que cuanta menos luz o más oscuridad detecte (que es lo mismo), más resistencia tendrá. En este caso, es una resistencia con muy poco valor. 

---

Estas LDR tienen diferentes aplicaciones: 

·**Alumbrado público, doméstico e iluminación de vehículos**

·**Regulación de brillo en dispositivos móviles**

·**Sistemas de seguridad y conteo**

·**Seguidores solares y robots seguidores de la luz**

·**Fotómetros básicos y control de persianas y toldos domésticos**

---

También existen distintas variedades de estas LDR:

·**Según su material (Sulfuro de cadmio, selenuro de cadmio, sulfuro o selenuro de plomo o sin cadmio, que son más ecológicas)**

·**Según su encapsulado (Recubiertas de resina epoxi o herméticas)**

·**Según su tamaño y rango óhmico**


### NTC
---

Las resistencias NTC son resistencias variables cuyo valor de resistencia disminuye cuanta más temperatura detecte. También tiene dos patillas sin polaridad. Están fabricadas de materiales semiconductores cerámicos (mezclas sintetizadas de óxidos metálicos como níquel, manganeso, cobalto, hierro o cobre). En frío, los electrones estás muy juntos a los átomos del óxido, por lo que hay pocos portadores de cargas libres y su resistencia es considerablemente alta. Cuando estas se calientan, la energía térmica libera estos electrones y aumenta su conductividad, provocando que su valor de la resistencia baje de forma exponencial. Sirven para diferentes cosas, pero principalmente se utilizan como sensores de temperatura, como limitadores de corriente y arranque y como compensación térmica en diferentes circuitos. En este caso, no realizamos ninguna práctica con ellos ya que era innecesaria e irrelevante, nos centramos en otros componentes.

---

Aquí podemos ver una imagen real y su símbolo eléctrico:

<p align="center">
<img src="Imágenes/Dominio Público/NTC.jpg" width="300" height="300" />
</p>

<p align="center">
Lorenzo Manuel Latorre Martínez-Dominio Público
</p>

<p align="center">
<img src="Imágenes/Símbolos eléctricos/NTC.jpeg" width="300" height="300" />
</p>

<p align="center">
Tolopito-Dominio Público
</p>

---

Existen distintas variedades de estas resistencias variables:

·**Según su encapsulado y forma física (tipo disco/lentaja, de perla encapsuladas en vidrio, montaje superficial, sondas encapsuladas en vainas metálicas o plásticas y con terminal de ojal)**

·**Según su función (NTC de medición o limitadoras de corriente)**

---

También tienen diferentes aplicaciones de uso:

·**Impresión 3D y fabricación (control térmico del extrusor y la cama de impresión)**

·**Electrónica de consumo y baterías (Seguridad en carga rápida y protección de fuentes de alimentación)**

·**Electrodomésticos y climatización (Calderas y termos, neveras y aires acondicionados, cafeteras express y lavadoras)**

·**Automoción (Gestor del motor y climatizador automático)**

·**Medicina e industria (Termómetros clínicos digitales y compensación de osciladores de cristal)**

### PTC
---

Las resistencias PTC son resistencias variables que aumentan su valor de resistencia conforme aumenta la temperatura detectada. Sirven para cortar la corriente automáticamente de un circuito cuando hay un exceso de calor o un corto para proteger los componentes. Básicamente, funciona como un fusible que se arregla solo. Funcionan al contrario que las NTC. En frío, dejan pasar los electrones con normalidad, pero cuando la temperatura aumenta, su resistencia aumenta con ella, se dispara e impide el paso de la corriente. Por dentro, funcionan mediante un cambio físico en su material interno provocado por el calor. Según su fabricación, funcionan de una manera o de otra: 

·**Poliméricas**: Hechas de un plástico conductor recubierto de partículas de carbono. Cuando está fría, el plástico está contraido y las partículas se tocan, por lo tanto hay conductividad. Si se calienta, el plástico se dilata, separa las partículas e impide el paso de la corriente. Cuando se enfría, vuelve a su funcionamiento normal.

·**Cerámicas (Titanio de bario):** Formadas por una pastilla cerámica que cuando alcanza una temperatura crítica, conocida como temperatura de Curie, cambia su estructura interna y crea diferentes barreras, frenando de golpe el paso de los electrones.

·**Lineales:** están hechas de silicio dopado. Funcionan igual que las cerámicas, aunque en este caso el valor de la resistencia sube de forma suave y progresiva. 

---

Aquí vemos una imagen real y su símbolo eléctrico:

<p align="center">
<img src="Imágenes/Dominio Público/NTC.jpg" width="300" height="300" />
</p>

<p align="center">
Tiene la misma forma que una NTC-Lorenzo Manuel Latorre Martínez-Dominio Público
</p>

<p align="center">
<img src="Imágenes/Símbolos eléctricos/PTC.jpeg" width="300" height="300" />
</p>

<p align="center">
Tolopito-Dominio Público
</p>

---

Como ya hemos hablado de sus variantes cuando hemos explicado su funcionamiento interno, vamos a pasar directamente a sus aplicaciones:

·**Fusible rearmable (Protege puertos USB, placas como la Arduino o ESP32 y baterías. Es decir, si hay corto, frena la corriente protegiendo los componentes)**

·**Protección de motores**

·**Calefactores autorregulabes**

·**Medición de temperatura**


## Condensadores
Un condensador es un componente electrónico pasivo con dos terminales que almacena energía de forma temporal en un campo eléctrico. Existen dos tipos de condensadores según sus terminales. Unos tienen polaridad, es decir que tienes que conectar un terminal al positivo y otro al negativo, y no se puede cambiar. Y los otros no tienen polaridad, es decir, da igual donde conectes el positivo y negativo, no interfiere. Por dentro, están compuestos de dos tiras de aluminio, y entre estos hay una tira de papel o cerámica que actúa como aislante. 

Al aplicarle un voltaje, las cargas eléctricas se acumulan en las placas. Este no es como la batería, no almacena la energía con procesos químicos, sino de manera electroestática. Esto le permite cargar y descargar la energía de forma rápida. Su capacidad de guardar la carga eléctrica se mide en Faradios (F). Normalmente, no se suelen medir en así, se suelen medir en microfaradios (µF) o milifaradios (mF). 

---

Podemos ver una imagen real y su símbolo eléctrico: 

<p align="center">
<img src="Imágenes/Dominio Público/CONDENSADOR.jpg" width="300" height="300" />
</p>

<p align="center">
Lorenzo Manuel Latorre Martínez-Dominio Público
</p>

<p align="center">
<img src="Imágenes/Símbolos eléctricos/CONDENSADOR.jpeg" width="300" height="300" />
</p>

<p align="center">
Lorenzo Manuel Latorre Martínez-Dominio Público
</p>
---

Los principales tipos de condensadores son los siguientes:

·**Electrolíticos:** Son cilíndricos y si que tienen polaridad, tienen mucha capacidad de almacenamiento y se utilizan para estabilizar voltajes y alamacenar energía de fuentes de alimentación.

·**Cerámicos:** Tienen forma de lenteja y sin polaridad, sin mucha capacidad y sirven para eliminar ruidos eléctricos y señales de alta frecuencia.

·**Película plástica (o poliéster):** Forma de cajita rectangular sin polaridad. Muy precisos y estables, ideales para equipos de audio y circuitos con temporizador.

---

Tiene diferentes aplicaciones, que son las siguientes:

·**Estabilizar voltajes:** Una corriente que varía, sube y baja, la estabiliza.

·**Eliminar ruido eléctrico**: Absorbe pequeñas interferencias y picos de voltaje para que no se estropeen los componentes o placas en cuestión.

·**Entregar picos rápidos de energía**: Se carga poco a poco para luego descargar toda su energía en milisegundos, cuando un componente necesita mucha energía de golpe.

·**Controlar tiempos y retardos (un temporizador):** Se conjunta con una resistencia. Tarda un tiempo en cargarse y descargarse, lo que nos permite realizar pausas, o por ejemplo crear un semáforo, con luces intermitentes

---

En este caso si que realizamos una práctica, que consistía en medir el tiempo que tardaba en apagarse un diodo LED que estaba únicamente alimentado por un condensador previamente cargado por los 5V otorgados por una fuente de alimentación. Para ello, conectamos el condensador, la resistencia del LED y el diodo en paralelo, y de ahí sacamos dos cables para cargar el condensador. Justo debajo, podemos ver el tiempo que medimos nosotros que tardó un LED rojo en apagarse, con una resistencia de 220Ω, y la media total de los tiempos:

Medición de tiempo de apagado del LED: 7,12";7,13";7,08";7,58";7,34";7,46"- Media total: 7,29" 

También podemos ver un vídeo justo debajo en el que vemos como se apaga el LED de manera progresiva conforme se descarga el condensador. 

[![](https://img.youtube.com/vi/MYl8VByhM8A/0.jpg)](https://www.youtube.com/watch?v=MYl8VByhM8A)

## Diodos (Normal, Zener y LED)

### Diodo normal
Un diodo es un componente semiconductor de dos terminales que funciona como una válvula de sentido único que deja pasar la corriente en solo una dirección, cuando quiere pasar en dirección contraria corta la corriente. Este en este caso si que tiene polaridad, y sí que importa donde conectes sus patillas. El ánodo, o patilla positiva, es por donde entra la corriente, y el cátodo, o patilla negativa, es por donde sale. Se puede identificar esta patilla porque tiene una banda o anillo pintado, normalmente de color gris, que la caracteriza. 

Su funcionamiento interno es el siguiente: Está hecho de un cristal semiconductor, generalmente silicio, dividido en zonas tratadas químicamente, denominando a esto unión P-N (una zona tipo P con falta de lectrones y la de tipo N que tiene exceso de elctrones). Si se conecta el positivo de la pila al ánodo y el negativo al cátodo, las cargas se empujan hacia el centro, la barrera interna se rompe y dejan pasar la corriente con facilidad. Si se conectan al revés, las cargas se separan hacia los extremos, la barrera interna se ensancha y no deja pasar la corriente. 

---

Aquí podemos ver una imagen y su símbolo eléctrico:

<p align="center">
<img src="Imágenes/Dominio Público/DIODO.jpg" width="300" height="300" />
</p>

<p align="center">
Lorenzo Manuel Latorre Martínez-Dominio Público
</p>

<p align="center">
<img src="Imágenes/Símbolos eléctricos/DIODO.jpeg" width="300" height="300" />
</p>

<p align="center">
Lorenzo Manuel Latorre Martínez-Dominio Público
</p>

---

### Diodo Zener
Este es un tipo de diodo especial diseñado para conducir la corriente en sentido contrario de forma controlada cuando se alcanza un voltaje específico, llamado tensión Zener, sin destruirse. Está hecho de lo mismo que un didod normal, solo que durante su fabricación se le añade una concentración de impurezas adicional. Si se conecta como un diodo normal, se obtiene la misma función, ahora si se conecta al contrario, activamos su función estrella. Si el voltaje de la corriente es menor que su tensión Zener (Zener de 5'1V que recibe 3V), bloquea la corriente como un diodo normal porque no llega al voltaje suficiente. En cambio, si el voltaje de la corriente supera la tensión Zener (por ejemplo, 9V), se produce el efecto Zener, el diodo abre paso y deja pasar la corriente hacia la tierra, haciendo que el voltaje en cada uno de sus extremos sea exactamente 5'1V, como hemos expuesto en el caso. 

---

Aquí podemos ver una imagen real y su símbolo eléctrico:

<p align="center">
<img src="Imágenes/Dominio Público/DIODO.jpg" width="300" height="300" />
</p>

<p align="center">
Tiene la misma forma que un diodo normal-Lorenzo Manuel Latorre Martínez-Dominio Público
</p>

<p align="center">
<img src="Imágenes/Dominio Público/ZENER.png" width="300" height="300" />
</p>

<p align="center">
Kormoran-CC BY-SA 3.0
</p>

---

### Diodo LED
El diodo LED es un tipo de diodo que emite luz cuando la corriente eléctrica pasa en el sentido correcto. Este tiene polaridad al igual que el resto de diodos, y se diferencia por la longitud de sus patillas. La patilla más larga es el ánodo y la corta el cátodo. Si se conectan al revés, no dejará pasar la corriente y no emitirá luz. A diferencia de los otros diodos, están hechos de materiales semiconductores especiales como el arseniuro de galio, fosfuro de galio o nitruro de galio e indio encapsulados dentro de una lente de resina epoxi transparente o coloreada. Funciona exactamente al igual que un diodo normal, solo que en normal la energía que se pierde se libera en forma de calor y en el LED se libera en forma de fotones, es decir, luz. El color del LED no depende del color del casquillo que lo proteja, sino del material semiconductor que lleve el chip interno. Para proteger al LED, siempre debe de ir acompañado de una resistencia en serie que limite la corriente, o se quemará.  

---

Aquí podemos ver una imagen real y su símbolo eléctrico:

<p align="center">
<img src="Imágenes/Dominio Público/LED.jpg" width="300" height="300" />
</p>

<p align="center">
Lorenzo Manuel Latorre Martínez-Dominio Público
</p>

<p align="center">
<img src="Imágenes/Símbolos eléctricos/LED.jpeg" width="300" height="300" />
</p>

<p align="center">
Lorenzo Manuel Latorre Martínez-Dominio Público
</p>

---

Antonio nos propuso la siguiente cuestión. Trataba de lo siguiente: Calcular el voltaje de la fuente de alimentación necesario para hacer funcionar un diodo LED azul, sabiendo que el diodo LED está protegido por una resistencia, teniendo en cuenta también la intensidad del LED. Cada un tiene sus valores, que nos dio Antonio a cada uno al azar. Debajo podemos ver el ejercicio propuesto con la fórmula a seguir. Lo único que debemos hacer es sustituir los valores que nos otorgó Antonio a cada uno. Mis valores fueron los siguientes: 

·LED de color azul con una intensidad de 0'02 A y un consumo de voltaje de 4'6 V. 

·Resistencia de 4 bandas: Rojo-Rojo-Marrón-Dorado. Esto equivale a 220 Ω, con una tolerancia de ±5%.

Ahora, debemos averiguar el voltaje que le debemos proporcionar al LED desde la fuente de alimentación, teniendo en cuenta los valores anteriores. 
Resistencia=(Voltaje<sub>fuente</sub>-Voltaje<sub>LED</sub>)/Intensidad<sub>LED</sub> ⟶ 220Ω=(V<sub>fuente</sub>-4'6V)/0'02A ⟶ 220Ω*0'02A+4'6V=V<sub>fuente</sub> ⟶ 9=V<sub>fuente</sub>

---

Como las variedades de los diodos están explicadas, pasamos directamente con las aplicaciones de uso:

·**Convertir corriente alterna en continua**

·**Protección de circuitos y componentes (Contra conexiones al revés, picos de motores y relés y sobretensiones)**

·**Estabilizar y fijar voltajes**

·**Iluminación, indicadores y pantallas**

## Transistores
Los transistores son un componente electrónico semiconductor con tres patillas cuya función principal es realizar la función de un interruptor controlado eléctricamente o amplificar una señal pequeña a una mucho mayor. Están hechos de cristal de silicio, como los diodos, pero en vez de tener dos zonas P-N, tiene 3 que se alternan, tratadas químicamente, pudiendo ser P-N-P o N-P-N (Mas utilizados). Sus tres patillas son el Colector (C), Base (B) y Emisor (E). Su explicación a continuación:

·**Colector (C):** Por aquí entra la corriente principal grande

·**Base (B):** Es lo que regula la salida de la otra señal. Si no se le aplica una señal aquí, la barrera se cierra y no permite el paso, pero si se le aplica una pequeña señal o voltaje, se abre la barrera interna y deja que pase una corriente desde el colector al emisor muchísimo más grande.

·**Emisor (E):** Por donde sale esa corriente.

---

Podemos ver una imagen real y su símbolo eléctrico:

<p align="center">
<img src="Imágenes/TRANSISTOR.jpg" width="300" height="300" />
</p>

<p align="center">
Lorenzo Manuel Latorre Martínez-Dominio Público
</p>

<p align="center">
<img src="Imágenes/Símbolos eléctricos/NPN.png" width="300" height="300" />
</p>

<p align="center">
Transistor NPN-Alejandro Reyes Delgado-Dominio Público
</p>

<p align="center">
<img src="Imágenes/Símbolos eléctricos/PNP.png" width="300" height="300" />
</p>

<p align="center">
Transistor PNP-Alejandro Reyes Delgado-Dominio Público
</p>

---

Principalmente, cumplen dos funciones:

·**Interruptor electrónico:** Permite encender o apagar una corriente muy grande usando una señal eléctrica muy pequeña.

·**Amplificador:** Recoge una señal muy débil y la convierte en una muchísimo mayor, manteniendo su forma. 

---

Aquí tenemos una imagen real y su símbolo eléctrico:

---

Tenemos dos variedades de familias grandes de transistores, que dentro tienen diferentes tipos:

·**Transistores bipolares:** Se controlan mediante una pequeña corriente que entra por la Base. Tienen las tres patillas que hemos mencionado antes, Colector, Base y Emisor.

   -**N-P-N:** Son los más comunes, se envía la corriente a la Base y luego el aumento se deja pasar desde el Colector al Emisor

   -**P-N-P:** Se utilizan menos, y se utilizan al revés, la base se conecta al negativo y la corriente pasa desde el Emisor al Colector.

·**Transistores de Efecto de Campo:** Se controlan mediante voltaje, y soportan cargas mucho más potentes sin apenas calentarse. Tienen tres patillas al igual que los otros, pero se llaman de diferente manera, Puerta o Gate (G), Drenador (D) y Surtidor (S).

   -**Canal N:** Se activan aplicando un voltaje positivo a la Puerta. 

   -**Canal P:** Se activan bajando el voltaje de la Puerta respecto al Surtidor.

---

En este caso, no realizamos una práctica como tal, pero si que cogimos cada uno un transistor y, utilizando un polímetro y una herramienta incluida en él, puedimos averiguar de qué tipo de transistor se trataba, y que ganancia se obtenía con él (con ganancia se refiero a las veces que se multiplicaba la potencia de la corriente cuando pasaba por el transistor). 

En este caso, me tocó un transistor con código CBC 548 C, en el que conseguí averiguar que era un transistor bipolar del tipo NPN con un valor de ganancia de 38. Básicamente, esa fue la práctica o situación a resolver.

---

Los transistores tienen muchos usos, pero estos son algunos de los principales que he encontrado:

·**Control de cargas desde microcontroladoras:** Por ejemplo, una placa de Arduino que aporta aproximadamente unos 20mA, con un transistor puede controlar bombas de aguas o relés de unos 12/24V

·**Electrónica digital y procesadores:** Los transistores, aunque no los veamos, están en todos lados. Si se combinan como interruptores ultrarrápidos, construyen las llamadas puertas lógicas o las memorias de cualquier ordenador o teléfono móvil.

·**Amplificación de audio y radio:** En los equipos de sonido, se amplifican las señales débiles para que tengan la suficiente potencia para mover un altavoz.

## Relés
Los relés son interruptores electromecánicos que se controlan mediante elcetricidad que permiten encender o apagar circuitos de alta potencia (como una bombilla de 230V o un motor grande) utilizando una señal eléctrica muy bajita (como por ejemplo 5, 6 o 9V), en los que ambos circuitos se mantienen completamente aislados el uno del otro. 

Un relé normal funciona por el elctromagnetismo, y tiene dos circuitos o partes internas que son totalmente independientes: 

·**Circuito de control (Bobina electromagnética):** Es un electroimán formado por un alambre de cobre enrollado con un núcleo de metal, cuando se le aplica un voltaje pequeño, este se activa y crea un campo magnético. 

·**Circuito de potencia (Contactos mecánicos):** Son unas láminas o placas de metal conductoras con un muelle que tienen tres terminales.

-**Común (COM):** La entrada principal del circuito que se quiere controlar.

-**Normalmente cerrado (NC):** Está tocando con COM cuando se encuentra apagado/en reposo.

-**Normalmente abierto (NA):** Cuando está en reposo, está separado de COM y solo se juntan cuando se activa el relé. 

---

Su funcionamiento es el siguiente: 

Primero, cuando está en reposo, el COM está conectado junto al NC, es decir, que la bobina/circuito de excitación no está activado. Por lo tanto, la corriente no puede pasar.

Segundo, cuando esta bobina se activa, se activa con ella el electroimán y atrae hacia él la pieza metálica del curcuito de excitación, se escucha un clic, por lo tanto, el muelle vence y se conecta el COM con el NA, por lo tanto permite el paso de la corriente.

Tercero, cuando el circuito de excitación vuelve al reposo, el NA se separa del COM y el NC vuelve junto al COM, impidiendo de nuevo el paso de la corriente. 

---

Aquí vemos una imagen real y su símbolo eléctrico:

<p align="center">
<img src="Imágenes/Dominio Público/RELÉ.jpg" width="300" height="300" />
</p>

<p align="center">
Lorenzo Manuel Latorre Martínez-Dominio Público
</p>

<p align="center">
<img src="Imágenes/Símbolos eléctricos/RELÉ.jpeg" width="300" height="300" />
</p>

<p align="center">
Lorenzo Manuel Latorre Martínez-Dominio Público
</p>

---

Existen diferentes variedades de los relés, las cuales las principales son las siguientes: 

·**Relé estándar:** El clásico de caja azul o negra con bobina y contactos físicos que hacen "clic". Es económico, soporta corriente alterna y continua, y aísla muy bien, pero tiene desgaste mecánico tras cientos de miles de activaciones. Dentro de estos, están los de 5 y 8 patillas. Los de 5 patillas solo tienen el circuito de excitación y un solo interruptor conmutador, sin embargo, los de 8 patillas tienen el circuito de excitación y dos interruptores conmitadores totalmente independientes.

·**Relé de estado sólido** No tiene bobina ni piezas móviles. Funciona por dentro usando semiconductores. Es totalmente silencioso, dura muchísimo más y cambia de posición rápidamente, aunque es más caro y se calienta más.

·**Relé Reed** Muy pequeño y rápido. Lleva dos láminas metálicas flexibles encerradas dentro de una ampolla de vidrio al vacío o con gas inerte rodeada por una bobina. Se usa en instrumentación y sensores magnéticos.

·**Relé biestable** Solo necesita un pulso breve de corriente para cambiar de posición y se queda bloqueado en ese estado (abierto o cerrado) sin gastar energía hasta que recibe otro pulso inverso. Ideal para sistemas con baterías.

---

Tienen distintas aplicaciones de uso:

·**Domótica y automatización del hogar:** Encender luces de casa, activar persianas eléctricas, calefacción o elementos de control desde el móvil.

·**Automoción:** En los coches hay cajas llenas de relés para activar elementos de mucho consumo usando interruptores pequeños en el salpicadero sin que pase mucha corriente por los mandos.

·**Protección y seguridad industrial:** Desconectar maquinaria pesada de forma segura o aislar circuitos de control delicados frente a altas tensiones.

---

### Circuito ejemplo de un relé
El objetivo del siguiente circuito es conseguir que un motor gire en una dirección u otra según la cantidad de luz que recibe un LDR, y por tanto, la resistencia que emite este. Existen dos partes del circuito: una que alimenta el circuito de excitación donde se encuentra la LDR que gestione la resistencia y el otro el circuito del relé que regula la polaridad en las diferentes situaciones del motor
<p align="center">
<img src="Imágenes/CIRUCUITO RELÉ.png" width="1000" height="800" />
</p>

<p align="center">
Lorenzo Manuel Latorre Martínez-Dominio Público
</p>

<p align="center">
<img src="Imágenes/CIRCUITO SIMBÓLICO RELÉ.PNG" width="1000" height="800" />
</p>

<p align="center">
Lorenzo Manuel Latorre Martínez-Dominio Público
</p>

---

Voy a ir paso a paso primero explicando la función que tiene cada componente en el circuito y posteriormente el circuito en su totalidad, es decir, qué pasos sigue:

·**Pila de 6V:** Suministra la tensión necesaria para alimentar la etapa de control, es decir, el circuito de excitación (la bobina del relé).

·**LDR:** Detecta el nivel de luz que hay en el ambiente y cambia su resistencia en función de la luz que haya (como ya sabemos, cuanta menos luz, más resistencia, y al revés).

·**Potenciómetro o en mi caso resistencia equivalente:** Actúa como un divisor de tensión trabajando con el LDR, que permite regular la cantidad de luz necesaria con la que se activa el circuito, pudiendo ser un potenciómetro o una resistencia equivalente.

·**Resistencia de 2'2KΩ:** Limita la corriente que circula a través del transmisor para que no se dañe.

·**Transistor NPN:** Actúa como interruptor, que activa la bobina del relé cuando recibe corriente, previamente permitiendo el paso de la corriente desde el colector al emisor. 

·**Diodo:** Protege al transistor al absorber la corriente inversa que genera la bobina del relé cuando se apaga o deja de estar alimentada.

·**Bobina del relé:** Es un electroimán, como he explicado antes, que cuando recibe corriente crea un campo magnético que cambia de posición las patillas del relé.

·**Contactos del relé:** Se abren y se cierran dependiendo de si la bobina está cargada o no. Son los encargados de cambiar el sentido del giro del motor dependiendo de los contactos activados en un momento concreto.

·**Fuente de alimentación dirigida a los comunes del relé:** Proporciona la energía al relé que mueve el motor.

·**Motor:** La electricidad que recibe desde el relé la transforma en movimiento, como ya sabemos.

---

Ahora paso a explicar paso a paso el funcionamiento del circuito. Ya conocemos la función que tiene cada componente, pero no como se conjuntan entre ellos:

1. La pila de 6V alimenta el circuito de control. A través de todos los componentes que vemos en el circuito se activa la bobina del relé. Proporciona una tensiuón contínua entre la parte de arriba (positivo) y parte de abajo (negativo) del circuito.

2. La LDR y el potenciómetro o resistencia equivalente dividen la tensión según la luz y la cantidad de resistencia estipulada. Según cuanta luz le llegue al LDR y según la cantidad de resistencia que tenga el potenciómetro o la resistencia fija, cambia la tensión en el punto medio que comparten.

3. La corriente llega a la base del transistor a través de la resistencia fija de 2'2KΩ. Si la tensión en ese punto medio anterior es la suficiente para que la base permita al emisor el paso de una corriente mayor, empieza a circular la corriente limitada por la resistencia.

4. EL transistor comienza a funcionar. Permite el paso de la corriente entre el emisor y el colector, la cual se dirige directamente hacia la bobina del relé.

5. Se activa la bobina del relé y genera ese campo magnético que acciona la plaquita de la bobina y cambia de posición las patillas del relé. Los contactos del relé pasan de estar en reposo a estar activos, del NC al NA. Para que se invierta el sentido de giro del motor, el positivo y el negativo que salen del motor tienen que estar en diferentes posiciones en los dos conmutadores de este relé en cuestión. Quiero decir, si en el primer conmutador el positivo del motor está en NC y el negativo en NA, en el otro conmutador tienen que estar al revés, positivo en NA y negativo en NC, para que al cambiar las patillas, se cambie el sentido de giro y también la polaridad con él.

6. Al cambiar de posición los conmutadores del relé, se invierte el sentido de giro del motor, cumpliendo el objetivo establecido con él.

7. Al dejarse de activar el transistor, es decir, la intensidad de la luz del LDR cambia, la bobina del relé se desactiva, las patillas de los conmuadores vuelven a su sitio, y la energía inversa que descarga la bobina del relé la recoge el diodo, protegiendo al transistor para que no se estropee.

---

Este sería básicamente el circuito en cuestión, y con esto finalizo mi apartado de electrónica analógica. Ha sido un proceso de aprendizaje bastante amplio con el que he aprendido mucho. Me ha aportado diferentes conocimientos que no conocía, y que me gustaría seguir ampliando. 



