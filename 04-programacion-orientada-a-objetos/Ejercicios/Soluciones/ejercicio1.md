# Ejercicio 1 - Punto

Crea una clase `Punto` con las coordenadas `x` e `y`, sus getters y setters y métodos para imprimir, modificar, desplazar y calcular la distancia.

---

## Código Java

<details>
<summary><b>Ver solución completa (Punto.java)</b></summary>

```java
public class Punto {
    private int x;
    private int y;

    public Punto(int x, int y) {
        this.x = x;
        this.y = y;
    }

    public int getX() { return x; }
    public int getY() { return y; }
    public void setX(int x) { this.x = x; }
    public void setY(int y) { this.y = y; }

    public void imprime() {
        System.out.println("(" + x + ", " + y + ")");
    }

    public void setXY(int x, int y) {
        this.x = x;
        this.y = y;
    }

    public void desplaza(int dx, int dy) {
        x += dx;
        y += dy;
    }

    public int distancia(Punto p) {
        int dx = x - p.x;
        int dy = y - p.y;
        return (int) Math.round(Math.sqrt(dx * dx + dy * dy));
    }
}
```

</details>

<details>
<summary><b>Ver clase principal (Main.java)</b></summary>

```java
public class Main {
    public static void main(String[] args) {
        Punto p1 = new Punto(5, 0);
        Punto p2 = new Punto(10, 10);
        Punto p3 = new Punto(-3, 7);

        p1.imprime();
        p2.imprime();
        p3.imprime();

        p1.setX(p1.getX() + 2);
        p1.setY(p1.getY() - 3);
        p2.desplaza(5, -5);
        p3.setXY(p3.getX() * 2, p3.getY() + 1);

        p1.imprime();
        p2.imprime();
        p3.imprime();
        System.out.println("Distancia: " + p1.distancia(p2));
    }
}
```

</details>
