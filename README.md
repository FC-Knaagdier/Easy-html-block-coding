# 🧱 Blokken HTML-editor

Een intuïtieve **visuele HTML-editor** waarmee je websites kunt bouwen door blokken te slepen en neer te zetten. Perfect voor beginners en onderwijsdoeleinden!

## ✨ Functies

### Blokken-categorieën
- 📄 **Pagina** – Start hier (titel, taal)
- 🏗️ **Structuur** – div, section, header, nav, main, article, footer, span
- 📝 **Tekst** – Koppelingen, alinea's, vetgedrukt, schuin, code, links
- 🖼️ **Media** – Afbeeldingen, video's, audio, embedded pagina's
- 📋 **Lijsten** – Ongeordende/geordende lijsten, tabellen
- 📋 **Formulieren** – Input velden, tekstgebieden, knoppen, selecties
- 🎨 **Stijl** – CSS styling, kleuren, lettertypen, animaties, hover-effecten
- ⚙️ **Gedrag** – JavaScript events, animaties, interactiviteit

### Responsief Design
- 📱 Geoptimaliseerd voor **telefoon, tablet en laptop**
- 🎯 Media queries voor alle schermformaten
- 📐 Flexibele layouts met CSS Grid en Flexbox

### Slimme Functies
- 🔄 Undo/Redo functionaliteit
- 💾 Projecten opslaan en laden (JSON)
- 🖼️ Upload je eigen afbeeldingen en video's
- 👁️ Live preview van je website
- 📋 HTML-code weergave
- 🎨 Kleurpicker voor styling
- 🧲 Snap-to-grid voor netjes plaatsen

## 🚀 Hoe te gebruiken

1. Open `index.html` in je browser
2. Sleep een **Pagina-blok** naar de werkruimte
3. Voeg blokken toe door ze in elkaar te nesten
4. Stijl je website met het **Stijl-paneel**
5. Voeg interactiviteit toe met **Gedrag-blokken**
6. Bekijk live preview en kopieer je HTML!

## 🎮 Controls

| Actie | Shortcut |
|-------|----------|
| Ongedaan maken | `Ctrl+Z` / `Cmd+Z` |
| Opnieuw | `Ctrl+Y` / `Cmd+Y` |
| Blok kopiëren | Rechter-klik → Dupliceer |
| Blok verwijderen | Rechter-klik → Verwijder |
| Paneel vergroten/verkleinen | Sleep de scheidingslijn |

## 📦 Projectstructuur

```
HTML editor blocks/
├── index.html          # Alles-in-één HTML-bestand
├── LICENSE.md          # CC BY-NC-SA 4.0 licentie
└── README.md          # Dit bestand
```

## 🎨 Stijlblokken (beschikbaar)

**Basale styling:**
- Tekstkleur, Achtergrond, Achtergrondfoto
- Tekstgrootte, Lettertype, Tekstdikte
- Rand, Afronding, Breedte, Marge
- Weergave (block, flex, grid, etc.)
- Schaduw, Doorzichtigheid, Transformatie
- Animatie & Hover-effecten

**Responsieve styling (telefoon/tablet/laptop):**
- Grootte per apparaat
- Opvulling per apparaat
- Marge per apparaat
- Kolom-layout aanpassingen
- Element verbergen per scherm

## 💡 Voorbeelden

### Eenvoudige pagina
1. Voeg een Pagina-blok toe
2. Voeg een Div toe met klasse "container"
3. Voeg een H1 en P toe
4. Voeg de stijlregel toe voor body (achtergrond, lettertype)
5. Voeg de stijlregel toe voor .container (breedte, marge, padding)

### Interactieve knop
1. Voeg een Button toe met id "knop"
2. Voeg een Script-blok toe: "wanneer button geklikt wordt"
3. Voeg JavaScript toe (alert, tekst veranderen, etc.)
4. Voeg styling toe met hover-effect

### Responsief ontwerp
1. Voeg media queries toe voor verschillende schermformaten
2. Gebruik "Kolommen op [telefoon/tablet/laptop]" blokken
3. Verberg/toon elementen per apparaat met "Verbergen op" blokken

## 📚 Onderwijsdoeleinden

Perfect voor lessen over:
- HTML-structuur
- CSS-styling
- Responsive design
- JavaScript-events
- Visueel programmeren

## ⚙️ Technische Details

- **Geen externe dependencies** – Zuiver HTML/CSS/JavaScript
- **LocalStorage** – Projecten en foto's worden opgeslagen in de browser
- **Data URLs** – Afbeeldingen worden ingebed als base64
- **JSON-export** – Projecten kunnen worden gedownload en gedeeld
- **Sandbox iframe** – Preview is veilig (geen XSS)

## 🛠️ Responsive Breakpoints

- 📱 **Kleine telefoon:** tot 480px
- 📱 **Telefoon:** tot 768px
- 📱 **Tablet:** 768px - 1024px
- 💻 **Laptop/Desktop:** 1025px en hoger

## 📄 Licentie

CC BY-NC-SA 4.0 International – Zie [LICENSE.md](LICENSE.md)

**Samengevat:**
- ✅ Vrij te gebruiken, wijzigen en delen
- ❌ Niet voor commerciële doeleinden
- 📝 Bronvermelding vereist
- 🔄 Afgeleide werken moet dezelfde licentie hebben

## 🤝 Bijdragen

Verbeteringen en suggesties zijn welkom! Fork dit project en deel je verbeteringen.

## 📸 Screenshots

*Voeg hier screenshots van het editor-interface toe voor GitHub/Codeberg*

---

**Veel plezier met het bouwen van websites!** 🎉
