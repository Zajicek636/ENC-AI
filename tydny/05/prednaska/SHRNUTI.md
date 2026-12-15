# Shrnutí — Přednáška 05 a výtah ze cvičení

[Přehled týdne](../README.md)

Ve složce jsou dva odlišné zdroje: dodaná přednáška o deterministickém plánování a architektuře BDI a dřívější výtah ze cvičení Vacuum World.

| Soubor | Obsah |
| --- | --- |
| [Přednáška 05 — PDF, 74 stran](2026_Lekce_05_CZ_Deterministic_Planovani_BIDI.pdf) | „Rozhodování agentů“: DLS, IDS, obousměrné prohledávání, BDI a PRS |
| [TEORIE.md](TEORIE.md) | Výtah ze cvičení: agenti, PEAS, lokální vnímání, vnitřní stav, velikost stavového prostoru, Monte Carlo porovnání a dynamické prostředí |

## Orientace v přednášce

Odkazy používají pořadí stránek PDF od 1. Shrnutí nenahrazuje grafické průchody stavovým prostorem.

| Strany | Téma |
| --- | --- |
| [1–3](2026_Lekce_05_CZ_Deterministic_Planovani_BIDI.pdf#page=1) | Úvod, semestrální projekt a podmínky zápočtu |
| [4–12](2026_Lekce_05_CZ_Deterministic_Planovani_BIDI.pdf#page=4) | Opakování: přechodový systém, hodnocení algoritmů, BFS a DFS |
| [13–22](2026_Lekce_05_CZ_Deterministic_Planovani_BIDI.pdf#page=13) | Prohledávání do hloubky s omezením (DLS), průchod s limitem 3 |
| [23–43](2026_Lekce_05_CZ_Deterministic_Planovani_BIDI.pdf#page=23) | Iterativní prohledávání do hloubky (IDS), průchod s limity 0–3 |
| [44–52](2026_Lekce_05_CZ_Deterministic_Planovani_BIDI.pdf#page=44) | Obousměrné prohledávání (BIDI) |
| [53–66](2026_Lekce_05_CZ_Deterministic_Planovani_BIDI.pdf#page=53) | Prakticky usuzující agent, BDI, STRIPS, řídicí smyčka a oddanost cílům |
| [67–74](2026_Lekce_05_CZ_Deterministic_Planovani_BIDI.pdf#page=67) | Procedural Reasoning System (PRS), příklad v Jasonu a závěr |

## Hlavní obsah podle slidů

### Prohledávání

`b` je větvicí faktor, `d` hloubka nejlepšího řešení a `l` limit hloubky. Údaje o DLS, IDS a BIDI se týkají stromové verze.

| Algoritmus | Čas | Paměť | Úplnost | Optimálnost |
| --- | --- | --- | --- | --- |
| BFS | `O(b^d)` | `O(b^d)` | ano | ano |
| DLS | `O(b^l)` | `O(bl)` | pro `l ≥ d` | pro `l = d` |
| IDS | `O(b^d)` | `O(bd)` | ano | ano |
| BIDI | `O(b^(d/2))` | `O(b^(d/2))` | ano | ano |

- DLS je DFS s pevným limitem; stavy pod limitem ignoruje. Hlavní potíží je volba meze.
- IDS spouští DLS opakovaně a limit zvyšuje o 1. Spojuje malou paměť DFS s úplností a optimálností BFS. Pro `b = 10` a `d = 5` slidy uvádějí 123 450 vygenerovaných uzlů u IDS a 111 110 u BFS, opakování mělkých úrovní tedy stojí poměrně málo.
- BIDI hledá současně od počátku i od cíle a místo testu cíle kontroluje průnik obou hledání. Varianty jsou 2× BFS a BFS + IDS. Úskalím je paměť, volba cílového stavu a rekonstrukce cesty.

### Architektura BDI

- Praktické usuzování vede k akcím a má dvě fáze: rozhodování (čeho dosáhnout) a means-ends reasoning (jak toho dosáhnout). Teoretické usuzování ovlivňuje jen domněnky.
- Touha je možný záměr, který soupeří s ostatními. Záměr přetrvává, vede k plánu a omezuje další rozhodování.
- Základními funkcemi jsou `brf` (aktualizace domněnek), `options` (generování možností), `filter` (výběr záměrů) a `plan` (sestavení nebo výběr plánu). Řídicí smyčka na [straně 62](2026_Lekce_05_CZ_Deterministic_Planovani_BIDI.pdf#page=62) je doplňuje o `reconsider` a kontrolu `sound`.
- STRIPS popisuje akci podmínkami a seznamy Add a Delete. V praxi se často používá knihovna předpřipravených plánů.
- Opatrný agent přehodnocuje záměry po každé akci a hodí se do rychle se měnícího prostředí; odvážný až po dokončení plánu, což je efektivní při pomalých změnách.
- PRS vybírá z knihovny plány, jejichž cíl odpovídá vrcholu zásobníku záměrů a jejichž kontext platí. Při selhání zkusí jiný použitelný plán. Příklad v Jasonu popisuje robota, který nosí pivo a hlídá denní limit.

## Doplňující vysvětlení a upřesnění

Následující body jsou vlastní upřesnění, nikoli obsah slidů. PDF zůstává beze změn.

- **Optimálnost BFS, IDS a BIDI** znamená nejmenší počet kroků. Nejnižší cenu zaručuje jen při stejné ceně všech kroků; úplnost předpokládá konečné větvení. Různé ceny řeší UCS v [lekci 06](../../06/prednaska/SHRNUTI.md).
- **BIDI:** uvedené vlastnosti odpovídají variantě 2× BFS s vhodným ukončením. Zpětné hledání navíc vyžaduje známý cíl a možnost určit předchůdce stavu.
- **Strana 12:** úplnost grafového DFS „pro každý problém“ platí jen pro konečný dosažitelný stavový prostor, stejně jako u [lekce 04](../../04/prednaska/SHRNUTI.md).
- **Strana 63, slepá oddanost:** text „pracuje, dokud se domnívá, že cíl již splnil“ má obrácený smysl. Agent pokračuje, dokud neuvěří, že cíle dosáhl.
- **Strana 64:** podmínka ukončení „věří, že cíl je možný“ má znít „není možný“. Odpovídá tomu `impossible(I,B)` na téže straně i smyčka na straně 62.

## Organizační informace ze zdroje

- [Strana 2](2026_Lekce_05_CZ_Deterministic_Planovani_BIDI.pdf#page=2): projekt tvoří 10 % hodnocení; milníky 15.10., 1.11., 19.11. a 13.12. jsou stejné jako v lekci 04.
- [Strana 3](2026_Lekce_05_CZ_Deterministic_Planovani_BIDI.pdf#page=3): zápočet je uveden jako 40 % hodnocení, s osmi týdenními úkoly, „Senzorickým testem“ a vstupním kvízem.

Označení „done“ a „in progress“ na slidu nejsou osobní evidencí splnění ani potvrzením aktuálních podmínek.

## Souvislosti a původ

Přednáška navazuje na [BFS a DFS v lekci 04](../../04/prednaska/SHRNUTI.md) a pokračuje [lekcí 06](../../06/prednaska/SHRNUTI.md), která DLS, IDS, BIDI i BDI zopakuje. BDI a Jason se procvičují ve [cvičení 07](../../07/cviceni/SHRNUTI.md) a [cvičení 08](../../08/cviceni/SHRNUTI.md). Zdejší cvičení Vacuum World tematicky souvisí s [lekcí 03](../../03/prednaska/SHRNUTI.md).

Zdroj: [2026_Lekce_05_CZ_Deterministic_Planovani_BIDI.pdf](2026_Lekce_05_CZ_Deterministic_Planovani_BIDI.pdf), převzato beze změn; titulní strana uvádí „Vytvořeno s AI“. `TEORIE.md` vychází z [notebooku cvičení 5](../cviceni/xdvora20_2026_ENC_AI_Seminar_05_Lab_Worksheet_Ex.ipynb), nikoli z této přednášky.
