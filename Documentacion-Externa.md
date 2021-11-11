Institución: Instituto Tecnológico de Costa Rica.

Área: Ingeniería en Computadores.

Curso: Algoritmos y Estructuras de Datos I.

Profesor: Antonio Gonzales Torres.

Grupo: 02.

Proyecto #2

Integrantes:

Fabián Ceciliano Ortega |2021035484.

Sebastián Chaves Ruiz | 2021032506.

Año: 2021

***
A. Breve descripción del problema:
Este problema consiste en construir una calculadoraa que evalúa expresiones de longitud arbitraria, estas se utilizaran con el fin de crear un árbol de expresión binaria, esta calculadora solo podra realizar expresiones algebraicas simples, el programa debe de tener los siguiente requerimientos:
* Se debe implementar una arquitectura cliente/servidor utilizando sockets TCP que soporte n cantidad de clientes.
* El cliente emplea una interfaz web sencilla el cual le permite ingreso de expresiones matemáticas de cualquier longitud que usan los operadores +, -, *, /,%, ( y ).
*  Las expresiones ingresadas por el o los clientes seran enviadas al envidas al servidor.
* El servidor será el encargado de evaluar las expresiones y envía el resultado de vuelta al cliente, que despliega el valor calculado en un campo para ese fin. 
* El usuario puede ingresar expresiones cualquier tipo estas se evaluaran con base en el mismo orden que utiliza Java
* El servidor debe mantener el registro de las operaciones realizadas por cada cliente. Este registro debe
contener la expresión, el resultado y la fecha en que realizó su evaluación en un archivo .csv. 
* El cliente puede consultar la lista de expresiones que mandó a evaluar, cuando recibe el resultado lo
despliega en una tabla que contiene una columna para la fecha, la expresión y su resultado.
* El servidor debe ser capaz de evaluar varias operaciones de clientes distintos al mismo tiempo.
Todo esto por medio de programacion JSP.

***
b. Diagrama de clases:
![](https://cdn.discordapp.com/attachments/819678169606651934/908414570585006080/UML.png)
***
c. Descripción de las estructuras de datos desarrolladas:
Tomcat: Este es un servidor remoto que permite la creacion de la pagina web, el cual se abrieron los puertos de manera local.
Arbol de expresion binaria: Segun la página medium estos se utilizan para almacenar en la memoria de una computadora expresiones lógicas, aritméticas o algebraicas. Por lo cual nosotros decidimios implementar el nuestro el cual se llama `Binary Tree` el cual tiene como clase hija a la clase `Node` esta clase es la que se encarga de agregarle las "hojas" al arbol por medio de "root" de forma manual.
La clase `Utils` se utilizo más que todo para pruebas de como iba a expresarse el arbol binario.

***
d. Descripción detallada de los algoritmos desarrollados:
Para la pagina web se uso Tomcat, en la cual establecimos los puertos y el host de manera local.
Se uso lenguaje de programación HTML y CSS para el diseño y formato de la pagina web, en el cual se creo en el archivo `index.jsp` en la cual se toma la variable que introduce el usuario en el se envia a `procesar.jsp` este archivo se encarga de imprimir la variable que envio el usuario en la pagina web para que asi pueda verificar cual fue la expresion a evaluar
***

Problemas encontrados.
No se pudo mantener el registro de las expresiones dadas por el usuario y no las puede consultar.
Solo expresiones con numeros de un digito.
La operación de modulo(%) no se ejecuta bien.
***
