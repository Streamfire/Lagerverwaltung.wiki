# Alle Meeting-Logs
## 22.10.18 - ab ~15:30: Oberfläche, DB, Konkretere Ideen zu Funktionen
### Anwesende
> Martin, Benjamin, Lukas

#### Behandelte Punkte (grob)

- Brauchen Anbindung an Datenbank vor weiteren Schritten

- Einzelne Pakete nicht als Objekt

- Optimaler Lagerauslastungsalgorithmus gibt an wie viele Pakete maximal in Fach passen

- Eine Art von Paket in Fach (exakte Maße)

- Wenn Paket bspw. andere Menge, aber selbe Abmaße hat wie in deinem Fach gelagerte Teile -> trotzdem anderes Fach

- Lager verwalten: 

                   1. Lager als Reiter darunter Expandable Panels für Regale
                   2. Toolbar mit Funktionen
                   3. Aufklappbares Panel für Fächer mit Informationen über Teile in Beschreibung
                   4. Aufklappbare Zusatzinformationen
                   5. Gesamtes Lager aus DB beim Aufrufen der Funktion laden

- Liste von Teilen, wo Maße schon eingelagerter Pakete vorhanden sind

- Dynamische Liste mit Haltbarkeiten für ein jeweiliges Lagerfach

- Eigene Datenbank für Pakete (Fremdschlüssel zu Artikeln)

- Farbcodes für Auslastung von Lagerfach in Lagerfächeransicht

- Artikel = Teile

- Datenbanken für: 

                   1. Lager
                   2. Regale
                   3. Historie
                   4- Artikel
                   5. Pakete
                   6. Benutzer

- Historie: Beschreibung, Zeitstempel; Überlaufende (alte) Einträge werden aus Historie rausgeschoben (gelöscht)

- Suche: Seperate Felder für verschiedene Suchkriterien (Name, Menge, Preis, etc.; optional: speicherbare Filteroptionen)

## 05.10.18 - ab 13:00: Besprechung Einlagerungskonzept
### Anwesende
> Martin, Benjamin, Conny, Lukas

#### Behandelte Punkte (grob)

- Nur quaderförmige Pakete

- Gefächertes Lagersystem

- Nur 1 Art von Teilen in einem Fach (z.B. nur M9 Edelstahlschrauben)

- Einheitliche Fächergröße in einem Regal

- Vorüberlegung zum Algorithmus zum Einlagern in Fach (z.B. nur Z-Achse drehen)

- Bei vorhandener zusätzlicher Zeit: Chaotisches System

- Liste von Regalen, wobei jedes Element eine Liste der Fächer enthält

- Mit VirtualBox verschiedene Konfigurationen von PCs testen

## 04.10.18 - ab 21:00: Github Einführung
### Anwesende
> Martin, Benjamin, Conny, Lukas, Marlene

#### Behandelte Punkte (grob)
- Erklärung Github Prinzip
- Github Arbeitsweise (dezentral) im Vgl. zu SVN (zentral)
- Besitzt Repositories (Ordner mit Quellcode)
- Funktionsweise Pull (Aktualisierung Repositories)
- Funktionsweise Commit (nur Änderung auf PC)
- Funktionsweise Push (Finalisierung)
---
- Erklärung Branches (Master und Dev)
- Master für stabil
- Dev für work in progress
- Erstmal nur in Dev pushen 
---
- Durchführung eines Test Commits
- Durchführung eines Reverts (nur in rückwärts chronologischer Folge)
- Merges passieren, wenn Änderungen durch Pull und Commit akzeptiert werden