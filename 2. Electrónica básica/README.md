<p align="center">
<img src="Imágenes/Electrónica básica 2.png" width="300" height="300" />
</p>

# Electrónica básica
Bienvenidos a este segundo proyecto de la asignatura, Electrónica básica. Aquí vamos a ver y analizar los distintos componentes que podemos utilizar en un circuito. Vamos a dividir este README en varios apartados en referencia a cada componente. Nos vamos a centrar en qué son, para qué sirven, su funcionamiento interno, su símbolo eléctrico, una imagen real, algunas aplicaciones o usos que les podamos dar y las distintas variedades que tienen: 

## Resistencias fijas
Las resistencias fijas son un componente electrónico y su función principal es oponerse al paso de la corriente eléctrica con un valor de resistencia único y constante que no se puede cambiar. Esta, transforma parte de la energía en calor y provoca una caída de tensión en sus extremos. Este valor ya viene de fábrica, y no se puede modificar. Para eso ya tenemos las resistencias variables, que veremos ahora. Por dentro están compuestas por un núcleo aislante de cerámica cubierto por una capa de material resistivo, como el carbono o alguna aleación metálica, conectado a las dos patillas y protegido finalmente por una capa de pintura o resina. Justo debajo podemos ver una imagen de una resistencia fija, en la que nos podemos fijar que tiene dos patillas y diferentes líneas de color, las cuales veremos posteriormente:

<p align="center">
<img src="Imágenes/RESISTENCIA RRBG.png" width="300" height="300" />
</p>

Al contrario que otros componentes, estas no tienen polaridad, esto quiere decir que da igual en que sentido pongas sus dos patillas que tiene, puedes conectarlas al positivo y negativo o al revés. Su unidad de medida son los ohmios (Ω), que miden la cantidad de resistencia, como su nombre indica, que se opone a la corriente. Podemos identificar cuantos ohmios tiene según las bandas de color que he mencionado antes. Según el color, obtienen un valor u otro. Para eso, podemos fijarnos en una tabla de referencia con la que identificamos los valores fácilmente, con los distintos códigos de color y la tolerancia, que explicaré ahora. Podemos ver una imagen justo debajo:

<p align="center">
<img src="Imágenes/CÓDIGOS DE COLOR RESISTENCIAS.png" width="500" height="500" />
</p>

Las resistencias fijas suelen tener 4 bandas, pero hay algunas que tienen 5. Estas bandas, como podemos observar en la imagen, sirven para indicar el valor de la resistencia:

**·1ª banda: Cifra de valor**

**·2ª banda: Cifra de valor**

**·3ª banda: Multiplicador de cifras según el color (se añaden tantos ceros como indique el color). En el caso de que se trate de una resistencia de 5 bandas, esta 3ª banda se utilizaría también como cifra de valor.**

**·4ª banda: Indica la tolerancia (error que puede cometer el valor de la resistencia en cuanto al valor supuesto). En el caso de que se trate de una resistencia de 5 bandas, esta 4ª banda se utilizaría como multiplicador.**

**·5ª banda (en el caso de que exista una quinta banda): Indica la tolerancia.**

Después de toda la explicación que nos dio Antonio, nos dio una resistencia a cada uno y nos dijo que averiguáramos el valor de esta, y comprobáramos si su tolerancia se cumplía. En mi caso, me tocó una resistencia con las siguientes bandas de color: ROJO-ROJO-MARRÓN-DORADO. Siguiendo el código de colores, tenemos que la primera banda roja (valor significativo) corresponde al número 2; la segunda banda, roja también (valor significativo), toma el número 2 al igual que la otra; la tercera banda, de color marrón, indica el número de ceros que tenemos que incluir al valor, siendo marrón incluye solo uno; por último, la cuarta banda indica la tolerancia, que en este caso es dorada, con una tolerancia del ±5%. 

El supuesto valor de la resistencia era de 220Ω, pero cuando medí sus valores con el polímetro me dio 218Ω. Podemos comprobar comprobamos la tolerancia de la resistencia, debemos seguir el proceso matemático siguiente: 5% de X= (X*5)/100. Este valor es el error que se puede cometer en cuanto al valor total de la resistencia, por arriba o por abajo. Vamos a calcular lo que puede variar el valor de la resistencia en mi caso: 5% de 220=(200*5)/100=11Ω. Este valor que nos da, como he mencionado antes, puede variar por encima o por debajo, es decir, que la resistencia puede estar entre los 231Ω y los 209Ω, si sumamos o restamos 11 al valor que nos indica la resistencia. Como el valor medido con el polímetro es de 218Ω, la tolerancia se cumple correctamente.

## Resistencias variables (Potenciómetro, NTC, PTC, y LDR)

### Potenciómetro
Valor total del potenciómetro=435k
Patilla izquierda=240k 
" derecha= 103k

### LDR

830 Ω con luz ambiental
3450 Ω con luz tapada

### NTC

### PTC

## Condensadores
Un condensador es un componente electrónico pasivo con dos terminales que almacena energía de forma temporal en un campo eléctrico. Existen dos tipos de condensadores según sus terminales. Unos tienen polaridad, es decir que tienes que conectar un terminal al positivo y otro al negativo, y no se puede cambiar. Y los otros no tienen polaridad, es decir, da igual donde conectes el positivo y negativo, no interfiere. Por dentro, están compuestos de dos tiras de aluminio, y entre estos hay una tira de papel o cerámica que actúa como aislante. 

Al aplicarle un voltaje, las cargas eléctricas se acumulan en las placas. Este no es como la batería, no almacena la energía con procesos químicos, sino de manera electroestática. Esto le permite cargar y descargar la energía de forma rápida. Su capacidad de guardar la carga eléctrica se mide en Faradios (F). Normalmente, no se suelen medir en así, se suelen medir en microfaradios (µF) o milifaradios (mF). Aquí podemos observar una imagen sobre el condensador: 

<p align="center">
<img src="Imágenes/CONDENSADOR.jpg" width="300" height="400" />
</p>

Medición de tiempo de apagado del LED: 7,12";7,13";7,08";7,58";7,34";7,46"- Media total: 7,29" 


[![](https://img.youtube.com/vi/MYl8VByhM8A/0.jpg)](https://www.youtube.com/watch?v=MYl8VByhM8A)

## Diodos (Normal, Zener y LED)

### Diodo normal

### Diodo Zener

### Diodo LED

Antonio nos propuso la siguiente cuestión. Trataba de lo siguiente: Calcular el voltaje de la fuente de alimentación necesario para hacer funcionar un diodo LED azul, sabiendo que el diodo LED está protegido por una resistencia, teniendo en cuenta también la intensidad del LED. Cada un tiene sus valores, que nos dio Antonio a cada uno al azar. Debajo podemos ver el ejercicio propuesto con la fórmula a seguir. Lo único que debemos hacer es sustituir los valores que nos otorgó Antonio a cada uno. Mis valores fueron los siguientes: 

·LED de color azul con una intensidad de 0'02 A y un consumo de voltaje de 4'6 V. 
·Resistencia de 4 bandas: Rojo-Rojo-Marrón-Dorado. Esto equivale a 220 Ω, con una tolerancia de ±5%.

Ahora, debemos averiguar el voltaje que le debemos proporcionar al LED desde la fuente de alimentación, teniendo en cuenta los valores anteriores. 
Resistencia=(Voltaje<sub>fuente</sub>-Voltaje<sub>LED</sub>)/Intensidad<sub>LED</sub> ⟶ 220Ω=(V<sub>fuente</sub>-4'6V)/0'02A ⟶ 220Ω*0'02A+4'6V=V<sub>fuente</sub> ⟶ 9=V<sub>fuente</sub>

## Transistores
Distribución NPN (No penetra) Código CBC 548 C. 38 veces de ganancia.

## Relés
Los relés son un componente electrónico

### Circuito ejemplo de un relé
El objetivo del siguiente circuito es conseguir que un motor gire en una dirección u otra según la cantidad de luz que recibe un LDR, y por tanto, la resistencia que emite este. Existen dos partes del circuito: una que alimenta el circuito de excitación donde se encuentra la LDR que gestione la resistencia y el otro el circuito del relé que regula la polaridad en las diferentes situaciones del motor
<p align="center">
<img src="Imágenes/CIRUCUITO RELÉ.png" width="1000" height="800" />
</p>

<p align="center">
<img src="Imágenes/CIRCUITO SIMBÓLICO RELÉ.PNG" width="1000" height="800" />
</p>

