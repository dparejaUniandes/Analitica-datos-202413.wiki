# Entender los datos

A partir de la herramienta Anaconda con JupyterLab y PySpark se lleva a cabo el entendimiento de datos a través de la tabla movimientosCopia.

Cabe mencionar que el trabajo está en la máquina virtual que me ha sido asignada, está en la carpeta Tarea.notebook en el escritorio. **Por favor ignorar la carpeta Tarea Semana 2**<br>
<img width="103" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/df056e8e-b625-4932-851f-5dd51cc1f9c6">
<br>

**NOTA**: A continuación, se adjuntan varios enlaces, el primero contiene todos los archivos, como el notebook, el reporte en html con pandas, un script SQL que me ayudó para entender mejor los datos y una imagen para mostrar el requerimiento, el notebook se puede ejecutar sin problema descomprimiendo el archivo. Por otra parte, adjunto cada elemento por separado por si resulta mejor solo descargar el notebook, el reporte o el script SQL. Yo sugeriría mejor descargar el archivo comprimido.

Por medio de este enlace se puede descargar un archivo comprimido con todos los archivos que permitieron dar solución a la tarea:
* Enlace para descargar toda la carpeta y ejecutar el notebook: [Tarea notebook.zip](https://github.com/user-attachments/files/15890486/Tarea.notebook.zip)

A continuación, se pone por separado cada uno de los archivos que permiten lograr dar solución a la tarea de entendimiento de datos: 
* Enlace Notebook: [Notebook entender los datos](https://uniandes-my.sharepoint.com/:u:/g/personal/d_pareja_uniandes_edu_co/EdQg-ljcBHZBnE3yF1FbxXoBJjPJxlUNkAOIi4AshqQeeA?e=jzESQl)
* Enlace reporte de análisis de datos en HTML: [Reporte](https://uniandes-my.sharepoint.com/:u:/g/personal/d_pareja_uniandes_edu_co/EQdjpIMcbl9NtwVTw1RnL1YBTM5lLu2leK9TLtgF4OmXFQ?e=SjiMfa)
* Enlace consultas SQL que me ayudaron a entender aún más la información en la tabla movimientosCopia: [Enlace consultas sql](https://uniandes-my.sharepoint.com/:u:/g/personal/d_pareja_uniandes_edu_co/EbnzMkRD0sNKmozFEK_uEf4ByUgbnGo1HI3lIEWliydmBw?e=FWYWxn)

**¿Qué es una fila de la fuente compartida?**
Con los análisis realizados en el notebook, se puede concluir que una fila de la tabla movimientosCopia es la cantidad en la que se ha extraído o agregado un producto del inventario en una fecha determinada.

## Validación reglas de negocio y conclusiones

En este apartado se mostrará una parte de lo trabajado en el notebook, como la validación de reglas de negocio y las conclusiones, también se agrega una sección para la lista de preguntas o comentarios realizados a la organización, este último no está en el notebook en una sección a parte, pero sí está a lo largo de las conclusiones.

### Revisión de reglas de negocio 
Se confirmarán las reglas de negocio que se han suministrado, como primera medida, Wide World Importers menciona que la cantidad máxima de productos movidos es 50 millones por transacción, vemos que esta regla no se cumple dado que al agrupar por la columna TipoTransaccionID y contar el número de productos movidos por transacción, aparece que el tipo de transacción con id 11 posee 154.702.496 productos movidos, esto supera en más del triple a lo 50 millones que Wide World Importers mencionó, por lo que es necesario pedir aclaraciones al negocio en relación a este descubrimiento.

<img width="1073" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/5e6f7d07-4cf7-45b7-95f2-0699f786dce4">

Al examinar la segunda regla de negocio mencionada, se especifica que existen 236.668 movimientos de producto realizados desde 2013, como primera instancia, se procede a evaluar si existen registros cuya fecha sea inferior al año 2013.

<img width="505" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/393c7f57-4950-4cce-848b-68df9762d288">

Se garantiza que no existen años en la FechaTransaccion inferiores a 2013
<img width="647" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/427385de-0400-4b51-b1b4-7658ec859fc1">

Se puede observar que en la columna FechaTransaccion no existen fechas con año inferior a 2013, por lo que se asume que todos los movimientos almacenados son iguales o superiores al años 2013, de esta manera, se consultará el total de movimientos registrados.

<img width="251" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/548f89c2-49c9-4634-afc9-79223743cce4">

Se puede observar que la totalidad de movimientos no logra alcanzar la totalidad de movimientos que el negocio menciona ya que la totalidad de movimientos es 204.292. Los registros faltantes son 32.376.
La situación de datos faltantes podría aún ser peor, ya que pueden existir registros duplicados y si existen hay que reportarlos y eliminarlos en la fase de preparación de los datos. Esta es la primera **conclusión** del análisis de entendimiento de datos.

<img width="331" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/b7a64011-8039-468a-a771-0cd27d40afc7">

Como se puede apreciar, existen 173.659 movimientos únicos, es decir que hay 30.633 movimientos repetidos, por lo que en la base de datos en realidad tendríamos 173.659 movimientos únicos, de esta manera, se puede concluir que faltan 63.009 registros. Esta información debe ser reportada a negocio.

La siguiente regla de negocio a analizar es que los movimientos están relacionados con 228.265 clientes, se ejecutará la siguiente consulta con el fin de determinar cuántos clientes estuvieron relacionados con los movimientos. <br>
<img width="523" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/f8e6b29d-ddbe-4136-b07e-9671cf9f793c">

Esto se debe a que un cliente puete estar relacionado en varios movimientos, como se puede apreciar en la siguiente consulta

<img width="448" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/61a1c892-e2b3-4234-a26c-73fb9ef77022">

Algo que se puede evidenciar de la consulta anterior, es que ClientID es de tipo double, algo que no suele ser común en llaves primarias de una tabla. Ante el gran desfase de información referente a los clientes relacionados con los movimientos, se puede concluir que faltan más de 227.601 clientes para estar relacionados con los movimientos y esto se le debe comunicar al negocio ya que esta falta podría generar gran incertidumbre en el análisis de información.

La siguiente regla de negocio a evaluar es que el formato de fechas manejado es YYYY-MM-DD HH:MM:SS, para verificar la correctitud de la regla, en la tabla movimientosCopia existe el campo FechaTransaccion, este campo es de tipo cadena, por lo que podría estar aceptando fechas en diversos formatos, es más, sin las validaciones pertinentes podría estar aceptando cualquier cadena, por esto se hará uso de una expresión regular que permita obtener las fechas en el formato brindado por el negocio
<img width="1076" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/d1e6af8b-cdfe-4f2b-a612-ae292c174934">

Podemos ver cómo están viniendo aquellos registros con formato inválido

<img width="724" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/5075a628-0942-4893-8b68-c36a0fbecad3">

Esto nos da a entender que 64.254 registros no cumplen con el formato indicado por el negocio, sin embargo, esto tal vez no requiera de una aclaración por parte de negocio si no más bien podría ser notificado al negocio para que sea de su conocimiento.

La última regla de negocio es "Actualmente tenemos 13 proveedores", como la empresa no compartió información de las tablas de clientes ni proveedores, se procede a exáminar cuántos proveedores existen relacionados con los movimientos.

<img width="525" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/3740b10d-d41b-4205-a706-425555a9e7bc">

Se puede apreciar que desde la información proporcionada por la empresa, existen 4 proveedores, lo cuál muestra una diferencia considerable de 9 proveedores que aún no tienen relación con los movimientos, es importante pedir una aclaranción al negocio con respecto a este descubrimiento.

## Conclusiones

**Conclusiones generales:**

1. En la tabla de movimientosCopia hay información relacionada al **producto**, **clientes**, **facturas**, **proveedores** y a los **movimientos**.
2. Una fila de la tabla movimientosCopia es la cantidad en la que se ha extraido o agregado un producto del inventario en una fecha determinada.

**Conclusiones de reglas de negocio:**

1. La regla 1 no es completamente cierta, esta regla indica que la cantidad máxima de productos movidos es 50 millones por transacción, ya que  aparece que el tipo de transacción con id 11 posee 154.702.496 productos movidos,  por lo que es necesario pedir aclaraciones al negocio en relación a este descubrimiento.
2. La regla 2 no es cierta dado que el número de registros de movimientos no coincide con el número dado por el negocio, el negocio menciona que hay 236.668 movimientos desde el 2013, pero en realidad existen 204.292 movimientos en la tabla, sin embargo, pueden existir muchos menos ya que hay 30.633 registros duplicados, ante esta falta de información es necesario pedirle una aclaración al negocio o preguntar ¿En realidad son 236.668 movimientos? y si es así ¿de dónde se pueden extraer los demás registros que hacen falta de movimientos?.
3. La siguiente regla de negocio la cual indica que los movimientos están relacionados con 228.265 cliente dista bastante de la realidad, ya que se encontró que solo hay 664 clientes relacionados en los movimientos, es necesario preguntar a negocio si ¿Es un error la estimación de clientes brindada? o si faltan datos ¿de qué fuente se pueden obtener los clientes faltantes relacionados a movimientos?
4. Algunos formatos de fecha no coinciden con el dado en la regla 4 el cual es YYYY-MM-DD HH:MM:SS, esto se puede evidenciar en la columna  FechaTransaccion en donde hay 140.038 movimientos con fecha en el formato indicado de 204.292 movimientos, además, esta columna es de tipo texto. Por lo que se podría cambiar el tipo de la columna a fecha y cambiar los formatos por los indicados desde negocio, ¿estan de acuerdo?
5. La regla 5 menciona "Actualmente tenemos 13 proveedores", como la empresa no compartió información de las tablas de clientes ni proveedores, se pudo apreciar que desde la tabla de movimientos solo hay 4 proveedores relacionados, lo cual dista de los 13 que el negocio informó, ¿Hacen falta proveedores? si es así ¿De dónde se puede obtener la información de los 9 proveedores faltantes?

**Conclusiones de calidad:**

1. Se puede apreciar que las columnas ClienteID e InvoiceID son de tipo cadena y que cada una tiene 197.182 valores vacíos, esto representa un 96% de registros que contienen estos identificadores vacíos, lo cual es un porcentaje bastante alto, de esta manera, es importante preguntar a negocio sobre la relevancia de estas columnas en la tabla de movimientos para determinar si se pueden eliminar.
2. Vemos por ejemplo que el valor máximo de Cantidad indica valores anómalos o extremos, pues en su percentil 75% el valor máximo era -5 retiros, es decir, para el 75% de los datos, el valor de Cantidad no superaba el -5, pero el valor máximo es de 67368 ingresos, esta cantidad de ingresos corresponde al producto con identificador 193, lo cuál podría llevar a formular la pregunta a negocio ¿es normal que este producto tenga esa cantidad de ingresos?
3. Observamos que existen registros en la tabla de movimientos cuya cantidad es 0 y estos movimientos tienen productos relacionados, es importante preguntar a negocio ¿bajo cuáles circunstancias un movimiento puede tener como cantidad 0?, con esto se puede identificar si estos registros son relevantes o si se pueden eliminar.
4. Se determinó que el formato de fecha indicado YYYY-MM-DD HH:MM:SS no es cumplido en 64.254 movimientos con respecto a la columna FechaTransaccion.
5. Respecto a cardinalidad, solo la columna TransaccionProductoID tiene una cardinalidad superior al 50%. 

**Usando herramientas:**

Seccion general del reporte:
1. Tenemos 9 variables y 204.292 registros de movimientos, 5 variables son numéricas y 4 categóricas
2. En total la herramienta muestra que hay 0% de datos vacíos, sin embargo, como se mencionó anteriormente, si bien no hay valores nulos, las columnas ProveedorID o ClienteID al ser de tipo String almacenan cadenas vacías.
3. El archivo ocupa en memoria 11.7 MB
4. Existen 30.633 registros duplicados, lo que corresponde a un 15%.

Sección de variables del reporte:

5. La variable TransaccionProductoID tiene 173.659 registros distintos, lo cuál permite ver que al ser la llave primaria de la tabla, se pueden estar duplicando 30.633 registros, lo cuál equivale a los duplicados en la sección general, esto equivale al 85% de valores diferentes.

6. Para la variable ProductoID se puede ver que hay 227 valores distintos, entonces en los movimientos registrados solo se hizo uso de 227 tipos de productos, ya sea para ingresarlos o retirarlos
7. Para la variable TipoTransaccionID se puede observar que solo se utilizaron 3 tipos de transacciones, la 10, 11 y 12 y en memoria esta variable ocupó 1.6MB
8. La variable ClienteID refleja información importante, en donde solo hubieron 664 clientes relacionados en todos los registros de movimientos
9. Se puede apreciar que la variable ProveedorID tiene 4 valores diferentes, lo cual indica que a lo largo de todos los movimientos registrados solo hubieron 4 proveedores relacionados.
10. En la variable FechaTransaccion solo existen 2155 valores diferentes, esto significa que el 98.9% de los movimientos se hicieron en las fechas pertenecientes a los 2155 registros, es decir que muchos movimientos se hicieron en las mismas fechas.
11. En la variable Cantidad se puede apreciar que existe una media de 719.499765, si bien, hubieron más movimientos de retiros que ingresos (esto se puede apreciar en el diagrama de caja Cantidad de productos Ingresos/Retiro), la media tiende a un valor positivo dado que hubieron movimientos con valores hasta 67.368, mientras que los mínimos valores en Cantidad de movimiento fueron hasta -360.

Sección de interacciones y correlaciones:

12. En la tabla movimientosCopia parecen haber columnas con correlaciones iguales a 1, esto puede significar que ambas columnas representan la misma información, sin embargo, las columnas TransaccionProductoID e InvoiceID por el nombre que poseen, parecen tener propósitos diferentes, por lo que sería mejor preguntar a negocio si se dejan ambas columnas o qué representan realmente.

**Conclusiones de consultoria**

<img width="986" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/f216213c-6193-4690-81a5-1e9fd06e835c">

Teniendo en cuenta el requerimiento de WWI, la diferencia con respecto a la cantidad de movimientos que el negocio mencionó que existían es considerable, sin embargo, también es cosiderable la cantidad de movimientos que actualmente están almacenados en el sistema, por lo que es viable realizar el requerimiento con la información suministrada, es importante también tener claridad con las preguntas antes mencionadas y realizar las correcciones a los datos para poder llevar a cabo un análisis más confiable.

### Lista de preguntas o comentarios realizados a la organización
En las conclusiones y a lo largo del notebook se han hecho preguntas y comentarios a la organización, pero en este apartado se sintetizarán:

1. ¿Por qué la primera regla menciona que la cantidad máxima de productos movidos es 50 millones por transacción, si el tipo de transacción con id 11 posee 154.702.496?
2. Si existen 236.668 movimientos desde el 2013 ¿Por qué existen 173.659 movimientos sin duplicados? ¿En realidad son 236.668 movimientos? y si es así ¿de dónde se pueden extraer los demás registros que hacen falta de movimientos?
3. Solo existen 664 clientes relacionados en los movimientos, ¿Es un error la estimación de clientes brindada por el negocio? o si faltan datos ¿de qué fuente se pueden obtener los clientes faltantes relacionados a movimientos?
4. ¿Están de acuerdo en poner la columna FechaTransaccion de tipo fecha en lugar de cadena y poner todos los datos en el formato YYYY-MM-DD HH:MM:SS?
5. Dado que no fue provista la tabla de proveedores, encontramos que en los movimientos hay 4 proveedores relacionados, esto es diferente de los 13 proveedores que el negocio indicó que existen, ¿Es posible tener acceso a la tabla de proveedores para hacer un análisis más conciso sobre la cantidad de proveedores que tienen?
6. Dado que las columnas ClienteID e InvoiceID tienen 197.182 valores vacíos cada una, lo cual representa un 96% de datos, ¿Estas columnas se pueden eliminar? en caso de que no se puedan eliminar, ¿Se puede cambiar el tipo de dato por enteros en lugar de cadenas y reemplazar los valores vacíos por null?
7. El producto con identificador 193 registra 67368 ingresos, ¿es normal que este producto tenga esa cantidad de ingresos?
8. ¿Bajo cuáles circunstancias un movimiento puede tener como cantidad 0?, ¿Son relevantes estos movimientos? de no ser relevantes, ¿Se pueden eliminar?.

