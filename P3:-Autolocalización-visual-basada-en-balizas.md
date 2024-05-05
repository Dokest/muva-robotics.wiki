# Introducción
Esta práctica consistía en el cálculo de una estimación de la posición de la cámara utilizando _frames_ de video, en concreto se ha utilizado un video grabado con anterioridad.

Enlace al resultado: [link](https://urjc-my.sharepoint.com/:v:/g/personal/j_morenof_2019_alumnos_urjc_es/EUoPAVDLNj5Ng_kUKhXtPGgBf1uxfZAbaI2HKl9E_R9lag?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=fdyp8O)

# Desarrollo
Para el desarrollo de la práctica se ha utilizado OpenCV, por sus funciones de calibración y optimización. Y como marcadores se han utilizado marcadores ARUCO.

## Calibración
Lo primero que es necesario realizar es una calibración de la cámara a usar. Para ello se han tomado múltiples imágenes de una plantilla CHARUCO. El programa proporcionado cuenta con un script de calibración que dadas las imagenes realiza la calibración y guarda en disco dos archivos. Por un lado se guarda la matriz de la cámara y por otro lado se guardan unos coeficientes que devuelve OpenCV.

## Estimación de la posición
El script de calibración comienza con la carga del video sobre el cual se va a estimar la posición. El programa esta desarrollado de forma que se pueda cambiar fácilmente entre el _source_ del video ya sea uno pre-grabado o uno que se grabe en el momento.

A partir de los datos de calibración ya cargados y el frame actual, se procede primero a la detección del marcador ARUCO, y después a la optimización del problema de estimación. El planteamiento del problema de optimización es posible gracias a la relación entre el tamaño en la imagen (en pixeles) del marcador detectado, y el conocimiento del tamaño real del mismo marcador. Como se puede ver en la siguiente imagen, el marcador ARUCO se está detectando correctamente.

![image](https://github.com/Dokest/muva-robotics/assets/35165785/51b764e6-5acf-4540-b760-bddd5ac08bd1)

En mi caso, el tamaño real del marcador no es exacto, debido a que se ha realizado zoom sobre la imagen del marcador en la pantalla de la tableta donde se muestra el marcador, aun así el resultado es muy cercano a la realidad. Para mostrar esto, se le da la vuelta al problema, y una vez detectados los puntos en la imagen y conociendo los puntos 3D, se reproyectan los puntos 3D para ver como de cerca están:

![image](https://github.com/Dokest/muva-robotics/assets/35165785/d8ad9b00-4b67-4401-9dcf-88716d69e910)

Otra forma de comprobar que se está obteniendo una solución con sentido espacial es dibujar los ejes sobre la imagen, para ello, OpenCV dispone de una función llamada _drawFrameAxes_, que nos permite realizar la siguiente visualización:

![image](https://github.com/Dokest/muva-robotics/assets/35165785/64569e17-f7d9-4315-a738-e212505839a1)

Una vez que el problema de optimización nos devuelve unos valores, el programa dispone de una cola que permite mostrar un trazo histórico de por donde ha pasado la cámara en los últimos 20 frames. Por último, se muestran también los ejes de la cámara, así como una pirámide que muestra la orientación de la misma.

Enlace al resultado: [link](https://urjc-my.sharepoint.com/:v:/g/personal/j_morenof_2019_alumnos_urjc_es/EUoPAVDLNj5Ng_kUKhXtPGgBf1uxfZAbaI2HKl9E_R9lag?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=fdyp8O)

# Problemas encontrados
Algunos de los problemas que han surgido a lo largo de la realización de la práctica han sido:
## _Matplotlib_ dibuja muy lento con _imshow_
Este problema me surgía al intentar visualizar los resultados, y se debía a que se estaba usando un plot con dos "axes", pero el que representa a la imagen no se estaba limpiando entre ejecuciones del bucle por lo que cada vez iba más lento.



