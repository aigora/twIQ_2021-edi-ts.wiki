## COCINANDO CON EDI'TS


#### **Objetivos:**


El objetivo principal del programa que hemos creado es el de poder poner en mano de cualquier persona todo tipo de recetas; útiles para diferentes situaciones, celebraciones o gustos. Este programa está diseñado para que personas de todas las edades puedan descubrir una infinidad de recetas.


![registro](https://github.com/aigora/twIQ_2021-edi-ts/blob/master/Images/registro.png?raw=true)

#### **Menú de inicio:**


Dentro del menú de inicio podemos encontrar dos opciones; la primera es “registrarse”, a partir de la cual el usuario puede elegir su nombre de usuario y una contraseña (si el usuario introducido coincide con alguno de los ya registrados, el programa nos pedirá que introduzcamos otro); la segunda es la opción de “iniciar sesión”, esta solo se puede utilizar una vez  tengamos un usuario registrado previamente (en caso de no coincidir con los datos guardados en el fichero, el programa dará error). 


![menu](https://github.com/aigora/twIQ_2021-edi-ts/blob/master/Images/menu.png?raw=true)


#### **Menú principal:**


En esta parte del programa encontramos 5 diferentes secciones de recetas, además de la opción de “salir” por la cual saldríamos del programa. Estas secciones son:

-¿Qué tienes en la nevera?: esta opción nos ofrece una serie de alimentos básicos a elegir, a partir de los cuales obtendremos las recetas seleccionadas. 

![nevera](https://github.com/aigora/twIQ_2021-edi-ts/blob/master/Images/nevera.png?raw=true)


-Por categorías: en esta sección encontraremos diferentes estilos de preparación para todo tipo de platos a degustar.

![menu](https://github.com/aigora/twIQ_2021-edi-ts/blob/master/Images/categorias.png?raw=true)

 
-Festividades: dentro de esta sección podremos ver una gran variedad de recetas y menús para las fechas más señaladas del año. 


-Ver todas las recetas: se trata de la opción la cual nos muestra todas las recetas del programa.

 
-Ver mis favoritos: una vez elegidas las recetas favoritas se mostrarán mediante esta opción.





#### **Fichero “usuarios.txt”:**


Se trata de un fichero en el que se irán almacenando los datos de cada usuario, desde el nombre de usuario y la contraseña hasta sus recetas favoritas; para ello contamos con un indicador que  asociará cada usuario con sus datos. De la misma forma, los favoritos se asociarán mediante tres marcadores que harán referencia a cada una de las opciones que el usuario haya marcado hasta llegar a la receta elegida; siendo el primer número una de las dos primeras secciones de recetas, el segundo una de las opciones ofrecidas por las anteriores, ya mencionadas, y el tercer y último marcador será el número de la receta favorita elegida por el usuario. 
