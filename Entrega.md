# Proyecto1_Org-Comp
## resumen
En este proyecto se desarrollará una simulación de procesamiento paralelo, que involucra la
ejecución de múltiples tareas de manera simultánea. El procesamiento en paralelo es crucial en la
computación moderna para mejorar el rendimiento y la eficiencia. La simulación requerirá del
diseño de un sistema con múltiples procesadores, memoria compartida y mecanismos de
comunicación entre procesadores.

# Entregable

Proyecto Parte 1

Julian Osorio Alturo, Jose Miguel Burgos Cuartas y Jeronimo Velasquez Escobar

EJERCICIO 1
![image](https://github.com/user-attachments/assets/2f99aaa2-63e0-44c6-b021-ef4f5b9dd9d0)



EJERCICIO 2
![image](https://github.com/user-attachments/assets/dfc56fbc-9f0d-4eeb-8c12-dca123eae820)

//Codigo del Ejercicio 2
import kareltherobot.*;
import java.awt.Color;
public class MiPrimerRobot implements Directions
{
public static void main(String [] args)
{
// Usamos el archivo que creamos del mundo
 World.readWorld("Mundo.kwld");
 World.setVisible(true);
// Coloca el robot en la posición inicial del mundo (1,1),
// mirando al Este, sin ninguna sirena.
Robot Karel = new Robot(1, 1, East, 0);
// Mover el robot 4 pasos
Karel.move();
Karel.move();
Karel.move();
Karel.move();
// Recoger los 5 beepers
Karel.pickBeeper();
Karel.pickBeeper();
Karel.pickBeeper();
Karel.pickBeeper();
Karel.pickBeeper();
// Girar a la izquierda y salir de los muros
Karel.turnLeft();
Karel.move();
Karel.move();
// Poner los beepers fuera de los muros
Karel.putBeeper();
Karel.putBeeper();
Karel.putBeeper();
Karel.putBeeper();
Karel.putBeeper();
// Ponerse en otra posición y apagar el robot
Karel.move();
Karel.turnOff();
}
}

EJERCICIO 3
![image](https://github.com/user-attachments/assets/2c71bbe7-6db2-4578-a411-36d0d2e0557d)

Que el robot azul se apague antes es algo que hicimos a propósito puesto que no nos pedían en ningún momento que se apagaran en el mismo punto.

//Codigo Ejercicio 3
import kareltherobot.*;
import java.awt.Color;
public class MiPrimerRobot implements Directions
{
public static void main(String [] args)
{
// Usamos el archivo que creamos del mundo
 World.readWorld("Mundo.kwld");
 World.setVisible(true);
// Coloca el robot en la posición inicial del mundo (1,1),
// mirando al Este, sin ninguna sirena.
Robot Karel = new Robot(1, 1, East, 0);
Robot Yandel = new Robot(1, 1, East, 0, Color.blue);
// Mover el robot 4 pasos
// IMPORTANTE ES A PROPO
Karel.move();
Yandel.move();
Karel.move();
Yandel.move();
Karel.move();
Yandel.move();
Karel.move();
// Recoger los 5 beepers
Karel.pickBeeper();
Karel.pickBeeper();
Karel.pickBeeper();
Karel.pickBeeper();
Karel.pickBeeper();
// Girar a la izquierda y salir de los muros
Karel.turnLeft();
Karel.move();
Yandel.move();
Karel.move();
Yandel.turnLeft();
Yandel.move();
// Poner los beepers fuera de los muros
Karel.putBeeper();
Karel.putBeeper();
Karel.putBeeper();
Karel.putBeeper();
Karel.putBeeper();
// Ponerse en otra posición y apagar el robot
Karel.move();
Yandel.move();
Karel.turnOff();
Yandel.turnOff();// Aqui se estan ejecutando en un mismo hilo y yandel termina en una calle atras
}
}





EJERCICIO 4
![image](https://github.com/user-attachments/assets/f82a2db6-b4cd-40c8-9363-4ce4b2631434)

Para este creamos un archivo llamado Racer.java, se encuentra tambien en la carpeta trabajos, que la puede encontrar en el repositorio de gitHub.

No utilizamos específicamente el código que se nos brindó en el enunciado, puesto que no se ejecutaban simultáneamente o en paralelo, pero buscando alternativas encontramos que implementando Runnable y creando un hilo y ejecutándolo llegamos a la solución. El lugar de aparicion del robot rojo es Calle 2 avenida 1, como se especificaba en pdf. 
//Codigo Punto 4
import kareltherobot.*;
import java.awt.Color;


class Racer extends Robot implements Runnable {
    public Racer(int Street, int Avenue, Direction direction, int beepers, Color color) {
        super(Street, Avenue, direction, beepers, color);
    } // World.setupThread(this);  // Decidi comentar esta parte debido a que no le encontraba utilidad a usarlo, no cambia en nada


    public void race() {
        while (!nextToABeeper()) // Tratara de moverse al estar encima de un beeper, luego recoge el beeper y se apaga
            move();
            pickBeeper();
            turnOff();
        }


    public void run() {
        race();
    }


    public static void main(String[] args) {
        World.readWorld("Mundo.kwld");
        World.setVisible(true);
        Racer first = new Racer(1, 1, East, 0, Color.blue);
        Racer second = new Racer(2, 1, East, 0, Color.red);
        Thread fiThread = new  Thread(first); //Implementando Runnable, nos permite el crear hilos funcionales y ejecutarlos con el metodo start(), al comenzar o iniciar el thread automaticamente llama al metodo run
        Thread sThread = new  Thread(second);
        sThread.start();    //Iniciamos los hilos de manera independiente y estos se ejecutan en paralelo, pero ambos hacen lo que el metodo race() especifica, por lo que siguen una misma ruta
        fiThread.start();
       
       
    }


}



Todo se encuentra comentado en el código.
