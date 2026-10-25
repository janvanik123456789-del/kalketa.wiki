# First calculation

We check a steel IPE 200 beam spanning 5 m. The whole calculation is below the guide; paste it into an empty sheet.

## 1. A new sheet

Start Kalketa and choose **New blank calculation** on the start screen (or **File → New**). The sheet looks like the printed page; each line is calculated as soon as you write it.

- **Enter** ends the line and starts the next one, **Shift+Enter** continues the line, **Esc** cancels the edit.
- Type `=` after a new name and the program makes it a definition `:=` (shown as `≔`).
- **/** on an empty line opens a menu of what to insert (definition, check, table, chart, picture…) with a preview.

## 2. Input

```text
# Simple beam
"A steel IPE 200 beam spanning 5 m carries a uniform load."
## Input
L := 5 m                 ' span
q := 12 kN/m             ' uniform load
W_y := 194.3 cm^3        ' section modulus of IPE 200
I_y := 1943 cm^4
E := 210 GPa
f_y := 235 MPa           ' steel S235
```

- `#` and `##` are headings, text in quotes is a paragraph, `'` starts a comment.
- The unit follows the number. `_` starts a subscript (`f_y` → f<sub>y</sub>); Greek letters are typed directly (σ) or by name (`sigma`).

## 3. Calculation

```text
## Calculation
M := q·L^2/8 | kN·m
σ := M/W_y | MPa
w := 5·q·L^4/(384·E·I_y) | mm
```

`| kN·m` sets the unit of the result. Without it the program composes the unit from the inputs (kN and m give kN·m). Units are checked: adding metres to kilonewtons is an error.

In print each line shows the formula, the numbers put in and the result: M = q·L²/8 = 12 kN/m·(5 m)²/8 = **37.5 kN·m**.

## 4. Checks

```text
## Checks
check "Bending": σ ≤ f_y                  source "EN 1993-1-1, 6.2.5"
check "Deflection": w ≤ L/250             source "EN 1990, A1.4"
```

Each check shows its utilization (σ/f_y = 82 %) and whether it passes; a summary of all checks heads the first printed page and the status bar. Here the deflection fails (23.9 mm > 20 mm).

## 5. The longest span that passes

```text
solve L_max: 5·q·L_max^4/(384·E·I_y) == L_max/250 in 1 m .. 20 m
```

The solver finds L_max = 4.71 m. An equation uses `==`; the interval gives the unknown its unit.

## 6. A chart

```text
M_x(x) := q·x·(L - x)/2
plot(M_x(x), x: 0 m .. L) | kN·m
```

The right mouse button on the chart offers its look, a hatched area, extremes and more.

## 7. Print and save

- **File → Print…** or **File → Export PDF…**; the look of the print (style, numbering, language) is in **File → Properties…**.
- **File → Save** keeps the calculation in one `.kalk` file together with its tables, pictures and layers.

Go on with [Calculation language](Calculation-language), or open one of the [sample calculations](Sample-calculations).

[Česká verze](Prvni-vypocet)
