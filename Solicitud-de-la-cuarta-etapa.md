## Integración con R

Posibilidad de correr codigo de R sobre una seleccion de perfiles, con botones.
Por ej. Seleccionamos perfiles a partir de una búsqueda, y boton en menu (?) que diga: "analisis de parentesco". Corre un script sobre la seleccion, y muestra una salida grafica. 

Otra sería: 
Sobre una seleccion de perfiles, tener una ventana abajo (en comic sans), con un interprete de R. Idealmente que sea un interprete cosa que coloree el codigo o autcomplete. Sino al menos una caja de texto donde escribimos codigo y despues lo corre sobre la seleccion. El tema es que muchas veces las salidas pueden ser graficas o texto, o incluso archivos... 

Una solucion es integrar algo, por ejemplo: Shiny
http://www.rstudio.com/shiny/

## Visualización espacial

Sería interesante en la ventana de búsqueda un mapa con el los puntos del resultado de la busqueda. 
En este caso se podría usar algo como geoserver, o mapserver para simplemente visualizar la distribución espacial de la búsqueda.
Incluso cuando uno pone ver los perfiles, sería bueno que además de la lista poder ver la distribución espacial, Y con respecto a la lista: Podemos poner un "mostrando 20 de 1034 perfiles"? 

De todas maneras, también sería interensante poder hacer búsquedas espaciales: 
Por coordendas límites por ejemplo, o idealmente dibujando una caja. 
Más complejo quizás, por toponimia: Poner el nombre de una provincia, o de un departamento/partido.

