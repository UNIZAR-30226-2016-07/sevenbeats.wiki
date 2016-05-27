# Clases:

## MainActivity:
1. Problemas con la visualización de álbumes en distintos tamaños de pantallas.<br>
 Solución: Adaptar desde el código las imágenes en tiempo de ejecución, y crear una clase que mantiene el formato cuadrado de los álbumes.
2. Al volver a la pantalla principal desde SeeAlbum no se volvía a la lista de álbumes.<br>
 Solución: Modificar la acción del botón atrás.

## SeeAlbum:
1. Problemas con threads: Android dio problemas al descargar la imagen de la URL en el thread principal ya que era demasiada carga de trabajo para él.<br>
 Solución: crear un nuevo thread para realizar la tarea. 
2. Problemas con la ruta: las ruta a la carpeta drawable no funcionaba de la forma esperada.<br>
 Solución: consultar en la documentación como acceder a la carpeta drawable.

## SeeSong:
1. Problemas con los permisos para acceder a los archivos de imagénes.<br>
 Solución: cambiar el android manifest y la ruta a los archivos.
2. Problemas con el rating, daba falla en el thread principal y no se guardaba bien en la base de datos. <br>
 Solución: mover el acceso a la base de datos a otro thread y comprobar que el método de la base de datos para acceder a la base de datos es correcto.

## SeeListaReproduccion:
1. Problemas a la hora de reproducir, debido a que se llegaban a estados no soportados.<br>
 Solución: se tuvo que revisar la información sobre Media Player para cerrarlo correctamente, dado que el fallo resulto ser por cierre incorrecto.
2. Problemas con los permisos en versiones nuevas de android. Las nuevas versiones android piden los permisos a medida que se van usando.<br>
 Solución: es el programador el que se debe preocupar de pedir al usuario los permisos. Se creo un método que pide permisos de almacenamiento.