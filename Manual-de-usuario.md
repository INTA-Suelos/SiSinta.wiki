## Perfiles

### Asociando perfiles y series

Si al crear o editar un perfil en el campo *Nombre* ponemos, por ejemplo, **Ramallo**, el perfil va a ser asociado con la serie **Ramallo**. Si no existe una serie con ese nombre, se crea automáticamente. De esta manera, si cargamos varios perfiles con eso en *Nombre*, la serie **Ramallo** empieza a acumular perfiles. En la [lista de series](http://sisinta.inta.gov.ar/series) aparecerá una sola entrada **Ramallo**, que agrupa todos los perfiles que le fueron asignados.

El símbolo de una serie se puede generar al crear una serie desde la carga de perfiles o editando un perfil de dicha serie siempre y cuando no esté cargado el símbolo. Para modificar un símbolo ya creado, se debe hacer desde la edición de la serie en sí.

### Búsqueda avanzada

El [buscador avanzado](http://sisinta.inta.gov.ar/busquedas/nueva) de SiSINTA permite hacer consultas muy complejas sobre los datos, tanto a usuarios del sistema como a invitados.

#### Búsquedas guardadas y búsquedas públicas
Los usuarios del sistema pueden elegir guardar los parámetros de búsqueda para repetir o compartir la búsqueda en otro momento, dandole un nombre y, opcionalmente, haciéndola pública. Las búsquedas públicas son accesibles por cualquiera, en la [lista de búsquedas guardadas](http://sisinta.inta.gov.ar/busquedas). Los usuarios anónimos sólo podrán ver las búsquedas que otros usuarios hayan guardado y publicado.

#### Niveles de acceso
Los resultados de una búsqueda variarán de usuario a usuario, de acuerdo con el nivel de acceso o permisos que tenga dicho usuario. Por ejemplo, los usuarios anónimos sólo recibirán en los resultados de una búsqueda aquellos perfiles marcados como *públicos*, para evitar que se puedan determinar los valores de un perfil privado acotando las consultas progresivamente.

#### Ordenamiento
Los resultados de una búsqueda pueden ser ordenados en base a diversos campos. Simplemente se agregan estos campos en la sección **Ordenar por** y se determina si es ascendente o descendente.

#### Condiciones y grupos
Se pueden definir varias condiciones de búsqueda y su relación entre sí (i.e. *AND/y* y *OR/o*), mediante el botón de **Agregar condición**. Además, los botones de **Agregar grupo** y **Agregar subgrupo** permiten agregar todo otro grupo de condiciones. De esta forma la consulta puede ser tan compleja como se requiera. Por ejemplo, en la consulta "a = 1 **y** b = 2 **y** (c = 3 **o** d = 4)", *a* y *b* se definen como condiciones del grupo principal, que debe cumplir **todas las condiciones**, y tanto *c* como *d* son condiciones de un subgrupo donde se configuró que se cumpliera **cualquiera de las condiciones**.

## Equipos de trabajo

Simplemente representan un grupo de usuarios. Este grupo puede ser usado para seleccionar varios usuarios simultáneamente en la asignación de permisos. Una vez [creado el equipo](http://sisinta.gov.ar/equipos/nuevo), podemos agregar miembros buscando usuarios del sistema mediante el nombre o el email.

### Asignando permisos

Los equipos creados aparecen agrupando usuarios en la pantalla de asignación de permisos (clickeando en 'Permisos' para un perfil o serie, por ejemplo). Al seleccionarlos, se le asignará permiso de administración (para dicho perfil o serie) a todos los miembros del grupo. Si más adelante se agregara un miembro nuevo al grupo, este miembro no hereda automáticamente los permisos de los demás miembros, ya que están relacionados con el usuario, y no con el equipo.