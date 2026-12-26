# Manuelle CSS-Prüfungsanleitung

## Etablierte Reihenfolge (MDN)

CSS-Attribute sollten in dieser Reihenfolge angeordnet werden:

### 1. **Box Sizing**
```css
box-sizing: border-box;
```

### 2. **Positioning & Display**
```css
position: relative/absolute/fixed/sticky;
display: block/flex/grid/block;
```

### 3. **Spacing (Margin/Padding)**
```css
margin: <value>;
padding: <value>;
```

### 4. **Border**
```css
border: <width> <style> <color>;
border-radius: <value>;
```

### 5. **Background**
```css
background-color: <color>;
background-image: <url>;
```

### 6. **Typography**
```css
font-family: <family>;
font-size: <size>;
font-weight: <weight>;
line-height: <value>;
color: <color>;
text-align: <align>;
```

### 7. **Effects & Interactions**
```css
cursor: pointer/default;
transition: <property> <duration>;
opacity: <value>;
```

### 8. **Accessibility (immer am Ende)**
```css
outline: <style>;
outline-offset: <value>;
tabindex: <value>;
aria-label: "<text>";
```

---

## Prüfliste für jedes Element

### ✅ Box Model
- [ ] `box-sizing` gesetzt?
- [ ] `margin` vorhanden (oder 0)?
- [ ] `padding` vorhanden (oder 0)?
- [ ] `border` definiert?
- [ ] `border-radius` konsistent?

### ✅ Spacing
- [ ] Margin/Padding in der richtigen Reihenfolge?
- [ ] Werte konsistent (z.B. immer `6px` oder `var(--spacing-sm)`)?

### ✅ Border
- [ ] Border-Style klar definiert?
- [ ] Border-Radius vorhanden, wenn benötigt?

### ✅ Background
- [ ] `background-color` gesetzt?
- [ ] CSS-Variablen verwendet (nicht direkte Farbwerte)?

### ✅ Typography
- [ ] `font-family` gesetzt?
- [ ] `font-size` konsistent?
- [ ] `color` definiert?
- [ ] `font-weight` vorhanden, wenn benötigt?

### ✅ Effects
- [ ] `cursor` für interaktive Elemente?
- [ ] `transition` für hover/active Zustände?

### ✅ Accessibility
- [ ] `focus-visible` vorhanden (für Buttons/Inputs)?
- [ ] `aria-label` bei fehlendem Text?
- [ ] Hover-Zustand (`:hover`) definiert?

---

## Häufige Fehlerquellen

❌ **Falsche Reihenfolge:**
```css
/* FALSCH */
color: red;
font-size: 14px;
padding: 8px;
margin: 4px;
border-radius: 4px;
background-color: blue;
```

✅ **Richtige Reihenfolge:**
```css
/* RICHTIG */
padding: 8px;
margin: 4px;
border-radius: 4px;
background-color: blue;
font-size: 14px;
color: red;
```

❌ **Wiederholte Attribute:**
```css
/* FALSCH - mehrfach definiert */
button {
    padding: 8px;
    background-color: var(--primary);
}

button:hover {
    background-color: var(--primary-hover);
}

button:focus {
    outline: 2px solid blue;
}
```

✅ **Optimiert mit Variablen:**
```css
/* RICHTIG - einmal definieren */
:root {
    --spacing-sm: 8px;
    --color-primary: var(--primary);
    --color-primary-hover: var(--primary-hover);
}

button {
    padding: var(--spacing-sm);
    background-color: var(--color-primary);
}

button:hover {
    background-color: var(--color-primary-hover);
}

button:focus-visible {
    outline: 2px solid var(--color-primary);
}
```

---

## Quick-Check beim Schreiben von CSS

1. **Beginne immer mit Box Sizing** (falls benötigt)
2. **Positioning/Display zuerst**
3. **Dann Spacing** (margin → padding)
4. **Border und border-radius**
5. **Background-Farben**
6. **Typografie** (font-family, size, weight, color)
7. **Effekte** (cursor, transition)
8. **Accessibility** (focus-visible, aria-labels)

---

## CSS-Variablen für Konsistenz

Definiere diese im `:root`:

```css
:root {
    /* Farben */
    --color-primary: rgb(100, 100, 200);
    --color-primary-hover: rgb(80, 80, 170);
    --color-background: rgb(240, 240, 240);
    --color-text: rgb(20, 20, 20);
    
    /* Spacing */
    --spacing-xs: 4px;
    --spacing-sm: 6px;
    --spacing-md: 8px;
    --spacing-lg: 14px;
    
    /* Border Radius */
    --radius-sm: 2px;
    --radius-md: 4px;
}
```
