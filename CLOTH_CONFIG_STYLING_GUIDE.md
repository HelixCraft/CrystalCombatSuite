# Cloth Config Design-Sprache für ColorEditorScreen

## Analyse: Aktuelle vs. Cloth Config Stil

### Aktueller Zustand

- **Hintergrund**: Schwarzes Overlay (`0x80000000`) + schwarzer Dialog (`0xFF000000`)
- **Rahmen**: Harter weißer Rahmen (`0xFFFFFFFF`)
- **Input-Felder**: Standard TextFieldWidget (Minecraft-Stil)
- **Slider**: Dünne Rahmen (`0xFF444444`)
- **Text**: Weiß ohne konsistente Schatten

### Cloth Config Stil

- **Hintergrund**: Dunkelgrau mit leichter Transparenz
- **Rahmen**: 3D-Effekt mit Licht/Schatten-Kanten
- **Input-Felder**: "Eingedrückter" Look (Inset-Effekt)
- **Slider**: Vanilla-Button-Stil mit 3D-Effekt
- **Text**: Immer mit Schlagschatten (Drop Shadow)

---

## Konkrete Änderungen für ColorEditorScreen.java

### 1. Dialog-Hintergrund & Rahmen

**Aktuell:**

```java
// Dialog Background
context.fill(dialogX, dialogY, dialogX + dialogWidth, dialogY + dialogHeight, 0xFF000000);
context.drawBorder(dialogX, dialogY, dialogWidth, dialogHeight, 0xFFFFFFFF);
```

**Cloth Config Stil:**

```java
// Dialog Background - Dunkelgrau statt Schwarz
context.fill(dialogX, dialogY, dialogX + dialogWidth, dialogY + dialogHeight, 0xFF101010);

// 3D-Rahmen-Effekt (Licht oben/links, Schatten unten/rechts)
// Äußerer Rahmen - Hell (Lichtquelle)
context.fill(dialogX, dialogY, dialogX + dialogWidth, dialogY + 1, 0xFFC6C6C6); // Top
context.fill(dialogX, dialogY, dialogX + 1, dialogY + dialogHeight, 0xFFC6C6C6); // Left

// Innerer Rahmen - Dunkel (Schatten)
context.fill(dialogX, dialogY + dialogHeight - 1, dialogX + dialogWidth, dialogY + dialogHeight, 0xFF373737); // Bottom
context.fill(dialogX + dialogWidth - 1, dialogY, dialogX + dialogWidth, dialogY + dialogHeight, 0xFF373737); // Right
```

---

### 2. Text mit Schlagschatten

**Aktuell:**

```java
context.drawText(this.textRenderer, "HEX:", dialogX + 15, dialogY + dialogHeight - 30, 0xFFAAAAAA, false);
context.drawText(this.textRenderer, labels[i], x, cy + 2, 0xFFFFFF, false);
```

**Cloth Config Stil:**

```java
// IMMER mit Shadow (letzter Parameter = true)
context.drawText(this.textRenderer, "HEX:", dialogX + 15, dialogY + dialogHeight - 30, 0xFFAAAAAA, true);
context.drawText(this.textRenderer, labels[i], x, cy + 2, 0xFFFFFFFF, true);
```

**Änderung in `renderParameterSliders()`:**

```java
context.drawText(this.textRenderer, labels[i], x, cy + 2, 0xFFFFFFFF, true); // Shadow aktiviert
```

---

### 3. SV-Picker & Preview Box - Inset-Effekt

**Aktuell:**

```java
// Preview Box
context.fill(startX, previewY, startX + SV_SIZE, previewY + PREVIEW_HEIGHT, getARGB());
context.drawBorder(startX, previewY, SV_SIZE, PREVIEW_HEIGHT, 0xFF888888);
```

**Cloth Config Stil (Eingedrückt):**

```java
// SV-Picker Rahmen (nach renderSVPicker)
// Dunkel oben/links (Schatten)
context.fill(startX - 1, startY - 1, startX + SV_SIZE + 1, startY, 0xFF373737); // Top
context.fill(startX - 1, startY - 1, startX, startY + SV_SIZE + 1, 0xFF373737); // Left

// Hell unten/rechts (Licht)
context.fill(startX - 1, startY + SV_SIZE, startX + SV_SIZE + 1, startY + SV_SIZE + 1, 0xFFC6C6C6); // Bottom
context.fill(startX + SV_SIZE, startY - 1, startX + SV_SIZE + 1, startY + SV_SIZE + 1, 0xFFC6C6C6); // Right

// Preview Box - Inset-Rahmen
context.fill(startX - 1, previewY - 1, startX + SV_SIZE + 1, previewY, 0xFF373737); // Top
context.fill(startX - 1, previewY - 1, startX, previewY + PREVIEW_HEIGHT + 1, 0xFF373737); // Left
context.fill(startX - 1, previewY + PREVIEW_HEIGHT, startX + SV_SIZE + 1, previewY + PREVIEW_HEIGHT + 1, 0xFFC6C6C6); // Bottom
context.fill(startX + SV_SIZE, previewY - 1, startX + SV_SIZE + 1, previewY + PREVIEW_HEIGHT + 1, 0xFFC6C6C6); // Right
```

---

### 4. Slider-Track - 3D-Effekt

**Aktuell:**

```java
context.drawBorder(x - 1, y - 1, w + 2, h + 2, 0xFF444444);
```

**Cloth Config Stil:**

```java
// Ersetze drawBorder durch 3D-Rahmen
// Dunkel oben/links (Eingedrückt)
context.fill(x - 1, y - 1, x + w + 1, y, 0xFF373737); // Top
context.fill(x - 1, y - 1, x, y + h + 1, 0xFF373737); // Left

// Hell unten/rechts
context.fill(x - 1, y + h, x + w + 1, y + h + 1, 0xFFC6C6C6); // Bottom
context.fill(x + w, y - 1, x + w + 1, y + h + 1, 0xFFC6C6C6); // Right
```

**Vollständige Methode:**

```java
private void drawSliderTrack(DrawContext context, int x, int y, int type) {
    int w = SLIDER_WIDTH;
    int h = SLIDER_HEIGHT;

    // Alpha slider needs special checkerboard rendering
    if (type == 6) {
        // Draw checkerboard background first
        for (int px = 0; px < w; px++) {
            for (int py = 0; py < h; py++) {
                boolean isLight = ((px / 4) + (py / 4)) % 2 == 0;
                int bgColor = isLight ? 0xFFC0C0C0 : 0xFF808080;
                context.fill(x + px, y + py, x + px + 1, y + py + 1, bgColor);
            }
        }
        // Now blend current color on top with increasing alpha
        int[] rgb = hsvToRgb(hue, saturation, value);
        for (int px = 0; px < w; px++) {
            float t = px / (float)w;
            int a = (int)(t * 255);
            for (int py = 0; py < h; py++) {
                boolean isLight = ((px / 4) + (py / 4)) % 2 == 0;
                int bgR = isLight ? 0xC0 : 0x80;
                int bgG = isLight ? 0xC0 : 0x80;
                int bgB = isLight ? 0xC0 : 0x80;

                int finalR = (rgb[0] * a + bgR * (255 - a)) / 255;
                int finalG = (rgb[1] * a + bgG * (255 - a)) / 255;
                int finalB = (rgb[2] * a + bgB * (255 - a)) / 255;

                context.fill(x + px, y + py, x + px + 1, y + py + 1, packArgb(255, finalR, finalG, finalB));
            }
        }
    } else {
        // Normal slider - horizontal gradient via loop
        for (int i = 0; i < w; i++) {
            float t = i / (float)w;
            int color = getSliderColor(type, t);
            context.fill(x + i, y, x + i + 1, y + h, color);
        }
    }

    // 3D-Rahmen statt drawBorder (CLOTH CONFIG STIL)
    // Dunkel oben/links (Eingedrückt)
    context.fill(x - 1, y - 1, x + w + 1, y, 0xFF373737); // Top
    context.fill(x - 1, y - 1, x, y + h + 1, 0xFF373737); // Left

    // Hell unten/rechts
    context.fill(x - 1, y + h, x + w + 1, y + h + 1, 0xFFC6C6C6); // Bottom
    context.fill(x + w, y - 1, x + w + 1, y + h + 1, 0xFFC6C6C6); // Right
}
```

---

### 5. Hue-Slider Rahmen

**Nach `renderHueSlider()` in `render()`:**

```java
// Hue Slider
int hueX = startX + SV_SIZE + 10;
renderHueSlider(context, hueX, startY);

// Hue Slider Rahmen (Inset-Effekt)
context.fill(hueX - 1, startY - 1, hueX + HUE_WIDTH + 1, startY, 0xFF373737); // Top
context.fill(hueX - 1, startY - 1, hueX, startY + SV_SIZE + 1, 0xFF373737); // Left
context.fill(hueX - 1, startY + SV_SIZE, hueX + HUE_WIDTH + 1, startY + SV_SIZE + 1, 0xFFC6C6C6); // Bottom
context.fill(hueX + HUE_WIDTH, startY - 1, hueX + HUE_WIDTH + 1, startY + SV_SIZE + 1, 0xFFC6C6C6); // Right
```

---

### 6. Input-Felder (TextFieldWidget)

Die Standard-TextFieldWidget von Minecraft haben bereits einen guten Stil. Für noch mehr Cloth Config Look:

**Optional - Custom Rendering um TextFields:**

```java
// Nach super.render() in render()
// Zeichne zusätzliche Rahmen um Input-Felder für "Inset"-Effekt
int inputX = startX + SV_SIZE + HUE_WIDTH + SLIDER_WIDTH + 45;
int inputY = startY;
int inputWidth = 40;
int inputHeight = 16;
int rowSpacing = 20;

TextFieldWidget[] fields = {sField, vField, rField, gField, bField, aField};
for (int i = 0; i < fields.length; i++) {
    int fx = fields[i].getX();
    int fy = fields[i].getY();
    int fw = fields[i].getWidth();
    int fh = fields[i].getHeight();

    // Subtiler Inset-Effekt
    context.fill(fx - 1, fy - 1, fx + fw + 1, fy, 0xFF555555); // Top
    context.fill(fx - 1, fy - 1, fx, fy + fh + 1, 0xFF555555); // Left
}
```

---

## Zusammenfassung der Farbwerte

### Cloth Config Farbpalette

```java
// Hintergründe
0xFF101010  // Dunkelgrau (Dialog-Hintergrund)
0x80000000  // Halbtransparent Schwarz (Screen-Overlay) - BEHALTEN

// 3D-Rahmen
0xFF373737  // Dunkelgrau (Schatten - oben/links bei Inset)
0xFFC6C6C6  // Hellgrau (Licht - unten/rechts bei Inset)

// Text
0xFFFFFFFF  // Weiß (Haupttext) - IMMER mit Shadow
0xFFAAAAAA  // Hellgrau (Sekundärtext) - IMMER mit Shadow

// Checkerboard (Alpha-Visualisierung)
0xFF808080  // Dunkelgrau
0xFFC0C0C0  // Hellgrau
```

---

## Vollständige render() Methode mit allen Änderungen

```java
@Override
public void render(DrawContext context, int mouseX, int mouseY, float delta) {
    this.renderBackground(context, mouseX, mouseY, delta); // Dark overlay

    // Dialog Background - CLOTH CONFIG: Dunkelgrau statt Schwarz
    context.fill(dialogX, dialogY, dialogX + dialogWidth, dialogY + dialogHeight, 0xFF101010);

    // 3D-Rahmen-Effekt (Licht oben/links, Schatten unten/rechts)
    context.fill(dialogX, dialogY, dialogX + dialogWidth, dialogY + 1, 0xFFC6C6C6); // Top
    context.fill(dialogX, dialogY, dialogX + 1, dialogY + dialogHeight, 0xFFC6C6C6); // Left
    context.fill(dialogX, dialogY + dialogHeight - 1, dialogX + dialogWidth, dialogY + dialogHeight, 0xFF373737); // Bottom
    context.fill(dialogX + dialogWidth - 1, dialogY, dialogX + dialogWidth, dialogY + dialogHeight, 0xFF373737); // Right

    int startX = dialogX + PADDING;
    int startY = dialogY + 30;

    // 1. SV Picker
    renderSVPicker(context, startX, startY);

    // SV-Picker Inset-Rahmen
    context.fill(startX - 1, startY - 1, startX + SV_SIZE + 1, startY, 0xFF373737); // Top
    context.fill(startX - 1, startY - 1, startX, startY + SV_SIZE + 1, 0xFF373737); // Left
    context.fill(startX - 1, startY + SV_SIZE, startX + SV_SIZE + 1, startY + SV_SIZE + 1, 0xFFC6C6C6); // Bottom
    context.fill(startX + SV_SIZE, startY - 1, startX + SV_SIZE + 1, startY + SV_SIZE + 1, 0xFFC6C6C6); // Right

    // 2. Preview Box
    int previewY = startY + SV_SIZE + 5;
    fillCheckerboard(context, startX, previewY, SV_SIZE, PREVIEW_HEIGHT);
    context.fill(startX, previewY, startX + SV_SIZE, previewY + PREVIEW_HEIGHT, getARGB());

    // Preview Box Inset-Rahmen
    context.fill(startX - 1, previewY - 1, startX + SV_SIZE + 1, previewY, 0xFF373737); // Top
    context.fill(startX - 1, previewY - 1, startX, previewY + PREVIEW_HEIGHT + 1, 0xFF373737); // Left
    context.fill(startX - 1, previewY + PREVIEW_HEIGHT, startX + SV_SIZE + 1, previewY + PREVIEW_HEIGHT + 1, 0xFFC6C6C6); // Bottom
    context.fill(startX + SV_SIZE, previewY - 1, startX + SV_SIZE + 1, previewY + PREVIEW_HEIGHT + 1, 0xFFC6C6C6); // Right

    // 3. Hue Slider
    int hueX = startX + SV_SIZE + 10;
    renderHueSlider(context, hueX, startY);

    // Hue Slider Inset-Rahmen
    context.fill(hueX - 1, startY - 1, hueX + HUE_WIDTH + 1, startY, 0xFF373737); // Top
    context.fill(hueX - 1, startY - 1, hueX, startY + SV_SIZE + 1, 0xFF373737); // Left
    context.fill(hueX - 1, startY + SV_SIZE, hueX + HUE_WIDTH + 1, startY + SV_SIZE + 1, 0xFFC6C6C6); // Bottom
    context.fill(hueX + HUE_WIDTH, startY - 1, hueX + HUE_WIDTH + 1, startY + SV_SIZE + 1, 0xFFC6C6C6); // Right

    // 4. Parameter Sliders
    int slidersX = hueX + HUE_WIDTH + 10;
    renderParameterSliders(context, slidersX, startY, mouseX, mouseY);

    // Hex Label - MIT SHADOW
    context.drawText(this.textRenderer, "HEX:", dialogX + 15, dialogY + dialogHeight - 30, 0xFFAAAAAA, true);

    super.render(context, mouseX, mouseY, delta);
}
```

---

## Vorher/Nachher Vergleich

### Vorher

- Schwarzer Dialog mit hartem weißen Rahmen
- Flache Slider mit dünnem grauen Rahmen
- Text ohne Schatten
- Technischer, nicht-Minecraft Look

### Nachher (Cloth Config Stil)

- Dunkelgrauer Dialog mit 3D-Rahmen
- Slider mit "eingedrücktem" Inset-Effekt
- Alle Texte mit Schlagschatten
- Integriert sich nahtlos in Vanilla/Cloth Config UI

---

## Zusätzliche Optimierungen (Optional)

### 1. Slider-Handle verbessern

```java
// In renderParameterSliders() - Handle mit 3D-Effekt
int handleX = barX + (int)(vals[i] * SLIDER_WIDTH);

// Statt einfachem weißen Rechteck:
context.fill(handleX - 2, cy - 1, handleX + 2, cy + SLIDER_HEIGHT + 1, 0xFFFFFFFF); // Weiß
context.fill(handleX - 2, cy - 1, handleX + 2, cy, 0xFFC6C6C6); // Top hell
context.fill(handleX - 2, cy + SLIDER_HEIGHT, handleX + 2, cy + SLIDER_HEIGHT + 1, 0xFF373737); // Bottom dunkel
```

### 2. Hue-Slider Handle verbessern

```java
// In renderHueSlider()
int handleY = y + (int)((hue / 360.0f) * SV_SIZE);
handleY = MathHelper.clamp(handleY, y, y + SV_SIZE - 2);

// 3D-Handle
context.fill(x - 2, handleY, x + HUE_WIDTH + 2, handleY + 2, 0xFFFFFFFF);
context.fill(x - 2, handleY, x + HUE_WIDTH + 2, handleY + 1, 0xFFC6C6C6); // Top hell
context.fill(x - 2, handleY + 1, x + HUE_WIDTH + 2, handleY + 2, 0xFF373737); // Bottom dunkel
```

### 3. SV-Picker Selection Circle verbessern

```java
// In renderSVPicker() - Bessere Sichtbarkeit
int circleX = x + (int)(saturation * SV_SIZE);
int circleY = y + (int)((1.0f - value) * SV_SIZE);

// Doppelter Rahmen für besseren Kontrast
context.drawBorder(circleX - 4, circleY - 4, 9, 9, 0xFFFFFFFF); // Äußerer weiß
context.drawBorder(circleX - 3, circleY - 3, 7, 7, 0xFF000000); // Mittlerer schwarz
context.drawBorder(circleX - 2, circleY - 2, 5, 5, 0xFFFFFFFF); // Innerer weiß
```

---

## Implementierungs-Reihenfolge

1. **Text-Schatten** (einfachste Änderung, größter visueller Effekt)
2. **Dialog-Hintergrund** (von Schwarz zu Dunkelgrau)
3. **Dialog-Rahmen** (3D-Effekt)
4. **Slider-Rahmen** (Inset-Effekt)
5. **SV-Picker & Preview Rahmen** (Inset-Effekt)
6. **Hue-Slider Rahmen** (Inset-Effekt)
7. **Optional: Handle-Verbesserungen**

---

## Testing

Nach jeder Änderung:

1. Mod neu kompilieren: `./gradlew build`
2. Minecraft starten: `./gradlew runClient`
3. Config-Screen öffnen (R-Taste)
4. Color-Picker öffnen
5. Visuell mit Cloth Config Screens vergleichen

---

## Fragen?

Falls du Hilfe bei der Implementierung brauchst oder spezifische Code-Snippets anpassen möchtest, lass es mich wissen!
