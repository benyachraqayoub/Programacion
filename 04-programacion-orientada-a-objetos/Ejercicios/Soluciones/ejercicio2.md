# Ejercicio 2 - Persona

Crea una clase `Persona` con DNI, nombre, apellidos y edad. Debe incluir getters, setters y métodos para comprobar si es mayor de edad o jubilado.

---

## Código Java

<details>
<summary><b>Ver solución completa (Persona.java)</b></summary>

```java
public class Persona {
    private String dni;
    private String nombre;
    private String apellidos;
    private int edad;

    public Persona(String dni, String nombre, String apellidos, int edad) {
        this.dni = dni;
        this.nombre = nombre;
        this.apellidos = apellidos;
        this.edad = edad;
    }

    public String getDni() { return dni; }
    public void setDni(String dni) { this.dni = dni; }
    public String getNombre() { return nombre; }
    public void setNombre(String nombre) { this.nombre = nombre; }
    public String getApellidos() { return apellidos; }
    public void setApellidos(String apellidos) { this.apellidos = apellidos; }
    public int getEdad() { return edad; }
    public void setEdad(int edad) { this.edad = edad; }

    public void imprime() {
        System.out.println("DNI: " + dni);
        System.out.println("Nombre: " + nombre);
        System.out.println("Apellidos: " + apellidos);
        System.out.println("Edad: " + edad);
    }

    public boolean esMayorEdad() {
        return edad >= 18;
    }

    public boolean esJubilado() {
        return edad >= 65;
    }

    public int diferenciaEdad(Persona p) {
        return Math.abs(edad - p.edad);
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
        Persona p1 = leerPersona(sc, 1);
        Persona p2 = leerPersona(sc, 2);

        mostrarPersona(p1);
        mostrarPersona(p2);
        System.out.println("Diferencia de edad: " + p1.diferenciaEdad(p2));
        sc.close();
    }

    private static Persona leerPersona(Scanner sc, int numero) {
        System.out.println("Datos de la persona " + numero + ":");
        System.out.print("DNI: ");
        String dni = sc.nextLine();
        System.out.print("Nombre: ");
        String nombre = sc.nextLine();
        System.out.print("Apellidos: ");
        String apellidos = sc.nextLine();
        System.out.print("Edad: ");
        int edad = Integer.parseInt(sc.nextLine());
        return new Persona(dni, nombre, apellidos, edad);
    }

    private static void mostrarPersona(Persona p) {
        p.imprime();
        String mayorEdad = p.esMayorEdad() ? "es" : "no es";
        System.out.println(p.getNombre() + " " + p.getApellidos()
                + " con DNI " + p.getDni() + " " + mayorEdad + " mayor de edad.");
    }
}
```

</details>
