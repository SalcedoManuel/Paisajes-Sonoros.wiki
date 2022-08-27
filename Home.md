![Portada](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/Portada.png)

# Índice
> * [Introducción](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/_new#:~:text=%C3%8Dndice-,Introducci%C3%B3n,-Informaci%C3%B3n%20t%C3%A9cnica%20usada)
> * [Información técnica usada.](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/_new#:~:text=%C3%8Dndice-,Introducci%C3%B3n,-Informaci%C3%B3n%20t%C3%A9cnica%20usada)
> * [¿Cómo funciona la Aplicación?](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/Paisajes-Sonoros-Wiki#c%C3%B3mo-funciona-la-aplicaci%C3%B3n)
> * [Diario de Desarrollo.](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki/Paisajes-Sonoros-Wiki#diario-de-desarrollo)
> * [Páginas usadas para la Aplicación](https://github.com/SalcedoManuel/Paisajes-Sonoros/wiki#p%C3%A1ginas-usadas-para-la-aplicaci%C3%B3n)

# Introducción


* El objetivo principal de esta aplicación es la de **recoger los resultados de los cuestionarios sobre Paisajes Sonoros**. Además de la aplicación, existirá una página web por si algún sistema operativo no soporta la "***app***" de forma  que se pueda realizar la encuesta.

* Estos cuestionarios consisten en escuchar uno o varios audios y responder a las preguntas generadas por la aplicación. Estos audios deben ir acompañados de apoyo visual.

* Después de que el encuestado acabe de responder a todas las preguntas y decida terminar el cuestionario, la aplicación guarda la información recogida en un archivo para su posterior análisis. 

* Esta aplicación está desarrollada gracias a un paquete de **node.js** llamado ***Electron*** el cuál permite crear aplicaciones de escritorio con interfaces gráficas usando las mismas tecnologías que se usan para la creación de las páginas web: **HTML, Javascript y CSS**. Estas aplicaciones son multiplataforma garantizando que se puedan usar en los sistemas operativos **Windows, Linux y macOS **.

# Información técnica usada.
> La información técnica usada consiste en los estándares o normas empleadas para la creación de la aplicación.
* ISO 12913-1
* ISO/DIS 12913-2
* ISO/TS 12913-3

# ¿Cómo funciona la aplicación?
> ***La aplicación está actualmente en desarrollo. Por lo tanto, las referencias que se hagan en este apéndice pueden ser alteradas con el paso del tiempo.***

|![Página provisional](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/index_html.PNG)|
|----------------------|
|Figura 1. Página inicial de la Aplicación|

|![index_html](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/index_html2.PNG)|
|----------------------|
|Figura 2. Página inicial de la Aplicación|

|![index_html](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/index_html3.PNG)|
|----------------------|
|Figura 3. Página inicial de la Aplicación|


Después del inicio de la aplicación, se muestra al usuario varias opciones:

1. **Contacto**: Botón que muestra una dirección de correo de contacto.
2. **Ajustes**: Esta característica sirve para dos funciones claves, la primera es la de resetear el archivo donde se guarda la información más importante de la aplicación y la segunda es la de activar o desactivar el "Modo Root", este modo es muy útil cuando se tienen que realizar muchos cuestionarios seguidos eliminando opciones al encuestado facilitándole la tarea de rellenar el cuestionario. 
4. **Ayuda**: Al pulsar, el sistema explica lo que hacen las funciones principales sin necesidad de tener que volver al menú principal.

A continuación se muestran las tres funciones principales.
 
5. **Crear un Cuestionario**: Esta función sirve para generar un cuestionario personalizado de forma que el usuario pueda introducir los archivos de audio, video o imágenes que desea usar. Además, se pueden modificar las preguntas que el usuario quiere hacerle al encuestado. En caso de que no se quiera modificar ni añadir nada se puede crear uno por defecto.

|![Página principal de la sección Crear tu Cuestionario](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/crear_tu_cuestionario_html3.png)|
|--------------------------------------------------------------------------------------------|
| Figura 2. Se muestra la sección "Crear tu Cuestionario" |

> * En el primer punto se debe añadir el nombre del Cuestionario de forma que se pueda distinguir cada cuestionario. 
> * En el segundo punto aparecen dos opciones desplegables, en la de la izquierda (desplegada) se pulsará sobre el número que marque cuántos paisajes sonoros habrá. En la segunda opción aparece los sistemas de grabación o el número de grabaciones que se harán por cada lugar. Ambos valores se mostrarán de inicio como el de la derecha sin desplegar, solo cuando se sitúa el ratón por encima de uno de ellos se muestran la opciones. Se decidió de origen capar tanto el número de lugares como las grabaciones por lugar a **3** cada uno. Esto hace solo sea necesario como máximo introducir 9 archivos de audio y de apoyo visual.
>* Después de introducir todos los valores (Si no se modifica el valor de lugares, no se pasa al siguiente paso) se pulsa el botón "Iniciar recogida de archivos".

|![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/crear_tu_cuestionario_html4.PNG)|
|---------------|
|![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/crear_tu_cuestionario_html6.PNG)|
|---------------|
|![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/crear_tu_cuestionario_html7.PNG)|
|----------------------------------------------------------------|
| Figura 3. Se muestra la apariencia de la recogida de archivos. |

>* Después de haber seleccionado la opción para iniciar este proceso se activarán una de las opciones que muestra en la Figura 3.

>* De esta forma el usuario puede asignar fácilmente cada archivo a cada escenario. Además, el usuario deberá introducir el nombre de cada escenario de forma que a la hora de realizar el test el usuario tenga mayor facilidad para resolverlo. Si los archivos introducidos son correctos tanto en número como en el formato aparecerá un "tick" verde de forma que el usuario pueda ver que todo está correcto.

>*  A continuación se muestra como quedaría si se hubiesen introducido todos los ficheros correctamente.


|![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/crear_tu_cuestionario_html9.PNG)|
|-------------------|
| Figura 4. Ejemplo de una recogida de ficheros de 3 Escenarios y un sistema de grabación |


>* Después de introducir los archivos, en la parte inferior de la página se puede apreciar que aparecen las preguntas seleccionables de forma que el usuario pueda configurar y seleccionar las que quiere. En caso de que se quiera seleccionar todas las opciones lo único que tiene que hacer es pulsar el botón "Seleccionar" que aparece justo debajo.

| ![](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/crear_tu_cuestionario_html8.PNG) |
|-----------------------------------------------------|
| Figura 5. Preguntas seleccionables del Cuestionario |

> * Después se pulsa el botón de "Finalizar", acabando con la creación del test.

6. **Hacer Cuestionario**: Es un botón por el cuál se comienza a realizar el cuestionario que hay habilitado. Si un usuario ya realizó un examen anteriormente, no es necesario tener que volver a crear un cuestionario puesto que el sistema entiende que el que ya está almacenado es el que el usuario quiere que se rellene. (04/07/2022)***Al no poseer ejemplos sobre cuestionarios sobre paisajes sonoros esta función aún no ha sido implementada***.

7. **Mostrar Resultados**: El objetivo de esta parte es la de enseñar los datos recogidos para facilitar su posterior análisis de forma que la aplicación cumpla su función de facilitar la recogida y el análisis de los datos. La propia [ISO/TS 12913-3:2019(E)](https://cdn.standards.iteh.ai/samples/75267/fa9dc11899ac4ac39244f3be09f5748e/ISO-TS-12913-2-2018.pdf) muestra representaciones gráficas de los resultados.

|![Ejemplo de una representación gráfica.](https://github.com/SalcedoManuel/Paisajes-Sonoros/blob/main/wiki/grafico_image.PNG)|
|----------------------|
|Figura 6. Representación gráfica mostrada en la ISO/TS 12913-3:2019|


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