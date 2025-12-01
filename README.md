# Dienstplan App - Automatischer Schichtplan Generator

Eine vollständige HTML/JavaScript-Anwendung zur automatischen Erstellung von Dienstplänen (Schichtplänen) mit intelligentem Algorithmus.

## 🌟 Features

### Mitarbeiterverwaltung
- Mitarbeiter hinzufügen und verwalten
- Individuelle maximale Schichten pro Woche festlegen
- Übersichtliche Mitarbeiterliste

### Schichtverwaltung
- Flexible Schichtdefinition (Früh-, Spät-, Nachtschicht)
- Konfigurierbare Anzahl benötigter Mitarbeiter pro Schicht
- Schichtzeiten definieren

### Intelligenter Planungsalgorithmus
Der Algorithmus berücksichtigt:
- ✅ Gleichmäßige Verteilung der Schichten unter allen Mitarbeitern
- ✅ Maximale Schichten pro Mitarbeiter pro Woche
- ✅ Keine Doppelschichten am selben Tag
- ✅ Mindestens 1 Tag Pause nach Nachtschichten
- ✅ Faire Verteilung der Schichttypen

### Visualisierung
- Übersichtliche Kalenderansicht
- Farbcodierte Schichttypen
- Statistiken und Auswertungen
- Responsive Design für alle Geräte

## 🚀 Verwendung

### 1. Öffnen
Einfach die `index.html` im Browser öffnen - keine Installation oder Server erforderlich!

### 2. Mitarbeiter hinzufügen
- Gehen Sie zum Tab "👥 Mitarbeiter"
- Namen eingeben
- Maximale Schichten pro Woche festlegen
- Auf "Mitarbeiter hinzufügen" klicken

### 3. Schichten definieren
- Wechseln Sie zum Tab "🕐 Schichten"
- Schichtname eingeben (z.B. "Frühschicht")
- Schichttyp auswählen
- Anzahl benötigter Mitarbeiter festlegen
- Startzeit eingeben
- Auf "Schicht hinzufügen" klicken

### 4. Dienstplan generieren
- Gehen Sie zum Tab "⚙️ Plan erstellen"
- Startdatum wählen
- Anzahl der zu planenden Tage eingeben
- Auf "🚀 Dienstplan generieren" klicken

### 5. Plan anzeigen
- Der generierte Plan wird automatisch im Tab "📋 Dienstplan" angezeigt
- Statistiken zeigen Übersicht über Schichtverteilung
- Farbcodierte Tabelle zeigt alle Zuweisungen

## 🧮 Algorithmus-Details

### Schichtzuweisungs-Logik

```
FÜR jeden Tag im Planungszeitraum:
    FÜR jede Schicht:
        1. Erstelle Pool verfügbarer Mitarbeiter:
           - Filter: Noch nicht max. Schichten in dieser Woche
           - Filter: Noch keine Schicht an diesem Tag
           - Filter: Bei vorheriger Nachtschicht min. 1 Tag Pause

        2. Sortiere nach Schichtanzahl (fair distribution)

        3. Weise benötigte Anzahl Mitarbeiter zu
           (bevorzugt die mit weniger Schichten)
```

### Constraint Handling
- **Wochenlimit**: Prüfung der Schichtanzahl pro Woche vor Zuweisung
- **Tageskonflikt**: Nur eine Schicht pro Mitarbeiter pro Tag
- **Erholungszeit**: Nach Nachtschicht automatisch 1 Tag Pause
- **Gleichverteilung**: Algorithmus bevorzugt Mitarbeiter mit weniger Schichten

## 💾 Datenspeicherung

Die App verwendet den Browser LocalStorage:
- Alle Daten bleiben lokal gespeichert
- Keine Server-Verbindung erforderlich
- Daten bleiben nach Browser-Neustart erhalten
- Privacy-friendly - keine Datenübertragung

## 🎨 Technologie

- **Reines HTML/CSS/JavaScript** - Keine Frameworks oder Dependencies
- **Responsive Design** - Funktioniert auf Desktop, Tablet und Smartphone
- **Modern UI** - Gradient-Design mit intuitivem Tab-Layout
- **LocalStorage API** - Persistente Datenspeicherung

## 📱 Browser-Kompatibilität

- ✅ Chrome/Edge (empfohlen)
- ✅ Firefox
- ✅ Safari
- ✅ Opera

## 🔧 Anpassungen

### Schichttypen erweitern
Im Code in der `addShift()` Funktion können weitere Schichttypen hinzugefügt werden:
```javascript
<select id="shiftType">
    <option value="morning">Frühschicht</option>
    <option value="afternoon">Spätschicht</option>
    <option value="night">Nachtschicht</option>
    <!-- Weitere Typen hier -->
</select>
```

### Farben anpassen
CSS-Klassen für Schichtfarben:
```css
.shift-morning { background: #ffeaa7; }
.shift-afternoon { background: #fab1a0; }
.shift-night { background: #6c5ce7; }
```

### Algorithmus-Parameter
In der `generateSchedule()` Funktion können Constraints angepasst werden:
- Mindest-Pausenzeit nach Nachtschichten
- Maximale aufeinanderfolgende Schichten
- Bevorzugte Schichtverteilung

## 📄 Lizenz

Open Source - Frei verwendbar für private und kommerzielle Zwecke.

## 🤝 Beitragen

Verbesserungsvorschläge und Pull Requests sind willkommen!

---

**Viel Erfolg bei der Dienstplanung!** 📅✨
