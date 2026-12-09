# Practica3DYF



Juan José Regueira Fernández.



W -> Moverse hacia delante

A -> Moverse hacia la izquierda
S -> Moverse hacia atrás
D -> Moverse hacia la derecha

F -> Bajar

R-> Subir



4 -> Agarrar objeto



Ficha de diseño:



Nombre: "La bola luminosa"

Que enseña y en qué orden: mirar, moverse, agarrar, lanzar.

Como se comunica: Hay una bola en el centro de la habitación, cuando el jugador la toca esta empieza a a brillar y al agarrarla hace un sonido.



Bola: La misma utilizada para la practica anterior editada.



Pedestal: "Pedestal" de Krag Studio.





Tras intentar todas las opciones, no he podido encontrar el error por el cual no se pueden agarrar los objetos.

El peso de la bola de bolos es de 2kg. La bola tiene el BP grab component para poder agarrarla y lanzarla. Lo mismo con el resto de componentes que se tienen que agarrar.



El damage threshold de la estatua está en 50000.0, de otra forma se rompía al iniciar la simulación.



Tanto las partes del mr potato como el dardo tienen lógica, si se sueltan cerca del cuerpo o de la diana, hacen snap a estos.

