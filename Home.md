# UNIVERSIDAD VERACRUZANA

Docente: José Antonio Vergara Camacho

Experiencia educativa: Principios de construcción

# LIBRETA DE DIRECCIONES

## Resumen

El proyecto que se describe a continuación es un programa que implementa las funcionalidades de una "Libreta de direcciones" a través del ingreso de datos del usuario por consola; en esta libreta se puede agregar nuevos contacos, eliminar contactos existentes, cargar contactos desde la entrada de un archivo de texto plano, mostrar todos los contactos registrados en la libreta, buscar los contactos por apellido y finalmente salir del programa.

## Descripción del funcionamiento del sistema
Como primer punto a consideras se tiene que el programa fue desarrollado en lenguaje 100% java, además de utilizar el paradigma de Programación Orientada a Objetos, mediante el cual se realizaron instanciaciones de objetos para poder utilizarlos en la libreta. Así mismo se hizo uso de 3 paquetes principales y 7 clases respectivamente.

### Package address
Dentro de este paquete se encuentran dos clases:
1. **Menu:** En esta clase se encuentran los métodos displayMenu() el cual al hacer uso de él, despliega el menú de opciones que el usuario puede seleccionar y validateNonEmptyInput, dicho método valida la entrada de cada campo solicitato al ingresar un nuevo registro, esto con la intención de que ningún campo vaya vacío.
2. **AddressBoookApplication:** Aquí se tiene el cuerpo del código el cual ejecuta todo lo implementado para mostrarlo al usuario y que él pueda comenzar a interactuar con el propio programa.

### Package address.data
Dentro de este paquete se encuentran dos clases:
1. **AddressEntry: Es la clase que sirve como base de cada registro que se agrega a la libreta de direcciones, en ella se especifican todos los atributos con los que cuenta un registro, así como sus respectivos métodos de acceso y modificación.
2. **