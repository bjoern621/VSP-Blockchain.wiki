- Scrum-ähnlich
- 3 wöchentlich Sprints
- Weeklies am Dienstag (Zwischenstand, Probleme, etc.)
- Discord, Issues, ARC42
- Sprint Planning +Retro nach jedem Praktikumstermin
- Organisiert in GitHub Issues + Kanban Board (Issues Templates)
- Entwicklung auf separaten Branches + Pull Request
- Ausführlicher dokumentiert in CONTRIBUTING.md



Die Entwicklung folgt Test-Driven Development (TDD), wobei zu Beginn der zweiten Woche Test-Stubs und Mock-Klassen für zentrale Module (Collector, Processor, Gateway) erstellt werden.
Zudem gelten die Prinzipien von Clean Code (z. B. geringe Kopplung, hohe Kohäsion, sprechende Methodennamen) sowie SOLID-Prinzipien.
Architekturentscheidungen werden über ein modulares Pattern umgesetzt, das lose gekoppelte Services mit definierten Schnittstellen erlaubt.
Jeder Service ist so gestaltet, dass er unabhängig deploybar und testbar bleibt – eine Vorstufe zur späteren Kubernetes-Orchestrierung.