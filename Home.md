

**Objetivo principal**
Nuestro trabajo tiene como objetivo general recoger datos de un archivo csv y realizar operaciones con los mismos. Dicho archivo contiene en este caso particular la potencia(en GWh) generada en cada mes por 17 distintos tipos de generaciones en España durante los años 2021 y 2022.

**Ejecución**
Al ejecutar el programa lo primero que se encontrara será un menú principal con 4 opciones, siendo la primera un buscador de datos, la segunda 4 cálculos estadísticos, la tercera ordenación de datos y por ultimo se permite elegir una opción que finaliza el programa. Al escoger alguna de las opciones se abrirá un menú secundario destinado a esa opción.
![Captura de pantalla 2023-06-29 101647](https://github.com/aigora/tw_E10X_2022_2023-la_resistencia/assets/130782414/70b7ac10-06b5-468f-b45c-97999ba0edd4)


_Buscador de datos_
Al elegir el buscador, al usuario se le da la opción de poder escoger de entre todas las diferentes energías.
![Captura de pantalla 2023-06-29 103245](https://github.com/aigora/tw_E10X_2022_2023-la_resistencia/assets/130782414/2f815a37-3c04-463d-936d-d8876c229619)
Después se pregunta al usuario la posición del dato que quiere elegir, se puede elegir entre 1 y 24 ya que son 2 años.(por ejemplo si el usuario introduce 5 será la potencia generada en mayo 2021 y si elige el 13 será enero de 2022) El dato aparecerá en pantalla.


_Cálculos estadísticos_
En el menú de cálculos estadísticos tenemos cuatro opciones que pertenecen a los cálculos estadísticos que hemos escogido, siendo estos calcular la media anual, la mediana anual, la varianza anual y calcular el máximo y mínimo.
![Captura de pantalla 2023-06-29 104055](https://github.com/aigora/tw_E10X_2022_2023-la_resistencia/assets/130782414/15a940af-674f-470c-8c40-d4876ddd41a5)
La segunda pregunta que hace el programa es qué año le interesa al usuario. Por ultimo, qué generación quiere escoger. El programa extrae el dato elegido del segundo archivo y lo muestra en la pantalla.


_Ordenación de datos_
En la tercera opción, el usuario escoge el tipo de energía que quiera ordenar, el año y la forma de ordenación(De mayor a menor o viceversa).
![Captura de pantalla 2023-06-29 104613](https://github.com/aigora/tw_E10X_2022_2023-la_resistencia/assets/130782414/ddba102c-edd6-4a6c-8bf2-abe1b1721a3f)
Tras cada resultado bien obtenido el programa vuelve al menú secundario en el que estaba para preguntarle otra vez lo mismo, por eso mismo hemos añadido una opción para volver al menú principal si el usuario lo desea. También es importante enunciar que cada vez que un error es cometido por el usuario al elegir una opción(introduce una letra o símbolo o introduce un numero equivocado) se volverá al menú secundario en el que estaba trabajando y se le avisa de este error.

**Objetivos secundarios**
Lo que queríamos conseguir era un programa que permitía fácilmente utilizar menús que dieran opciones de volver y continuar. En cada menú te pide el programa lo necesario para encontrar el dato que se busca.
En cuanto a las funcionalidades, la función mas importante del programa se llama recoger, que esta destinada a recoger los datos de un archivo de extensión csv. Esta misma almacena los datos cambiados a números reales dentro de la memoria del ordenador.