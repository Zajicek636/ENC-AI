# Shrnutí — Cvičení 8

[Přehled týdne](../README.md) · [Teorie ke cvičení](../prednaska/TEORIE.md)

## Téma a zadání

Pracovní list semináře 08 převádí BDI agenty do Pythonu. Navazuje na příklad `cleaning-robots` z [cvičení 07](../../07/cviceni/SHRNUTI.md) a pokračuje týmovou soutěží `gold-miners-II`. Notebook je určen pro Google Colab a podle zadání používá pouze standardní knihovnu Pythonu. Úkoly v [notebooku](<2026 ENC AI Seminar 08 Gold Miners II ST.ipynb>):

1. **Řízený průchod `cleaning-robots` (oddíl 3):** Odlišit BDI jádro (`B1`) od prostředí na mřížce 7 × 7 (`B2`) a sledovat cyklus uvažování agentů `r1` a `r2` (`B3`).
2. **Úpravy v `B4` (oddíl 4):** Přidat druhého spalovače `r3`, doplnit interní akci `NearestBurnerAction` pro volbu nejbližšího spalovače podle Manhattanské vzdálenosti a porovnat jednoho a dva uklízecí roboty.
3. **Architektura agenta v `gold-miners-II` (oddíl 5):** Prostudovat prostředí 12 × 12 s únavou (`B5`) a rozšíření `MinerArch`, `UniqueBelsBB`, `DiscardBelsBB`, `GoldPriorityAgent`, `ObstacleAction` a `NextStepBFSAction` (`B6`).
4. **Experiment (oddíl 6):** V `B7` porovnat `dummy` týmy s limitem nákladu 1 a 3 pro `seed` 123–125 se zapnutou i vypnutou únavou.
5. **Samostatný úkol (oddíl 7):** Navrhnout koordinovaný tým 6 těžících agentů a volitelně velitele s komunikací `send` / `broadcast`. Tým otestovat proti `dummy` týmu pro `seed` 101–105.
6. **Závěr:** Kontrolní seznam, závěrečné otázky, rychlá reference tříd a sebereflexe (oddíly 8–11).

## Soubory

| Soubor | Účel |
| --- | --- |
| [2026 ENC AI Seminar 08 Gold Miners II ST.ipynb](<2026 ENC AI Seminar 08 Gold Miners II ST.ipynb>) | Pracovní list s teorií, buňkami `B1`–`B7`, otázkami a šablonami k doplnění |

## Stav dodaných podkladů

Notebook obsahuje 15 buněk, sedm z nich s kódem. Žádná buňka nemá uložený výstup ani číslo spuštění. Odpovědi a tabulky obsahují zástupný text `[Doplňte]`. V `B4` je `best_burner` dosud pevně nastaven na `"r2"`. `B7` obsahuje výchozí `TEAM_PREFIX = "team_demo"` a nedokončenou šablonu `create_custom_team`. Jde tedy o nevyplněné zadání; řešení, výsledky ani odevzdání nejsou doloženy.

## Původ

Importováno ze stažené složky `2026_ENC_AI_Seminar_08_Gold_Miners_II_ST.ipynb` v adresáři Stažené soubory. Notebook byl zkopírován beze změny a jeho shoda s originálem byla ověřena kontrolním součtem SHA-256. Metadata macOS (`__MACOSX/`) nebyla převzata. Originál zůstal zachován.
