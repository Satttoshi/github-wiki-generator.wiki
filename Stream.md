## Streams in Java

Streams sind eine Funktionalität in Java, die es ermöglicht, Daten in einer unendlichen oder endlichen Sequenz zu verarbeiten. Hier sind einige grundlegende Konzepte von Streams:

- **Source**: Streams können aus verschiedenen Datenquellen erstellt werden, z. B. aus einer Sammlung, einem Array oder einem Generator.

- **Intermediate Operations**: Streams können durch verschiedene Arten von Zwischenoperationen transformiert werden, z.B. Filtern, Sortieren, Mappen oder Gruppieren von Daten.

- **Terminal Operations**: Streams enden mit Terminaloperationen, wie z.B. das Reduzieren der Daten zu einem einzigen Wert oder das Sammeln der Daten in einer Sammlung.

```java
List<String> namen = Arrays.asList("Peter", "Paul", "Mary", "Anton", "Alex");

// Filtern nach Namen, die mit "P" beginnen, sortieren und sammeln als Liste
List<String> p_Namen = namen.stream()
                           .filter(n -> n.startsWith("P"))
                           .sorted()
                           .collect(Collectors.toList());
                           
// Mappen von Namen in Großbuchstaben und Sammeln als Set
Set<String> upperCase_Namen = namen.stream()
                                   .map(n -> n.toUpperCase())
                                   .collect(Collectors.toSet());
```

In diesem Beispiel wird eine Liste von Namen in einen Stream umgewandelt, gefiltert, sortiert und in eine Liste gesammelt. Ebenso wird eine Mappen-Operation durchgeführt, die alle Namen in Großbuchstaben umwandelt und als Set sammelt.

Streams bieten eine effektive Möglichkeit, große Datensätze zu verarbeiten, da sie unterstützen, parallele Verarbeitung von Daten zu erstellen und Daten pipelinieren zu lassen. Darüber hinaus macht die Fähigkeit, die Zwischen- und Terminaloperationen zu kombinieren, den Code lesbarer, wiederverwendbarer und skalierbarer.