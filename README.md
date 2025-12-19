# WELT Blattmacher

**KI-gestützte Textredaktion – Artikel kürzen mit Präzision**

Ein webbasiertes Tool zur Generierung von Kürzungs-Prompts für WELT-Artikel. Das Tool erstellt strukturierte Anweisungen für KI-Modelle (Claude, ChatGPT etc.), um Artikel auf eine exakte Zielzeichenzahl zu kürzen.

## 🚀 Live-Demo

**URL:** `https://[DEIN-GITHUB-USERNAME].github.io/welt-blattmacher/`

## ✨ Features

- **Präzise Zeichenvorgaben:** Absolute Zeichenzahl oder Prozent des Originals
- **Flexible Toleranz:** ± 50 / 100 / 150 / 200 Zeichen
- **Redaktionelle Steuerung:**
  - Aspekte schützen (werden nicht gekürzt)
  - Aspekte freigeben (werden bevorzugt gestrichen)
  - Zusätzliche Anmerkungen
- **Live-Statistiken:** Zeichenzählung in Echtzeit
- **Ein-Klick-Export:** Prompt direkt in die Zwischenablage kopieren

## 📦 Installation auf GitHub Pages

### Schritt 1: Repository erstellen

1. Gehe zu [github.com/new](https://github.com/new)
2. Repository-Name: `welt-blattmacher`
3. Sichtbarkeit: **Public** (für GitHub Pages erforderlich)
4. Klicke auf **Create repository**

### Schritt 2: Datei hochladen

1. Klicke auf **uploading an existing file**
2. Lade die `index.html` hoch
3. Commit-Nachricht: `Initial commit`
4. Klicke auf **Commit changes**

### Schritt 3: GitHub Pages aktivieren

1. Gehe zu **Settings** → **Pages**
2. Source: **Deploy from a branch**
3. Branch: **main** / **(root)**
4. Klicke auf **Save**

### Schritt 4: URL abrufen

Nach 1–2 Minuten ist das Tool erreichbar unter:

```
https://[DEIN-GITHUB-USERNAME].github.io/welt-blattmacher/
```

## 🛠️ Technische Details

- **Einzelne HTML-Datei** mit eingebettetem CSS und JavaScript
- **Keine externen Abhängigkeiten** – funktioniert komplett offline
- **Deutsche Dezimalschreibweise** (1.000 statt 1,000)
- **Responsive Design** – funktioniert auf Desktop, Tablet und Smartphone
- **Farbschema:** Blaulastig (#0066CC als Hauptfarbe)

## 📋 Nutzung

1. **Artikel einfügen:** Headline, Vorspann, Autor und Fließtext in die entsprechenden Felder eingeben
2. **Parameter festlegen:** Zielzeichenzahl und Toleranz wählen
3. **Optional:** Redaktionelle Vorgaben eingeben (Aspekte schützen/freigeben)
4. **Prompt generieren:** Klick auf den Button
5. **Prompt kopieren:** In Claude, ChatGPT oder ein anderes LLM einfügen

## 📐 Kürzungslogik

### Wird NICHT gekürzt:
- Headline, Vorspann, Autorenzeile
- Nachrichtenkern / zentrale Aussage
- Exklusive Informationen und O-Töne
- Szenischer Einstieg und Schlusspointe

### Wird BEVORZUGT gekürzt:
- Redundanzen und Wiederholungen
- Ausschmückende Adjektive
- Nebensächliche Hintergrundinfos
- Sekundäre Beispiele

## 📄 Lizenz

Intern für WELT entwickelt.

---

**Erstellt für die WELT-Redaktion**
