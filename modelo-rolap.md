En este apartado se da solución al segundo punto de la tarea para la semana 3

**NOTA**: En la máquina virtual, en el escritorio existe una carpeta Tarea Semana 3 en donde se encuentran los scripts

2. MODELO ROLAP CASO MOVIMIENTOS WWImporters: A partir del requerimiento analítico, modelo multidimensional y sentencias de creación de tablas que se dan como insumo para esta tarea, prepare los siguientes entregables. Es importante que mantenga las tablas creadas para que los tutores puedan validar las consultas en el momento de calificar su tarea.

* Entregable CREATE: Defina las sentencias para crear las tablas de cliente y movimiento de acuerdo con el modelo multidimensional que se comparte.

**Respuesta** 
1. <br><img width="234" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/e4cf0290-366f-4224-a8f7-5a5768067c06">

2. <br><img width="699" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/ac35517c-3623-4ea6-8ef8-9588b19c3c75">
<br>

* Entregable INSERT: Defina las sentencias para la inserción de 5 registros en todas las tablas del modelo multidimensional de movimientos.

**Respuesta** <br>
1. <br><img width="835" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/a0bf40ce-ab3e-4c04-98e0-40e28d5e7834">

2. <br><img width="985" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/5b8678b2-1ec1-41b9-b04c-a3e1f8682f4f">

3. <br><img width="1054" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/df32a42b-f2e7-494c-b468-23ea459a7e26">

4. <br><img width="575" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/dcdb2bbd-b973-4c93-b3cf-0e81547983e6">

5. <br><img width="936" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/b227c553-2594-4062-aec0-04b7a796f3c1">

6. <br><img width="923" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/291afd34-fe69-4189-88f0-2cf3e8fd84e8">


* Entregable SELECT: Defina las sentencias para consultar los datos de manera que le permita resolver el requerimiento analítico sobre movimientos.

**Respuesta** : como se puede apreciar a continuación, se realiza la consulta que permite visualizar el número de productos que se movieron en el inventario en un rango de fechas por cliente, proveedor, y tipo de transacción, en este caso, el rango de fecha seleccionado va desde el 15 de enero del 2024 hasta el 15 de marzo del 2024, por esta razón, se muestran 4 registros que están en el rango de fechas, por otra parte, se realiza el join entre las tablas Fecha, Cliente, Proveedor, TipoTransaccion, Producto y Hecho_Movimiento con el fin de poder brindar información relacionada al nombre de cliente, nombre del proveedor, tipo de transacción, fecha, nombre del producto y cantidad relacionada a cada movimiento<br>
1. <br><img width="785" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/6b679b3a-d84e-4ed8-9c1a-04214e5c5636"><br>


* Entregable EJECUTAR: Ejecute las sentencias para crear, insertar y consultar la base de datos que refleje el modelo multidimensional dado y muestre los resultados obtenidos.

**Respuesta** <br>
A continuación se ejecutan las consultas que permiten evidenciar la correcta inserción de las sentencias INSERT antes mencionadas de los registros para cada dimensión:

**Dimensión Fecha** <br>
<img width="442" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/94bed3ca-9636-41a5-ac63-bb57b1adbb11">
<br>

**Dimensión Producto** <br>
<img width="1375" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/7ad272e9-42b6-4e67-97f1-fda9c4cffad5">
<br>

**Dimensión Proveedor** <br>
<img width="804" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/4ceea3ae-adb7-4e8b-9c84-52cdf122148e">
<br>

**Dimensión TipoTransaccion** <br>
<img width="424" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/0177b864-e9a2-4846-8206-353f19762dfb">
<br>

**Dimensión Cliente** <br>
<img width="1103" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/721f7a1a-a8dd-4061-9e77-11da63d9005e">
<br>

**Dimensión Hecho_Movimiento** <br>
<img width="631" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/7892b8a5-5a84-4b30-bcfb-b4fa73618d30">
<br>

Adicionalmente, se adjunta el script SQL en donde se realizaron todas las operaciones a la base de datos
* [Script SQL](https://uniandes-my.sharepoint.com/:u:/g/personal/d_pareja_uniandes_edu_co/EdJTNFsJvNBIoJCso53asKoBvB4N9iETmjhwvsYIt7KnKQ?e=3eL67H)



