# README: Emotionen & Futurismus Processing Scripts

## Übersicht

Dieses Repository enthält eine Sammlung interaktiver Processing-Skripte, die zwei zentrale Themen explorieren:

1. Emotionen visualisieren – abstrakte, expressive Darstellungen von Stimmungen und Gefühlen.
2. Futuristische Systeme – dynamische, selbstorganisierte Simulationen inspiriert von Cyberpunk, Sci-Fi und post-impressionistischer Ästhetik.

Alle Skripte kombinieren ästhetische Visualisierung, interaktive Steuerung und logisch geschlossene Systeme, um visuell faszinierende und experimentelle Ergebnisse zu erzeugen.

---

## Skripte

### 1. Emotionale Visualisierung
- [Pulsierende Kreise](PulsierendeKreise): Darstellung von Stimmungen über Größe, Farbe und Bewegung der Kreise.
- [Herz / Spiegel der Stimmung](HerzSpiegelderStimmung): Interaktive Herzform, die Farb- und Bewegungsmuster basierend auf simulierten Emotionen anpasst.
- Steuerung: Maus bewegt Elemente, Tastatur verändert Intensität und Puls.

### 2. Futuristische Simulationen
- [Futuristisches Netz](FuturistischesNetz): Dynamisches, leuchtendes Netz, das Bewegungen von Knotenpunkten und Verbindungen simuliert.
- [Cyberpunk-Stadt:](Cyberpunk-Stadt) Neonfarbene, geometrische Architektur mit pulsierenden Lichtern und futuristischem Flair.

### 3. Selbstorganisierte Systeme
- [Game of Life](GameofLife) (Zellulärer Automat)
  - Conway’s Game of Life mit interaktiver Zellsteuerung.
  - Farben pulsieren je nach Generation, Space-Taste pausiert die Simulation.
- [Boids / Schwarmverhalten](BoidsSchwarmverhalten)
  - Schwarmintelligenz: Separation, Alignment, Cohesion.
  - Maus zieht oder stößt Boids ab; Q/W & A/S passen Geschwindigkeit und Wendekraft an.
- [Diffusions-Limited Aggregation (DLA)](Diffusions-Limited-Aggregation(DLA))
  - Fraktale Strukturen durch zufällige Partikelbewegung und Aggregation.
  - Farbmodulation nach Distanz zum Zentrum; W/S passen Partikelgeschwindigkeit an.
- [Predator-Prey / Lotka-Volterra](Predator-PreyLotka-Volterra)
  - Simulation von Räuber- und Beutepopulationen.
  - Dynamische Populationszyklen sichtbar; C-Taste setzt die Simulation zurück.
- [Reaction-Diffusion / Turing Patterns](Reaction-Diffusion/TuringPatterns)
  - Gray-Scott Modell erzeugt biologisch inspirierte Muster (Streifen, Punkte, Wirbel).
  - Maus lokal verändert die Substanzkonzentration.
- [Lindenmayer-System (L-System)](Lindenmayer-System(L-System))
  - Rekursive Baum-/Pflanzenstrukturen.
  - Zufällige Winkel, Längen und Farben erzeugen lebendige, natürliche Formen.
  - Optionen für Strichstärke, Iterationen und dynamische Variation.

---

## Installation & Nutzung

1. Processing IDE installieren: https://processing.org/download
2. Repository klonen oder Skripte herunterladen.
3. Skript öffnen: .pde-Datei in Processing öffnen.
4. Starten: Play-Button in Processing drücken.
5. Interaktivität nutzen:
   - Mausbewegungen, Drag & Drop, Klicks (abhängig vom Skript)
   - Tastatursteuerung für Parameteranpassungen (siehe Kommentare im Code)

---

## Steuerung (Beispiele)

Skript                | Steuerung
----------------------|-------------------------------
Game of Life          | Space = Start/Stop, Klick = Zelle umschalten, C = Reset
Boids                 | Maus = anziehen/abstoßen, Q/W = maxSpeed, A/S = maxForce, Space = Modus
DLA                   | W/S = Geschwindigkeit, C = Reset
Predator-Prey         | C = Reset
Reaction-Diffusion    | Maus drag = lokale B-Erhöhung
L-System              | Iterationen, Winkel, Strichstärke, Farben variabel im Code

---

## Ziel & Philosophie

Diese Skripte sind mehr als einfache Animationen. Sie dienen dazu:
- Gefühle sichtbar zu machen
- Futuristische und organische Systeme zu erkunden
- Selbstorganisation und emergentes Verhalten zu demonstrieren
- Künstlerische Experimente mit Logik, Mathematik und Interaktivität zu verbinden

Alle Skripte sind modular, interaktiv und leicht anpassbar, um eigene Experimente mit Emotionen und futuristischen Systemen durchzuführen.
