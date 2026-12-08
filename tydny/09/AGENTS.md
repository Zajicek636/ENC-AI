# Pokyny pro týden 09

Platí také [kořenová pravidla](../../AGENTS.md). Orientaci poskytuje [přehled týdne](README.md).

- Dodaným zdrojem je jediný notebook `cviceni/2026-ENC-AI Seminar 09 - MARL.ipynb`. Původní název obsahuje mezery; v Markdown odkazech jej uváděj v lomených závorkách `<...>`. Samostatná přednáška dodána nebyla; `prednaska/TEORIE.md` je výtah ze cvičení.
- Notebook je soběstačný: nečte ani nezapisuje soubory. Povinná část používá standardní knihovnu a `matplotlib`; `numpy` a `torch` jsou jen pro volitelnou cestu úrovně 3. Buňky na sobě závisí a musí běžet shora dolů.
- Text odkazuje na logická čísla „Buňka 1–21“, která neodpovídají pořadí 17 fyzických buněk. Kód prostředí (`ForagingEnvironment`, „Buňka 5“) a evaluační aparát (`ExampleAgent`, `run_episodes`, `plot_learning_curve`, „Buňka 7“) se podle zadání nemění. Pracovní kód patří do `TODO` částí v `CooperativePlannerAgent`, `TabularJALAgent` a `SharedPolicyQLearningAgent` („Buňky 12, 15 a 20“).
- Simulace používají `random` bez pevného seedu, výsledky se proto mezi běhy liší. Případné výsledky v odpovědích označ jako převzaté, pokud nebyly nově naměřeny.
- Kontrolní seznam požaduje zachovat výstupy `run_episodes` a grafy křivek učení a před odevzdáním zakomentovat volání `render_history()`.
