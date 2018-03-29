# Todas las piezas que se necesitan para la construcción de garabullo 

## Las herramientas.
Antes de nada, es importante saber qué herramientas se han usado para el diseño de todas las piezas. Igual a mucha gente le da igual, pero creo que un robot libre basado en tecnologías libres solo pertenece al patrimonio tecnológico de la humanidad si puede ser modificado por cualquiera en cualquier parte del mundo, y eso implica el uso de herramientas libres... que serio me he puesto... que va...

Lo dicho, para el diseño se han usado [FreeCAD](https://freecadweb.org/) y [OpenSCAD](http://www.openscad.org/) bajo [Ubuntu](https://www.ubuntu.com/). En cada momento usé uno de los dos programas en función de hacia donde me iba el aire ese día. No es una explicación muy técnica pero es la realidad.

## ORGANIZACION DEL REPOSITORIO.
Dentro de la carpeta [PIEZAS IMPRIMIBLES](https://github.com/garabullo/garabullo2018/tree/master/Piezas%20imprimibles) hay dos carpetas. 

En [SRC](https://github.com/garabullo/garabullo2018/tree/master/Piezas%20imprimibles/src) están las fuentes, suele ponerse así (src = source = fuentes). Ahí encontrarás los archivos con extensión _**.scad**_ de las piezas diseñadas con openscad, y las que tienen extensión _**.fcstd**_ que son las diseñadas con freecad.

Si lo que quieres es imprimir las piezas sin tocar nada del diseño, en la carpeta [STL](https://github.com/garabullo/garabullo2018/tree/master/Piezas%20imprimibles/stl) están los archivos imprimibles.

### CHASIS.
El chasis está diseñado en openscad, fue un poquito como reto, cansado de decir que con openscad no se pueden hacer "formitas", me decidí a usarlo para demostrarme a mi mismo que me equivocaba pensando eso. Aunque si yo creía que se podía, entonces... :thinking: ... yo estaba en lo cierto... sí se puede... otro dilema... estaba equivocado y en lo cierto a la vez... :alien: 

Aquí el archivo imprimible: [STL DEL CHASIS](https://github.com/garabullo/garabullo2018/blob/master/Piezas%20imprimibles/stl/garabullo_chasis.stl). Y Aquí su archivo fuente: [.scad del chasis](https://github.com/garabullo/garabullo2018/blob/master/Piezas%20imprimibles/src/garabullo_chasis.scad)

El chasis es la pieza más grande del robot, no necesita soportes. Todos los agujeros "altos" tienen debajo puentes, precisamente para evitar tener que poner soportes. Al tener que albergar un montón de componentes es recomendable, casi imprescindible, que la impresora esté bien calibrada, especialmente en la cantidad de filamento.