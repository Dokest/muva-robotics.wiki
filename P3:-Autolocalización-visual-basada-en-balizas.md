# Introducción
Esta práctica consistía en el cálculo de una estimación de la posición de la cámara utilizando _frames_ de video, en concreto se ha utilizado un video grabado con anterioridad.

# Desarrollo
Para el desarrollo de la práctica se ha utilizado OpenCV, que gracias a sus funciones de calibración y optimización.

# Problemas encontrados
Algunos de los problemas que han surgido a lo largo de la realización de la práctica han sido:
## _Matplotlib_ dibuja muy lento con _imshow_
Este problema me surgía al intentar visualizar los resultados, y se debía a que se estaba usando un plot con dos "axes", pero el que representa a la imagen no se estaba limpiando entre ejecuciones del bucle por lo que cada vez iba más lento.



