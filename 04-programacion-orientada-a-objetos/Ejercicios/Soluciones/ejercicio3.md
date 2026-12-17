# Ejercicio 3 - Rectángulo

Crea una clase `Rectangulo` definida por las esquinas inferior izquierda y superior derecha. El constructor y los setters deben validar las coordenadas.

---

## Código Java

<details>
<summary><b>Ver solución completa (Rectangulo.java)</b></summary>

```java
public class Rectangulo {
    private int x1, y1, x2, y2;

    public Rectangulo(int x1, int y1, int x2, int y2) {
        if (x1 <= x2 && y1 <= y2) {
            setAllValid(x1, y1, x2, y2);
        } else {
            System.out.println("ERROR al instanciar Rectangulo...");
            setAllValid(0, 0, 0, 0);
        }
    }

    private void setAllValid(int x1, int y1, int x2, int y2) {
        this.x1 = x1;
        this.y1 = y1;
        this.x2 = x2;
        this.y2 = y2;
    }

    private void error() {
        System.out.println("ERROR: coordenadas no validas.");
        setAllValid(0, 0, 0, 0);
    }

    public int getX1() { return x1; }
    public int getY1() { return y1; }
    public int getX2() { return x2; }
    public int getY2() { return y2; }

    public void setX1(int x1) { if (x1 <= x2) this.x1 = x1; else error(); }
    public void setY1(int y1) { if (y1 <= y2) this.y1 = y1; else error(); }
    public void setX2(int x2) { if (x2 >= x1) this.x2 = x2; else error(); }
    public void setY2(int y2) { if (y2 >= y1) this.y2 = y2; else error(); }

    public void setX1Y1(int x1, int y1) {
        if (x1 <= x2 && y1 <= y2) setAllValid(x1, y1, x2, y2);
        else error();
    }

    public void setX2Y2(int x2, int y2) {
        if (x2 >= x1 && y2 >= y1) setAllValid(x1, y1, x2, y2);
        else error();
    }

    public void setAll(int x1, int y1, int x2, int y2) {
        if (x1 <= x2 && y1 <= y2) setAllValid(x1, y1, x2, y2);
        else error();
    }

    public void imprime() {
        System.out.println("(" + x1 + ", " + y1 + ") - (" + x2 + ", " + y2 + ")");
    }

    public int getPerimetro() {
        return 2 * ((x2 - x1) + (y2 - y1));
    }

    public int getArea() {
        return (x2 - x1) * (y2 - y1);
    }
}
```

</details>

<details>
<summary><b>Ver clase principal (Main.java)</b></summary>

```java
public class Main {
    public static void main(String[] args) {
        Rectangulo r1 = new Rectangulo(0, 0, 5, 5);
        Rectangulo r2 = new Rectangulo(7, 9, 2, 3);

        imprimir(r1);
        imprimir(r2);

        r1.setAll(2, 3, 8, 10);
        r2.setX1Y1(3, 4);

        imprimir(r1);
        imprimir(r2);
    }

    private static void imprimir(Rectangulo r) {
        r.imprime();
        System.out.println("Perimetro: " + r.getPerimetro()
                + " - Area: " + r.getArea());
    }
}
```

</details>
