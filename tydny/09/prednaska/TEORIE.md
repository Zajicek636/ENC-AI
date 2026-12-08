# Multiagentní zpětnovazební učení — výtah ze cvičení 09

Výtah vychází z textových oddílů 1–9 a komentářů v kódu [pracovního listu semináře 09](<../cviceni/2026-ENC-AI Seminar 09 - MARL.ipynb>). Samostatná přednáška 09 zatím nebyla dodána. Sám pracovní list v poznámce „NEJISTÉ“ uvádí, že není jasné, zda cvičení předchází přednáška o MDP a Q-učení. Tento text proto přednášku nenahrazuje.

## Markovský rozhodovací proces

Prostředí se popisuje jako čtveřice $(S, A, P, R)$:

- $S$ je konečná množina stavů, $A$ množina akcí (případně $A_s$ podle stavu),
- $P_a(s, s')$ je přechodová pravděpodobnost závislá jen na aktuálním stavu a akci (markovská podmínka),
- $R_a(s, s')$ je okamžitá odměna.

Strategie (policy) $\pi: S \times A \to [0, 1]$ určuje pravděpodobnost volby akce $a$ ve stavu $s$. Cílem je optimální strategie $\pi^\star$ maximalizující očekávanou diskontovanou odměnu s diskontním faktorem $\gamma \in [0, 1)$:

$$V^\pi(s) = \mathbb{E}\left[\sum_{t=0}^{\infty} \gamma^t r_t \,\middle|\, s_0 = s\right], \qquad V^{\pi^\star}(s) = \max_\pi V^\pi(s)$$

## Bellmanova rovnice a Q-učení

Hodnota akce $Q^\pi(s, a)$ je očekávaná diskontovaná odměna po provedení $a$ v $s$ a dalším sledování $\pi$:

$$Q^\pi(s, a) = \sum_{s'} P_a(s, s') \left[ R_a(s, s') + \gamma \sum_{a'} \pi(s', a') Q^\pi(s', a') \right]$$

**Q-učení** je bezmodelové: model prostředí nezná a aproximuje $Q^\star$ z přechodů $(s_t, a_t, r_t, s_{t+1})$ TD-aktualizací s rychlostí učení $\alpha \in (0, 1]$:

$$Q_{\text{new}}(s_t, a_t) \leftarrow (1 - \alpha)\, Q(s_t, a_t) + \alpha \left( r_t + \gamma \max_{a} Q(s_{t+1}, a) \right)$$

**ε-greedy:** s pravděpodobností $\epsilon$ náhodná akce (explorace), jinak akce s maximálním $Q(s_t, a)$ (exploatace).

Implementační poznámky z listu:

- Rozhraní agenta předává odměnu metodou `reward(r)` bez následného stavu. Neterminální aktualizace proto proběhne až při dalším volání `action(state)` a použije maximum v novém stavu pro *předchozí* dvojici stav–akce.
- Terminální aktualizace v `end_episode()` používá budoucí hodnotu 0.
- Při rovnosti hodnot Q (zejména počátečních nul) se má akce vybrat náhodně. Jinak `max` vždy zvolí první akci, tedy všichni agenti jdou na sever.

## Multiagentní učení a škálování

- **Joint-Action Learning (JAL):** $n$ agentů se modeluje jako jeden centrální agent s akčním prostorem $A_1 \times \dots \times A_n$. Q-učení lze použít přímo, ale počet sdružených akcí roste exponenciálně jako $|A|^n$. List uvádí pro 5 agentů a 4 směry $|A|^5 = 1024$.
- **Sdílená politika / self-play:** Každý agent rozhoduje sám podle vlastního, často lokálního pozorování, všichni však používají stejnou politiku (Q-tabulku nebo síť). Složitost klesá na $|A|$ za cenu omezené specializace rolí. V kompetitivních hrách umožňuje trénink proti zlepšujícím se kopiím vlastní strategie.
- **Funkční aproximace:** *Deep Q-Learning (DQN)* aproximuje $Q_\theta(s, a)$ neuronovou sítí. Minimalizuje kvadrát rozdílu mezi $Q_\theta(s, a)$ a cílem $R + \gamma \max_{a'} Q_{\theta^-}(s', a')$. Stabilizuje se replay bufferem a periodicky synchronizovanou cílovou sítí $\theta^-$.
- **Evoluční algoritmy:** Váhy politiky tvoří jedince spojitého evolučního algoritmu (například evoluční strategie či diferenciální evoluce), fitness je celková epizodická odměna. List je označuje za dobře paralelizovatelné a odolné vůči řídkým odměnám.

## Kritéria optimality v MARL

- **Nashovo ekvilibrium:** žádný agent si jednostrannou změnou strategie nepolepší.
- **Pareto optimum:** podle listu neexistuje jiný profil strategií, který by zlepšil užitek všech agentů (nebo žádnému nezhoršil a alespoň jednomu zlepšil).
- **Sociální blahobyt:** součet užitků $\sum_i U_i$.
- **Sociální spravedlnost:** součin užitků $\prod_i U_i$, maximální při rovnoměrném rozdělení.

## Prostředí Level-Based Foraging

- Stav je dvojice `(world_map, agent_locations)`. V `world_map` záporné číslo $-i$ značí $i$ agentů, kladné číslo úroveň objektu a 0 prázdné pole. Zbývající objekty v mapě přepisují agenty na stejném políčku, polohy agentů je tedy nutné číst z `agent_locations`. První souřadnice je řádek (`NORTH`/`SOUTH`), druhá sloupec (`WEST`/`EAST`).
- Akce `NORTH = 0`, `SOUTH = 1`, `WEST = 2`, `EAST = 3`; akce `STAY` neexistuje a pohyb do okraje nechá agenta na místě.
- Agenti mají úroveň 1, objekty úroveň $1 \dots \text{agents}$. Objekt úrovně $l$ se sebere, je-li na jeho políčku alespoň $l$ agentů, a tým dostane sdílenou odměnu $+l$. Každý krok stojí $-0{,}1$. Epizoda končí po sebrání všech objektů nebo po 500 krocích.
- Naivní chamtivá strategie (každý k nejbližšímu objektu) selhává u objektů úrovně $l > 1$, protože se agenti rozptýlí. Centralizovaný plánovač je může koordinovat.

## Doplňující vysvětlení

*Následující poznámky nejsou převzaté z podkladů. Jde o vlastní vysvětlení k orientaci.*

- Standardní definice Pareto optima: profil je Pareto optimální, pokud neexistuje jiný profil, který nikomu nezhorší užitek a alespoň jednomu jej zlepší. Formulace v listu obě varianty slučuje do jedné věty.
- Velikost $|A|^n$ pro $n = 2$ je $4^2 = 16$. Jde o přímý výpočet, nikoli o ověřenou odpověď listu.
- Sdílená odměna pro celý tým způsobuje problém přiřazení zásluh (*credit assignment*): agent nedokáže z odměny poznat, zda k ní přispěl. Z pohledu jednoho nezávislého agenta se navíc ostatní učící se agenti chovají jako proměnlivá součást prostředí. Pracovní list se na obojí ptá v závěrečných otázkách; zde nejde o odpověď na ně.
- Souvislost s dřívějšími tématy: koordinace agentů navazuje na multiagentní architektury z [cvičení 04](../../04/cviceni/SHRNUTI.md) a týmovou úlohu z [cvičení 08](../../08/cviceni/SHRNUTI.md); herně-teoretické pojmy na [vězňovo dilema z týdne 06](../../06/prednaska/TEORIE.md).

## Mezery

Chybí samostatná přednáška 09. List nevysvětluje podmínky konvergence Q-učení, volbu hyperparametrů $\alpha$, $\gamma$, $\epsilon$ ani jejich útlum. DQN a evoluční přístupy jsou popsány jen heslovitě jako možnosti pro domácí rozšíření. Odpovědi na otázky listu nejsou k dispozici.
