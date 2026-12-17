# Ejercicio 8 - Cuenta bancaria DawBank

Crea una clase `CuentaBancaria` con IBAN, titular y saldo. Los ingresos y retiradas deben validar importes y controlar los avisos por saldo negativo o movimientos superiores a 3000 euros.

---

## Código Java

<details>
<summary><b>Ver solución (CuentaBancaria.java)</b></summary>

```java
public class CuentaBancaria {
    private final String iban;
    private final String titular;
    private double saldo;

    public CuentaBancaria(String iban, String titular) {
        if (!ibanValido(iban)) {
            throw new IllegalArgumentException("IBAN no valido.");
        }
        if (titular == null || titular.trim().isEmpty()) {
            throw new IllegalArgumentException("Titular no valido.");
        }
        this.iban = iban;
        this.titular = titular;
        this.saldo = 0;
    }

    public static boolean ibanValido(String iban) {
        if (iban == null || iban.length() != 24) return false;
        if (!Character.isLetter(iban.charAt(0))
                || !Character.isLetter(iban.charAt(1))) return false;

        for (int i = 2; i < iban.length(); i++) {
            if (!Character.isDigit(iban.charAt(i))) return false;
        }
        return iban.equals(iban.toUpperCase());
    }

    public String getIban() { return iban; }
    public String getTitular() { return titular; }
    public double getSaldo() { return saldo; }

    public boolean ingresar(double cantidad) {
        if (cantidad <= 0) return false;
        saldo += cantidad;
        comprobarAvisos(cantidad);
        return true;
    }

    public boolean retirar(double cantidad) {
        if (cantidad <= 0 || saldo - cantidad < -50) return false;
        saldo -= cantidad;
        comprobarAvisos(cantidad);
        return true;
    }

    private void comprobarAvisos(double movimiento) {
        if (saldo < 0) {
            System.out.println("AVISO: Saldo negativo");
        }
        if (movimiento > 3000) {
            System.out.println("AVISO: Notificar a hacienda");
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
        CuentaBancaria cuenta = crearCuenta(sc);
        if (cuenta == null) return;

        int opcion;
        do {
            System.out.println("1. Datos de la cuenta");
            System.out.println("2. IBAN");
            System.out.println("3. Titular");
            System.out.println("4. Saldo");
            System.out.println("5. Ingreso");
            System.out.println("6. Retirada");
            System.out.println("7. Salir");
            opcion = leerEntero(sc);

            if (opcion == 1) {
                System.out.println("IBAN: " + cuenta.getIban());
                System.out.println("Titular: " + cuenta.getTitular());
                System.out.println("Saldo: " + cuenta.getSaldo() + " EUR");
            } else if (opcion == 2) {
                System.out.println(cuenta.getIban());
            } else if (opcion == 3) {
                System.out.println(cuenta.getTitular());
            } else if (opcion == 4) {
                System.out.println(cuenta.getSaldo() + " EUR");
            } else if (opcion == 5) {
                System.out.print("Cantidad a ingresar: ");
                if (!cuenta.ingresar(leerDouble(sc))) {
                    System.out.println("Cantidad no valida.");
                }
            } else if (opcion == 6) {
                System.out.print("Cantidad a retirar: ");
                if (!cuenta.retirar(leerDouble(sc))) {
                    System.out.println("Operacion no posible.");
                }
            } else if (opcion != 7) {
                System.out.println("Opcion no valida.");
            }
        } while (opcion != 7);

        sc.close();
    }

    private static CuentaBancaria crearCuenta(Scanner sc) {
        while (true) {
            System.out.print("IBAN: ");
            String iban = sc.nextLine().trim();
            System.out.print("Titular: ");
            String titular = sc.nextLine().trim();
            try {
                return new CuentaBancaria(iban, titular);
            } catch (IllegalArgumentException e) {
                System.out.println("Datos no validos. Intentelo de nuevo.");
            }
        }
    }

    private static int leerEntero(Scanner sc) {
        try {
            return Integer.parseInt(sc.nextLine());
        } catch (NumberFormatException e) {
            return -1;
        }
    }

    private static double leerDouble(Scanner sc) {
        try {
            return Double.parseDouble(sc.nextLine());
        } catch (NumberFormatException e) {
            return -1;
        }
    }
}
```

</details>
