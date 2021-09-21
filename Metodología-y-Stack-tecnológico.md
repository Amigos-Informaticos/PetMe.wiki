## Definición de la metodología
Para desarrollar el sistema de software PetMe, se ha decidido aplicar la metodología eXtreme Programming, ya que nos permite desarrollar el sistema de forma iterativa, centrándonos en la creación de productos orientados a la satisfacción del usuario. Su desarrollo guiado por pruebas nos permite asegurar en mayor medida la calidad del producto de software.  
Las etapas del desarrollo y la creación de sus artefactos se seguirá de a lo establecido por la metodología:  
![Programación Extrema - Diagrama](https://proagilist.es/wp-content/uploads/2016/07/Pr%C3%A1cticas-eXtreme-Programming.png)

## Justificación de la elección metodológica
Se ha decidido aplicar la metodología Extreme Programming, debido a que es útil cuando se tienen fechas próximas de entrega, así como tiempos cortos de desarrollo. También es útil cuando se busca realizar desarrollo orientado a pruebas y funcionalidad. Se pueden combinar los principios de Extreme Programming con Test Driven Development, para crear un flujo de trabajo centrado en la entrega de módulos del sistema completos, funcionales y probados.  
Otro punto importante por el cual se eligió utilizar Extreme Programming, es el pequeño tamaño del equipo. Siendo que el equipo consta de 2 personas, y uno de los principios de la metodología es la cooperación en el desarrollo, así como la responsabilidad compartida, se ha comprendido a ésta metodología como una opción idónea de acuerdo a las circunstancias.  
Una de las cualidades del desarrollo web, es el cambio constante, tanto en los requerimientos del proyecto, como en las circunstancias de desarrollo, cualidades para las cuales Extreme Programming está preparado. La naturaleza ágil e iterativa de la metodología, en conjunto con el pequeño tamaño del equipo de desarrollo, permiten afrontar los problemas típicos del desarrollo de sistemas basados en tecnologías web.
Como parte del flujo de trabajo, se ha elegido aplicar Test Driven Development para la construcción del sistema de software. Con ésta metodología, se busca crear código con un alto nivel de cobertura de pruebas, así como un alto nivel de funcionalidad y bajo acoplamiento entre las funcionalidades del sistema.  
## Selección del framework de desarrollo y tecnología
El desarrollo del sistema estará orientado a una arquitectura dividida por componentes independientes. Se desarrollará un sistema web que fungirá como cliente, y un servidor escrito en Python, el cual expondrá una API con comunicación en HTTP. El cliente, basado en tecnologías web, realizará peticiones a la interfaz expuesta por el servidor, el cual aplicará la lógica del negocio y mantendrá comunicación con la base de datos.  
A continuación se presenta un listado de los lenguajes y frameworks a utilizar para el desarrollo del sistema.  
### FrontEnd
Para el frontend se decidió utilizar la librería React debido a sus ventajas de rendimiento producto de su DOM virtual. También se consideró su amplia comunidad, lo cual nos facilitará el desarrollo junto con su buena documentación. Por último, su desarrollo basado en componentes nos ayudará a que la aplicación sea más fácil de mantener, reutilizar y escalar.  

Lenguajes utilizados:
* HTML
* CSS
* JavaScript
* JSX
### Frameworks/Librerías:
* React
* Jest
### BackEnd
Para el desarrollo del sistema de backend, se ha decidido emplear el lenguaje Python, en conjunto con el framework de desarrollo Flask, debido a la familiaridad que presenta el equipo de desarrollo con éstas tecnologías.  
Para la base de datos, se ha decidido utilizar SQL, bajo la premisa de reducir la curva de aprendizaje y los tiempos invertidos en el desarrollo.  

### Lenguajes utilizados:
* Python
* SQL
### Frameworks/Librerías:
* Flask
* Pytest

### Testing
Debido a que el proceso de construcción será orientado a pruebas de software, se consideró añadir ésta sección, donde se especifiquen las herramientas y librerías que serán empleadas para el proceso de creación y ejecución de pruebas.  
#### Pytest
Para la creación y ejecución de pruebas unitarias en el servidor desarrollado en Python, se aprovecharán las cualidades provistas por la librería de testing Pytest. Ésta librería nos permitirá escribir pruebas unitarias de forma rápida y concisa. Dentro del contexto del desarrollo guiado por pruebas, Pytest nos permitirá agilizar el proceso de desarrollo, permitiéndonos escribir pruebas expresivas y legibles, con las cuales podamos crear software de calidad y con un alto nivel de cobertura.  
#### Postman
Para probar la funcionalidad de la interfaz provista por el servidor, se hará uso de la herramienta Postman, la cual nos permite crear flujos de comunicación con el servidor, y verificar que el comportamiento es el esperado.  
Postman brinda herramientas muy útiles, con las cuales se pueden definir los endpoints que se buscan probar, la información que se debe proveer a cada endpoint, y la información que se espera recibir de vuelta de cada endpoint. Además, se pueden definir suites de pruebas, las cuales contengan un conjunto específico de casos de prueba con una secuencia específica, con las cuales se busca simular la interacción de un usuario real contra los casos de uso definidos en los requerimientos del proyecto. De ésta forma, Postman nos permitirá probar, en un alto nivel, el funcionamiento del servidor y de la interfaz que éste expone.  
#### Jest
De acuerdo al principio de construcción de pruebas para comprobar funcionalidad, se ha elegido utilizar Jest como framework de testing para el sistema cliente. Con Jest, se pueden definir archivos de pruebas como unidad de contexto, y dentro de cada archivo definir un conjunto de pruebas. Las pruebas buscarán comprobar el funcionamiento correcto del sistema desde un punto de vista de alto nivel, verificando que la comunicación con el servidor funcione de forma correcta, y que el sistema cliente reaccione de forma correspondiente a lo definido en los casos de uso.  
#### GitHub Workflows
La herramienta GitHub, permite crear flujos de acciones, las cuales pueden ser ejecutadas en máquinas virtuales provistas por la organización. Éstas acciones podrán ejecutarse bajo ciertos eventos o disparadores. El objetivo de utilizar estas herramientas, es probar de forma continua que todos los componentes del sistema funcionan correctamente a lo largo del desarrollo en una base automática.
De ésta forma, no es necesario que los desarrolladores ejecuten las pruebas de forma manual, sino que basta con que actualicen sus progresos en el repositorio para disparar todo un conjunto de pruebas que buscan comprobar que el trabajo se lleva a cabo de forma correcta y sin errores.  