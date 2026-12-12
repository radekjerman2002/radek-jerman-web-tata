# Radek Jerman – web

Statický web (HTML + CSS + JS). Všechny soubory leží v kořeni repozitáře (bez složek).
Nasazení: Settings → Pages → Deploy from a branch → main / (root).

## Výstavy – jak přidat novou
1. V `index.html` zkopírujte celou kartu `<a class="xc" href="#vystava-jablonec" …>` v sekci `v-vystavy` (přehled).
2. Zkopírujte celou stránku `<div class="view xview" id="v-vystava-jablonec">` (za `</main>`) a změňte id na `v-vystava-nazev`, odkaz karty na `#vystava-nazev`.
3. V `main.js` přidejte klíč `'vystava-nazev'` do objektu `T` (titulek stránky).
4. `data-start` / `data-end` (RRRR-MM-DD) automaticky přepínají štítek Připravujeme → Právě probíhá → Proběhlo.
Videa na stránce výstavy se spouští sama (ztlumená, ve smyčce) při zobrazení, tlačítko reproduktoru zapne zvuk.
