# Shrnutí — Přednáška 06 a výtah ze cvičení

[Přehled týdne](../README.md)

Ve složce jsou dva odlišné zdroje: dodaná přednáška o plánování a heuristickém hledání a dřívější výtah ze cvičení o vězňově dilematu.

| Soubor | Obsah |
| --- | --- |
| [Přednáška 06 — PDF, 106 stran](2026_Lekce_06_CZ_Neinformovane_metody_-_BDI_.pdf) | „Rozhodování agentů - Deterministické plánování“: opakování, UCS, hladové hledání, A* a heuristiky |
| [TEORIE.md](TEORIE.md) | Výtah ze cvičení: vězňovo dilema, odměny, opakování hry, strategie, turnaj a evoluční simulace |

Název souboru zmiňuje jen neinformované metody a BDI. Přibližně druhá polovina přednášky se ale věnuje metodám informovaným.

## Orientace v přednášce

Odkazy používají pořadí stránek PDF od 1. Průběhy hledání jsou graficky znázorněné přímo ve slidech.

| Strany | Téma |
| --- | --- |
| [1–2](2026_Lekce_06_CZ_Neinformovane_metody_-_BDI_.pdf#page=1) | Úvod a semestrální projekt |
| [3–8](2026_Lekce_06_CZ_Neinformovane_metody_-_BDI_.pdf#page=3) | Novinky ze světa AI |
| [9–17](2026_Lekce_06_CZ_Neinformovane_metody_-_BDI_.pdf#page=9) | Opakování DLS, IDS a BIDI |
| [18–38](2026_Lekce_06_CZ_Neinformovane_metody_-_BDI_.pdf#page=18) | Opakování BDI, PRS a příkladu v Jasonu |
| [39–53](2026_Lekce_06_CZ_Neinformovane_metody_-_BDI_.pdf#page=39) | Prohledávání dle ceny (UCS) |
| [54–61](2026_Lekce_06_CZ_Neinformovane_metody_-_BDI_.pdf#page=54) | Využití znalostí, úloha se dvěma nádobami |
| [62–67](2026_Lekce_06_CZ_Neinformovane_metody_-_BDI_.pdf#page=62) | Heuristická funkce, přípustnost a konzistence |
| [68–82](2026_Lekce_06_CZ_Neinformovane_metody_-_BDI_.pdf#page=68) | Uspořádané prohledávání a hladové heuristické hledání |
| [83–90](2026_Lekce_06_CZ_Neinformovane_metody_-_BDI_.pdf#page=83) | Algoritmus A* a jeho paměťově úspornější varianty |
| [91–96](2026_Lekce_06_CZ_Neinformovane_metody_-_BDI_.pdf#page=91) | Efektivní faktor větvení, relaxace a složená heuristika |
| [97–106](2026_Lekce_06_CZ_Neinformovane_metody_-_BDI_.pdf#page=97) | Metapravidla v řídicí strategii a závěr |

## Hlavní obsah podle slidů

DLS, IDS, BIDI a BDI shrnuje [lekce 05](../../05/prednaska/SHRNUTI.md). Zde jsou nová témata.

| Algoritmus | Pořadí expanze | Úplnost | Optimálnost |
| --- | --- | --- | --- |
| UCS | nejnižší `g(v)`, cena cesty od počátku | ano, pokud každá akce stojí alespoň `ε > 0` | ano |
| Hladové hledání | nejnižší `h(v)`, odhad ceny do cíle | stromová verze ne; grafová v konečném prostoru ano | ne |
| A* (grafová verze) | nejnižší `f(v) = g(v) + h(v)` | ano | ano, při konzistentní heuristice |

- UCS používá prioritní frontu. Při stejné ceně všech přechodů odpovídá BFS. Cyklit může při nekonečné posloupnosti akcí s nulovou cenou.
- Znalosti lze vložit už do podmínek akcí. Úloha s nádobami o objemu 4 a 3 litry ukazuje, jak zpřísněné podmínky zmenší prohledávaný prostor.
- Heuristika `h` je nezáporná a v cíli nulová. Přípustná nenadhodnocuje cenu do cíle (stromová verze); konzistentní splňuje `h(vi) ≤ c(vi, vj, ak) + h(vj)` (grafová verze). Každá konzistentní heuristika je i přípustná.
- Pro hlavolam 3×3 slidy používají `h1`, počet chybně umístěných kostek, a `h2`, součet manhattanských vzdáleností. Pro uvedený počáteční stav je `h2 = 18`.
- Efektivní faktor větvení `b*` vyjadřuje kvalitu heuristiky; ideál se blíží 1. Ve srovnání na [straně 92](2026_Lekce_06_CZ_Neinformovane_metody_-_BDI_.pdf#page=92) generuje A* s `h2` od hloubky 4 méně uzlů než s `h1` a obě varianty výrazně méně než IDS.
- Přípustnou heuristiku lze získat relaxací, tedy uvolněním podmínek úlohy: cena optimálního řešení zjednodušené úlohy nepřevýší cenu původní. Více heuristik lze spojit maximem.
- Paměť je hlavním omezením A* u složitějších úloh. Slidy jmenují varianty IDA*, obousměrný A*, MA* a SMA*.
- Metapravidla mohou určovat pořadí expanze; hodnoticí funkce pak rozhoduje mezi stejně preferovanými stavy.

## Doplňující vysvětlení a upřesnění

Následující body jsou vlastní upřesnění, nikoli obsah slidů. PDF zůstává beze změn.

- **Strany 53 a 82, ztracené exponenty:** zápis `O(b1 + ⌊C* / ε⌋)` čti jako `O(b^(1 + ⌊C*/ε⌋))` a `O(bm)` u hladového hledání jako `O(b^m)`. `C*` je cena optimální cesty, `ε` nejnižší cena akce a `m` maximální hloubka.
- **Strana 52:** „nejkratší cesta“ u UCS znamená nejlevnější, nikoli cestu s nejmenším počtem kroků.
- **Strana 96, složená heuristika:** maximum přípustných heuristik je přípustné. Konzistentní je zaručeně tehdy, když jsou konzistentní všechny složky; samotná přípustnost nestačí.
- **Strany 97–105, metapravidla:** pokud mají přednost před `f`, záruka optimálnosti A* obecně neplatí.
- **Strany 28 a 29** opakují dvě obrácené formulace o oddanosti cílům; jejich výklad je u [lekce 05](../../05/prednaska/SHRNUTI.md#doplňující-vysvětlení-a-upřesnění).

## Organizační informace a novinky

[Strana 2](2026_Lekce_06_CZ_Neinformovane_metody_-_BDI_.pdf#page=2) opakuje milníky projektu z lekcí 04 a 05. Strany 3–8 obsahují dobové novinky o nástroji Mistral Vibe a vstupu Anthropicu na burzu. Uvedené ceny a finanční údaje nebyly ověřeny a nepatří k výkladu plánování.

## Souvislosti a původ

Přednáška uzavírá deterministické plánování z [lekce 04](../../04/prednaska/SHRNUTI.md) a [lekce 05](../../05/prednaska/SHRNUTI.md); [lekce 07](../../07/prednaska/SHRNUTI.md) přechází ke stochastickému prostředí. BDI část souvisí se [cvičením 07](../../07/cviceni/SHRNUTI.md) a [cvičením 08](../../08/cviceni/SHRNUTI.md). Se zdejším cvičením o vězňově dilematu sdílí jen číslo.

Zdroj: [2026_Lekce_06_CZ_Neinformovane_metody_-_BDI_.pdf](2026_Lekce_06_CZ_Neinformovane_metody_-_BDI_.pdf), převzato beze změn; titulní strana uvádí „Vytvořeno s AI“. `TEORIE.md` vychází z [notebooku cvičení 6](../cviceni/2026_ENC_AI_Seminar_06_Veznovo_Dilema_Lab_Worksheet.ipynb), nikoli z této přednášky. Výtah odděluje doplňující vysvětlení a opravuje záměnu pojmů Grim Trigger a Pavlov bez změny notebooku.
