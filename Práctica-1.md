<h1>Product Backlog: Práctica 1 </h1>
<h3>Transformaciones lineales/no lineales de los niveles de gris</h3>

**Objetivos:**

- Creación del entorno de trabajo para cargar, transformar y visualizar imágenes así como otros elementos de información asociados a las mismas. 
- Codificar, probar y utilizar operaciones lineales de transformación de los niveles de gris sobre una imagen digital para cambiar la apariencia visual de la misma actuando sobre su brillo y contraste. 
- Codificar, probar y utilizar transformaciones no lineales sobre los niveles de gris basadas en la alteración del histograma.


<h4>Considerciones Generales </h4>
<table>
<tr>
  <td><strong>Id</strong></td>
  <td><strong>Nombre</strong></td>
  <td><strong>Descripción</strong></td>
  <td><strong>Estado</strong></td>
</tr>

<tr>
  <td>1</td>
  <td>Abrir/Almacenar imágenes</td>
  <td>Abrir y guardar imágenes de al menos un formato de compresión con y sin pérdida (.JPEG, <strike>.TIFF</strike>,<strong>.PNG</strong>).</td>
  <td>Terminado</td>
</tr>

<tr>
  <td>2</td>
  <td>Uso de tablas de transformación</td>
  <td>Para las operaciones de punto (solo el nivel de gris) almacenar en una tabla los valores de entrada y salida de cada píxel en vez de calcular cada píxel con su fórmula.</td>
  <td>Terminado</td>
</tr>

<tr>
  <td>3</td>
  <td>Visualización de la imagen de entrada y la de salida</td>
  <td>Siempre que se modifique una imagen, el resultado aparecerá en una nueva ventana como una nueva imagen.</td>
  <td>Terminado</td>
</tr>

<tr>
  <td>4</td>
  <td>Imágenes en color</td>
  <td>Si se abre imágenes en color se añadirá la opción de transformarla a escala de grises mediante las transformaciones estándar (NTSC o PAL).</td>
  <td>Terminado</td>
</tr>

<tr>
  <td>5</td>
  <td>ROI (Region of Interest</td>
  <td>En todo momento se podrá seleccionar una región de la imagen y trabajar con ella, como si fuera una imagen nueva.</td>
  <td>Terminado</td>
</tr>
<table>


<h4>Codificación</h4>
<table>
<tr>
  <td><strong>Id</strong></td>
  <td><strong>Nombre</strong></td>
  <td><strong>Descripción</strong></td>
  <td><strong>Estado</strong></td>
</tr>

<tr>
  <td>6</td>
  <td>Información de la imagen</td>
  <td>Se podra acceder a la información de la imagen como: tipo de fichero, histograma, tamaño de la imagen, rango de valores, brillo y contraste, entropía, posición y nivel de gris.</td>
  <td>Terminado</td>
</tr>

<tr>
  <td>7</td>
  <td>Transformaciones lineales por tramos</td>
  <td>Permitir al usuario diseñar una transformación lineal por tramos introduciendo los datos de tramos y coordenadas, y visualizarla en una gráfica.</td>
  <td><strong>Sin comenzar</strong></td>
</tr>

<tr>
  <td>8</td>
  <td>Ajuste lineal del brillo y contraste</td>
  <td>Modificar brillo y contraste dando valores finales manualmente en tiempo real.</td>
  <td>Terminado</td>
</tr>

<tr>
  <td>9</td>
  <td>Ecualización del histograma</td>
  <td>A partir de un histograma absoluto con un contraste muy pobre, obtener una nueva imagen con mejor contraste.</td>
  <td><strong>En progreso<strong></td>
</tr>

<tr>
  <td>10</td>
  <td>Especificación del histograma</td>
  <td>Obtener nuevo histograma de un imagen a partir del histograma de otra imagen.</td>
  <td><strong>Sin comenzar<strong></td>
</tr>

<tr>
  <td>11</td>
  <td>Corrección Gamma</td>
  <td>Trabajar con factor gamma para corregir este valor de cada dispositivo.</td>
  <td><strong>Sin comenzar<strong></td>
</tr>

<tr>
  <td>12</td>
  <td>Perfil (Image-Cross Section) (Opcional)</td>
  <td>-</td>
  <td><strong>Sin comenzar<strong></td>
</tr>

<tr>
  <td>13</td>
  <td>Simulación de la digitalización de una imagen (Opcional)</td>
  <td>Realizar un muestreo y una cuantización de una imagen.</td>
  <td><strong>Sin comenzar<strong></td>
</tr>

<tr>
  <td>14</td>
  <td>Diferencia entre dos imágenes</td>
  <td>Resta entre los histogramas de las imágenes para obtener uno nuevo y poder mostrar las diferencias.</td>
  <td><strong>Sin comenzar<strong></td>
</tr>
</table>
 