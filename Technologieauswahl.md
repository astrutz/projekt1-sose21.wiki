Aus dem Anwendungsszenario der Anwendung ergibt sich, dass sie als mobile Anwendung umgesetzt werden muss. Daher wurden die Wireframes für mobile Endgeräte umgesetzt. Im Folgenden werden verfügbare Technologien zur Umsetzung der PoCs auf Smartphones aufgelistet und verglichen. Daraufhin wird eine Technologie ausgewählt, in welcher die PoCs und auch die spätere Anwendung umgesetzt werden sollen. Zur Auswahl einer Technologie werden [Architectural Decision Records](https://adr.github.io/), kurz ADRs verwendet, die dazu dienen verschiedene Lösungen anhand ihrer Vorteile für ein Projekt gegeneinander abzuwägen, um so eine Entscheidung treffen zu können. Als Vorlage wird das [Markdown Architectural Decision Records](https://github.com/adr/madr) (MADR) verwendet und auf Deutsch übersetzt.  

Durch die in [Systemarchitektur](Systemarchitektur) vorgestellte Struktur sind Frontend und Backend getrennt. Daher werden für das Frontend und das Backend zwei unabhängige ADRs erstellt

## Nutzung von Flutter als Frontend-Technologie

* Status: vorgeschlagen
* Entscheider: Svend Becker, Alexander Strutz, Miriam Wiedmann
* Datum: 14.07.2021

### Entscheidungsfaktoren

* [driver 1, e.g., a force, facing concern, …]
* [driver 2, e.g., a force, facing concern, …]
* … <!-- numbers of drivers can vary -->

### Mögliche Optionen

* Kotlin
* Swift
* JavaScript
* React Native
* Flutter

### Entscheidung

Gewählte Option: Flutter

#### Positive Consequences <!-- optional -->

* [e.g., improvement of quality attribute satisfaction, follow-up decisions required, …]
* …

#### Negative Consequences <!-- optional -->

* [e.g., compromising quality attribute, follow-up decisions required, …]
* …

### Vor- und Nachteile der Optionen

#### Kotlin

[example | description | pointer to more information | …] <!-- optional -->

* Good, because [argument a]
* Good, because [argument b]
* Bad, because [argument c]
* … <!-- numbers of pros and cons can vary -->

#### Swift

[example | description | pointer to more information | …] <!-- optional -->

* Good, because [argument a]
* Good, because [argument b]
* Bad, because [argument c]
* … <!-- numbers of pros and cons can vary -->

#### JavaScript

[example | description | pointer to more information | …] <!-- optional -->

* Good, because [argument a]
* Good, because [argument b]
* Bad, because [argument c]
* … <!-- numbers of pros and cons can vary -->

#### React Native

[example | description | pointer to more information | …] <!-- optional -->

* Good, because [argument a]
* Good, because [argument b]
* Bad, because [argument c]
* … <!-- numbers of pros and cons can vary -->

#### Flutter

[example | description | pointer to more information | …] <!-- optional -->

* Good, because [argument a]
* Good, because [argument b]
* Bad, because [argument c]
* … <!-- numbers of pros and cons can vary -->

### Links

* [Link type] [Link to ADR] <!-- example: Refined by [ADR-0005](0005-example.md) -->
* … <!-- numbers of links can vary -->


***


## Nutzung von Node.js als Backend-Technologie

* Status: vorgeschlagen
* Entscheider: Svend Becker, Alexander Strutz, Miriam Wiedmann
* Datum: 14.07.2021

### Mögliche Optionen

* Node.js
* C#
* PHP
* Kotlin (Ktor)

### Entscheidung

Gewählte Option: Node.js

#### Positive Konsequenzen

* practicing frameworks that are relevant for other projects
* no explicit training because the technologies are common
* prototype is written in Node.js
* testing frameworks avaiable

#### Negative Konsequenzen

* common technologies are reused instead of trying new technologies
* not all team members are familiar with it

### Vor- und Nachteile der Optionen

#### Node.js

Node.js ist ein Server-seitiges JavaScript Web Framework zur Erstellung von HTTP Servern und REST APIs.

* Gut, weil es einen eigenen Package Manager gibt
* Gut, weil die erweiterbar ist
* Gut, weil es wenig "Boilerplate-Code" gibt
* Gut, weil sie einfach gehostet oder in der Cloud genutzt werden kann
* Schlecht, weil sie große Projektdateien erzeugt

#### C#

C# ist eine objektorientierte Sprache, die HTTP Server in Kombination mit dem ASP.NET Core-Webframework bereitstellt.

* Gut, weil sie eine stabile Sprache ist
* Schlecht, weil sie Overhead erzeugt
* Schlecht, weil sie typspezifisch ist
* Schlecht, weil sie dem Team unbekannt ist

#### PHP

PHP ist eine serverseitige Sprache zum Einrichten von HTTP-Webservern.

* Gut, denn die Dokumentation ist gründlich und vollständig
* Gut, weil sie eine stabile Sprache ist
* Gut, weil sie einfach gehostet oder in der Cloud genutzt werden kann
* Schlecht, weil es viel "Boilerplate-Code" gibt

#### Kotlin (Ktor)

Ktor ist ein von JetBrains entwickeltes Framework zum Erstellen von Webanwendungen in Kotlin, das Co-Routinen für eine hohe Skalierbarkeit verwendet und eine idiomatische API bietet.

* Schlecht, weil sie typspezifisch ist
* Schlecht, weil es nur einen kleinen Paketmanager bietet 


### Links

* [Node.js](https://nodejs.org/en/)
* [C#](https://docs.microsoft.com/de-de/dotnet/csharp/tour-of-csharp/)
* [PHP](https://php.net/manual/de/intro-whatis.php)
* [Ktor](https://github.com/ktorio/ktor)
