![Portada](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/Portada.png)

# Índice
> * [Introducción](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/_new#:~:text=%C3%8Dndice-,Introducci%C3%B3n,-Informaci%C3%B3n%20t%C3%A9cnica%20usada)
> * [Versión para Windows y Linux](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki#versi%C3%B3n-para-windows-y-linux)
> * [Información técnica usada.](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/_new#:~:text=%C3%8Dndice-,Introducci%C3%B3n,-Informaci%C3%B3n%20t%C3%A9cnica%20usada)
> * [¿Cómo funciona la Aplicación?](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/Paisajes-Sonoros-Wiki#c%C3%B3mo-funciona-la-aplicaci%C3%B3n)
> * [Diario de Desarrollo.](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/Paisajes-Sonoros-Wiki#diario-de-desarrollo)
> * [Páginas usadas para la Aplicación](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki#p%C3%A1ginas-usadas-para-la-aplicaci%C3%B3n)

# Introducción


* El objetivo principal de esta aplicación es la de **recoger los resultados de los cuestionarios sobre Paisajes Sonoros**. Además de la aplicación, existirá una página web por si algún sistema operativo no soporta la "***app***" de forma  que se pueda realizar la encuesta.

* Estos cuestionarios consisten en escuchar uno o varios audios y responder a las preguntas generadas por la aplicación. Estos audios deben ir acompañados de apoyo visual aunque este apoyo puede ser simplemente una imagen.

* Después de que el encuestado acabe de responder a todas las preguntas y decida terminar el cuestionario, la aplicación guarda la información recogida en un archivo para su posterior análisis. 

* Esta aplicación está desarrollada gracias a un paquete de **node.js** llamado ***Electron*** el cuál permite crear aplicaciones de escritorio con interfaces gráficas usando las mismas tecnologías que se usan para la creación de las páginas web: **HTML, Javascript y CSS**. Esta aplicación por ahora NO es multiplataforma garantizando de momento que se puede usar en el sistema operativo **Windows**.

* Si el usuario detecta cualquier error y desea compartirlo para mejorar el desarrollo futuro de la aplicación se recomienda abrir una incidencia (_new issue_) en este enlace: [Inciencias](https://github.com/SalcedoManuel/Paisajes-Sonoros/issues) y marcar como etiqueta la opción _bug_. 

* Si por el contrario tiene una duda que no resuelve ni el manual de ayuda ni esta wiki, por favor escríbame a este correo: m.salcedoa.2016@alumnos.urjc.es . También puede abrir una [incidencia](https://github.com/SalcedoManuel/Paisajes-Sonoros/issues) y seleccionar como etiqueta la opción _question_.

# Versión para Windows y Linux

* A continuación se muestra el enlace para descargar la versión de **Windows**: [Descargar archivo](https://drive.google.com/file/d/1k3QUy5WkDqGxpIiXzLPgqOSsLq4yndJJ/view?usp=sharing)

* En cambio, si se desea la versión de **Linux**, pulse aquí [Descargar archivo](https://drive.google.com/file/d/1dU7R4nT4_KijVsCHRGurw6ZKQkL0vMub/view?usp=sharing)

* Se han creado dos versiones de cuestionarios online. El primero el contenido es solo de Audio y en el otro el contenido es de audio más apoyo visual.

## Cuestionario SOLO AUDIO:
* Pulse en en enlace de abajo para abrir el fichero JSON del cuestionario. Para introducirlo en la aplicación solo tendrá que copiar la URL y pegarla en la aplicación en la sección asignada para ello y luego SoundscapeApp se encargará de todo.

>[Cuestionario SOLO AUDIO](https://raw.githubusercontent.com/SalcedoManuel/Paisajes-Sonoros/main/resources/quiz_files/Online-Audio.json)

## Cuestionario AUDIO Y VÍDEO:
* Pulse en en enlace de abajo para abrir el fichero JSON del cuestionario. Para introducirlo en la aplicación solo tendrá que copiar la URL y pegarla en la aplicación en la sección asignada para ello y luego SoundscapeApp se encargará de todo.
>[Cuestionario AUDIO+VIDEO](https://raw.githubusercontent.com/SalcedoManuel/Paisajes-Sonoros/main/resources/quiz_files/Online-Video.json)


# Información técnica usada.
> La información técnica usada consiste en los estándares o normas empleadas para la creación de la aplicación.
* ISO 12913-1
* ISO/DIS 12913-2
* ISO/TS 12913-3

# ¿Cómo funciona la aplicación?
> ***La aplicación está actualmente en desarrollo. Por lo tanto, las referencias que se hagan en este apéndice pueden ser alteradas con el paso del tiempo.***

Nada más ejecutar el programa aparecerá ante el usuario el menú sin estar en modo administrador. De esta forma el usuario que se descargue la app tendrá más sencillo el poder realizar el cuestionario que quiera al haber solo una opción disponible  

|![Página provisional](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/menu_principal_sin_modo_admin.PNG)|
|----------------------|
|Figura 1. Página inicial de la Aplicación sin el Modo Administración.|


|![Página provisional](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/menu_principal_con_modo_administrador.PNG)|
|----------------------|
|Figura 2. Página inicial de la Aplicación con el Modo Administración activado|

|![index_html](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/index_html2.PNG)|
|----------------------|
|Figura 3. Página inicial mostrando la opción rellenar cuestionario|

|![index_html](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/index_html3.PNG)|
|----------------------|
|Figura 4. Página inicial mostrando la opción mostrar resultados|


Después del inicio de la aplicación, se muestra al usuario varias opciones:

1. **Contacto**: Botón que muestra una dirección de correo de contacto.
2. **Ajustes**: Esta característica sirve para dos funciones claves, la primera es la de resetear el archivo donde se guarda la información más importante de la aplicación y la segunda es la de activar o desactivar el "Modo Root", este modo es muy útil cuando se tienen que realizar muchos cuestionarios seguidos eliminando opciones al encuestado facilitándole la tarea de rellenar el cuestionario. 
4. **Ayuda**: Al pulsar, el sistema explica lo que hacen las funciones principales sin necesidad de tener que volver al menú principal.

A continuación se muestran las tres funciones principales.
 
5. **Crear un Cuestionario**: Esta función sirve para generar un cuestionario personalizado de forma que el usuario pueda introducir los archivos de audio, video o imágenes que desea usar. Además, se pueden modificar las preguntas que el usuario quiere hacerle al encuestado. En caso de que no se quiera modificar ni añadir nada se puede crear uno por defecto.

|![Página principal de la sección Crear tu Cuestionario](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/crear_tu_cuestionario_html.PNG)|
|--------------------------------------------------------------------------------------------|
| Figura 5. Se muestra la sección "Crear tu Cuestionario" |

* En el primer punto se debe añadir el nombre del Cuestionario de forma que se pueda distinguir cada cuestionario. 

*  En el segundo punto se introduce si los recursos serán online o serán ficheros en local.

* En el tercer punto aparecen dos opciones desplegables, en la de la izquierda (desplegada) se pulsará sobre el número que marque cuántos paisajes sonoros habrá. En la segunda opción aparece los sistemas de grabación o el número de grabaciones que se harán por cada lugar. Ambos valores se mostrarán de inicio como el de la derecha sin desplegar, solo cuando se sitúa el ratón por encima de uno de ellos se muestran la opciones. Se decidió de origen capar tanto el número de lugares como las grabaciones por lugar a **3** cada uno. Esto hace solo sea necesario como máximo introducir 9 archivos de audio y de apoyo visual.
>* Después de introducir todos los valores (Si no se modifica el valor de lugares, no se pasa al siguiente paso) se pulsa el botón "Iniciar recogida de archivos".
Una vez iniciado el proceso de recogida se puede volver un paso atrás a través del botón "Modificar número de audios". Como se puede pareciar en la Figura 6.

|![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/crear_tu_cuestionario_html4.PNG)|
|---------------|
|![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/crear_tu_cuestionario_html5.PNG)|
|---------------|
|![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/crear_tu_cuestionario_html7.PNG)|
|----------------------------------------------------------------|
| Figura 6. Se muestra la apariencia de la recogida de archivos. |


* De esta forma el usuario puede asignar fácilmente cada archivo a cada escenario. Además, el usuario deberá introducir el nombre de cada escenario de forma que a la hora de realizar el test el usuario tenga mayor facilidad para resolverlo al saber a que escenario corresponde cada audio. Si los archivos introducidos son correctos tanto en número como en el formato aparecerá un "tick" verde de forma que el usuario pueda ver que todo está correcto. En el formato de la parte "Videos" se admite tanto imágenes como videos.

*  A continuación se muestra como quedaría si se hubiesen introducido todos los ficheros correctamente.


|![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/crear_tu_cuestionario_html9.PNG)|
|-------------------|
| Figura 7. Ejemplo de una recogida de ficheros de 3 Escenarios y un sistema de grabación |


>* Después de introducir los archivos, en la parte inferior de la página se puede apreciar que aparecen las preguntas que el usuario tendrá que responder a su vez. Esto facilita a que el creador del cuestionario pueda adaptar tanto los contenidos multimedia a las preguntas. El usuario deberá rellenar la primer pregunta de la parte 4 con el lugar de estudio y la zona de estudio.

| ![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/crear_tu_cuestionario_html8.PNG) |
|-----------------------------------------------------|
| Figura 8. Preguntas del Cuestionario |

> * Después se pulsa el botón de "Finalizar", acabando con la creación del test.

6. **Rellenar un Cuestionario**: Esta característica sirve para que los encuestados puedan hacer los cuestionarios previamente creados. 

| ![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/rellenar_un_cuestionario_html.PNG) |
|-----------------------------------------------------|
| Figura 9. Opciones del Cuestionario |

| ![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/rellenar_un_cuestionario_html10.PNG) |
|-----------------------------------------------------|
| Figura 10. Opciones del Cuestionario Online |

> * La opción de la izquierda sirve para introducir las direcciones de los cuestionarios online pudiendo introducir un cuestionario ajeno sin necesidad de descargar nada (ya lo hace la aplicación por nosotros).

> * La opción del centro "Iniciar Recogida de Datos" comienza el cuestionario que ya se ha elegido anteriormente. En caso de no haber hecho ninguno antes no se activará esta función al no haber ninguno hecho.

> * La opción de la derecha "Buscar Cuestionarios Creados" muestra todos los cuestionarios ya creados y que son aptos para ser rellenados. Luego el usuario selecciona el cuestionario que quiera hacer.
   
| ![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/rellenar_un_cuestionario_html2.PNG) |
|-----------------------------------------------------|
| Figura 11. Opciones del Cuestionario y los cuestionarios válidos para rellenar |

Luego de haber seleccionado el Cuestionario se muestran las preguntas generales al participante:
| ![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/rellenar_un_cuestionario_html3.PNG) |
|-----------------------------------------------------|
| Figura 12. Preguntas Generales del Cuestionario |

| ![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/rellenar_un_cuestionario_html3-1.PNG) |
|-----------------------------------------------------|
| Figura 13. Instrucciones para rellenar el cuestionario |

> * Como se puede apreciar aparece en la imagen de la Figura 12 el código QR sirve para facilitar el descargar la aplicación. El usuario podrá introducir la puntuación de manera manual o usando las flechas.

| ![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/rellenar_un_cuestionario_html4.PNG) |
|-----------------------------------------------------|
| Figura 14. Preguntas sobre el Escenario |

Luego de las preguntas sobre el escenario se pasan a las preguntas sobre las grabaciones. En este apartado aparecen los contenidos auditivos y multimedia con sus respectivas preguntas. En la Figura 15 se puede observar los audios de apoyo y para escucharlos es muy fácil, pulsar en la flecha o en las palabras y luego pulsar al botón de play.

| ![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/rellenar_un_cuestionario_html5.PNG) |
|-----------------------------------------------------|
| Figura 15. Audios de apoyo|
| ![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/rellenar_un_cuestionario_html7.PNG) |
|-----------------------------------------------------|
| Figura 16. Audios de apoyo desplegados|

Al acabar de rellenar todas las preguntas sobre los lugares y sobre las grabaciones llegan las preguntas sobre la relación del encuestado con el escenario o el entorno. En ella como se puede ver en la Figura 17 están las dos preguntas que hablan sobre ello, incluida la "modificada".

| ![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/rellenar_un_cuestionario_html6.PNG) |
|-----------------------------------------------------|
| Figura 17. Preguntas genéricas|

> * En caso de no haber marcado correctamente algunas de las preguntas la APP te mandará un mensaje emergente indicando cuales no se han rellenado de manera satisfactoria.

Finalmente se podrá dar al botón de finalizar para acabar el cuestionario. A continuación aparecerá lo mostrado en la Figura 18.

> * Como bien aparece ahí el botón "Exportar fichero" sirve para extraer el fichero y no guardarlo en la propia aplicación. Es muy útil si lo que se desea es hacer solo un cuestionario.

> * La otra opción se encarga de almacenarlo en la app juntándolos con todos aquellos que pertenezcan a este cuestionario.

Una vez seleccionado una de las dos opciones se da por cerrado completamente el rellenado del cuestionario.

| ![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/rellenar_un_cuestionario_html8.PNG) |
|-----------------------------------------------------|
| Figura 18. Página de Cuestionario rellenado satisfactoriamente y esperando a ser como será guardado|

7. **Mostrar Resultados**: El objetivo de esta parte es la de enseñar los datos recogidos para facilitar su posterior análisis de forma que la aplicación cumpla su función de facilitar la recogida y el análisis de los datos. La propia ISO/TS 12913-3:2019(E) muestra como deben ser las representaciones gráficas de los resultados.

A continuación, se muestra página que muestra los resultados de los Cuestionarios.
|![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/mostrar_resultados_html.PNG)|
|----------------------|
|Figura 20. Página principal de "Mostar Resultados de los Cuestionarios".|

Para observar los cuestionarios que se han realizado al menos una vez es necesario pulsar el botón "Cargar Resultados".
|![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/mostrar_resultados_html2.PNG)|
|------------|
|Figura 21. Cargar los Resultados del Cuestionario.|

Para observar los cuestionarios que se han realizado al menos una vez es necesario pulsar el botón "Cargar Resultados".
|![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/mostrar_resultados_html2.PNG)|
|------------|
|Figura 22. Cargar los Resultados del Cuestionario.|


Después de clickear la opción para mostrar los resultados en la tabla aparecerán ordenados dependiendo de la fecha de realización.

|![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/mostrar_resultados_html3.PNG)|
|-----------------|
|Figura 17. Resúmenes de los Resultados.|

Además de enseñar un resumen rápido de los resultados se puede observar los resultados de cada pregunta, mostrando en cada una de ellas el número de participantes que seleccionaron esa opción y el porcentaje en relación al total.

|![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/mostrar_resultados_html4.PNG)|
|-------------|
|Figura 18. Resultados sobre la pregunta "Edades de los Participantes"|

|![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/mostrar_resultados_html6.PNG)|
|------------|
|Figura 19. Resultados a la pregunta "¿Conoces el escenario?"|

También se puede apreciar el resumen de las preguntas genéricas en el que en una columna se pondrá la toma que más se asemeja a la descripción y en la columna de la derecha la toma que menos cumple.

|![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/mostrar_resultados_html7.PNG)|
|--------|
|Figura 20. Resumen de las Preguntas Genéricas|

Una de las representaciones que aparecen en la ISO/TS 12913-3:2019 es el diagrama que aparece en la Figura 21.
Este diagrama es muy útil para observar si la toma es caótica, monótona o vibrante...

|![Ejemplo de una representación gráfica.](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/grafico_image.PNG)|
|----------------------|
|Figura 21. Representación gráfica mostrada en la ISO/TS 12913-3:2019|

## ¿Cómo se calcula el diagrama?

Pues siguiendo lo enunciado en la ISO/TS 12913-3 el diagrama es una representación de dos fórmulas.
>*FÓRMULA A*: Pleasantness = (pleasant - annoying) + cos(45º)x(calm - chaotic) + cos(45º)x(vibrant - monotonous)
>
>*FÓRMULA B*: Eventfulness = (eventful - uneventful) + cos(45º)x(chaotic - calm) + cos(45º)x(vibrant - monotonous)

Después del cálculo se obtendrá un valor el cuál habrá que normalizar, para ello se procede a dividir cada valor de cada fórmula por el valor máximo que puede obtener de cada fórmula que es *1+√2*.

Ahora que se posee el valor de cada fórmula hay que averiguar a que cuadrante pertenece ese valor, si al cuadrante "Vibrante", al cuadrante "Calma", al cuadrante "Monótono" o al cuadrante "Caótico".

**¿Cómo sabemos a qué cuadrante pertenece?**

Para saberlo se debe comparar los valores antagonistas principales. Estos valores son: 
>Eventful
>
>Uneventful
>
>Pleasant
>
>Annoying

Si el valor de Eventful es mayor que el valor de Uneventful y el valor de Annoying es mayor al valor de Pleasant el valor está en el cuadrante de arriba a la izquierda.

Si el valor de Eventful es mayor que el valor de Uneventful y el valor de Pleasant es mayor al valor de Annoying el valor está en el cuadrante de arriba a la derecha.

Si el valor de Uneventful es mayor que el valor de Eventful y el valor de Pleasant es mayor al valor de Annoying el valor está en el cuadrante de abajo a la derecha.

Si el valor de Uneventfull es mayor que el valor de Eventful y el valor de Annoying es mayor al valor de Pleasant el valor está en el cuadrante de abajo a la izquierda.

Conociendo el cuadrante correspondiente se calcula el ángulo que forma la componente Pleasantness y la componente Eventfulness a través de la arcotangente. Este ángulo se multiplica con los puntos normalizados

|![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/mostrar_resultados_html8.PNG)|
|--------------|
|Figura 22. Representación del diagrama de la ISO/TS 12913-3:2019 en la aplicación.|

# Diario de Desarrollo.
## [Diario de Desarrollo 1 [23/06/2022]](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/Diario-de-Desarrollo#diario-de-desarrollo-1-23062022)
## [Diario de Desarrollo 2 [23/06/2022]](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/Diario-de-Desarrollo#diario-de-desarrollo-2-23062022)
## [Diario de Desarrollo 3 [23/06/2022]](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/Diario-de-Desarrollo#diario-de-desarrollo-3-23062022)
## [Diario de Desarrollo 4 [23/06/2022]](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/Diario-de-Desarrollo#diario-de-desarrollo-4-23062022)
## [Diario de Desarrollo 5 [24/06/2022]](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/Diario-de-Desarrollo#diario-de-desarrollo-5-24062022)
## [Diario de Desarrollo 6 [02/07/2022]](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/Diario-de-Desarrollo#diario-de-desarrollo-6-02072022)
## [Diario de Desarrollo 7 [03/07/2022]](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/Diario-de-Desarrollo#diario-de-desarrollo-7-03072022)
## [Diario de Desarrollo 8 [04/07/2022]](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/Diario-de-Desarrollo#diario-de-desarrollo-8-04072022)
## [Diario de Desarrollo 9 [04/07/2022]](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/Diario-de-Desarrollo#diario-de-desarrollo-9-04072022)
## [Diario de Desarrollo 10 [04/07/2022]](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/Diario-de-Desarrollo#diario-de-desarrollo-10-04072022)
## [Diario de Desarrollo 11 [05/07/2022]](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/Diario-de-Desarrollo#diario-de-desarrollo-11-05072022)
## [Diario de Desarrollo 12 [06/07/2022]](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/Diario-de-Desarrollo#diario-de-desarrollo-12-06072022)
## [Diario de Desarrollo 13 [13/07/2022]](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/Diario-de-Desarrollo#diario-de-desarrollo-13-13072022)
## [Diario de Desarrollo 14 [08/07/2022]](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/Diario-de-Desarrollo#diario-de-desarrollo-14-14072022)
## [Diario de Desarrollo 15 [09/07/2022]](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/Diario-de-Desarrollo#diario-de-desarrollo-15-09072022)
## [Diario de Desarrollo 16 [13/07/2022]](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/Diario-de-Desarrollo#diario-de-desarrollo-16-13072022)
## [Diario de Desarrollo 17 [14/07/2022]](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/Diario-de-Desarrollo#diario-de-desarrollo-17-14072022)
## [Diario de Desarrollo 18 [15/07/2022]](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/Diario-de-Desarrollo#diario-de-desarrollo-18-15072022)
## [Diario de Desarrollo 19 [17/07/2022]](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/Diario-de-Desarrollo#diario-de-desarrollo-19-17072022)

# Páginas usadas para la Aplicación
* [Lectura de archivos.](https://developer.mozilla.org/en-US/docs/Web/API/FileList)
* [Lectura de un valor text](https://developer.mozilla.org/es/docs/Web/HTML/Element/input/text)
* [Convertir a número entero](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Number/parseInt)
* [Buscar un carácter en un string](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String/indexOf)
* [Eliminar un carácter de una cadena de texto](https://midu.dev/elimina-primer-caracter-string-javascript/)
* [Insertar solo números](https://developer.mozilla.org/es/docs/Web/HTML/Element/input/number)
* [Elegir una opción seleccionada entre todas](https://stackoverflow.com/questions/9618504/how-to-get-the-selected-radio-button-s-value)
* [SweetAlert](https://sweetalert.js.org/guides/)
* [Eliminar fichero con node](https://midu.dev/como-eliminar-un-ficher-con-node-js/)
* [Representación Gráfica de las Fórmulas A1 y A2](https://frw.studenttheses.ub.rug.nl/3294/1/Final%20version_thesis_soundscapes_olivierbruinen.pdf)