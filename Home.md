# UNIVERSIDAD VERACRUZANA

**Aumna:** Alejandra Bautista Ortiz

**Docente:** José Antonio Vergara Camacho

**Experiencia educativa:** Principios de construcción

# LIBRETA DE DIRECCIONES

## Resumen

El proyecto que se describe a continuación es un programa que implementa las funcionalidades de una "Libreta de direcciones" a través del ingreso de datos del usuario por consola; en esta libreta se puede agregar nuevos contacos, eliminar contactos existentes, cargar contactos desde la entrada de un archivo de texto plano, mostrar todos los contactos registrados en la libreta, buscar los contactos por apellido y finalmente salir del programa.

## Descripción del funcionamiento del sistema
Como primer punto a consideras se tiene que el programa fue desarrollado en lenguaje 100% java, además de utilizar el paradigma de Programación Orientada a Objetos, mediante el cual se realizaron instanciaciones de objetos para poder utilizarlos en la libreta, la redacción del programa se hizo en inglés para segir estandares de codificación, de igual manera se utilizó la estructura de datos ArrayList para la manipulación eficiente de los registros, no menos importate se hizo uno del patrón **Singleton** para obtener una única instancia del ArrayList Así mismo se hizo uso de 4 paquetes principales y 7 clases respectivamente.

### Package address
Dentro de este paquete se encuentran dos clases:
1. **Menu:** En esta clase se encuentran los métodos displayMenu() el cual al hacer uso de él, despliega el menú de opciones que el usuario puede seleccionar y validateNonEmptyInput, dicho método valida la entrada de cada campo solicitato al ingresar un nuevo registro, esto con la intención de que ningún campo vaya vacío.
2. **AddressBoookApplication:** Aquí se tiene el cuerpo del código el cual ejecuta todo lo implementado para mostrarlo al usuario y que él pueda comenzar a interactuar con el propio programa.

### Package address.data
Dentro de este paquete se encuentran dos clases:
1. **AddressEntry:** Es la clase que sirve como base de cada registro que se agrega a la libreta de direcciones, en ella se especifican todos los atributos con los que cuenta un registro, así como sus respectivos métodos de acceso y modificación.
2. **AddressBook:** Contiene los métodos utilizados en la clase con la que interactua el usuario, así mismo se encarga de la instanciación del ArrayList que se utiliza.

### Package test.address
Dentro de este paquete se encuentra una sola clase:
1. **MenuTest:** Se encarga de la validación de los campos de entrada del usuario

### Package test.address.data
Dentro de este paquete se encuentran dos clases:
1. **AddressEntryTest:** Prueba el correcto funcionamiento de los constructores de la clase, así como el funcionamiento de los getters y setters y el método toString el cual da el formato de salida al imprimir n registro.
2. **AddressBookTest:** Prueba los métodos principales con los que el usuario interactua, todo lo relacionado con la mutación del ArrayList.

## Operaciones disponibles

### _Todos los datos que se ingresan son a través de consola_
**1. Agregar un nuevo registro:** Permite al usuario ingresar los datos de un nuevo registro a través de consola, el cual se guarda en la libreta de direcciones.
**2. Eliminar un contacto existente:** Permite al usuario eliminar un registro de la libreta de direcciones ingresando su apellido.
**3. Leer un registro desde un archivo:** Permite al usuario ingresar el nombre de un archivo de texto plano con los datos de un registro a ingresar, se encarga de leer dicho archivo y obtener los datos para crear un nuevo rgistro.
**4. Mostrar todos los contactos:** Permite al usuario visualizar todas las entradas realizadas en la libreta, sin excepción alguna.
**5. Buscar contacto:** Permite al usuario realizarr la búsqueda de contactos ingresando un apellid o las letras iniciales del mismo.
**6. Salir:** Permite al usuario salir del programa eficientemente en caso de no querer continuar operando en el programa.

##JavaDoc
Por razones de comodidad, el url del javaDoc se desplegó a través de otro repositorio, sin embargo se encuentra como una carpeta dentro de este mismo proyecto:
Enlace al repositorio: https://github.com/Ortiz05Ale/javaDocLibretaDirecciones.git

Enlace al javaDoc: https://ortiz05ale.github.io/javaDocLibretaDirecciones/

## UML/Diseño
El siguiente modelo corresponde a la primera versión, en la cual solo me basé en lo especificado en el documento sin mucho análisis
![image](https://github.com/Ortiz05Ale/LibretaDeDirecciones/assets/133040376/e1304f2a-286f-4b5c-a714-84b8d6bb9b60)

El siguiente modelo corresponde a la versión final
![LibretaDeDirecciones](https://github.com/Ortiz05Ale/LibretaDeDirecciones/assets/133040376/925e7737-5e4c-4157-a585-452820a79ba4)

##Capturas de pantalla del sistema


