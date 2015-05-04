# Objetivo: Crear un simulador de manejador de memoria virtual utilizando paginacion y politica de reemplazo
# FIFO 2nd chance.

Se necesita tener una memoria real de 2048 bytes 
Se necesita tener una memoria swap de 4096 bytes. 
**El tamanio de pagina es 8 bytes.**
Entonces la memoria real consiste 256 marcos.
Y la memoria swap consiste de 512 marcos.

La manera en que se cargan procesos a memoria es de un archivo en disco (puede ser un archivo de texto) que contiene solicitudes de memoria para cada proceso.

Cada proceso puede hacer varias solicitudes de los siguientes tipos.

## ----COMPLETADO
**Pedir ser cargado en memoria**
_Formato_: P cantBytes idProceso
Donde P indica la instruccion, cantBytes es el tamanio en bytes del proceso y idProceso es el identificador unico del proceso. 
## ----COMPLETADO----

_Accion_: El programa debe de alojar la cantidad correcta de marcos de memoria real para el tamanio del proceso. En caso de estar llena la memoria primero debe de alojar marcos utilizando la politica de reemplazo y mandar las paginas a marcos de memoria swap, y cuando haya espacio colocar el proceso en memoria.

_Output_: La instruccion y sus valores (P cantBytes idProceso), lista de marcos asignados, si fue necesario hacer swapping, marcos que fueron swappeados (que paginas eran, de que proceso y donde quedaron en swap).

**Accessar (y posiblemente) Modificar una pagina**
_Formato_: A dirVirtual idProceso escribir
Donde A indica la instruccion, dirVirtual es una direccion virtual y escribir es un valor booleano que indica si se va a escribir o no en la pagina que se va a accesar. 

_Accion_: EL programa debe de modificar los datos necesarios para indicar que se hizo una lectura y/o escritura de la pagina.

_Output_: La instruccion y sus valores, direccion de memoria real donde se encontraba la direccion virtual, si estaba en swap indicar en donde y donde se puso en memoria real, si se tuvo que swappear otra pagina para meter la que se queria accesar hacer el mismo output con respecto a swapping de **Pedir ser cargado en memoria**

**Liberar paginas de un Proceso**
_Formato_: L idProceso
Donde L es la instruccion. 

_Accion_: El programa debe de librerar de memoria real y swap todas las paginas del proceso correspondiente.

_Output_: La instruccion y su valor y una lista de los marcos liberados.

**Fin de tanda de solicitudes**
_Formato_: F
Donde F es la instruccion. 

_Accion_: El programa debe de reinicializar todo al estado inicial (como si se acabara de correr) y mostrar unas estadisitcas sobre el uso de memoria. En caso que queden programas cargados en memoria indicar error.

_Output_: La instruccion, Turnaround Time de cada proceso (que termino), Turnaround Time promedio (de los que terminaron), page faults por proceso (cuando un programa es cargado por 1era vez no causa page faults).

**Fin del Programa**
_Formato_: E
Donde E es la instruccion. Esta sera la ultima linea en el archivo que contiene las solicitudes. 

_Accion_: Debe de cerrar el programa.

_Output_: La instruccion y un mensaje de despedida.

