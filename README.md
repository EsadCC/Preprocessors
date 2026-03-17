# Portfolio (SCSS/Sass)

In deze portfolio wordt **SCSS** gebruikt. De bronbestanden staan in `scss/` en worden normaal gesproken gecompileerd naar `style.css`.

## Waar staat wat?

- `index.html`: je pagina
- `scss/main.scss`: het startpunt (importeert de andere SCSS-bestanden)
- `style.css`: de CSS die je browser leest (output)

## Opdracht-checklist (wat zit erin?)

In `scss/` zit o.a.:

- **Geneste selectors (nesting)**: bijv. `header { nav { ... } }`
- **`&` op meerdere manieren**:
  - `&:hover` / `&:focus-visible`
  - `&.is-secondary` (modifier class)
- **Namespace / “tokens” via maps**: `$colors`, `$font`, `$breakpoints`
- **Minimaal 5 variabelen + 3 types**:
  - map: `$colors`, `$font`, `$breakpoints`
  - number/length: `$space`, `$radius`, `$container`
  - list: `map-get($font, family)` bevat een font-list
- **Operations**: bijv. `$space * 2.5`
- **`@import`**: `main.scss` importeert de partials
- **`@media`**: responsive via `@mixin mq(...)`
- **`@extend`**: `%card` wordt hergebruikt in cards
- **`@if / @elseif / @else`**: in `@mixin elevation(...)`
- **`@for`**: `.u-mb-1` t/m `.u-mb-6`
- **`@each`**: `.u-hide-tablet`, `.u-hide-mobile`
- **`@while`**: `.u-p-1` t/m `.u-p-6`

## SCSS compileren (2 makkelijke opties)

### Optie A (meest beginner friendly): Live Sass Compiler (VS Code/Cursor)

1. Installeer de extension **Live Sass Compiler**.
2. Open `scss/main.scss`.
3. Klik op **Watch Sass**.
4. Stel output in naar `style.css` (of laat `main.css` genereren en pas je `<link>` aan).

### Optie B: Node installeren + sass (aanrader als je npm hebt)

1. Installeer Node.js (dit levert `npm`).
2. In de projectmap:

```bash
npm init -y
npm i -D sass
```

3. Compile (eenmalig):

```bash
npx sass scss/main.scss style.css
```

4. Of compile automatisch bij wijzigingen:

```bash
npx sass --watch scss/main.scss:style.css
```

