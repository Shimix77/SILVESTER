# Silvester 2026 – Emanuel, Boh s nami

Stránka silvestrovskej púte mladých vo Vysokej nad Uhom (29. 12. 2026 – 1. 1. 2027).
Je to obyčajná statická stránka: žiadny build, žiadne knižnice. Stačí upraviť súbor a pushnúť do vetvy `main` –
Render ju nasadí sám (Auto-Deploy: On Commit, Publish Directory: `.`).

## Kde čo je

| Súbor / priečinok | Čo obsahuje |
|---|---|
| `index.html` | celý obsah stránky (texty, odkazy, otázky) |
| `css/style.css` | vzhľad; farby sú hore v `:root` |
| `js/main.js` | menu na mobile, odpočítavanie, galéria, prepínanie dní programu |
| `img/hero/` | plagát 16:9 (počítač) a 4:5 (mobil) |
| `img/galeria/` | fotky: `NN.jpg` (veľká), `NN-800.*` a `NN-400.webp` (náhľady) |
| `img/partneri/` | logá partnerov |
| `fonts/` | písma uložené priamo na webe (licencia SIL OFL, texty licencií sú priložené) |

## Najčastejšie úpravy

**Hostia** – zoznam `<ul class="guests">` v sekcii `id="hostia"`. Fotky sú v `img/hostia/` vo formáte 4 : 5 (800 × 1000 px),
všetky s rovnakým výrezom na tvár. Hosť bez fotky má obrázok `img/hostia/bez-fotky.svg`.

**Program** – blok `<div class="schedule" data-tabs>` v sekcii `id="program"`. Každý deň má záložku (`button`) a zoznam bodov.
Bod bez času má namiesto `<time>` prázdny `<span class="timeline__notime">`. Počas púte sa sama otvorí záložka dnešného dňa
(podľa atribútu `data-date`).

**Prihlasovanie je ukončené** – tlačidlá s triedou `js-waitlist` (hlavička, pás pod plagátom, téma, prihlasovanie) otvárajú
vyskakovacie okno `<dialog id="nahradnici">` s pokynmi pre náhradníkov. Ak sa prihlasovanie znovu otvorí, vráť na tieto štyri
miesta odkaz na formulár (vzor je v komentári v sekcii `id="prihlasovanie"`) a zmaž oznam `<p class="notice">`.

**Termíny a ceny** – sekcia `id="prihlasovanie"` a otázky v sekcii `id="otazky"`.

**Odpočítavanie** – atribúty `data-start` a `data-end` pri `id="countdown"` v `index.html`.

**Nová fotka do galérie** – pridaj ďalšiu položku `<li class="grid__item">` podľa vzoru ostatných.
Veľká fotka má mať šírku 1600 px, náhľady 800 px a 400 px.

## Na ďalší ročník

Vymeň plagáty v `img/hero/`, obrázok `img/nahlad-zdielanie.jpg` (1200 × 630 px, zobrazuje sa pri zdieľaní odkazu),
texty témy, dátumy, dni v programe, termíny prihlasovania a odkaz na formulár. Farby stačí zmeniť v `:root` v `css/style.css`.

## Bezpečnosť

Stránka nenačítava nič z cudzích serverov (žiadne Google Fonts, analytika ani cookies). V hlavičke `index.html`
je pravidlo Content-Security-Policy, ktoré povoľuje len vlastné súbory. Ak niekedy pridáš vložené video alebo mapu,
treba toto pravidlo rozšíriť, inak sa nezobrazia.
