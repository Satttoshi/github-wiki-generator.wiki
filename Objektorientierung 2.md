## Interfaces in Java

Interfaces in Java definieren eine Sammlung von Methoden, die von Klassen implementiert werden müssen. Im Gegensatz zu abstrakten Klassen können Interfaces mehrere Methoden enthalten, aber sie können keine Felder oder Implementierungen enthalten.

Interfaces können in Java anstelle von abstrakten Klassen für die Implementierung von Polymorphismus verwendet werden. Eine Klasse kann beliebig viele Interfaces implementieren, was es ermöglicht, mehrere Verhaltensweise zu definieren.

### Deklaration von Interfaces

```java
public interface Schnittstelle {
    void methode1();
    void methode2();
}
```

Interfaces werden mit dem Schlüsselwort `interface` statt `class` definiert. Innerhalb des Interfaces wird nur die Signatur der Methoden definiert, jedoch ohne ihren Körper. Klassen, die ein Interface implementieren, müssen alle in der Schnittstelle definierten Methoden implementieren.

### Implementierung von Interfaces

```java
public class Klasse implements Schnittstelle {
    @Override
    public void methode1() {
        System.out.println("Methode 1 wurde aufgerufen");
    }

    @Override
    public void methode2() {
        System.out.println("Methode 2 wurde aufgerufen");
    }
}
```

Eine Klasse, die ein Interface implementiert, verwendet das Schlüsselwort `implements` gefolgt vom Namen der Schnittstelle. Die Methoden, die in der Schnittstelle definiert sind, müssen in der Klasse implementiert werden. Die Implementierung der Methoden ist ähnlich wie bei einer abstrakten Methode, und der `@Override`-Annotation wird verwendet, um anzuzeigen, dass eine Methode eine Implementierung einer Schnittstelle ist.

### Verwendung von Interfaces

```java
public static void main(String[] args) {
    Schnittstelle objekt = new Klasse();
    objekt.methode1(); // Gibt "Methode 1 wurde aufgerufen" aus
    objekt.methode2(); // Gibt "Methode 2 wurde aufgerufen" aus
}
```

Wie bei abstrakten Klassen kann auch ein Interface als Datentyp verwendet werden. Ein Objekt, das ein Interface implementiert, kann als das Interface-Datentyp deklariert werden. In diesem Beispiel wird `objekt` als `Schnittstelle`-Datentyp deklariert und mit einer `Klasse`-Instanz initialisiert. Die Methoden `methode1()` und `methode2()` werden aufgerufen, und da `Klasse` das `Schnittstelle`-Interface implementiert, hat das `Klasse`-Objekt auch die Methoden `methode1()` und `methode2()`.