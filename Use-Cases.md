Im Folgenden werden Use Cases definiert, die den Interaktionsfluss des Nutzers mit dem System beschreiben.

## Use Case 1: Informationen zu Lebensmittelverschwendung einholen
**Akteur(e)**: Beliebiger Nutzer  
**Vorbedingung(en)**: -  
**Auslöser**: Nutzer ist interessiert an Tipps und Hilfen zur Vermeidung von Lebensmittelverschwendung  
**Endzustand im Erfolgsfall**: Nutzer ist informierter und kann die vorgeschlagenen Tipps im Alltag umsetzen.  
**Endzustand im Fehlerfall**: Nutzer findet keine Tipps, die er umsetzen kann/will.  

### Normaler Ablauf:
1. Nutzer öffnet die Anwendung.
2. Nutzer wählt über die Startseite die Schaltfläche zu "Tipps und Informationen" aus.
3. Nutzer sieht eine Liste von Informationen zur Lebensmittelverschwendung mit einem kurzen Beschreibungstext, sortiert nach Erstelldatum.
4. Nutzer wählt eine für ihn interessante Information aus und erhält weitere Inhalte diesbezüglich angezeigt.
5. Nutzer speichert Information auf dem eigenen Endgerät ab.

### Erweiterungen:
3a. Nutzer filtert oder sortiert die Liste nach bestimmten Faktoren, wie Autor, Stichworte, Kategorie oder Beliebtheit.  
4a. Nutzer stimmt mit Ja/Nein über die Relevanz und den Nutzen der angezeigten Information ab, wodurch sich der Wert "Beliebtheit" der Information ändert.  
5a. Nutzer teilt die Information mit weiteren Personen, beispielsweise über Messenger oder soziale Medien.  

### Variationen:
2'. Nutzer wählt "Tipps und Informationen" über ein Menü aus.

## Use Case 2: Einkaufsliste aus Essensvorschlägen generieren
**Akteur(e)**: Beliebige Nutzerzahl, Moderierender Nutzer mit weiteren Berechtigungen im System ("Moderator" genannt im Folgenden)  
**Vorbedingung(en)**: Nutzer befinden sich in einer gemeinsamen Gruppe  
**Auslöser**: Moderator möchte die nächste(n) Mahlzeite(n) und den damit verbundenen Einkauf planen  
**Endzustand im Erfolgsfall**: Mahlzeit(en) für die nahe Zukunft wurden festgelegt und eine Einkaufsliste wurde erstellt  
**Endzustand im Fehlerfall**: Es wurde(n) keine Mahlzeit(en) festgelegt; die Einkaufsliste ist unvollständig.  

### Normaler Ablauf:
1. Moderator öffnet die Anwendung.
2. Moderator wählt über die Startseite die Schaltfläche zu "Mahlzeiten und Einkaufspläne" aus.
3. Moderator konfiguriert das System (den Bot) bezüglich der Anzahl der Mahlzeiten, Einschränkungen (z.B. Allergien) und weiteren Parametern.
4. Moderator aktiviert das System (den Bot) zur Ermittlung der Mahlzeiten und startet somit die Vorschlagsphase.
5. Alle Nutzer werden über eine neue Umfrage des Bots benachrichtigt.
6. Alle Nutzer teilen dem Bot in einer Gruppenchat-Oberfläche mit, welche Gerichte oder Zutaten sie essen möchten.
7. Alle Nutzer bewerten die Vorschläge der anderen Nutzer mit "Gefällt mir/gefällt mir nicht".
8. Moderator beendet die Vorschlagsphase.
9. Bot schlägt den Nutzern eine Herausforderung für die nächste Mahlzeit vor, die die Verschwendung weiter verrringt, z.B: "Nutzt drei Zutaten, die im Kühlschrank sind und zeitnah ablaufen"
10. Nutzer akzeptieren die Herausforderung oder lehnen sie ab.
11. Bot schlägt den Nutzern Mahlzeiten vor, die die vorher angegebenen Wünsche und Meinungen berücksichtigen und startet somit die Abstimmungsphase.
12. Nutzer stimmen für Gerichte ab, die sie essen möchten.
13. Moderator beendet die Abstimmungsphase.
14. Bot zeigt Mahlzeiten und Gerichte an, die gekocht und gegessen werden.
15. Bot generiert eine Einkaufsliste, basierend auf den Mahlzeiten und Gerichten.

### Erweiterungen:
7a. Moderator entfernt Vorschläge, die Regeln brechen oder nicht erwünscht sind.  
10a. Falls die Herausforderung angenommen wird, gibt der Moderator nötige Eingaben, wie z.B. vorhandene Lebensmittel im Kühlschrank ein.  
15a. Moderator exportiert die Einkaufsliste oder teilt sie mit weiteren Personen.

### Variationen:
2'. Moderator wählt "Mahlzeiten und Einkaufspläne" über ein Menü aus.  
6'. Nutzer hat keine Vorlieben und wählt aus, dass es ihm egal sei.  
6''. Nutzer hat keine konkreten Vorlieben, bevorzugt aber eine bestimmte Art von Mahlzeit, wie z.B. "etwas warmes", "etwas ohne Fleisch", "etwas deftiges", "ohne Gluten" etc.  