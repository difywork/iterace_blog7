# VŠ efektivně static deploy

Statická verze pro Vercel bez npm/pnpm instalace.

Přidané stránky:
- `/balicky/deadline`
- `/deadline`
- `/balicky/prakticka-cast`
- `/balicky/prakticka`
- `/prakticka-cast`

Do GitHubu nahrávejte pouze obsah tohoto ZIPu. V repozitáři nemá být `package.json`, `App.jsx`, `vite.config.js`, `tailwind.config.js` ani jiné zdrojové instalační soubory.


## AI balíček v1

Přidána statická stránka balíčku `Piš s AI text jako člověk`.

Dostupné adresy:
- `/balicky/ai`
- `/ai`
- `/balicky/pis-s-ai-text-jako-clovek`
- `/pis-s-ai-text-jako-clovek`
- `/balicky/ai-text`

Projekt je stále statický, bez `package.json`, aby Vercel nic neinstaloval.


## Route fix

Opraveno `vercel.json`: konkrétní statické stránky jako `/balicky/ai` jsou nyní přesměrované na vlastní `index.html` před obecným fallbackem na hlavní stránku.


## AI button link fix

Na stránce `/balicky` opraveno tlačítko balíčku AI:
- z `#kontakt-balicky`
- na `/balicky/ai`


## Teorie balíček v1

Přidána statická stránka `Teorie na pohodu za 2 hodiny`.

Dostupné adresy:
- `/balicky/teorie`
- `/teorie`
- `/balicky/teorie-za-2-hodiny`
- `/teorie-za-2-hodiny`
- `/balicky/teorie-na-pohodu`

Na stránce `/balicky` je tlačítko balíčku teorie přesměrováno na `/balicky/teorie`.


## Metodika balíček v1

Přidána statická stránka `Metodika pro líné a dálkaře`.

Dostupné adresy:
- `/balicky/metodika`
- `/metodika`
- `/balicky/metodika-pro-line-a-dalkare`
- `/metodika-pro-line-a-dalkare`
- `/balicky/metodika-vyzkumu`

Na stránce `/balicky` je tlačítko balíčku metodiky přesměrováno na `/balicky/metodika`.


## Vše v jednom balíček v1

Přidána statická stránka `Nálož všeho v jednom`. Hlavní cesta: `/balicky/vse-v-jednom`.


## Kontakt stránka v1

Přidána statická stránka `/kontakt` a alias `/contact`.

Navigace v projektu byla přesměrována z původního anchoru `/#kontakt` na samostatnou stránku `/kontakt`.


## Detail fix v1

Úpravy:
- nové vtipné logo s dronem a textem `VŠ efektivně`
- odstraněna položka `Co najdeš` z desktopové i mobilní navigace
- položka `Blog` přejmenována na `Články pro závěrečné práce`
- sjednocena a zjemněna typografie odstavců v tmavém úvodním bloku
- upraveny čtyři úvodní karty směrem k čistšímu Fluent/Microsoft stylu


## Home cards v2 fixed

Oprava po bílé obrazovce:
- návrat ke stabilnímu JS bundlu
- bez přímého přepisování minifikovaného JS
- nové úvodní karty se aplikují bezpečným DOM enhancementem po načtení stránky
- přidány čtyři obrazové panely s metodikem


## Typography polish v1

Úpravy:
- sjednocena odstavcová typografie na Segoe UI / Microsoft styl
- zmenšené řádkování odstavců napříč webem
- mírně menší odstavcový text
- ostřejší vykreslení textu
- nadpisy ponechány výrazné, ale s kultivovanějším display font fallbackem


## Detailfix v7
- stavěno ze stabilní verze v5
- odstraněny rizikové DOM skripty, které rozbíjely horní statistické karty
- upraveno pouze lícování obrázků ve čtyřech homepage kartách
- obrázky mají malou mezeru od karty, čistý rádius a žádné další modré linky
- odkaz statistické karty vede na /balicky/statistika


## Detailfix v8
- zmenšené řádkování v horních statistikách
- zmenšené řádkování ve 4 hlavních kartách
- zmenšené řádkování v pravých blocích Pro koho


## Blog v1

Přidána samostatná stránka /blog:
- high-tech holografický carousel kategorií
- Závěrečné práce
- Články ke zkouškám
- Historicko-politologické zajímavosti
- samostatné statické HTML/CSS/JS bez build procesu
- odkazy z homepage na blog přesměrovány na /blog


## Blog v2

- úvodní obrazovka blogu nyní používá vlastní full-width background
- text hero upraven podle zadání
- carousel je posunut přirozeně pod hero sekci


## Blog v3

- zachován horní full-width hero s mozkem
- vložen bílý přechodový pás s vysvětlením rozcestníku
- původní světlý carousel nahrazen prémiovým černým futuristickým carousel modulem
- carousel má 5 modulů: závěrečné práce, zkoušky, historicko-politologické zajímavosti, AI a psaní textu, metodika a výzkum
- samostatný statický HTML/CSS/JS bez build procesu


## Blog v4

- pod bílý pás vložena full-width vesmírná sekce kolem futuristického carouselu
- hvězdné pozadí je animované čistě přes CSS pseudo-elementy, bez videa a bez knihoven
- panel carouselu má jemné modro-fialové svícení kolem hran
- animace respektuje prefers-reduced-motion


## Blog v5

- opravena chyba ve v4, kde pravidlo pro přímé děti future-frame rozbilo absolutní pozice carouselu
- stage, šipky, tečky a spodní nápověda jsou znovu správně pozicované
- vesmírné pozadí a glow efekt zůstávají zachované


## Blog v6

- upraven mezi-pásek pod hero sekcí
- nadpis „Vyberte si oblast, kterou chcete projít“ má ostřejší a méně tučné microsofťácké písmo
- pravý text byl nahrazen novým delším popisem modulů podle zadání
- pásek je vzdušnější a jemněji vizuálně oddělený


## Blog v7

- pravý odstavec v mezi-pásku je na desktopu vertikálně centrovaný vůči levému nadpisu
- ponechán vzdušný layout a microsofťácká typografie z v6


## Blog v8

- přejmenováno 5 modulů futuristického carouselu podle nové struktury:
  1. Závěrečné práce
  2. AI a život
  3. Články ke zkouškám
  4. O jednotlivých univerzitách
  5. Historicko-politologické články
- upraveny popisky karet
- doplněno jemnější typografické pravidlo, aby delší texty nepůsobily natlačeně
