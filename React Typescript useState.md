## React useState Hook

Die ```useState``` Hook ist eine Funktion, welche die Verwendung von Zuständen (```state```) in React-Komponenten ermöglicht. 

### Anwendung

Die ```useState``` Hook kann innerhalb einer Funktionskomponente durch Destrukturierung importiert werden:

```javascript
import React, { useState } from 'react';
```

Mithilfe von ```useState``` kann innerhalb der Komponente eine Variable für den Zustand deklariert sowie initialisiert werden:

```javascript
const [counter, setCounter] = useState(0);
```

Die erste Variable ```counter``` enthält den aktuellen Zustand des Zählers, während die zweite Variable ```setCounter``` zum Aktualisieren des Zustands verwendet wird.

### Nutzen

Die ```useState``` Hook trägt dazu bei, die Komponenten in React zu vereinfachen, indem sie es dem Entwickler ermöglicht, Zustandsvariablen innerhalb einer Komponenten-Funktion zu verwenden. Sie vereinfacht die Implementierung von Komponenten, da man keine Klassen-Komponente verwenden muss, um auf die State-Variable zuzugreifen. Durch den Einsatz der ```useState```-Hook kann der Code kürzer und übersichtlicher werden.