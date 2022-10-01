En este documento se detallarán las modificaciones realizadas en el algoritmo IEmotions en Python él cual nos permite realizar la detección de rostros y emociones. La actualización que se hizo en el código permite mostrar el confidence de los rostros detectados.

***


**Proceso**

En el servidor desde PHP se hace una captura en la cuadrícula de la clase, esa imagen se pasa al algoritmo de Python 🡪 folder (imagen), esta se lee con OpenCV (CV2). Posteriormente se pasa la imagen a la función EmotionDetection esta cuenta los rostros > a 0.

Cuando se detecta el rostro, guarda los resultados en un arreglo por cada imagen.

Como primer paso, se hizo una revisión del algoritmo en Python.

Imagen

Actualmente no se guarda el confidence en la base de datos.

**Proceso 001. Modificar algoritmo para guardar _confidence_ en la base de datos**

**MTCNN** detecta los rostros, las  coordenadas de cada uno y su  confidence entre otros datos como keypoints que corresponden a la posición de ojos, nariz y boca.

Imagen

De cada rostro obtenemos las coordenadas con el índice ‘box’ y de igual manera con el índice ‘confidence’ obtenemos el confidence.

**Proceso 002. Modificar algoritmo AWS para guardar confidence en la base de datos**

1. Creación de un cliente para lograr la conexión.
2. Identificar la región donde se encuentra la cuenta y obtener los archivos.
3. Se obtienen los bytes de la imagen con la función ‘fread’ para posteriormente analizarlos con la función ‘detectFaces’ de AWS.

Una vez analizado por AWS, obtenemos la información de coordenadas, emotions y confidence de cada rostro.
Para obtener las coordenadas utilizamos el índice ´BoundingBox’, para las emociones el índice ‘Emotions’ y finalmente para confidence el índice ‘confidence’.

Imagen

