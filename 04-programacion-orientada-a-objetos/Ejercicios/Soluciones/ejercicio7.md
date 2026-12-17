# Ejercicio 7 - Entradas de Expocoches

Gestiona las entradas disponibles de la sala principal, compra-venta y zona VIP. El programa debe controlar las entradas agotadas y las cantidades solicitadas.

---

## Código Java

<details>
<summary><b>Ver solución (Zona.java)</b></summary>

```java
public class Zona {
    private int entradasPorVender;

    public Zona(int n) {
        entradasPorVender = n;
    }

    public int getEntradasPorVender() {
        return entradasPorVender;
    }

    public void vender(int n) {
        if (n <= 0) {
            System.out.println("La cantidad debe ser mayor que cero.");
        } else if (entradasPorVender == 0) {
            System.out.println("Lo siento, las entradas para esa zona estan agotadas.");
        } else if (entradasPorVender < n) {
            System.out.println("Solo me quedan " + entradasPorVender
                    + " entradas para esa zona.");
        } else {
            entradasPorVender -= n;
            System.out.println("Aqui tiene sus " + n + " entradas, gracias.");
        }
    }
}
```

</details>

<details>
<summary><b>Ver clase principal (Main.java)</b></summary>

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Zona principal = new Zona(1000);
        Zona compraVenta = new Zona(200);
        Zona vip = new Zona(25);
        int opcion;

        do {
            System.out.println("1. Mostrar numero de entradas libres");
            System.out.println("2. Vender entradas");
            System.out.println("3. Salir");
            opcion = leerEntero(sc);

            if (opcion == 1) {
                System.out.println("Principal: " + principal.getEntradasPorVender());
                System.out.println("Compra-venta: " + compraVenta.getEntradasPorVender());
                System.out.println("VIP: " + vip.getEntradasPorVender());
            } else if (opcion == 2) {
                System.out.println("1. Principal  2. Compra-venta  3. VIP");
                int zona = leerEntero(sc);
                System.out.print("Cantidad: ");
                int cantidad = leerEntero(sc);

                if (zona == 1) principal.vender(cantidad);
                else if (zona == 2) compraVenta.vender(cantidad);
                else if (zona == 3) vip.vender(cantidad);
                else System.out.println("Zona no valida.");
            } else if (opcion != 3) {
                System.out.println("Opcion no valida.");
            }
        } while (opcion != 3);

        sc.close();
    }

    private static int leerEntero(Scanner sc) {
        try {
            return Integer.parseInt(sc.nextLine());
        } catch (NumberFormatException e) {
            return -1;
        }
    }
}
```

</details>
