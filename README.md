# Dnevnik dogodkov (primer)

Majhna spletna aplikacija za predmet **Spletno programiranje (SP)**, Alma Mater Europaea, 2026/27. Na njej v predavanjih pokažemo, kje teče koda, kaj je DOM, kako deluje dogodek in kako aplikacija s pomočjo localStorage ohrani podatke.

Aplikacija je narejena iz treh datotek (HTML, CSS in JavaScript) in ne uporablja knjižnic. Ne potrebuje namestitve ali strežnika.

## Kako jo odprem

- Objavljena različica: povezava je v Moodlu (GitHub Pages).
- Lokalno: prenesite repozitorij (Code > Download ZIP) in odprite `index.html` v brskalniku.

## Kaj si oglejte v DevTools (F12)

| Zavihek | Kaj vidite |
| --- | --- |
| Elements | DOM: seznam `ul#seznam` se ob vsakem dodajanju spremeni; desno zavihek Event Listeners |
| Console | napake in izpisi; tu lahko stran spremenite z ukazom |
| Sources | `script.js`; s klikom na številko vrstice postavite prelomno točko |
| Application | Local storage: zapis `dogodki` v obliki JSON |

Poskusite še: v DevTools izklopite JavaScript (Ctrl+Shift+P > Disable JavaScript) in osvežite stran. Kaj ne deluje več in zakaj?

## Datoteke

- `index.html` – vsebina in obrazec
- `style.css` – videz
- `script.js` – vedenje: stanje, shranjevanje, prikaz seznama, poslušalec dogodka

## Licenca

MIT – glejte `LICENSE`.
