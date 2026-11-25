# BDI agenti v Pythonu a architektura těžících agentů — výtah ze cvičení 08

Výtah vychází z textových oddílů a komentářů v kódu [pracovního listu semináře 08](<../cviceni/2026 ENC AI Seminar 08 Gold Miners II ST.ipynb>). Samostatná přednáška 08 zatím nebyla dodána. Zadání se přitom odvolává na „základní pojmy architektury BDI z přednášky“. Tento text proto přednášku nenahrazuje. Navazuje na [výtah ze cvičení 07](../../07/prednaska/TEORIE.md).

## Proč BDI

Podle pracovního listu se agent psaný větvemi `if–elif–else` stává nepřehledným, jakmile sleduje více cílů, reaguje na změny prostředí a spolupracuje s dalšími agenty. Architektura BDI (*Belief–Desire–Intention*) proto odděluje tři vrstvy:

- **Beliefs:** přesvědčení o světě. Každý fakt nese anotaci zdroje (`source`), například `percept`, `self` nebo jméno odesílatele zprávy.
- **Goals / desires:** cíle, kterých chce agent dosáhnout.
- **Intentions:** rozpracované záměry, tedy plány, jejichž kroky agent právě vykonává.

Prostředí a agent jsou oddělené. Agent nemění stav světa přímo. Přijímá vjemy a odesílá akce, které prostředí může provést, nebo odmítnout. Do báze přesvědčení se proto nemá zapisovat vnitřní stav prostředí, ale jen to, co agent získal z vjemů, pravidel a zpráv.

## Pravidla, události a plány

- **Pravidla** odvozují nová fakta. Proměnné `Var(...)` se vážou unifikací jako v Prologu. Příklad: `at(P) :- pos(P, X, Y) & pos(r1, X, Y)`.
- **Plán** se skládá ze spouštěče, kontextu a těla.
  - Spouštěč: `+` přidání přesvědčení, `-` jeho odebrání, `+!` přijetí cíle, `+?` dotazovací cíl.
  - Kontext: podmínka nad bází přesvědčení.
  - Tělo: akce prostředí (`EnvAction`), podcíle (`GoalAction` `!` / `?`), změny přesvědčení (`BeliefAction` `+` / `-` / `-+`) a interní akce (`InternalCall`).
- **Negace nezdarem** `Not(...)` znamená, že agent nevěří, že podmínka platí. **Silná negace** `StrongNot(...)` znamená, že agent explicitně věří, že predikát neplatí.
- **Rekurzivní plány** potřebují ukončovací podmínku v kontextu. V příkladu je to `Not(("garbage", "r1"))` u plánu `+!ensure_pick(S)`. Jádro v notebooku má proti zacyklení ochranný limit `max_internal_steps = 12` vnitřních kroků na jeden cyklus.
- **Interní akce** (`InternalAction`) je procedurální výpočet uvnitř agenta s přístupem k jeho bázi přesvědčení, například hledání nejbližšího spalovače. Výsledek zapisuje do proměnné unifikátoru. Pracovní list ji doporučuje pro výpočty, které se nehodí do deklarativních pravidel.

## Cyklus uvažování v jádru notebooku

Podle kódu buňky `B1` agent v jednom cyklu nejprve zpracuje poštu (`check_mail`), potom vjemy (`perceive`). Z fronty vybere událost (`select_event`, výchozí výběr je FIFO) a najde první použitelný plán. Jeho tělo se stane novým záměrem. Kroky se vykonávají, dokud agent neprovede jednu akci prostředí; tou cyklus končí. Kroky jednoho plánu sdílejí slovník vazeb proměnných.

## Prostředí s nejistotou: `gold-miners-II`

Pracovní list popisuje prostředí takto:

- Mřížka 12 × 12 s překážkami, zlatem a jedním skladem (`depot`) společným pro oba týmy. Tým má nejvýše 6 těžících agentů a volitelně velitele bez pozice na mřížce.
- Agent unese nejvýše 3 kusy zlata. Vidí okolní políčka do vzdálenosti 1 (`cell(x, y, t)`).
- **Únava** zvyšuje pravděpodobnost selhání vjemu i akce lineárně z 0,1 bez nákladu na 0,5 při 3 kusech zlata. Větší náklad tak šetří cesty do skladu, ale zvyšuje riziko selhání.

Výchozí báze přesvědčení a architektura proto nestačí. Notebook ukazuje tato rozšíření:

| Rozšíření | Co mění |
| --- | --- |
| `LocalWorldModel` | Vlastní mapa agenta: sklad, překážky, zlato, spojenci, nepřátelé a navštívená pole |
| `MinerArch` (potomek `AgArch`) | Zpracuje v jednom cyklu všechny zprávy, ukládá vjemy `cell` do mapy a do fronty propouští jen nově objevené zlato |
| `UniqueBelsBB`, `DiscardBelsBB` | Drží jediný aktuální `pos` a `carrying_gold` a zahazují vjemy `cell`, které už jsou v mapě |
| `GoldPriorityAgent` | Přepisuje `select_event`, aby objevení zlata mělo přednost |
| `ObstacleAction`, `NextStepBFSAction` | Kontrola překážky a první krok nejkratší cesty (BFS) nad vlastní mapou |

Chybějící vjem znamená podle listu selhání senzorů, nikoli zmizení překážek a zlata. Mapa se proto při něm nemaže.

## Komunikace mezi agenty

Zprávy se posílají interními akcemi `send(prijemce, performative, obsah)` a `broadcast(performative, obsah)`. Performativ určuje význam zprávy:

- `tell`: předání informace, například o zlatu, překážce nebo poloze,
- `achieve`: zadání cíle jinému agentovi, například rozdělení úkolu velitelem,
- `untell`: pokyn zapomenout neplatnou informaci, například již sebrané zlato.

Obsah zprávy je n-tice s funktorem na první pozici.

## Doplňující vysvětlení

*Následující poznámky nejsou převzaté z podkladů. Jde o vlastní vysvětlení k orientaci.*

- Prostředí z cvičení 08 je oproti `cleaning-robots` částečně pozorovatelné, stochastické a multiagentní se soupeřícím týmem. Proto potřebuje vnitřní model světa a odolnost vůči selhání vjemů. Souvisí to s vlastnostmi prostředí v [přednášce 03](../../03/prednaska/SHRNUTI.md).
- Výběr nejbližšího cíle podle Manhattanské vzdálenosti odpovídá pohybu po mřížce ve čtyřech směrech. Vhodnost vůči konkrétní implementaci `move_towards` je jednou z otázek pracovního listu a zde není odpovězena.

## Mezery

Chybí samostatná přednáška 08. Pracovní list nevysvětluje obecný cyklus BDI interpretu (například výběr záměru při více rozpracovaných záměrech) ani srovnání s Jasonem nad rámec použitých názvů tříd. Odpovědi na otázky listu nejsou k dispozici.
