# Jazyk výpočtu

Přehled zápisu pro každodenní práci. Úplný popis s důvody jednotlivých rozhodnutí je v [docs/03-jazyk.md](https://github.com/janvanik123456789-del/kalketa/blob/main/docs/03-jazyk.md). V programu je nápověda ke každé funkci v **Nápověda** a v panelu **Podrobnosti** u řádku, na kterém stojí kurzor.

## Řádky

| Zápis | Význam |
|---|---|
| `a := 5 m` | definice (v listu `≔`); stačí napsat `=` za nové jméno |
| `a` nebo `a =` | vypíše hodnotu |
| `x^2 + 2·x == 8` | rovnice (pro řešič) |
| `' text` | komentář na konci řádku |
| `# Nadpis`, `##`, `###` | nadpisy kapitol |
| `"Odstavec textu."` | volný text; `*kurzíva*`, `**tučně**`, odkazy `https://…` |
| `výraz \| kN·m` | jednotka výsledku |

Ukázky jsou zapsané tak, jak se ukládají do souboru (desetinná tečka, čárka mezi argumenty). V češtině můžete psát desetinnou čárku a argumenty oddělovat středníkem, program zápis převede.

Řádky se čtou shora dolů: jméno musí být definované výš, než se použije, a každé jméno se definuje jen jednou. Díky tomu má každá hodnota jednoznačný původ: panel **Podrobnosti** u řádku ukáže, z čeho hodnota vznikla.

## Jména

Písmena včetně řeckých a diakritiky, číslice a `_`. `_` zahajuje dolní index: `M_Ed` → M<sub>Ed</sub>. ASCII zápisy jsou rovnocenné: `sigma` = σ, `*` = ·, `^2` = ², `<=` = ≤, `sqrt(x)` = √x.

## Čísla a jednotky

```text
q := 12 kN/m
c_p := 4180 J/(kg·K)
t := 20 °C
η := 85 %
cena := 4,20 Kč/kWh
```

- Za číslem je vždy jednotka (`5 m`, `12 kN/m`). Samostatné jméno je proměnná, pokud je definovaná, jinak jednotka.
- Výsledek součinu skládá jednotky (`q·L^2/8` z kN/m a m dá kN·m); jinou jednotku vynutí `| …`.
- **Teploty:** `°C` je absolutní teplota, rozdíl dvou teplot je v K (`Δ°C`); sečíst dvě absolutní teploty je chyba.
- Úhly: `°`, `rad`, geodetické `gon`. Měny (`Kč`, `EUR`, `USD`…) jsou jednotky jako ostatní.
- Zlomkové mocniny jednotek se píšou v závorce: `s/m^(1/3)`.

## Funkce

```text
A_kruh(d) := π·d^2/4            ' vlastní funkce
A := A_kruh(20 mm) | mm^2
k := if(λ ≤ 0.2, 1.0, 0.8)       ' podmíněná hodnota
x := [18.6, 18.55, 18.7] s       ' řada
x_m := mean(x)                   ' v tisku x̄; také stdev, median, sum, min, max, len
```

Vestavěné funkce: matematika (`sqrt`, `cbrt`, `root`, `exp`, `ln`, `log`, `abs`, `round`, `floor`, `ceil`, `mod`, `min`, `max`, `hypot`), trigonometrie (`sin`… `atan2`), statistika, finance (`npv`, `irr`, `pmt`, `payback`), data (`date`), komplexní čísla (`3 + 4j`, `re`, `im`, `arg`), matice a vektory, `integral`, `derivative`, `sum`, `roots`, `fit`, `minimize`, `maximize`. Seznam s příklady je v programu: **Vložit → Funkce…**.

## Řešič rovnic

```text
solve x: x^2 + 2·x == 8 in 0 .. 10                 ' jedna neznámá v intervalu
solve x ∈ ℝ, x > 0: 5·x^2 + 4·x - 10 == 0          ' všechny kořeny, jako na papíře
solve (x, y): x^2 + y^2 == 25, y == x + 1 guess x = 1, y = 1
solve d: S_min ≤ π·d^2/4                            ' nerovnice: d ≥ …
```

Kde to jde, program neznámou nejdřív vyjádří vzorcem (`L = √(8·M/q)`) a vytiskne ho s dosazením. Řeší i diferenciální rovnice s okrajovými podmínkami.

## Řady, tabulky po řádcích, matice

```text
d := [10, 12, 16] mm
A := π·d^2/4 | mm^2              ' funkce funguje na celou řadu
table S: {rows=1..n}
    | k | i = prev(B, P)·r | B = prev(B, P)·(1 + r) - pay |
v := vector(k^2, k: 1 .. 5)      ' také matrix(…) a scatter(…)
```

`{rows=1..n}` udělá řádek pro každé číslo; `prev(B, P)` je buňka sloupce `B` o řádek výš, v prvním řádku `P`. `solve` stojí i uvnitř vzorce jako hodnota: `λ(Re) := solve l: 1/sqrt(l) == 2·log10(Re·sqrt(l)) - 0.8 in 0.005 .. 0.1`.

## Soustavy diferenciálních rovnic

```text
solve (a(t), b(t)): a′ == -k_1·a + k_2·b, b′ == k_1·a - k_2·b in 0 s .. 60 s
    a(0 s) == 1 mol/l
    b(0 s) == 0 mol/l
```

Výsledkem jsou funkce `a(t)`, `b(t)` s derivacemi. Číslo hledané spolu s nimi (kritická síla) se píše za křivky s odhadem `guess`. Tuhé rovnice (kinetika, relaxační kmity) řešič pozná a přejde na metodu pro ně. `derivative(f(x), x: a, order: n)` bere řády až do 10.

## Nosníky, rámy, průřezy

```text
N := beam(L: 10 m, EI: 20 MN·m^2, pins: [0 m, 6 m], fixed: [10 m], q: 5 kN/m, at: [3 m], F: [20 kN])
M_max := N.M_max
plot(beam_M(N, x), x: 0 m .. 10 m) | kN·m
S := i_section(300 mm, 150 mm, 7.1 mm, 10.7 mm, 15 mm)
```

`beam` počítá přesně deformační metodou, s víc poli, vetknutím, klouby, osamělými silami a momenty: reakce `N.R`, `N.M_max`, `N.w_max`, křivky `beam_M`, `beam_V`, `beam_w`. `frame(nodes: U, members: P)` vezme rovinný rám nebo příhradovinu ze dvou tabulek.

## Lineární algebra, komplexní čísla, celá čísla

`lsolve`, `det` a `inverse` i komplexních matic, `rank`, `cond`, `nullspace`; `whole(nullspace(A))` dá nejmenší celá čísla, tedy koeficienty chemické rovnice. `gcd`, `lcm`, `rat` (číslo jako zlomek).

## Statistika, náhodná čísla, speciální funkce

```text
U := rndn(5000, 1, 230 V, 3 V)   ' 5000 čísel normálního rozdělení, semínko 1: pokaždé stejná
U_95 := quantile(U, 0.975) | V
plot(U, kind: "hist", bins: 20) | V
```

Také `rnd` (rovnoměrné), krabicové grafy (`kind: "box"`), chybové úsečky (`errors:`), rozdělení s parametry (`normcdf(x, μ, σ)`, `wblcdf`, …), `gamma`, `erf`, `besselj`, integrály do `∞`, `minimize` přes víc parametrů, `max_of(M(x), x: 0 m .. L)`.

## Jednotky starých knih a jiných programů

Kalketa zná `kp`, `Mp`, `kgf`, `at`, `hp_M`, `psi`, `Btu` a další s jejich přesnou hodnotou; výpočet ze staré učebnice jde zapsat v jejích jednotkách a ukázat v SI.

## Posudky

```text
check "Ohyb": σ ≤ f_y      source "EN 1993-1-1, 6.2.5"
```

Výsledek ✓/✗ s využitím; souhrn posudků je na první straně tisku. `source` u posudku i u definice (`M_Ed := … source "EN 1990, 6.10"`) se tiskne v hranatých závorkách.

## Grafy

```text
plot(M(x), x: 0 m .. L) | kN·m
plot(M(x), V(x), x: 0 m .. L, title: "Vnitřní síly")
plot(v, x: t, kind: "points")
plot(w(x, y), x: 0 m .. a, y: 0 m .. b, kind: "surface")
```

Graf se nastaví i myší: **Vložit → Graf…** a pravé tlačítko na grafu.

## Varianty výpočtu

```text
table Varianty: {variants=B}
    | varianta | b [mm] | h [mm] |
    | A        | 200    | 300    |
    | B        | 250    | 400    |
σ := M/(b·h^2/6) | MPa
porovnani := compare(Varianty, σ)
```

Sloupce tabulky variant jsou vstupy listu; list počítá se zvolenou variantou (`=B`, bez ní s první). `compare` spočítá list pro každou variantu a porovná zadané hodnoty a posudky. Variantu přepnete pravým tlačítkem na tabulce → **Počítat s variantou B**.

## Veličiny v textu

V textovém řádku i v nadpisu lze veličinu pojmenovat nebo vytisknout její hodnotu:

```text
## Posouzení {M_Ed}
"Průřez {S_min} volíme tak, aby {M_Rd} bylo větší než {=M_Ed | kN·m}."
```

`{A}` vysází jméno jako ve vzorci, `{=M}` vytiskne hodnotu, `{=L | mm}` v dané jednotce. Po napsání `{` editor nabídne veličiny listu (**Tab** vloží), tlačítka `{ }` a `{=}` jsou v horní liště; na české klávesnici je `{` AltGr+B a `}` AltGr+N. Jméno, které v listu není, dostane varování.

## Hledání a nahrazování

**Ctrl+F** najde, **Ctrl+H** nahradí, **F3** jde dál. Tlačítko 𝑥 hledá jen veličiny ve výpočtu (ne text, komentáře ani jednotky); nahrazení pak veličinu přejmenuje, i ve značkách `{…}`.

## Matice z menu

Matici zapsanou v řádku, třeba `A := [1; 2 | 3; 4]`, upravíte pravým tlačítkem na její položce: vložit nebo smazat řádek a sloupec. Tlačítko matice na liště se zeptá na velikost.

## Vzhled jednoho řádku

Na konec řádku (před komentář) lze přidat značky ve složených závorkách, většinou je za vás napíše pravé tlačítko na řádku:

| Značka | Význam |
|---|---|
| `{decimals=2}`, `{digits=3}` | desetinná místa nebo platné číslice výsledku |
| `{decimals=2 rounded}` | dál počítat se zaokrouhlenou hodnotou |
| `{exact}` | i přesně jako zlomek nebo odmocnina: 49/9 ≐ 5,444 |
| `{eq}`, `{eq=hooke}` | číslo rovnice vpravo, odkaz `(#hooke)` v textu |
| `{slider=0..10}` | posuvník pod vstupem v editoru |

Pro více řádků najednou: `@digits 3`, `@exact` … `@noexact`, `@nosub` (bez dosazení), `@result` (jen výsledek), `@hide` (spočítat, netisknout), `@page` (nová stránka).

[English version](Calculation-language)
