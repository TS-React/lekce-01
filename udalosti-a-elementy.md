# Události

U webových aplikací často reagujeme na různé události (`click`, `submit`, apod.). Ve funkci, která na událost reaguje obvykle potřebujeme tzv. *event object*, který událost popisuje. Každý typ události má event object s trochu jinými vlastnostmi.

Pracujeme-li v TypeScriptu, musíme event objectu nastavit správný typ, aby TypeScript věděl, jaké vlastnosti má v objektu očekávat.

Například pro události týkající se myši můžeme nastavit typ `MouseEvent`:

```ts
function handleClick(e: MouseEvent) {
  console.log(e);
}

const div = document.querySelector('.box');

div.addEventListener('click', handleClick);
```

## Typy pro nejčastější události

| Kategorie | Událost | TypeScript typ | Popis |
|------------|----------|----------------|--------|
| 🖱️ Myš | `click`, `dblclick`, `mousedown`, `mouseup`, `mousemove`, `mouseenter`, `mouseleave`, `mouseover`, `mouseout`, `contextmenu` | `MouseEvent` | Interakce s myší – kliknutí, pohyb, pravé tlačítko apod. |
| 🖱️ Myš | `wheel` | `WheelEvent` | Kolečko myši (scrollování). |
| 👆 Dotyk | `touchstart`, `touchmove`, `touchend`, `touchcancel` | `TouchEvent` | Dotyková gesta na mobilech a tabletech. |
| ⌨️ Klávesnice | `keydown`, `keypress`, `keyup` | `KeyboardEvent` | Stisk, podržení nebo uvolnění klávesy. |
| 🔠 Formuláře | `input`, `change` | `InputEvent` nebo `Event` | Změna hodnoty v `<input>`, `<textarea>`, `<select>`. |
| 🔠 Formuláře | `submit` | `SubmitEvent` | Odeslání formuláře. |
| 📱 Fokus | `focus`, `blur`, `focusin`, `focusout` | `FocusEvent` | Prvek získal nebo ztratil fokus. |
| 🧭 Okno | `scroll` | `Event` | Posunutí stránky. |
| 🧭 Okno | `resize` | `UIEvent` | Změna velikosti okna. |

# Elementy

Možná jste si v příkladu výše všimli, že jsme nenastavili typ proměnné, do které jsme uložili výsledek `querySelectoru`. Funkce vrací datový typ `Element | null`, což znamená, že se nám vrátí:
- objekt obecného typu `Element`, pokud odpovídající prvek na stránce existuje,
- nebo `null`, pokud se žádný prvek nenašel.

Pokud víme, jaký přesně element vybíráme, je lepší ho podrobně specifikovat pomocí tzv. generického typu.

```ts
const div = document.querySelector<HTMLDivElement>('.box');
```

## Nejčastější elementy

Z tabulky je asi jasné, jak se jména typu sestavují. Není těžké domyslet si, jak bude nazvaný typ pro další elementy, které v tabulce nejsou.
| Selektor (příklad) | Generický typ | Návratový typ z querySelectoru |
|--------------------|----------------|----------------|
| `'div'` | `HTMLDivElement` | `HTMLDivElement \| null` |
| `'span'` | `HTMLSpanElement` | `HTMLSpanElement \| null` |
| `'a'` | `HTMLAnchorElement` | `HTMLAnchorElement \| null` |
| `'img'` | `HTMLImageElement` | `HTMLImageElement \| null` |
| `'button'` | `HTMLButtonElement` | `HTMLButtonElement \| null` |
| `'input'` | `HTMLInputElement` | `HTMLInputElement \| null` |
| `'textarea'` | `HTMLTextAreaElement` | `HTMLTextAreaElement \| null` |
| `'select'` | `HTMLSelectElement` | `HTMLSelectElement \| null` |
| `'form'` | `HTMLFormElement` | `HTMLFormElement \| null` |
| `'table'` | `HTMLTableElement` | `HTMLTableElement \| null` |
| `'tr'` | `HTMLTableRowElement` | `HTMLTableRowElement \| null` |
| `'td'` | `HTMLTableCellElement` | `HTMLTableCellElement \| null` |
| `'ul'` | `HTMLUListElement` | `HTMLUListElement \| null` |
| `'ol'` | `HTMLOListElement` | `HTMLOListElement \| null` |
| `'li'` | `HTMLLIElement` | `HTMLLIElement \| null` |
| `'video'` | `HTMLVideoElement` | `HTMLVideoElement \| null` |
| `'audio'` | `HTMLAudioElement` | `HTMLAudioElement \| null` |
| `'canvas'` | `HTMLCanvasElement` | `HTMLCanvasElement \| null` |
| `'svg'` | `SVGSVGElement` | `SVGSVGElement \| null` |
| `'body'` | `HTMLBodyElement` | `HTMLBodyElement \| null` |

## Pozor na null

Protože `querySelector` může vrátit i hodnotu `null`, nebude-li prvek na stránce nalezen, bude na nás TypeScript křičet, že na hodnotě `null` nic jako metoda `addEventListener` neexistuje.

Aby byl TypeScript spokojený, musíme tento potenciálně chybový stav ošetřit.

```ts
function handleClick(e: MouseEvent) {
  console.log(e);
}

const div = document.querySelector<HTMLDivElement>('.box');

if (div !== null) {
  div.addEventListener('click', handleClick);
}
```

