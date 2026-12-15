# Shrnutí — Přednáška 07 a výtah ze cvičení

[Přehled týdne](../README.md)

Ve složce jsou dva odlišné zdroje: dodaná přednáška o rozhodování ve stochastickém prostředí a dřívější výtah ze cvičení o BDI.

| Soubor | Obsah |
| --- | --- |
| [Přednáška 07 — PDF, 70 stran](2026_Lekce_07_CZ_Stochasticke_prostredi.pdf) | „Rozhodování agentů ve stochastickém prostředí“: očekávaný užitek, rozhodovací sítě a MDP |
| [TEORIE.md](TEORIE.md) | Výtah z oddílů 1–4 [pracovního listu](../cviceni/2026-ENC-AI-CZ_Seminar_07_BDI_Agenti.md): architektura BDI, vjemy a plány agentů v Jasonu |

## Orientace v přednášce

Odkazy používají pořadí stránek PDF od 1.

| Strany | Téma |
| --- | --- |
| [1–3](2026_Lekce_07_CZ_Stochasticke_prostredi.pdf#page=1) | Úvod a semestrální projekt |
| [4–10](2026_Lekce_07_CZ_Stochasticke_prostredi.pdf#page=4) | Novinky ze světa AI |
| [11–23](2026_Lekce_07_CZ_Stochasticke_prostredi.pdf#page=11) | Stochastické prostředí, jednorázové rozhodnutí, rozhodovací strom a očekávaný užitek |
| [24–36](2026_Lekce_07_CZ_Stochasticke_prostredi.pdf#page=24) | Jednostupňové rozhodovací sítě, eliminace proměnných a opakování |
| [37–38](2026_Lekce_07_CZ_Stochasticke_prostredi.pdf#page=37) | Sekvenční rozhodování |
| [39–57](2026_Lekce_07_CZ_Stochasticke_prostredi.pdf#page=39) | Rozhodovací síť, politika a příklad s deštníkem |
| [58–63](2026_Lekce_07_CZ_Stochasticke_prostredi.pdf#page=58) | Markovův rozhodovací proces (MDP), hodnota politiky a optimální politika |
| [64–70](2026_Lekce_07_CZ_Stochasticke_prostredi.pdf#page=64) | Iterace hodnot, iterace politik, jejich srovnání a závěr |

## Hlavní obsah podle slidů

### Jednorázové rozhodnutí

- Ve stochastickém prostředí nevede akce vždy ke stejnému výsledku. Volby agenta popisují rozhodovací proměnné, náhodné děje náhodné proměnné a preference užitková funkce.
- V rozhodovacím stromu jsou rozhodovací uzly čtverce, náhodné uzly kruhy a výsledky, tedy možné světy `ω`, trojúhelníky.
- Optimální rozhodnutí maximalizuje očekávaný užitek `E(u | D = d) = Σ u(ω) · P(ω | D = d)` přes světy, v nichž `D(ω) = d`.

Doručovací robot volí brnění a cestu. Pravděpodobnost pádu je 0,2 na krátké a 0,01 na dlouhé cestě:

| Brnění | Cesta | Očekávaný užitek |
| --- | --- | --- |
| ano | krátká | **83** |
| ano | dlouhá | 74,55 |
| ne | krátká | 80,6 |
| ne | dlouhá | 79,2 |

Nejvyšší hodnotu má brnění a krátká cesta.

### Rozhodovací sítě

- Síť je orientovaný acyklický graf s náhodnými uzly (ovály), rozhodovacími uzly (obdélníky) a užitkovým uzlem (diamant). Šipky do rozhodovacího uzlu určují informace dostupné při rozhodování.
- Politika přiřazuje každé rozhodovací proměnné funkci hodnot jejích rodičů. Binární rozhodnutí s `n` binárními rodiči má `2^(2^n)` možných rozhodovacích funkcí, takže výčet všech politik rychle přestává být použitelný.
- Eliminace proměnných vysčítá náhodné proměnné, které nejsou rodiči rozhodnutí, maximalizuje poslední rozhodnutí a pokračuje s menší sítí.
- V příkladu s deštníkem vychází politika „vezmi deštník jen při deštivé předpovědi“ s očekávaným užitkem 49 + 14 + 14 = 77.

### Markovův rozhodovací proces

- MDP je čtveřice `(S, A, P, R)`: stavy, akce, pravděpodobnosti přechodu a odměny. Podle Markovovy vlastnosti závisí přechod jen na aktuálním stavu a akci.
- Diskontní faktor `γ` určuje váhu budoucích odměn; při `γ = 0` rozhoduje jen odměna okamžitá.
- `V^π(s)` je očekávaná kumulativní odměna při sledování politiky `π`. `Q^π(s, a)` předpokládá nejprve akci `a` a poté politiku `π`.
- Pro optimální politiku platí `V*(s) = max_a [R(s, a) + γ Σ P(s' | s, a) V*(s')]`; politika volí akci, která maximum dosahuje.

| Aspekt | Iterace hodnot | Iterace politik |
| --- | --- | --- |
| Postup | opakovaně zpřesňuje odhad `V` | střídá vyhodnocení a vylepšení politiky |
| Rychlost konvergence | nižší, zejména při vysokém `γ` | vyšší |
| Efektivita pro velké stavové prostory | vyšší | nižší |
| Přesnost hodnot | aproximace | přesné |
| Náročnost jedné iterace | nižší | vyšší, řeší soustavu lineárních rovnic |

## Doplňující vysvětlení a upřesnění

Následující body jsou vlastní upřesnění, nikoli obsah slidů. PDF zůstává beze změn.

- **Strana 45, tabulka užitku:** popisky počasí jsou u dvou prostředních řádků prohozené. Správně je má [strana 53](2026_Lekce_07_CZ_Stochasticke_prostredi.pdf#page=53): bez deště 20 s deštníkem a 100 bez něj, za deště 70 s deštníkem a 0 bez něj. Kontrolní přepočet potvrzuje hodnoty faktoru na straně 53 i výsledek 77.
- **Strany 33–35:** sloupec výsledné tabulky nadepsaný `P(pád|která_cesta)` obsahuje očekávané užitky, nikoli pravděpodobnosti.
- **Strana 66, iterace hodnot:** podmínka za `until` je obrácená. Cyklus má skončit, když největší změna klesne pod `ε`; strana 65 správně uvádí, že se pokračuje, dokud je alespoň `ε`.
- **Strana 68, iterace politik:** při výpočtu `Qsa` má být `P(s' | s, a)` pro zkoušenou akci, nikoli `P(s' | s, π(s))`. Při vyhodnocení politiky se naopak používá odměna `R(s, π(s))`.
- **Nekonečný horizont:** pro zaručeně konečný součet omezených odměn se volí `γ < 1`. Při `γ = 1` může součet divergovat.

## Organizační informace a novinky

[Strana 2](2026_Lekce_07_CZ_Stochasticke_prostredi.pdf#page=2) opakuje milníky projektu z předchozích lekcí. Strany 4–10 obsahují dobové novinky o Claude Explore a agentech v Google Workspace; jejich údaje nebyly ověřeny a nepatří k výkladu rozhodování.

## Souvislosti a původ

Přednáška rozšiřuje přechodový systém z [lekce 04](../../04/prednaska/SHRNUTI.md) o pravděpodobnosti a odměny. Na MDP tematicky navazuje zpětnovazební učení ve [cvičení 09](../../09/cviceni/SHRNUTI.md) a jeho [výtah teorie](../../09/prednaska/TEORIE.md). Ke zdejšímu cvičení o BDI patří tematicky [lekce 05](../../05/prednaska/SHRNUTI.md) a opakování v [lekci 06](../../06/prednaska/SHRNUTI.md).

Zdroj: [2026_Lekce_07_CZ_Stochasticke_prostredi.pdf](2026_Lekce_07_CZ_Stochasticke_prostredi.pdf), převzato beze změn; titulní strana uvádí „Vytvořeno s AI“.
