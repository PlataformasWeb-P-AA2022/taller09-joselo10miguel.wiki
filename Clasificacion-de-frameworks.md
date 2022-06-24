# Clasificación de frameworks de ambiente web 
### ¿Que es un framework?
* Un framework es una especie de esqueleto o estructura que le va a servir de base al programador para ordenar toda la información que implica desarrollar un determinado software. Python es también fácil de escribir porque, los bloques no están separados con caracteres especiales, sino mediante sangrías, el lenguaje es sencillo de aprender y de utilizar.

## Python
Python es un lenguaje de programación web de alto nivel basado en un código compacto, pero con una sintaxis fácil de entender. 
### Frameworks para Python
**DJANGO**
* Está creado para que su manejo sea fácil y rápido, y consta de un sistema de templates y una interfaz de administración muy potentes. Ofrece formularios model-based, utiliza un ORM para asignar objetos a tablas de bases de datos y su código facilita la portabilidad entre diferentes tipos de bases de datos.

**PYRAMID**
* Las características principales de este framework de Python son la sencillez, la rapidez y la flexibilidad. En su instalación se pueden elegir los módulos que estarán activos dentro del framework, lo cual nos permite personalizarlo según de las necesidades que tengamos en cada proyecto.

**FLASK**
* Flask se ha convertido en un framework simple y ágil. Es un micro-framework, un único archivo, un grupo de módulos. En vez de partir de un esqueleto o estructura, se parte de una página en blanco y está formado por componentes que se pueden intercambiar. Aunque no ofrece grandes funcionalidades, hay extensiones para agregar ORM, validación de formularios o manejo de carga.
### Ventajas
* Es lenguaje open source, lo que quiere decir que es de software libre. Podrás usarlo gratuitamente en todo momento.
* Es multiplataforma, válido para todo tipo de sistemas y dispositivos.
* Es entendible para todos los programadores. La forma de escribir código Python es ordenada y limpia, por lo que cualquiera sabrá entender y trabajar sobre tu estructura creada.
* Tiene un estilo flexible. Con Python web podrás crear multitud de elementos, desde listas hasta funciones más complejas.
* Estilo sano de programación. Python web está pensado para que funcione siguiendo unas reglas concretas, de forma que todo el mundo siga las mismas directrices. 
### Desventajas 
* Problemas con hosting: existen muchos servidores que no soportan Python y en caso de hacerlo, su configuración suele ser compleja.
* Librerías incorporadas :a pesar de incluir un compendio de librerías populares (por ejemplo: kivy, requests, scapy, entre otras), algunas de esas no son necesarias o se usan muy poco. Respecto a estas últimas, te menciono como ejemplo aquellas que sirven para trabajar con HTTP. En este caso puedes optar por usar librerías de terceros.
* Lentitud al ejecutar múltiples hilos: a pesar de que no necesita compilarse, si quieres ejecutar múltiples hilos de programación puede que no aproveches toda la potencia de tu PC. Por ejemplo, pueden surgir errores por parte del intérprete o simplemente tener problemas para usar todos los núcleos del procesador.
### ORM 
**SQLAlchemy**
* El ORM SQLAlchemy es un sólido kit de herramientas SQL para Python. Este ORM ofrece flexibilidad y todo el potencial de SQL a los desarrolladores de Python de forma optimizada. Este ORM está diseñado para accesos a bases de datos eficientes y de alto rendimiento utilizando Python. 
* El ORM SQLAlchemy es uno de los mejores ORM para aplicaciones a gran escala. Organizaciones como Yelp!, DropBox, reddit, Survey Monkey y The OpenStack Project utilizan el ORM SQLAlchemy en su pila tecnológica.
* Generalmente, el ORM SQLAlchemy se usa junto con el marco web Flask en la comunidad. Las grandes bases de datos traen problemas de rendimiento. Este ORM ayuda a realizar consultas CRUD (crear, leer, actualizar y eliminar) complejas en bases de datos gigantes con facilidad y eficiencia.
### Instalacion
* Instalar SQLAlchemy mediante consola con el siguiente comando: 
**pip install SQLAlchemy**

### Documentacion 
[Documentacion Oficial de SQLAlchemy](https://docs.sqlalchemy.org/en/14/)

## Ruby
Es un lenguaje de programación de alto nivel, desarrollado por Yukihiro Matsumoto a mediados de los años noventa. Este sencillo lenguaje de programación orientado a objetos tiene una gran acojida por ofrecer una escritura dinámica y permitir reflexión sobre los objetos y las listas, sino también gracias a su recolector de basura automático. La sintaxis de Ruby es flexible. Por ejemplo, el uso de paréntesis suele ser opcional. Esto lo convierte en un lenguaje muy fácil de leer que, en muchas ocasiones, parece a simple vista un lenguaje de marcado. No obstante, Ruby ofrece una gran potencia y permite también la metaprogramación, una habilidad que los desarrolladores utilizan para generar sus propios métodos, manipular la jerarquía de herencia y modificar otras constantes del lenguaje de programación y así poder personalizarlas. Ruby es denominado como un lenguaje **“fácil de aprender, pero difícil de dominar”.**
### Frameworks para Ruby
**Ruby on Rails**
* Es considerado como uno de los mejores frameworks ruby. Fue el lenguaje principal en el desarrollo de grandes proyectos como Twitter y ayudó a que el idioma impulsara a la comunidad. A menudo denominado Rails, Ruby on Rails es un marco de desarrollo web con una estructura de control MVC.

**Sinatra**
* Es el mejor framework ruby ​​disponible en el mercado para el desarrollo web. Sinatra es un DSL simple y fácil de usar escrito en Ruby y a menudo se usa popularmente en lugar de Ruby on Rails como marco de desarrollo web. Sinatra lleva el nombre del legendario músico Frank Sinatra y es lo suficientemente potente como para configurar una aplicación web completamente funcional con un solo archivo. 

**Camping**
* El código fuente del marco para acampar tiene un tamaño de solo 4 KB, lo que lo convierte en el marco Ruby más ligero de Internet (con las mismas capacidades). Aparte de su tamaño, acampar también ha sido popular desde que fue escrito por un programador no identificado que desapareció en agosto de 2009. Identificado con el pseudo-nombre Why the lucky stiff, el programador ha dejado el proyecto, y desde entonces, acampar ha sido un marco de código abierto con una gran comunidad.

### Ventajas 
* Cuenta con código libre.
* Tiene una extensa comunidad detrás de él que la respalda.
* Favorece en el ahorro de líneas de código.
* Tiene una forma más fácil de interactuar con
### Desventajas 
* No es un lenguaje muy conocido.
* Primero se tiene que aprender el lenguaje Ruby.
### ORM
**Sequel**
* Sequel proporciona seguridad de subprocesos, agrupación de conexiones y un DSL conciso para la construcción de consultas SQL y esquemas de tabla.
* Sequel incluye una capa completa de ORM para mapeos de tablas a objetos Ruby.
* Sequel es compatible con funciones de base de datos avanzadas como sentencias, variables enlazadas, procedimientos almacenados, confirmación de dos fases, aislamiento de transacciones y fragmentación de bases de datos.
* Actualmente, Sequel tiene adaptadores para ADO, Amalgalite, IBM_DB, JDBC, MySQL, Mysql2, ODBC, Oracle, PostgreSQL, SQLAnywhere, SQLite3 y TinyTDS.
### DOCUMENTACION
[Documentacion Oficial Sequel](https://sequel.jeremyevans.net/)
# Bibliografia 
* [https://www.ionos.es/digitalguide/paginas-web/desarrollo-web/lenguajes-de-programacion-web/](https://www.ionos.es/digitalguide/paginas-web/desarrollo-web/lenguajes-de-programacion-web/)
* [(https://profile.es/blog/mejores-frameworks-python/)](https://profile.es/blog/mejores-frameworks-python/)
[https://es.quish.tv/awesome-ruby-frameworks](https://es.quish.tv/awesome-ruby-frameworks)
[https://sequel.jeremyevans.net/](https://sequel.jeremyevans.net/)