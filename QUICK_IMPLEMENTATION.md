# Quick Implementation - Cloth Config Stil

## Schritt-für-Schritt Anleitung

### Schritt 1: Text-Schatten aktivieren (2 Minuten)

Suche in `ColorEditorScreen.java` nach allen `drawText()` Aufrufen und ändere den letzten Parameter von `false` zu `true`:

**Zeile ~220:**

```java
// VORHER:
context.drawText(this.textRenderer, "HEX:", dialogX + 15, dialogY + dialogHeight - 30, 0xFFAAAAAA, false);

// NACHHER:
context.drawText(this.textRenderer, "HEX:", dialogX + 15, dialogY + dialogHeight - 30, 0xFFAAAAAA, true);
```

**In `renderParameterSliders()` (Zeile ~290):**

```java
// VORHER:
context.drawText(this.textRenderer, labels[i], x, cy + 2, 0xFFFFFF, false);

// NACHHER:
context.drawText(this.textRenderer, labels[i], x, cy + 2, 0xFFFFFFFF, true);
```

---

### Schritt 2: Dialog-Hintergrund & Rahmen (5 Minuten)

Ersetze in der `render()` Methode (Zeile ~210-213):

**VORHER:**

```java
// Dialog Background
context.fill(dialogX, dialogY, dialogX + dialogWidth, dialogY + dialogHeight, 0xFF000000);
context.drawBorder(dialogX, dialogY, dialogWidth, dialogHeight, 0xFFFFFFFF);
```

**NACHHER:**

```java
// Dialog Background - Cloth Config: Dunkelgrau statt Schwarz
context.fill(dialogX, dialogY, dialogX + dialogWidth, dialogY + dialogHeight, 0xFF101010);

// 3D-Rahmen-Effekt (Licht oben/links, Schatten unten/rechts)
context.fill(dialogX, dialogY, dialogX + dialogWidth, dialogY + 1, 0xFFC6C6C6); // Top
context.fill(dialogX, dialogY, dialogX + 1, dialogY + dialogHeight, 0xFFC6C6C6); // Left
context.fill(dialogX, dialogY + dialogHeight - 1, dialogX + dialogWidth, dialogY + dialogHeight, 0xFF373737); // Bottom
context.fill(dialogX + dialogWidth - 1, dialogY, dialogX + dialogWidth, dialogY + dialogHeight, 0xFF373737); // Right
```

---

### Schritt 3: SV-Picker & Preview Rahmen (5 Minuten)

Füge nach `renderSVPicker()` und nach der Preview Box in `render()` hinzu:

**Nach Zeile ~223 (nach renderSVPicker):**

```java
// SV-Picker Inset-Rahmen
context.fill(startX - 1, startY - 1, startX + SV_SIZE + 1, startY, 0xFF373737); // Top
context.fill(startX - 1, startY - 1, startX, startY + SV_SIZE + 1, 0xFF373737); // Left
context.fill(startX - 1, startY + SV_SIZE, startX + SV_SIZE + 1, startY + SV_SIZE + 1, 0xFFC6C6C6); // Bottom
context.fill(startX + SV_SIZE, startY - 1, startX + SV_SIZE + 1, startY + SV_SIZE + 1, 0xFFC6C6C6); // Right
```

**Ersetze Zeile ~230 (Preview Box Border):**

```java
// VORHER:
context.drawBorder(startX, previewY, SV_SIZE, PREVIEW_HEIGHT, 0xFF888888);

// NACHHER:
// Preview Box Inset-Rahmen
context.fill(startX - 1, previewY - 1, startX + SV_SIZE + 1, previewY, 0xFF373737); // Top
context.fill(startX - 1, previewY - 1, startX, previewY + PREVIEW_HEIGHT + 1, 0xFF373737); // Left
context.fill(startX - 1, previewY + PREVIEW_HEIGHT, startX + SV_SIZE + 1, previewY + PREVIEW_HEIGHT + 1, 0xFFC6C6C6); // Bottom
context.fill(startX + SV_SIZE, previewY - 1, startX + SV_SIZE + 1, previewY + PREVIEW_HEIGHT + 1, 0xFFC6C6C6); // Right
```

---

### Schritt 4: Hue-Slider Rahmen (3 Minuten)

Füge nach `renderHueSlider()` in `render()` hinzu (nach Zeile ~235):

```java
// Hue Slider Inset-Rahmen
context.fill(hueX - 1, startY - 1, hueX + HUE_WIDTH + 1, startY, 0xFF373737); // Top
context.fill(hueX - 1, startY - 1, hueX, startY + SV_SIZE + 1, 0xFF373737); // Left
context.fill(hueX - 1, startY + SV_SIZE, hueX + HUE_WIDTH + 1, startY + SV_SIZE + 1, 0xFFC6C6C6); // Bottom
context.fill(hueX + HUE_WIDTH, startY - 1, hueX + HUE_WIDTH + 1, startY + SV_SIZE + 1, 0xFFC6C6C6); // Right
```

---

### Schritt 5: Slider-Track Rahmen (5 Minuten)

Ersetze in `drawSliderTrack()` die letzte Zeile (Zeile ~340):

**VORHER:**

```java
context.drawBorder(x - 1, y - 1, w + 2, h + 2, 0xFF444444);
```

**NACHHER:**

```java
// 3D-Rahmen statt drawBorder (Cloth Config Stil)
// Dunkel oben/links (Eingedrückt)
context.fill(x - 1, y - 1, x + w + 1, y, 0xFF373737); // Top
context.fill(x - 1, y - 1, x, y + h + 1, 0xFF373737); // Left

// Hell unten/rechts
context.fill(x - 1, y + h, x + w + 1, y + h + 1, 0xFFC6C6C6); // Bottom
context.fill(x + w, y - 1, x + w + 1, y + h + 1, 0xFFC6C6C6); // Right
```

---

## Fertig! 🎉

Das war's! Dein Color Picker sollte jetzt den Cloth Config Stil haben.

### Testen:

```bash
./gradlew runClient
```

Drücke `R` im Spiel, um den Config-Screen zu öffnen, und klicke auf einen Color-Picker.

---

## Bonus: Noch bessere Handles (Optional)

### Slider-Handle mit 3D-Effekt

In `renderParameterSliders()` (Zeile ~300):

**VORHER:**

```java
// Draw Handle
int handleX = barX + (int)(vals[i] * SLIDER_WIDTH);
context.fill(handleX - 1, cy - 1, handleX + 1, cy + SLIDER_HEIGHT + 1, 0xFFFFFFFF);
```

**NACHHER:**

```java
// Draw Handle mit 3D-Effekt
int handleX = barX + (int)(vals[i] * SLIDER_WIDTH);
context.fill(handleX - 2, cy - 1, handleX + 2, cy + SLIDER_HEIGHT + 1, 0xFFE0E0E0); // Basis
context.fill(handleX - 2, cy - 1, handleX + 2, cy, 0xFFFFFFFF); // Top hell
context.fill(handleX - 2, cy + SLIDER_HEIGHT, handleX + 2, cy + SLIDER_HEIGHT + 1, 0xFF808080); // Bottom dunkel
```

### Hue-Slider Handle mit 3D-Effekt

In `renderHueSlider()` (Zeile ~260):

**VORHER:**

```java
// Handle
int handleY = y + (int)((hue / 360.0f) * SV_SIZE);
handleY = MathHelper.clamp(handleY, y, y + SV_SIZE - 2);

context.fill(x - 2, handleY, x + HUE_WIDTH + 2, handleY + 2, 0xFFFFFFFF);
```

**NACHHER:**

```java
// Handle mit 3D-Effekt
int handleY = y + (int)((hue / 360.0f) * SV_SIZE);
handleY = MathHelper.clamp(handleY, y, y + SV_SIZE - 2);

context.fill(x - 2, handleY, x + HUE_WIDTH + 2, handleY + 3, 0xFFE0E0E0); // Basis
context.fill(x - 2, handleY, x + HUE_WIDTH + 2, handleY + 1, 0xFFFFFFFF); // Top hell
context.fill(x - 2, handleY + 2, x + HUE_WIDTH + 2, handleY + 3, 0xFF808080); // Bottom dunkel
```

---

## Troubleshooting

### Problem: Rahmen sehen komisch aus

- **Lösung**: Stelle sicher, dass die Koordinaten korrekt sind (x1 < x2, y1 < y2)

### Problem: Text ist schwer lesbar

- **Lösung**: Überprüfe, dass der Shadow-Parameter auf `true` steht

### Problem: Farben passen nicht

- **Lösung**: Verwende exakt diese Hex-Werte:
  - Dialog: `0xFF101010`
  - Schatten: `0xFF373737`
  - Licht: `0xFFC6C6C6`

---

## Vergleich: Vorher vs. Nachher

### Vorher

```
┌─────────────────┐  ← Harter weißer Rahmen
│ ████████████    │  ← Schwarzer Hintergrund
│ Text            │  ← Kein Schatten
│ [═══════]       │  ← Flacher Slider
└─────────────────┘
```

### Nachher (Cloth Config)

```
╔═════════════════╗  ← 3D-Rahmen (hell oben/links)
║ ████████████    ║  ← Dunkelgrauer Hintergrund
║ Text            ║  ← Mit Schlagschatten
║ ╚═══════╝       ║  ← Eingedrückter Slider
╚═════════════════╝  ← 3D-Rahmen (dunkel unten/rechts)
```

---

## Nächste Schritte

1. Implementiere die Änderungen in der angegebenen Reihenfolge
2. Teste nach jedem Schritt
3. Vergleiche mit echten Cloth Config Screens
4. Passe Farben bei Bedarf an (z.B. wenn dein Mod ein anderes Theme hat)

Viel Erfolg! 🚀
