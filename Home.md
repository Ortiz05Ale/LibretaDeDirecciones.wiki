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

## Capturas de pantalla del sistema

### Evidencia 1: 
* Contenido del archivo que se va a leer: 
![image](https://github.com/Ortiz05Ale/LibretaDeDirecciones/assets/133040376/e5a1245d-38ac-4223-ac5b-628e16cf4446)

* Entrada desde consola:
![image](https://github.com/Ortiz05Ale/LibretaDeDirecciones/assets/133040376/27348ef9-8c01-475b-b58f-7aea6a013731)

* Salida después de la lectura del archivo:
![image](https://github.com/Ortiz05Ale/LibretaDeDirecciones/assets/133040376/ae889a00-8ae1-4def-9e6f-2ccbdb0753bd)

* Cuenta con un método de validación en caso de que se quiera cargar nuevamente el archivo con los mismos registros:
![image](https://github.com/Ortiz05Ale/LibretaDeDirecciones/assets/133040376/06b4f8f9-02af-4d63-851a-c280ea90546e)

### Evidencia 2:
* Agregar un nuevo registro
![image](https://github.com/Ortiz05Ale/LibretaDeDirecciones/assets/133040376/c7629233-5310-43ac-963b-778d630dcba5)

* Se tiene la validación de cada campo para que este no quede vacío
![image](https://github.com/Ortiz05Ale/LibretaDeDirecciones/assets/133040376/3fbdbf3e-4564-4a8d-8ef7-1d0f62049efe)

* Validación en caso de que el contacto que se desea agregar manualmente ya exista:

![image](https://github.com/Ortiz05Ale/LibretaDeDirecciones/assets/133040376/c9c7a881-d058-498a-9449-60ace5953e8d)

* Mostrar los contactos existentes
![image](https://github.com/Ortiz05Ale/LibretaDeDirecciones/assets/133040376/39dcec01-7f48-4a8a-b0a2-063794c46b35)

### Evidencia 3:
* Eliminación de un registro
![image](https://github.com/Ortiz05Ale/LibretaDeDirecciones/assets/133040376/48e5e78b-9d91-4892-9f5c-8b345fe93772)

* En caso de que el contacto no exista
![image](https://github.com/Ortiz05Ale/LibretaDeDirecciones/assets/133040376/9e82dd53-2b3e-47a4-8d09-2bfee2263d0e)

* En caso de que ya no se desee eliminar el contacto
![image](https://github.com/Ortiz05Ale/LibretaDeDirecciones/assets/133040376/accf4650-7328-43e2-957f-1009a12269c3)

* Mostrar los contactos existentes
![image](https://github.com/Ortiz05Ale/LibretaDeDirecciones/assets/133040376/cd5f755c-3808-43e1-b376-7386ece50407)

### Evidencia 4:
* Búsqueda de contacto existente
![image](https://github.com/Ortiz05Ale/LibretaDeDirecciones/assets/133040376/8ce38e9b-7639-4694-8edb-423c991bf5db)

* Búsqueda de contacto no existente
![image](https://github.com/Ortiz05Ale/LibretaDeDirecciones/assets/133040376/67d9780f-f6d3-462b-b508-3c6244a5c1cd)

### Salida del programa
![image](https://github.com/Ortiz05Ale/LibretaDeDirecciones/assets/133040376/505f5275-2e23-4f4a-9406-80c9e6dec4cc)

## Historial de Commits
Para esto se llevó un formato a lo que corresponde cada commit
* [feat]: Corresponde a una nueva característica o función para el usuario 
* [fix]: Corresponde al arreglo de un bug que afecte al correcto funcionamiento del sistema
* [docs]: Corresponde a cambios en la documentación 
* [test]: Añadir y refactorizar test 
* [refactor]: Refactorizar ciertos métodos o test

Hay algunos commits que no tienen un formato, esos fueron de un problema que tuve con el repositorio y olvidé agregar una nomenclatura para el commit.

![image](https://github.com/Ortiz05Ale/LibretaDeDirecciones/assets/133040376/2f757d32-6cdb-412b-8f41-3e170fa1fdec)

![image](https://github.com/Ortiz05Ale/LibretaDeDirecciones/assets/133040376/1b9c87b9-4739-48a2-b9b0-084530944278)

![image](https://github.com/Ortiz05Ale/LibretaDeDirecciones/assets/133040376/b9976930-7c61-44cc-b55e-222d7cba1b55)
