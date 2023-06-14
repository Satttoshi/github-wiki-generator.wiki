## Integrationstests mit Mock MVC

Mock MVC ist eine Funktion des Spring Frameworks, die bei der Erstellung von Integrationstests hilft. Es ermöglicht das Testen von Spring MVC-Controller-Methoden, ohne dass die Anwendung auf einem Server gestartet werden muss.

### Anwendung

Zunächst muss Mock MVC in die Testklasse importiert werden:

```java
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.test.web.servlet.setup.MockMvcBuilders;

...

private MockMvc mockMvc;

@Before
public void setup() {
    this.mockMvc = MockMvcBuilders.standaloneSetup(new MyController()).build();
}
```

Dann kann die `perform()`-Funktion aufgerufen werden, um eine Anforderung an den Controller zu senden und die erwarteten Antworten zu testen:

```java
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

...

@Test
public void testMyController() throws Exception {
    this.mockMvc.perform(get("/my-url"))
                .andExpect(status().isOk())
                .andExpect(content().string("Hello, world!"));
}
```

### Nutzen

Mock MVC ermöglicht eine schnellere und effizientere Testsuite, die ohne den Start einer voll funktionsfähigen Anwendung auf einem Server ausgeführt werden kann. Es kann spezifische Endpunkte testen und sicherstellen, dass sie die erwarteten Antworten zurückgeben.

Darüber hinaus können mit Mock MVC umfangreiche Tests durchgeführt werden, einschließlich der Validierung von Formularen, des Testens von fehlerhaften Anforderungen und vielem mehr. Agilere Entwicklungsteams können so schnell Feedback auf ihre Anwendung erhalten und die Fehlersuche sowie Korrekturen optimieren.