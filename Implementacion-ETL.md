# Entregable 2 - Implementación del ETL

En esta etapa se busca llevar a cabo lo propuesto en el diseño del proceso ETL para cada dimensión, en las dimensiones Proveedores y TipoTransaccion se crean campos terminados en DWH para asignar identificadores únicos a cada registro en la bodega de datos, los campos finalizados en _T son los identificadores de las fuentes de datos provistas por WWImporters. 
Los nombres de las dimensiones en la bodega de datos finalizan en S4 para no solaparse con las otras tablas que ya existen. 
 <br> <br>
Es indispensable conocer las fuentes de datos para que la información quede bien representada en la bodega de datos, para esto, se extrae la información de las siguientes fuentes para cada dimensión:

### Dimensión Fecha
* La fuente de datos es la tabla movimientos_v2 y el campo requerido para extraer la información de fecha es FechaTransaccion, a partir de esta se obtiene el día, mes, año, número de semana ISO y el identificador de la dimensión en formato yyyymmdd para almacenarlos en la bodega de datos.

### Dimensión Proveedores
* Tiene varias fuentes de datos, la tabla Personas para obtener el nombre del contacto principal del proveedor, la tabla CategoriasProveedores para obtener el nombre de la categoría y la tabla en sí misma de proveedores, para extraer la información concerniente a los días de pago, código postal y el nombre del proveedor. Con esta información, se convierten los días de pago negativos a positivos y se añade una fila con identificador cero para relacionar los datos faltantes para almacenarlos en la bodega de datos.

### Dimensión TipoTransaccion
* La fuente de datos es la tabla TiposTransaccion y desde acá se puede extraer toda la información necesaria para identificar los tipos de transacción y realizar la carga en la bodega de datos.

### Tabla de hechos movimientos
* Acá se consolida la información de las dimensiones con respecto a la información que está almacenada en el modelo relacional provisto por WWImporters, es indispensable la tabla movimientos_v2 para poder realizar los joins y obtener la información de cada registro, además, se obtiene la Cantidad de productos movidos. La información es almacenada en la tabla Hecho_Movimiento en la bodega de datos.

Notebook con la implementación del proceso ETL:
* https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/blob/main/Semana%204/MISW-Soluci%C3%B3n-ETLS4.ipynb