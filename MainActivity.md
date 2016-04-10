Para rellenar el menu lateral se usa un ListView ("MainActivity_lista_menu") como el utilizado en clase.<br><br>

El botón de añadir canciones se llama "MainActivity_boton_anyadir".<br>
El botón de busqueda se llama "MainActivity_boton_busqueda".<br><br>

En la ventana principal también se utiliza un ListView ("MainActivity_lista_principal") para mostrar las canciones o los álbumes.<br>
Por si te atreves he añadido un GridLayout llamado "MainActivity_lista_cuadrada" para mostrar las caratulas de los albumes.<br>
Para cambiar el titulo de la ventana se utiliza "setTitle('lo que sea');".

Direcciones útiles:<br>
ListView Google: http://developer.android.com/intl/es/guide/topics/ui/layout/listview.html<br>
Ejemplo de Adaptador para hacerlo uno mismo: https://github.com/Pablololo12/Horarios/blob/master/app/src/main/java/pablololo12/horarios/TodoCursorAdapter.java<br>
Ejemplo de uso de adaptador y ListView:
https://github.com/Pablololo12/Horarios/blob/master/app/src/main/java/pablololo12/horarios/VerNotas.java<br>
Ejemplo de xml de cada elemento de la lista(Esto lo puede hacer Pablo):
https://github.com/Pablololo12/Horarios/blob/master/app/src/main/res/layout/vista.xml<br>
Más páginas con ejemplos:
http://jarroba.com/listview-de-android-en-pocas-lineas/<br>
http://www.limecreativelabs.com/usando-drawerlayout-para-crear-un-navigation-drawer/<br>
http://www.desarrollolibre.net/blog/tema/127/android/creando-un-navigation-drawer-menu-lateral-en-android (Bastante clara)<br>