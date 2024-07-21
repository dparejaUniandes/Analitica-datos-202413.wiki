A continuación, se evidencia la propuesta de modelo multidimensional que permite realizar los análisis propuestos por la organización.

<p align="center">
</p>

### Descripción y justificación
En el modelo se pueden apreciar dos tablas de hechos; por un lado, está la tabla de hechos para los vuelos que se registran cada mes, en esta se visualiza la información de sillas disponibles, número de pasajeros y carga a bordo en todos los vuelos durante el mes, esta información se relaciona con un municipio, departamento y aeropuerto en específico. Por otra parte, se plantea la tabla de hechos para las proyecciones que se toman durante un año por departamento según los vuelos registrados, en este se tiene el total de hombres y total de mujeres que realizaron un vuelo en un año.  

Este modelo es adecuado dado que permite obtener la información necesaria y de fácil acceso para las personas de negocio en donde pueden realizar diferentes análisis relacionados al registro de vuelos en trayectos nacionales en determinado mes y a las proyecciones realizadas por año. 

Dado que en el sistema transaccional no nos proporcionan información de países, este no se contempla en el modelo propuesto; por lo tanto, el modelo no soportaría filtrar por país como lo especifican algunos análisis. 

**Aeropuerto** 

Esta dimensión tiene dos relaciones hacia la tabla de hechos de vuelos, una es para tener la información del aeropuerto de origen y otra para el aeropuerto destino. Además, con el objetivo de visualizar la evolución del aeropuerto en términos de sus características respecto al tiempo, se agregan los campos Fecha_Inicio, Fecha_Fin y Fecha_Vigencia para determinar la vigencia de cada aeropuerto en el rango de fecha y saber rápidamente cuál de todas las versiones de aeropuertos es la actual. 

<i>En la sección de procesos de ETL se da una descripción particular para cada dimensión.</i>

A continuación, se presentan el modelo.

![image](https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Proyecto_G26_202413/assets/43754402/6c116c4b-11e6-479e-a46a-eaf09e686029)



## Diseño del proceso ETL

### Dimensión Divipola
**Descripción**: 
* No se incluye el campo NombreAreaMetropolitana porque tiene casi todos los valores en null, tiene 14958 registros en null de 15758 

* No se incluye el campo Nombre Distrito por que cuenta con 15132 registros, es decir, que solo 626 registros cuentan con valor, por lo que no se considera de utilidad la columna para los análisis propuestos. 

* No se incluye el campo CodigoDepartamento ya que este se gestionará en la dimensión de pib, esto contribuye a mantener la consistencia de la información, el campo NombreDepartamento también estará en la dimensión pib 

* Tanto CodigoMunicipio como NombreMunicipio no son incluidos porque estos van a estar consolidados en una nueva dimensión ciudad. 

* No se incluyen los campos Longitud y Latitud dado que estos se gestionarán en otra dimensión. 
<p align="center">
<img width="458" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Proyecto_G26_202413/assets/142551793/9f5f029a-b45c-4ca2-9a7a-5707398cb240">

</p>

### Dimensión Pib
* **Descripción**: En la dimensión Pib, lo que se busca es que exista un identificador único que determine todos los PIBs para cada año, desde el 2005 hasta el 2017, por esta razón, se dejan como campos todos los años, de esta manera, al querer identificar desde la tabla de hechos los valores de PIB relacionados con un departamento, se pueden obtener todos o una en específico. Actualmente en la tabla pib existen registros duplicados, por lo que se debe garantizar que para un departamento existan los respectivos valores de PIB sin duplicados, por esta razón, existe una transformación para eliminar duplicados. 
<p align="center">
<img width="640" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Proyecto_G26_202413/assets/142551793/4a94025c-353f-40fe-9882-20c859b25ebd">

</p>

### Dimensión Departamento
* **Descripción**: Para la dimensión Departamento se pretende cargar todos los nombres de departamentos y códigos de departamentos con los que la base de datos transaccional cuenta, para esto y a fin de evitar inconsistencias, se toman los códigos de departamentos y los nombres de todas las fuentes de datos que almacenan estos, con esta información, se busca consolidar todos los nombres de departamentos que pasarán por la transformación de estandarización y se le asociarán los respectivos códigos de departamento, de esta manera, se centraliza la información de departamentos que existe en toda la base de datos y que permite relacionarse con el hecho de vuelos para un departamento en específico. 
<p align="center">
<img width="503" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Proyecto_G26_202413/assets/142551793/4d4c0286-316b-4492-8045-89511c70ba90">

</p>

### Dimensión Municipio
* **Descripción**: Dimensión encargada de consolidar la información de los municipios de acuerdo con dos fuentes de datos, las cuales son aeropuertos y divipola, de las cuales solo se extraerá el código del municipio y nombre del municipio, con esta información proveniente de las dos fuentes, se pretende obtener información lo más consistente posible y completa, para que no se omita información de municipios. 
<p align="center">
<img width="640" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Proyecto_G26_202413/assets/142551793/0248e4d7-59df-4d41-9066-98af35a53f42">

</p>

