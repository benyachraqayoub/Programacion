# Ejercicio 6 - Pizza

Crea una clase `Pizza` con tipo, tamaño y estado. Cada pizza nueva comienza como pedida y solo puede servirse una vez.

---

## Código Java

<details>
<summary><b>Ver solución completa (Pizza.java)</b></summary>

```java
public class Pizza {
    private String tipo;
    private String tamano;
    private String estado;

    public Pizza(String tipo, String tamano) {
        this.tipo = tipo;
        this.tamano = tamano;
        this.estado = "pedida";
    }

    public void sirve() {
        if (estado.equals("pedida")) {
            estado = "servida";
        } else {
            System.out.println("esa pizza ya se ha servido");
        }
    }

    public void imprimir() {
        System.out.println("pizza " + tipo + " " + tamano + ", " + estado);
    }
}
```

</details>

<details>
<summary><b>Ver programa principal (PedidosPizza.java)</b></summary>

```java
public class PedidosPizza {
    public static void main(String[] args) {
        Pizza p1 = new Pizza("margarita", "mediana");
        Pizza p2 = new Pizza("funghi", "familiar");
        p2.sirve();
        Pizza p3 = new Pizza("cuatro quesos", "mediana");

        p1.imprimir();
        p2.imprimir();
        p3.imprimir();
        p2.sirve();
    }
}
```

</details>
