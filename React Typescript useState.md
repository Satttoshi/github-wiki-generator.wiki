## useState in Typescript React

`useState` ist eine Funktion aus der React-Bibliothek, die es Komponenten ermöglicht, Zustände zu speichern. 

### Anwendung

```typescript
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <button onClick={() => setCount(count - 1)}>Decrement</button>
    </div>
  );
}
```

In diesem Beispiel speichert `useState` den Zustand der Variable `count` in einer Komponente namens `Counter`. 
Durch die Verwendung von `setCount` wird der Zustand von `count` aktualisiert, wenn der Benutzer auf 
den "Increment" oder "Decrement" Button klickt.

### Nutzen

Die Verwendung von `useState` bietet folgende Vorteile:

- **Stateful Components**: Die Verwendung von Zuständen in Komponenten ermöglicht es, den Zustand von UI-Elementen 
  auf der Benutzeroberfläche des Anwenders zu speichern, welche sich über die Zeit ändern können. 
- **Aktualisierungslogik**: Zustände können mit der `setX`-Funktion aktualisiert werden, ohne dass eine manuelle Neuzeichnung 
  erforderlich ist. Dies führt zu einer besseren Leistung und einer einfachen Verwaltung des React-Lebenszyklus.
- **Vermeidung von Props-Drilling**: Wertlose Props wie `onClick`, werden an Kindkomponenten weitergegeben, um 
  Ereignissteuerungsfunktionen aufzurufen. Mit `useState` können diese Funktionen direkt in der Komponente 
  implementiert werden, ohne dass sie an Unterkomponenten weitergegeben werden müssen.

`useState` ist ein in React unverzichtbares Hilfsmittel, das in der Praxis häufig genutzt wird und die Entwicklung 
von robusten und wiederverwendbaren Komponenten erleichtert.