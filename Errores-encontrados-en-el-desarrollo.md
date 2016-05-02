# Clases:

## MainActivity:
1. Problemas con la visualización de álbumes en distintos tamaños de pantallas.<br>
 Solución: Adaptar desde el código las imágenes en tiempo de ejecución, y crear una clase que mantiene el formato cuadrado de los álbumes.

## SeeAlbum:
1. Problemas con threads: Android dio problemas al descargar la imagen de la URL en el thread principal ya que era demasiada carga de trabajo para él.<br>
 Solución: crear un nuevo thread para realizar la tarea. 
1. Problemas con la ruta: las ruta a la carpeta drawable no funcionaba de la forma esperada.<br>
 Solución: consultar en la documentación como acceder a la carpeta drawable.

##SeeSong:
1. Problemas con los permisos para acceder a los archivos de imagénes.<br>
 Solución: cambiar el android manifest y la ruta a los archivos.
2. Problemas con el rating, daba falla en el thread principal y no se guardaba bien en la base de datos. <br>
 Solución: mover el acceso a la base de datos a otro thread y comprobar que el método de la base de datos para acceder a la base de datos es correcto.