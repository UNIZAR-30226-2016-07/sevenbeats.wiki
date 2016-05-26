Esta clase sirve para crear la base de datos e interactuar con ella. Los nombres de las tablas son:

+ artistas (_id, nombre, ruta)
+ listas (_id, nombre)
+ asignaciones (_id, lista*, cancion*, posicion)
+ albums (_id, titulo, ruta, artista*)
+ canciones (_id, titulo, duracion, artista*, valoracion, album*, genero, ruta)

(*) = clave extranjera

Existen un álbum y un artista por defecto cuyo _id vale 1.