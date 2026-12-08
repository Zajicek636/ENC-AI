# Shrnutí — Cvičení 9

[Přehled týdne](../README.md) · [Teorie ke cvičení](../prednaska/TEORIE.md)

## Téma a zadání

Pracovní list semináře 09 se věnuje multiagentnímu zpětnovazebnímu učení (MARL) na zjednodušené úloze *Level-Based Foraging*. Agenti na mřížce společně sbírají objekty; objekt úrovně $l$ vyžaduje současnou přítomnost alespoň $l$ agentů. Notebook je určen pro Google Colab. Povinná část používá standardní knihovnu Pythonu a `matplotlib`, domácí rozšíření připouští `numpy` a `torch`. Úkoly v [notebooku](<2026-ENC-AI Seminar 09 - MARL.ipynb>):

1. **Teorie a složitost (krok 1):** MDP, Bellmanova rovnice, Q-učení, ε-greedy, Joint-Action Learning (JAL) a sdílená politika. Spočítat velikost prostoru sdružených akcí $|A|^n$ pro 2 a 5 agentů a zdůvodnit nepoužitelnost tabulkového JAL pro 5 agentů.
2. **Prostředí a baseline (krok 2):** Spustit `ForagingEnvironment`, evaluační aparát a náhodného `ExampleAgent` na mřížce 5 × 5 s 10 objekty a 5 agenty. Zapsat průměrnou odměnu a počet kroků.
3. **Úroveň 1 — povinná:** Implementovat centralizovaný heuristický `CooperativePlannerAgent.action()`, který přiřadí k objektům dostatek nejbližších agentů a porazí náhodnou baseline na 5 × 5.
4. **Úroveň 2 — povinná:** Doplnit v `TabularJALAgent` neterminální TD-aktualizaci a exploataci s náhodným rozbíjením shod. Trénovat 500 epizod na 3 × 3 s 1 objektem a 2 agenty, vykreslit křivku učení a testovat s `epsilon = 0`.
5. **Experiment s $\gamma$:** Porovnat `gamma = 0.95` a `gamma = 0.0` a vysvětlit rozdíl pomocí Bellmanovy rovnice.
6. **Úroveň 3 — domácí rozšíření:** Škálovatelné MARL na 5 × 5 s 5 agenty: buď `SharedPolicyQLearningAgent` s lokální abstrakcí stavu, nebo funkční aproximace (DQN, neuroevoluce).
7. **Závěr:** Otázky ke credit assignment, nestacionaritě, velikosti Q-tabulky, změně penalizace za krok, Nashově ekvilibriu a Pareto optimalitě. Následuje přehled funkcí, kontrolní seznam před odevzdáním a sebereflexe.

## Soubory

| Soubor | Účel |
| --- | --- |
| [2026-ENC-AI Seminar 09 - MARL.ipynb](<2026-ENC-AI Seminar 09 - MARL.ipynb>) | Pracovní list s teorií, prostředím `ForagingEnvironment`, šablonami agentů, otázkami a kontrolním seznamem |

## Stav dodaných podkladů

Notebook obsahuje 17 buněk, z toho 7 s kódem. Části `TODO` úrovní 1–3 jsou doplněné, evaluace odkomentované a volání `render_history()` zakomentovaná. Odpovědi a naměřené hodnoty jsou vyplněné; první otázka sebereflexe zůstala prázdná. Hodnoty pocházejí z jednoho běhu kódových buněk mimo Jupyter se zástupnými moduly `matplotlib` a `IPython`, bez pevného seedu. Notebook proto nemá uložené výstupy ani grafy a křivky učení jsou popsány průměry po 50 epizodách. Odevzdání ani hodnocení nejsou doloženy.

Původní zadání je zachováno v historii gitu (commit `5eb437f`).

Podle kontrolního seznamu se povinná část (úrovně 1 a 2) kontroluje po odevzdání notebooku po semináři.

## Zvláštnosti zdroje

- Text odkazuje na logicky číslované „Buňky 1–21“. Neodpovídají pořadí 17 fyzických buněk notebooku; například „Buňka 5“ je kód prostředí, „Buňka 7“ evaluační aparát.
- Výstupy učení uvádějí MDP u „Buněk 2–4“, oddíl kroku 1 u „Buněk 1–3“.
- Úvodní buňka obsahuje poznámku označenou „NEJISTÉ“ s otázkou pro vyučujícího, zda cvičení předchází přednáška o MDP a Q-učení.
- Poslední buňka uvádí jako zdroje odkazy na repozitář `git.hollmann.cz/mff/multiagent-systems-nail106` s licencí MIT.

## Původ

Importováno ze stažené složky `2026-ENC-AI_Seminar_09_-_MARL.ipynb` v adresáři Stažené soubory. Notebook byl zkopírován beze změny a jeho shoda s originálem byla ověřena kontrolním součtem SHA-256. Metadata macOS (`__MACOSX/`) nebyla převzata. Originál zůstal zachován.
