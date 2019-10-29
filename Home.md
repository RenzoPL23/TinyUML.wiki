1. Introducción 

En esta versión se modificara estos dos puntos:


Implementar un nuevo botón File -> New para la creación de diagramas. Además, configurar el comportamiento del mismo.
Implementar un nuevo botón File -> Close All con su propio código para el cierre de todos los diagramas. Además, configurar el comportamiento del mismo.

2. Ubicación de concepto

Se ubicaron los archivos, clases, funciones, etc que vayan a ser requeridas para la implementación de las funcionalidades mediante los siguientes procesos:
Búsqueda y entendimiento manual del código.
Buscada asistida con el comando Ctrl+Shift+f.
Debug.
La información que fue encontrada fue analizada y entendida para la correcta manipulación del código en la agregación de botones y en la implementación de funcionalidades.


3. Prefactoring

El primer paso para realizar las modificaciones es la identificación de partes relacionadas del código, para nosotros estas partes fueron:
Menu File, para la creación de los botones.
Funciones de creación de diagramas.
Funciones de eliminación de diagramas.

A continuación se implementan los botones en el menú file, que al ser desplegado mostrará tanto el botón New y el botón Close All. Seguido a esto se implementan las funcionalidades de cada botón.

La implementación de lo anterior es la simple agregación de pocas líneas de código independientes dentro del menú file, por lo cual esto no deberia tener ningun inconveniente en otras partes del código, botones o menús. Y no afecta el código de otras funcionalidades que posee el programa. 


4. El proceso de aprendizaje

Las siguientes clases han sido modificadas para lograr el objetivo de nuestras nuevas funcionalidades en el programa:
MainToolbarManager: Se agregan los botones.
MenuManager: Se agregan los botones.
AppFrame: Se asignan funcionalidades a los botones.

5. Conclusión 

La intervención realizada en el sistema se concentró en dos tareas específicas: agregar diagramas como pestañas y poder cerrar todas las abiertas con un botón. Para completar ello, se debió acceder a 3 clases, ya que cada una estaba utilizada en la anterior. Se hizo el mayor cambio en la clase AppFrame, en donde acá se agrego las distintas funcionalidades requeridas. 

Una vez agregadas los funcionamientos dichos, se debió acceder a unos archivos de propiedades para poder habilitar dichas funcionalidades. Además, se puede mejorar estas funcionalidades, implementando el cerrado individual de pestañas. Finalmente, se logró implementar satisfactoriamente las 2 funcionalidades propuestas.
