# Calculation language

An overview for everyday work. The full description with the reasons behind each decision is in [docs/03-jazyk.md](https://github.com/janvanik123456789-del/kalketa/blob/main/docs/03-jazyk.md) (in Czech). In the program, every function has help in **Help** and in the **Details** pane for the line under the cursor.

## Lines

| Written | Meaning |
|---|---|
| `a := 5 m` | definition (shown `≔`); typing `=` after a new name is enough |
| `a` or `a =` | shows the value |
| `x^2 + 2·x == 8` | equation (for the solver) |
| `' text` | comment at the end of a line |
| `# Heading`, `##`, `###` | chapter headings |
| `"A paragraph."` | free text; `*italic*`, `**bold**`, links `https://…` |
| `expression \| kN·m` | unit of the result |

Lines are read top to bottom: a name must be defined above its first use, and each name is defined once. Every value thus has one origin: the **Details** pane of a line shows what it comes from.

## Names

Letters including Greek and accented ones, digits and `_`. `_` starts a subscript: `M_Ed` → M<sub>Ed</sub>. ASCII spellings are equal: `sigma` = σ, `*` = ·, `^2` = ², `<=` = ≤, `sqrt(x)` = √x.

## Numbers and units

```text
q := 12 kN/m
c_p := 4180 J/(kg·K)
t := 20 °C
η := 85 %
price := 0.17 EUR/kWh
```

- A unit always follows a number (`5 m`, `12 kN/m`). A name standing alone is a variable if one is defined, otherwise a unit.
- Products compose units (`q·L^2/8` from kN/m and m gives kN·m); `| …` asks for another one.
- **Temperatures:** `°C` is an absolute temperature, the difference of two is in K (`Δ°C`); adding two absolute temperatures is an error.
- Angles: `°`, `rad`, the grad of surveying `gon`. Currencies (`EUR`, `USD`, `CZK`…) are units like the others.
- Fractional powers of units are written in brackets: `s/m^(1/3)`.
- With the program in Czech, decimals are written with a comma and arguments separated by a semicolon; the file always keeps a dot and a comma.

## Functions

```text
A_circle(d) := π·d^2/4           ' a function of your own
A := A_circle(20 mm) | mm^2
k := if(λ ≤ 0.2, 1.0, 0.8)       ' a conditional value
x := [18.6, 18.55, 18.7] s       ' a series
x_m := mean(x)                   ' printed x̄; also stdev, median, sum, min, max, len
```

Built in: maths (`sqrt`, `cbrt`, `root`, `exp`, `ln`, `log`, `abs`, `round`, `floor`, `ceil`, `mod`, `min`, `max`, `hypot`), trigonometry (`sin` … `atan2`), statistics, finance (`npv`, `irr`, `pmt`, `payback`), dates (`date`), complex numbers (`3 + 4j`, `re`, `im`, `arg`), matrices and vectors, `integral`, `derivative`, `sum`, `roots`, `fit`, `minimize`, `maximize`. The list with examples is in the program: **Insert → Function…**.

## Solver

```text
solve x: x^2 + 2·x == 8 in 0 .. 10                 ' one unknown in an interval
solve x ∈ ℝ, x > 0: 5·x^2 + 4·x - 10 == 0          ' all roots, as on paper
solve (x, y): x^2 + y^2 == 25, y == x + 1 guess x = 1, y = 1
solve d: S_min ≤ π·d^2/4                            ' an inequality: d ≥ …
```

Where it can, the program first expresses the unknown by a formula (`L = √(8·M/q)`) and prints it with the numbers put in. It also solves differential equations with boundary conditions.

## Series, tables row by row, matrices

```text
d := [10, 12, 16] mm
A := π·d^2/4 | mm^2              ' a function works on a whole series
table S: {rows=1..n}
    | k | i = prev(B, P)·r | B = prev(B, P)·(1 + r) - pay |
v := vector(k^2, k: 1 .. 5)      ' also matrix(…) and scatter(…)
```

`{rows=1..n}` makes a row for each number; `prev(B, P)` is the cell of column `B` one row up, `P` in the first row. `solve` also stands inside a formula as a value: `λ(Re) := solve l: 1/sqrt(l) == 2·log10(Re·sqrt(l)) - 0.8 in 0.005 .. 0.1`.

## Systems of differential equations

```text
solve (a(t), b(t)): a′ == -k_1·a + k_2·b, b′ == k_1·a - k_2·b in 0 s .. 60 s
    a(0 s) == 1 mol/l
    b(0 s) == 0 mol/l
```

The result is the functions `a(t)`, `b(t)` with their derivatives. A number sought with them (a critical force) is written after the curves with a `guess`. `derivative(f(x), x: a, order: n)` takes orders up to 10.

Stiff equations (kinetics, relaxation oscillators) are recognised and solved by a method made for them.

## Beams, frames, sections

```text
N := beam(L: 10 m, EI: 20 MN·m^2, pins: [0 m, 6 m], fixed: [10 m], q: 5 kN/m, at: [3 m], F: [20 kN])
M_max := N.M_max
plot(beam_M(N, x), x: 0 m .. 10 m) | kN·m
S := i_section(300 mm, 150 mm, 7.1 mm, 10.7 mm, 15 mm)
```

`beam` calculates exactly by the stiffness method, with more spans, fixed ends, hinges, point loads and moments: reactions `N.R`, `N.M_max`, `N.w_max`, curves `beam_M`, `beam_V`, `beam_w`. `frame(nodes: U, members: P)` takes a plane frame or truss from two tables.

## Linear algebra, complex numbers, whole numbers

`lsolve`, `det` and `inverse` also of complex matrices, `rank`, `cond`, `nullspace`; `whole(nullspace(A))` gives the smallest whole numbers, the coefficients of a chemical equation. `gcd`, `lcm`, `rat` (a number as a fraction).

## Statistics, random numbers, special functions

```text
U := rndn(5000, 1, 230 V, 3 V)   ' 5000 normal numbers, seed 1: the same every time
U_95 := quantile(U, 0.975) | V
plot(U, kind: "hist", bins: 20) | V
```

Also `rnd` (uniform), box plots (`kind: "box"`), error bars (`errors:`), distributions with parameters (`normcdf(x, μ, σ)`, `wblcdf`, …), `gamma`, `erf`, `besselj`, integrals to `∞`, `minimize` over several parameters, `max_of(M(x), x: 0 m .. L)`.

## Units of old books and of other programs

`kp`, `Mp`, `kgf`, `at`, `hp_M`, `psi`, `Btu` and others are known, with their exact values; a calculation from an old textbook can be written in its units and shown in SI.

## Checks

```text
check "Bending": σ ≤ f_y      source "EN 1993-1-1, 6.2.5"
```

The result ✓/✗ with its utilization; a summary of checks heads the print. `source` after a check or a definition (`M_Ed := … source "EN 1990, 6.10"`) is printed in brackets.

## Charts

```text
plot(M(x), x: 0 m .. L) | kN·m
plot(M(x), V(x), x: 0 m .. L, title: "Internal forces")
plot(v, x: t, kind: "points")
plot(w(x, y), x: 0 m .. a, y: 0 m .. b, kind: "surface")
```

Charts can also be set with the mouse: **Insert → Chart…** and the right mouse button on a chart.

## Variants of a calculation

```text
table Variants: {variants=B}
    | variant | b [mm] | h [mm] |
    | A       | 200    | 300    |
    | B       | 250    | 400    |
σ := M/(b·h^2/6) | MPa
comparison := compare(Variants, σ)
```

The columns of a table of variants are inputs of the sheet; the sheet calculates with the chosen variant (`=B`, or the first). `compare` calculates the sheet for each variant and compares the values named and the checks. Switch the variant by the right mouse button on the table → **Calculate with variant B**.

## Quantities in text

A line of text or a heading may name a quantity or print its value:

```text
## Check of {M_Ed}
"The section {S_min} is chosen so that {M_Rd} exceeds {=M_Ed | kN·m}."
```

`{A}` sets the name as in a formula, `{=M}` prints the value, `{=L | mm}` in a unit. After `{` the editor offers the quantities of the sheet (**Tab** inserts); the buttons `{ }` and `{=}` are on the top toolbar. A name the sheet does not have is warned of.

## Find and replace

**Ctrl+F** finds, **Ctrl+H** replaces, **F3** goes on. The 𝑥 button searches quantities of the calculation only (no text, comments or units); replacing then renames the quantity, also in `{…}`.

## Matrices from the menu

A matrix written in a line, such as `A := [1, 2 | 3, 4]`, is edited by the right button on one of its items: insert or delete a row or a column. The matrix button of the toolbar asks for the size.

## The look of one line

Marks in braces at the end of a line (before a comment); the right mouse button on a line usually writes them for you:

| Mark | Meaning |
|---|---|
| `{decimals=2}`, `{digits=3}` | decimal places or significant digits of the result |
| `{decimals=2 rounded}` | calculate on with the rounded value |
| `{exact}` | also exactly as a fraction or root: 49/9 ≐ 5.444 |
| `{eq}`, `{eq=hooke}` | equation number at the right, referred to as `(#hooke)` in text |
| `{slider=0..10}` | a slider below an input in the editor |

For several lines: `@digits 3`, `@exact` … `@noexact`, `@nosub` (no numbers put in), `@result` (result only), `@hide` (calculate, do not print), `@page` (new page).

[Česká verze](Jazyk-výpočtu)
