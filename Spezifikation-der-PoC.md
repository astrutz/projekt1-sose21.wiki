Im Folgenden werden die im Komponentendiagramm definierten Kernelemente aufgelistet und ihrer Relevanz für das Projekt nach sortiert. Auf Basis dieser Sortierung werden Proofs of Concept (PoC) definiert, die die am höchsten priorisierten Elemente prototypisch abbilden. Darüber hinaus wird der Funktionsumfang der PoC abgegrenzt, um Rücksicht auf die verfügbaren personellen Kapazitäten zu nehmen.

## Architekturelle Kernelemente

Nachfolgend werden die Kernelemente der Anwendung ohne eine Sortierung aufgelistet:

* Anzeige von Informationen zu Lebensmittelverschwendung
* Inventarisierung des Kühlschranks
* Chat, um innerhalb eines Haushalts die nächsten Mahlzeiten zu planen
* Bot, um automatische Vorschläge für die Essensplanung zu erhalten
* Vorschläge von Challenges durch den Bot anhand der Essensvorlieben
* Generierung einer Einkaufliste anhand der Essensplanung

## Priorisierung der Kernelemente
Im Folgenden werden die Kernelemente relativ zueinander priorisiert. Die Priorisierung der Kernelemente erfolgt anhand ihrer Relevanz für das strategische Ziel "Reduzierung der privaten Lebensmittelverschwendung".

1. Chat, um innerhalb eines Haushalts die nächsten Mahlzeiten zu planen
1. Bot, um automatische Vorschläge für die Essensplanung zu erhalten
1. Inventarisierung des Kühlschranks
1. Anzeige von Informationen zu Lebensmittelverschwendung
1. Generierung einer Einkaufliste anhand der Essensplanung
1. Vorschläge von Challenges durch den Bot anhand der Essensvorlieben

## Definition der PoC

Die Kernelemente "Inventarisierung des Kühlschranks" und "Anzeige von Informationen zu Lebensmittelverschwendung" lassen sich technisch durch die einfache Darstellung von Inhalten umsetzen und benötigen daher keinen Proof of Concept. Die "Generierung einer Einkaufliste anhand der Essensplanung" kann umgesetzt werden, indem die in der Essensplanung enthaltenen Lebensmittel aufgelistet werden. Da auch diese Funktionalität technisch trivial umsetzbar ist, wird sie als PoC vernachlässigt. Die drei restlichen Funktionalitäten werden als PoC eingeplant, wobei die Umsetzung von der personellen Kapazität und der Komplexität abhängt. Daher werden vorrangig die ersten beiden PoC umgesetzt, der dritte PoC wird optional umgesetzt, je nach zeitlicher Situation.

### PoC 1: Chat, um innerhalb eines Haushalts die nächsten Mahlzeiten zu planen

Die Chatfunktion soll so bereitgestellt werden, dass verschiedene Endgeräte miteinander kommunizieren und Nachrichten versenden können. Darüber hinaus soll es möglich sein Gerichte statt Nachrichten senden zu können. Die vorschlagbaren Gerichte sollen nicht aus einer Rezept API stammen, da dies einen zu hohen Aufwand für einen PoC bedeuten würde. Stattdessen wird eine Auswahl von 10 Rezepten implementiert, aus denen gewählt werden kann. Andere Personen können für diese Gerichte abstimmen. Diese Ergebnisse sollen für alle Teilnehmer des Chats sichtbar sein.

### PoC 2: Bot, um automatische Vorschläge für die Essensplanung zu erhalten

Aufbauend auf PoC 1 soll es jedem Teilnehmer des Chats möglich sein den Bot zu aktivieren. In der späteren Version wird diese Berechtigung auf bestimmte Teilnehmer eingeschränkt. Der Bot fragt nach Gerichten, die am nächsten Tag gekocht werden sollen. Daraufhin können Vorschläge gegeben und abgestimmt werden, wie in PoC 1 implementiert. Jeder Teilnehmer kann die Abstimmungsphase beenden. Daraufhin ermittelt der Bot einen Essensplan. Auch hier wird keine Rezept API verwendet, sondern eine feste Anzahl von Gerichten implementiert.

### PoC 3: Vorschläge von Challenges durch den Bot anhand der Essensvorlieben

*Optionale Umsetzung.* PoC 2 soll so erweitert werden, dass der Bot vor Bereitstellung des Essensplans den Teilnehmern eine passende Challenge anbietet. Diese Challenge kann angenommen oder abgelehnt werden per Abstimmung und hat Einfluss auf den Essensplan.