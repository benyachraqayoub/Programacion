# Ejercicio 4 - Artículo

Crea una clase `Articulo` que gestione nombre, precio sin IVA, IVA fijo al 21 %, stock, PVP, descuentos, ventas y almacenamientos.

---

## Código Java

<details>
<summary><b>Ver solución completa (Articulo.java)</b></summary>

```java
public class Articulo {
    private String nombre;
    private double precio;
    private int iva;
    private int cuantosQuedan;

    public Articulo(String nombre, double precio, int iva, int cuantosQuedan) {
        if (nombre == null || nombre.trim().isEmpty() || precio < 0
                || iva != 21 || cuantosQuedan < 0) {
            System.out.println("ERROR al instanciar Articulo.");
            nombre = "Articulo invalido";
            precio = 0;
            iva = 21;
            cuantosQuedan = 0;
        }
        this.nombre = nombre;
        this.precio = precio;
        this.iva = iva;
        this.cuantosQuedan = cuantosQuedan;
    }

    public String getNombre() { return nombre; }
    public double getPrecio() { return precio; }
    public int getIva() { return iva; }
    public int getCuantosQuedan() { return cuantosQuedan; }

    public void setNombre(String nombre) {
        if (nombre != null && !nombre.trim().isEmpty()) this.nombre = nombre;
        else System.out.println("ERROR: nombre no valido.");
    }

    public void setPrecio(double precio) {
        if (precio >= 0) this.precio = precio;
        else System.out.println("ERROR: precio no valido.");
    }

    public void setIva(int iva) {
        if (iva == 21) this.iva = iva;
        else System.out.println("ERROR: el IVA debe ser 21.");
    }

    public void setCuantosQuedan(int cuantosQuedan) {
        if (cuantosQuedan >= 0) this.cuantosQuedan = cuantosQuedan;
        else System.out.println("ERROR: stock no valido.");
    }

    public void imprime() {
        System.out.printf("%s - Precio: %.2f - IVA: %d%% - PVP: %.2f%n",
                nombre, precio, iva, getPVP());
    }

    public double getPVP() {
        return precio * (1 + iva / 100.0);
    }

    public double getPVPDescuento(double descuento) {
        if (descuento < 0 || descuento > 100) {
            System.out.println("ERROR: descuento no valido.");
            return getPVP();
        }
        return getPVP() * (1 - descuento / 100.0);
    }

    public boolean vender(int cantidad) {
        if (cantidad <= 0 || cantidad > cuantosQuedan) return false;
        cuantosQuedan -= cantidad;
        return true;
    }

    public boolean almacenar(int cantidad) {
        if (cantidad <= 0) return false;
        cuantosQuedan += cantidad;
        return true;
    }
}
```

</details>

<details>
<summary><b>Ver clase principal (Main.java)</b></summary>

```java
public class Main {
    public static void main(String[] args) {
        Articulo articulo = new Articulo("Pijama", 10.0, 21, 5);

        articulo.imprime();
        System.out.println("PVP con 15% de descuento: "
                + articulo.getPVPDescuento(15));
        System.out.println("Venta de 2 unidades: " + articulo.vender(2));
        System.out.println("Almacenamiento de 3 unidades: " + articulo.almacenar(3));

        articulo.setPrecio(12.5);
        articulo.imprime();
        System.out.println("Quedan: " + articulo.getCuantosQuedan());
    }
}
```

</details>
