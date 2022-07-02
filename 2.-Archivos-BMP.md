## Archivos BMP
Según Estefanía Mac (2019) es conocido como archivo de mapa de bits, también llamado como archivo de imagen Bitmap, el cual es un formato de imagen que está compuesto por pixeles dispuesto en forma de matriz que constituyen diferentes profundidades de color determinadas por los encabezados de archivo, cada pixel puede tener un tamaño de 1, 4, 8, 15, 24, 32 o 64 bits, entre ellas la más común es de 24 bits por pixel.

Este formato produce imágenes detallas en alta calidad, imagen bidimensional y buenos perfiles de color. No obstante, no se comprimen de forma óptima y suelen ser de gran tamaño, por lo que no es recomendable su uso en páginas web, ya que no son los más adecuados para trasferencia de datos vía web.

### Estándar de una imagen en formato BMP
Los datos son almacenados en little-endian

| Bytes | Información encabezado |
| ------------- | ------------- |
| 0, 1  | Tipo de fichero "BM"  |
| 2, 3, 4, 5  | Tamaño del archivo  |
| 6,7 | Reservado |
| 8,9 | Reservado |
| 10, 11, 12, 13 | Inicio de los datos de la imagen |
| 14, 15, 16, 17 | Tamaño de la cabecera del bitmap |
| 18, 19, 20, 21 | Anchura (píxels) |
| 22, 23, 24, 25 | Altura (píxels) |
| 26, 27 | Número de planos |
| 28, 29 | Tamaño de cada punto |
| 30, 31, 32, 33 | Compresión (0=no comprimido) |
| 34, 35, 36, 37 | Tamaño de la imagen |
| 38, 39, 40, 41 | Resolución horizontal |
| 42, 43, 44, 45 | Resolución vertical |
| 46, 47, 48, 49 | Tamaño de la tabla de color |
| 50, 51, 52, 53 | Contador de colores importantes |

### Procesamiento de una imagen en formato BMP

Según el blog Tips para estudiantes de Sistemas Computacionales (2012), para el procesamiento de imágenes en el formato BMP,  se recibe la dirección de memoria de la imagen, la cual debe estar cargada en el sistema operativo. Posteriormente, es necesario almacenar el archivo en un buffer, y para esto es necesario asegurarse que el archivo BMP es válido y que contiene la información correspondiente, esto se realiza mediante una lectura del archivo, ya que este consta de un encabezado de 54 bytes que contiene toda la información del BMP. Una vez almacenado el archivo en el buffer, este se utiliza para modificar la paleta de colores. Es importante recordar que los colores en un archivo BMP se guardan como BGR y no como RGB. Asimismo, para cargar la imagen, se debe realizar una lectura línea por línea y se despliega comenzando con la línea inferior hasta la superior. La esquina superior izquierda de la imagen se pinta en la esquina superior de la pantalla. 

En cuanto a la memoria de video (la cual es un tipo de memoria RAM que utiliza el controlador gráfico para poder manejar toda la información visual que le envía la CPU del sistema, y que es un arreglo bidimensional de bytes que se pueden manipular individualmente), cada byte representa un pixel en la pantalla y contiene el color del pixel que se va a pintar en esa posición, de esta manera, al cargar todos los bytes se logra obtener la imagen deseada. En caso de querer aplicar un filtro, se carga la imagen con diferentes valores por pixel y así obtener diferentes colores aplicados en la misma imagen (filtros).