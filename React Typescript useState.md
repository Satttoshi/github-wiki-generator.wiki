## Verwendung von useState in React-Komponenten

Eine der wesentlichen Funktionen der React-Bibliothek ist die Möglichkeit, 
Komponenten zu erstellen, die den Zustand der Anwendung widerspiegeln. 
`useState` ist eine React-Funktion, 
die es Entwicklern ermöglicht, den Zustand innerhalb von Komponenten zu verwalten.

### Anwendung

```javascript
import React, { useState } from 'react';

function ExampleComponent() {
    const [counter, setCounter] = useState(0);

    function incrementCounter() {
        setCounter(counter + 1);
    }

    return (
        <div>
            <p>Counter: {counter}</p>
            <button onClick={incrementCounter}>Increase</button>
        </div>
    );
}
```

In diesem Beispiel definiert die `useState`-Funktion den Zustand von `ExampleComponent`. 
Das Argument `0` stellt den initialen Zustand des `counter`-Wertes dar. 
Die Funktion `setCounter` aktualisiert den `counter`-Wert und löst 
eine Neuberechnung der Darstellung der Komponente aus.

Die Darstellung der Komponente `ExampleComponent` zeigt den aktuellen 
`counter`-Wert und einen Button zum Inkrementieren des Zählers.

### Nutzen

Die Verwendung von `useState` in React-Komponenten erlaubt es Entwicklern, 
den Zustand innerhalb der Komponenten zu verwalten und die Darstellung der 
Komponente in Echtzeit zu aktualisieren.

- **Dynamische Anwendungen**: Eine dynamische Anwendung kann mithilfe von `useState` erstellt werden, indem sie die Darstellung der Komponente neu berechnen.
- **Benutzerinteraktionen**: `useState` erlaubt es, auf Benutzerinteraktionen und Zustandsänderungen zeitnah zu reagieren und den neu berechneten Zustand der Benutzeroberfläche zu aktualisieren.

`useState` erleichtert die Verwendung von Zuständen in React-Komponenten, indem es eine einfache API mit einer leistungsstarken Implementierung bereitstellt.