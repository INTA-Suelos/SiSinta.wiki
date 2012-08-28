# Tareas

A ordenar por prioridad.
/
/
## FASE 1 (depuración) Fecha inicio:___ Duración aproximada: ___
_______________________________________________________________________________
## 1 - Permitir colores sin RGB

Implica estimar colores cercanos para el esquema gráfico del perfil, o ir
completando las equivalencias (tal vez colaborando con este blog:
http://munsell-to-rgb.blogspot.com.ar/).

## 2 - Paginar la lista de perfiles

Según prefiera el usuario por 10, 20 o 50 filas.

/
/
## FASE 2 (versión 1.0?) Fecha inicio:___ Duración aproximada: ___
________________________________________________________________________________

## 3 - Proyectos

Los perfiles pueden pertenecer a proyectos. Estos tienen:

* Nombre
* Descripción: detallada, con un mini editor
* Cita típica: template de cómo citar al proyecto

## 4 - Grupos de usuarios

Crear grupos (equivalente a los roles) donde puedan participar usuarios y
perfiles (u otros objetos del sistema). Los grupos imponen un control de
acceso para dichos objetos:

* Un anónimo (visitante sin usuario) puede ver los campos públicos, que son los
  que se muestran en la lista de perfiles y en el geojson.
* Un usuario cualquiera puede ver los perfiles marcados como públicos.
* Un usuario con el mismo grupo que un perfil puede modificarlo, y puede crear
  perfiles dentro de ese grupo. También puede agregar usuarios al grupo.
* Un usuario administrador puede hacer cualquier cosa (como crear otros
  administradores).

## 5 - Notificaciones por email

Notificar a los miembros de un grupo de los cambios realizados sobre perfiles
del grupo. Depende de la tarea *Grupos de usuarios*.


## 6 - Metadatos

Cada campo de horizonte, calicata, análisis, puede tener asociado el nombre del
método con el que se obtuvo el dato. El usuario puede definir perfiles
predeterminados para cuando se cargan nuevos datos.

/
/
## FASE 3 (?) Fecha inicio:___ Duración aproximada: ___
_________________________________________________________________________________

## 7 - Unidad cartográfica

Cada unidad cartográfica está compuesta en cierto % de 1 o más perfiles
modales.

Tabla con:
  * nombre
  * símbolo (dirige a GeoINTA)
  * serie
  * fase (de la serie)
  * %
  * IP (de la serie)
  * IP (de la unidad cartográfica)
  * capacidad de uso

Exportación en geojson de las regiones que conforman la unidad cartográfica o
las series individuales.

## 8 - Esquema del perfil

Con color, profundidad, nombre y un gif que representa la textura/estructura
del perfil.

## 9 - Series

Una serie incluye varios perfiles (con el mismo nombre), pero sólo uno de ellos
es modal. El número es único dentro de una Serie. Cada serie tiene una foto
característica, seleccionada entre los adjuntos de los perfiles.

Desde una serie se puede ir al mapa de la unidad cartográfica a la que
pertenece en GeoINTA.


Vistas:

* Lista de series:  http://anterior.inta.gov.ar/suelos/cartas/
* Cada serie (exportable a pdf):
  http://anterior.inta.gov.ar/suelos/cartas/series/Gelly.htm

Crear template de vistas

## 10 - Búsqueda avanzada

Una lista de campos y condiciones para la búsqueda (rangos, <, >, <=, >=, =).

## 11 - Exportar CSV en varios pasos

Estos serían los pasos:

1. Buscar perfiles
2. Marcar/seleccionar los requeridas
3. Seleccionar los campos de la descripción del perfil
4. Seleccionar los campos de horizontes

## 12 -Mostrar perfiles en un mapa

Desde la lista y la vista de cada perfil.

## 13 - Importar datos desde CSV

Hay que usar un csv estándar o tener una forma de detectar qué columnas están
presentes en el archivo.

