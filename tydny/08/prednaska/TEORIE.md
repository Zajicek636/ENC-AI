# BDI agenti v Pythonu – výtah ze cvičení 08

Výtah vychází z oddílů 3–7 [notebooku semináře 08](../cviceni/2026_ENC_AI_Seminar_08_Gold_Miners_II_ST.ipynb). Podklady k samostatné přednášce 08 nebyly dodány.

## Od vjemu k akci

Prostředí udržuje stav mřížky, provádí akce a vytváří vjemy. Agent si v bázi přesvědčení (`BeliefBase`) ukládá fakta včetně jejich původu. Pravidla mu dovolují odvodit například to, že se uklízeč nachází na stejném poli jako spalovač, když se jejich souřadnice shodují.

Změna přesvědčení nebo přijetí cíle vytváří událost. Agent vybere událost a hledá plán s odpovídající spouštěcí podmínkou a splněným kontextem. Kroky zvoleného plánu vykonává jako záměr. V prostředí `cleaning-robots` může pokus o sebrání odpadu selhat. Plán proto může využít další vjem odpadu na místě k opakování pokusu.

## Lokální mapa a koordinace těžařů

V prostředí `gold-miners-II` si každý těžař udržuje vlastní `LocalWorldModel` s údaji o překážkách a zlatě. Když senzor vrátí `None`, agent nemá nové pozorování, které by odůvodnilo vymazání dříve zaznamenaného zlata. Zprávou `tell` může předat objev spoluhráči, pomocí `achieve` mu zadat cíl a pomocí `untell` odvolat dřívější informaci.

Těžař unese až tři kusy zlata. Větší náklad umožňuje odvézt více zlata jednou cestou, zároveň při zapnuté únavě roste pravděpodobnost selhání vjemu či akce. Zadání proto porovnává dva limity nákladu na několika mapách a sleduje skóre i počty selhání. Tabulka výsledků v dodaném notebooku zůstává nevyplněná.
