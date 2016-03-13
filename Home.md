Proyecto-wtpc wiki!

** Proyecto I: Análisis sistemático de archivos de audio almacenados en directorios. **

Contenidos: Manipulación de archivos. Esto es útil  porque podrán generar gráficos, hacer alguna manipulación de señal usando librerías (scipy, numpy, matplotlib) y hacer algunos loop “inteligentes” sobre archivos. 
Objetivos:
Obligatorio

1) Tomar la carpeta con audios y hacer para cada uno de los archivos de  audio: señal vs tiempo, el sonograma (frec vs tiempo) y la envolvente. Adjunto un gráfico de sonido para que se entienda la idea.

2) Encontrar algún método que les permita comparar distintos archivos. Puede ser un método gráfico (comparando los gráficos obtenidos) o numérico.

Optativo

3) Podrían usar algunos patrones tipo templates de silabas de canto para comparar segmentos de la serie temporal y ver donde esta ese template, si es que esta en la serie. O sea, agarro una serie temporal, y busco alguno de los templates en la serie.

Para hacerlo automáticamente algunas ideas  son: analizando la similitud de los gráficos obtenidos y comparando por gráficos, o sea, como si uno hiciera reconocimiento de imágenes. 

Otra es aplicando algo de machine learning (me encantaría)


**Material útil:**

-Todas las paginas de documentación de Numpy, Scipy y matplotlib

http://www.birdsongs.it/songs/songspectro.asp

http://scikit-learn.org/
