# První výpočet

Posoudíme ocelový nosník IPE 200 na rozpětí 5 m. Celý výpočet je pod návodem, stačí ho vložit do prázdného listu.

## 1. Nový list

Spusťte Kalketu a na úvodní obrazovce zvolte **Nový prázdný výpočet** (nebo **Soubor → Nový**). List vypadá jako stránka tisku; každý řádek se počítá hned, jak ho napíšete.

- **Enter** zakončí řádek a založí další, **Shift+Enter** pokračuje v řádku na dalším, **Esc** úpravu zruší.
- Napíšete-li za nové jméno `=`, program z něj udělá definici `:=` (v listu se zobrazí jako `≔`).
- **/** na prázdném řádku otevře nabídku, co vložit (definici, posudek, tabulku, graf, obrázek…), s náhledem.

## 2. Zadání

```text
# Prostý nosník
"Ocelový nosník IPE 200 na rozpětí 5 m nese spojité zatížení."
## Zadání
L := 5 m                 ' rozpětí
q := 12 kN/m             ' spojité zatížení
W_y := 194.3 cm^3        ' průřezový modul IPE 200
I_y := 1943 cm^4
E := 210 GPa
f_y := 235 MPa           ' ocel S235
```

- `#` a `##` jsou nadpisy, text v uvozovkách je odstavec, za `'` je komentář.
- Jednotka stojí za číslem. `_` zahajuje dolní index (`f_y` → f<sub>y</sub>), řecká písmena se píšou přímo (σ) nebo slovem (`sigma`).
- Česky se píše desetinná čárka (`194,3`) a argumenty se oddělují středníkem; v souboru se uloží tečka a čárka, takže list otevře kdokoli v jakémkoli jazyce.

## 3. Výpočet

```text
## Výpočet
M := q·L^2/8 | kN·m
σ := M/W_y | MPa
w := 5·q·L^4/(384·E·I_y) | mm
```

`| kN·m` určuje jednotku výsledku. Bez ní program zvolí jednotku sám podle zápisu (kN a m dají kN·m). Jednotky se hlídají: sečíst metry a kilonewtony je chyba.

V tisku má každý řádek vzorec, dosazení a výsledek: M = q·L²/8 = 12 kN/m·(5 m)²/8 = **37,5 kN·m**.

## 4. Posouzení

```text
## Posouzení
check "Ohyb": σ ≤ f_y                     source "EN 1993-1-1, 6.2.5"
check "Průhyb": w ≤ L/250                 source "EN 1990, A1.4"
```

Každý posudek ukáže využití (σ/f_y = 82 %) a VYHOVUJE nebo NEVYHOVUJE; souhrn všech posudků je nahoře na první stránce tisku a ve stavovém řádku. Průhyb zde nevyhoví (23,9 mm > 20 mm).

## 5. Největší rozpětí, které vyhoví

```text
solve L_max: 5·q·L_max^4/(384·E·I_y) == L_max/250 in 1 m .. 20 m
```

Řešič najde L_max = 4,71 m. Rovnice se píše s `==`, interval dává neznámé jednotku.

## 6. Graf

```text
M_x(x) := q·x·(L - x)/2
plot(M_x(x), x: 0 m .. L) | kN·m
```

Pravé tlačítko na grafu nabídne vzhled, vyšrafování plochy, extrémy a další volby.

## 7. Tisk a uložení

- **Soubor → Tisk…** nebo **Soubor → Export do PDF…**; vzhled tisku (styl, číslování, jazyk) je v **Soubor → Vlastnosti výpočtu…**.
- **Soubor → Uložit** uloží výpočet do jednoho souboru `.kalk` i s tabulkami, obrázky a vrstvami.

Pokračujte stránkou [Jazyk výpočtu](Jazyk-výpočtu) nebo si otevřete některý z [vzorových výpočtů](Vzorové-výpočty), třeba R24 Police na knihy, který program provede krok za krokem.

[English version](First-calculation)
