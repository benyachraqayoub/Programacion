# Examen tipo A - Primera evaluación

**Curso:** Primero de DAW  
**Asignatura:** Programación  
**Fecha:** 25/11/2026

## Enunciado

### Ejercicio 1

Desarrolla un programa que lea por teclado la nota de una asignatura. Debes validar que el valor esté entre 0 y 10; no se permitirá continuar con la ejecución con la nota sea incorrecta y se mostrará un mensaje.

Continúa con la ejecución hasta que la nota sea correcta y muestra la calificación equivalente a la siguiente tabla:

- Si la nota es inferior a 5: Insuficiente.
- Si la nota es mayor o igual a 5 y menor a 6: Suficiente.
- Si la nota es mayor o igual a 6 y menor a 7: Bien.
- Si la nota es mayor o igual a 7 y menor a 9: Notable.
- Si la nota es mayor o igual a 9 y menor de 10: Sobresaliente.
- Si la nota es 10: Matrícula de honor.

La lectura y validación de la nota se llevará a cabo con una función que deberá tener la siguiente cabecera:

```java
double leerNota();
```

### Ejercicio 2

Desarrolla un programa para hacer una conversión de euros a dólares y mostrar la cantidad de dólares resultante por pantalla.

Cuando se inicia el programa, primero el usuario introduce por teclado la cantidad de euros a convertir y continúa. El valor del cambio con los dólares es de 1,10 USD por euro.

Después se le pedirá al usuario si quiere efectuar otra conversión. Si el usuario responde que sí, el programa vuelve a pedir la cantidad en euros.

Si la respuesta es que no, el programa se detiene y muestra por pantalla el cambio realizado hasta ese momento. Si se abre de nuevo el programa, el cambio se habrá reiniciado.

Para cada conversión se aplicará una comisión según la cantidad de dólares obtenida:

- Cantidad inferior a 1000 $: comisión fija de 50 $.
- Cantidad desde 1000 $ hasta 2000 $: comisión del 7 %.
- Cantidad superior a 2000 $: comisión del 5 %.

Al acabar se debe mostrar el cambio de dólares, el valor de la comisión y el total que recibirá el usuario.

### Ejercicio 3

El programa leerá 8 números por teclado y calculará y mostrará por pantalla su media aritmética y cuál es el menor de los 8 números.

Para la lectura se debe hacer uso de una función llamada `leeNumero`, con parámetros y retorno según criterios.

Si algún número leído es 0, se interrumpirá la lectura y no se mostrará ni la media ni el menor. Tan solo se mostrará el mensaje:

```text
Proceso abortado!
```

### Ejercicio 4

Construye un programa que muestre el siguiente menú repetitivo hasta que el usuario seleccione la opción 4:

```text
1. Calcular el área de un cuadrado.
2. Calcular el área de un triángulo rectángulo.
3. Calcular el área de una circunferencia.
4. Acabar la ejecución del programa.
```

- Si se selecciona la opción 1, se llamará a una función `calcularAreaCuadrado`, que solicitará al usuario la longitud del lado y mostrará por pantalla el valor del área (`área cuadrado = lado * lado`).
- Si se selecciona la opción 2, se llamará a una función `calcularAreaTriangulo`, que solicitará la altura y la base, y mostrará el resultado del cálculo del área (`área triángulo = (base * altura) / 2`).
- Si se selecciona la opción 3, se llamará a una función `calcularAreaCircunferencia`, que solicitará el radio y mostrará el área (`área circunferencia = 3,141592 * radio * radio`).

---

## Soluciones

### Ejercicio 1: Validación y calificación de una nota

```java
import java.util.Scanner;

public class Ejercicio1 {
    static Scanner teclado = new Scanner(System.in);

    public static double leerNota() {
        double nota;

        do {
            System.out.print("Introduce una nota entre 0 y 10: ");
            nota = teclado.nextDouble();

            if (nota < 0 || nota > 10) {
                System.out.println("Nota incorrecta.");
            }
        } while (nota < 0 || nota > 10);

        return nota;
    }

    public static void main(String[] args) {
        double nota = leerNota();

        if (nota < 5) {
            System.out.println("Insuficiente");
        } else if (nota < 6) {
            System.out.println("Suficiente");
        } else if (nota < 7) {
            System.out.println("Bien");
        } else if (nota < 9) {
            System.out.println("Notable");
        } else if (nota < 10) {
            System.out.println("Sobresaliente");
        } else {
            System.out.println("Matrícula de honor");
        }
    }
}
```

### Ejercicio 2: Conversión de euros y comisión

```java
import java.util.Scanner;

public class Ejercicio2 {
    static Scanner teclado = new Scanner(System.in);

    public static void main(String[] args) {
        char repetir;

        do {
            System.out.print("Introduce la cantidad de euros: ");
            double euros = teclado.nextDouble();
            double dolares = euros * 1.10;
            double comision;

            if (dolares < 1000) {
                comision = 50;
            } else if (dolares <= 2000) {
                comision = dolares * 0.07;
            } else {
                comision = dolares * 0.05;
            }

            double total = dolares - comision;

            System.out.printf("Cambio: %.2f dólares%n", dolares);
            System.out.printf("Comisión: %.2f dólares%n", comision);
            System.out.printf("Total recibido: %.2f dólares%n", total);

            System.out.print("¿Quieres hacer otra conversión? (S/N): ");
            repetir = teclado.next().trim().toUpperCase().charAt(0);
        } while (repetir == 'S');
    }
}
```

### Ejercicio 3: Media y mínimo de ocho números

```java
import java.util.Scanner;

public class Ejercicio3 {
    static Scanner teclado = new Scanner(System.in);

    public static double leeNumero() {
        return teclado.nextDouble();
    }

    public static void main(String[] args) {
        double suma = 0;
        double menor = Double.MAX_VALUE;
        boolean abortado = false;

        for (int i = 1; i <= 8; i++) {
            System.out.print("Introduce el número " + i + ": ");
            double numero = leeNumero();

            if (numero == 0) {
                abortado = true;
                break;
            }

            suma += numero;
            if (numero < menor) {
                menor = numero;
            }
        }

        if (abortado) {
            System.out.println("Proceso abortado!");
        } else {
            System.out.println("Media aritmética: " + (suma / 8));
            System.out.println("Número menor: " + menor);
        }
    }
}
```

### Ejercicio 4: Menú de cálculo de áreas

```java
import java.util.Scanner;

public class Ejercicio4 {
    static Scanner teclado = new Scanner(System.in);

    public static void calcularAreaCuadrado() {
        System.out.print("Introduce la longitud del lado: ");
        double lado = teclado.nextDouble();
        System.out.println("Área del cuadrado: " + (lado * lado));
    }

    public static void calcularAreaTriangulo() {
        System.out.print("Introduce la base: ");
        double base = teclado.nextDouble();
        System.out.print("Introduce la altura: ");
        double altura = teclado.nextDouble();
        System.out.println("Área del triángulo: " + ((base * altura) / 2));
    }

    public static void calcularAreaCircunferencia() {
        System.out.print("Introduce el radio: ");
        double radio = teclado.nextDouble();
        System.out.println("Área de la circunferencia: " + (3.141592 * radio * radio));
    }

    public static void main(String[] args) {
        int opcion;

        do {
            System.out.println("1. Calcular el área de un cuadrado.");
            System.out.println("2. Calcular el área de un triángulo rectángulo.");
            System.out.println("3. Calcular el área de una circunferencia.");
            System.out.println("4. Acabar la ejecución del programa.");
            System.out.print("Selecciona una opción: ");
            opcion = teclado.nextInt();

            switch (opcion) {
                case 1:
                    calcularAreaCuadrado();
                    break;
                case 2:
                    calcularAreaTriangulo();
                    break;
                case 3:
                    calcularAreaCircunferencia();
                    break;
                case 4:
                    System.out.println("Fin del programa.");
                    break;
                default:
                    System.out.println("Opción no válida.");
            }
        } while (opcion != 4);
    }
}
```
