# Knihovna vzorců

**Vložit → Vzorec z knihovny… (Shift+F4)** otevře knihovnu 149 vzorců ze všech oborů: napětí v tahu a ohybu, moment setrvačnosti, průhyb nosníku, hydrostatický tlak, tlaková ztráta v potrubí, Reynoldsovo číslo, prostup tepla, reaktance, anuitní splátka, nejistota měření a další.

## Jak se vzorec vloží

1. Najděte vzorec hledáním (bez diakritiky, v názvu, oboru i veličině) nebo v seznamu obor → podobor → vzorec.
2. Klikněte na **veličinu, kterou hledáte**. Kalketa vzorec přeskládá na ni (σ == M/W se dá vložit i jako M := σ·W).
3. Náhled ukáže řádky, které se vloží: vstupy, které list ještě nemá, a vzorec. Veličinu, kterou list už má, vzorec použije; jinou veličinu stejného jména přejmenuje.
4. **Vložit** zapíše řádky za řádek s kurzorem.

Vstupy dostanou **příkladné hodnoty** se značkou `{example}` a varováním, dokud je nepřepíšete svými. Zdroj vzorce se vloží k řádku a tiskne se (`source "Kalketa, vzor R12"`).

## Oblíbené

Hvězdička u vzorce ho přidá mezi oblíbené (nejvýš 15). Oblíbené nabídne **pravé tlačítko na řádku** (vzorec se vloží hned pod něj) a **„/“ na prázdném řádku**.

## Odkud vzorce jsou

Každý vzorec má zdroj a stav ověření: většina pochází ze [vzorových výpočtů](Vzorové-výpočty) Kalkety, ostatní z učebnic a fyzikálních zákonů (Snell, Wien, Colebrook…). Kontrolní hodnota každého vzorce je spočítaná v Pythonu jinou cestou než jeho rovnicí (řada sečtená člen po členu, kyvadlo integrované, maximum Planckova zákona) a testy programu vzorec přepočítají, přeskládají na každou veličinu a zkontrolují, že všechny vzorce spolu fungují v jednom listu. Knihovna jsou data (`packages/library/formulas/<obor>/<id>.json`), takže se dá rozšiřovat o vlastní a firemní vzorce.

[English version](Formula-library)
