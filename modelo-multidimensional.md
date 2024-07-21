# Modelo Multidimensional MovilidadAlpes

A continuación se propone un modelo multidimensional para el caso de MovilidadALPES.

<img width="917" alt="image" src="https://github.com/MISW-4402-Analisis-y-Modelado-de-datos/Estudiante_81_202413/assets/142551793/3c273c67-3c7d-4bc2-9ba6-2b3eddedf2c5"><br>

**Nivel de granularidad**
Detalle de accidente presentado en una ubicación y momento determinado incluyendo los actores y vehículos involucrados.

En este apartado se presenta una explicación de la tabla de hechos y de algunas dimensiones que vale la pena aclarar.

**Hecho Accidente**: permite dar respuesta a las diferentes cuestiones que se puedan presentar para lograr la reducción de accidentes con muertos. En esta tabla se presentan todas las llaves foráneas que indican las relaciones con las diferentes dimensiones mostradas. En base a lo que menciona el libro "The Data Warehouse Toolkit: The Definitive Guide to Dimensional Modeling, 3rd Edition", la tabla de hechos presenta lo que se denomina hechos derivados, por ejemplo, la medida **ValorTotalDañosMateriales** se deriva de la sumatoria de las medidas **ValorDañosMateriales** presente en la dimensión GrupoVehiculo para el accidente en cuestión, esta medida (ValorDañosMateriales) se asocia al valor del daño material que cada vehículo involucrado en el accidente o siniestro presentó. Esto es muy importante ya que permite la reducción de errores en la medida del total en comparación si se hiciera el cálculo manual de la sumatoria. De igual forma, la cantidad de personas heridas y fallecidas se puede tomar de la dimensión Actores según el estado (herido valorado, herido hospitalizado, muerto) y realizando los respectivos cálculos. 

**Grupo de Actores y Vehículos**: dado que un accidente o siniestro puede involucrar a varios actores y vehículos, se hace uso de grupos para poder identificar qué actores y vehículos estuvieron involucrados en un accidente. A continuación se presenta una explicación de las dimensiones involucradas:

**Grupo**: permite identificar los actores y vehículos relacionados a un accidente, por ejemplo, un grupo podría tener el identificador 1 y una descripción que permita identificar el accidente, si en el accidente hubieron 5 personas involucradas, estas 5 personas van a estar relacionadas con el grupo 1, si vemos el caso de los vehículos, puede existir otro grupo con identificador 2 y una descripción que lo corresponda, por lo que si en el accidente hubieron dos vehículos involucrados, estos se asociarían al grupo 2. Se puede observar que hay 2 relaciones de la dimensión Grupo a la tabla de hechos, esto indica que un grupo es para los actores y otro para los vehículos. 

**GrupoActor**: permite identificar los actores presentes en un accidente y dado que el policía de tránsito asigna una calificación del nivel de daños humanos y materiales entre 1 y 10, esta dimensión permite asignarle a cada actor la calificación correspondiente y también la edad del actor, el estado y tipo en un accidente determinado.

**GrupoVehiculo**: permite identificar los vehículos presentes en un accidente y a cada vehículo se le asigna un valor estimado de daños materiales.

Las dimensiones a continuación permite entender la perspectiva de infraestructura: 

**Localidad**: una localidad está compuesta por varias UPZ, por esta razón tiene una relación con la dimensión UnidadPlaneamientoZonal.

**UnidadPlaneamientoZonal**: una UPZ está compuesta por varias, por esta razón tiene una relación con la dimensión ZonaAnalisisTransporte

**Gravedad**: Dado que en el enunciado se menciona que la gravedad puede ser solo daños, con heridos, con muertos, la dimensión Gravedad tiene tantas columnas como tipos de gravedad, ya que un accidente podría tener, por ejemplo, heridos y muertos.

**Actor**: existen varios atributos que pueden cambiar a lo largo del tiempo, como la edad, el estado (herido valorado, herido hospitalizado, muerto) y el tipo de actor (peatón, ciclista, motociclista, pasajero o conductor de carro), por esta razón, estos atributos no se incluyen directamente en esta dimensión sino en la dimensión **GrupoActor** ya que de esta manera se permite identificar la edad del actor, el estado y tipo en un accidente determinado.