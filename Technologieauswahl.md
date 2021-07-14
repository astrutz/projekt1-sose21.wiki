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

#### Positive Consequences

* practicing frameworks that are relevant for other projects
* no explicit training because the technologies are common
* prototype is written in Node.js
* testing frameworks avaiable

#### Negative Consequences

* common technologies are reused instead of trying new technologies
* not all team members are familiar with it

### Vor- und Nachteile der Optionen

#### Node.js

Node.js is a server-side JavaScript web framework for creating HTTP servers and REST APIs.

* Good, because it has an own package manager
* Good, because it's extendable
* Good, because it minimizes boilerplate
* Good, because it's based on JavaScript such as the frontend
* Good, because it can be used in serverless enviroments
* Bad, because it creates large project files (node_modules)

#### C#

C# is an object oriented language, which provides HTTP Server in combination with the ASP.NET Core web framework.

* Good, because it's a stable language
* Bad, because it generates overhead
* Bad, because it's type-specific
* Bad, because it's unknown to the team

#### PHP

PHP is a server-side language to set up HTTP web servers.

* Good, because the documentation is thorough and complete
* Good, because it's a stable language
* Good, because it can be used in serverless enviroments
* Bad, because it has a lot of boilerplate

#### Kotlin (Ktor)

Ktor is a framework built by JetBrains for creating Web applications in Kotlin, making use of coroutines for high scalability and offering an idiomatic API.

* Good, because it provides syntactic sugar
* Bad, because it's type-specific
* Bad, because it offers only a small package manager


### Links

* [Node.js](https://nodejs.org/en/)
* [C#](https://docs.microsoft.com/de-de/dotnet/csharp/tour-of-csharp/)
* [PHP](https://php.net/manual/de/intro-whatis.php)
* [Ktor](https://github.com/ktorio/ktor)
