# Ejercicio 5 - Hora

Crea una clase `Hora` con hora, minutos y segundos privados. Los constructores y setters deben validar los valores permitidos.

---

## Código Java

<details>
<summary><b>Ver solución completa (Hora.java)</b></summary>

```java
public class Hora {
    private int hora;
    private int minutos;
    private int segundos;

    public Hora() {
        this(0, 0, 0);
    }

    public Hora(int hora, int minutos, int segundos) {
        setHoraCompleta(hora, minutos, segundos);
    }

    private boolean horaValida(int hora) {
        return hora >= 0 && hora <= 23;
    }

    private boolean minutosValidos(int minutos) {
        return minutos >= 0 && minutos <= 59;
    }

    private boolean segundosValidos(int segundos) {
        return segundos >= 0 && segundos <= 59;
    }

    public int getHora() { return hora; }
    public int getMinutos() { return minutos; }
    public int getSegundos() { return segundos; }

    public void setHora(int hora) { this.hora = horaValida(hora) ? hora : 0; }
    public void setMinutos(int minutos) { this.minutos = minutosValidos(minutos) ? minutos : 0; }
    public void setSegundos(int segundos) { this.segundos = segundosValidos(segundos) ? segundos : 0; }

    public void setHoraCompleta(int hora, int minutos, int segundos) {
        if (horaValida(hora) && minutosValidos(minutos) && segundosValidos(segundos)) {
            this.hora = hora;
            this.minutos = minutos;
            this.segundos = segundos;
        } else {
            this.hora = 0;
            this.minutos = 0;
            this.segundos = 0;
        }
    }

    public String getHoraCompleta() {
        return hora + ":" + minutos + ":" + segundos;
    }

    public void imprmirHora() {
        System.out.println(getHoraCompleta());
    }
}
```

</details>

<details>
<summary><b>Ver clase principal (Main.java)</b></summary>

```java
public class Main {
    public static void main(String[] args) {
        Hora h1 = new Hora();
        Hora h2 = new Hora(10, 30, 45);
        Hora h3 = new Hora(25, 70, 90);

        h1.imprmirHora();
        h2.imprmirHora();
        h3.imprmirHora();

        h1.setHoraCompleta(18, 5, 9);
        h2.setHora(23);
        h2.setMinutos(59);
        h2.setSegundos(58);
        h3.setHoraCompleta(12, 30, 15);

        h1.imprmirHora();
        h2.imprmirHora();
        h3.imprmirHora();
    }
}
```

</details>
