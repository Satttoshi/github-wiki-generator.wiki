## useState in React

In React ist `useState` ein Hook, um Zustände innerhalb von Komponenten zu verwalten. 
Der Zustand ist ein Objekt, welches die Daten enthält, die sich im Laufe der Zeit ändern können. 

### Anwendung

```jsx
import React, { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  const increment = () => setCount(count + 1);
  const decrement = () => setCount(count - 1);

  return (
    <div>
      <button onClick={decrement}>-</button>
      <span>{count}</span>
      <button onClick={increment}>+</button>
    </div>
  );
}
```

In diesem Beispiel hat die `Counter`-Komponente einen Zustand `count` sowie 
zwei Methoden `increment()` und `decrement()`, die den Zustand ändern.

### Nutzen

`useState` ermöglicht es, dass Komponenten auf Benutzereingaben und andere Ereignisse reagieren können, 
indem sie ihren Zustand verändern. Dieser Ansatz fördert eine programmatische 
Struktur - statt direkt auf das DOM zuzugreifen und Werte zu ändern, 
deklarieren Komponenten nur ihren Zustand und lassen React die Schwerarbeit leisten.

Dies verbessert die Wiederverwendbarkeit und Lesbarkeit von Komponenten 
und erhöht auch ihre Fehlertoleranz, indem unbeabsichtigte oder unerwartete Mutationen vermieden werden.