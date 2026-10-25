# Tables and data

Tables are part of the calculation, not of the program: they are saved in the `.kalk` file, so the calculation is complete for a colleague who does not have the table.

## A table in the sheet

For measured values and short overviews. **Insert → Table in the sheet**, or written:

```text
table Measured:
    | t [s] | T [°C] {0.0} | note  |
    | 0     | 20.1         | start |
    | 10    | 25.3         |       |
```

- The first row is the header: column name, unit in `[ ]`, number format in `{ }`.
- A click on the table opens it as a grid of cells (Enter down, Tab right).
- In the calculation: `Measured.T` is a series in °C, `Measured.t[2]` one value.
- A **calculated column** has its formula in the header, and **totals** a cell `Σ`:

```text
γ_G := 1.35
table Dead:
    | item     | h [mm] | ρ [kN/m³] | g_k [kN/m²] = h·ρ | g_d [kN/m²] = g_k·γ_G |
    | paving   | 10     | 22        |                   |                       |
    | concrete | 150    | 25        |                   |                       |
    | Total    |        |           | Σ                 | Σ                     |
```

- `{across}` after the head prints the table across (values side by side), `{variants}` makes it a table of variants (see [Calculation language](Calculation-language#variants-of-a-calculation)).

## Catalogue tables (the Database layer)

For sections, materials and other catalogues. **Insert → Import table (CSV, Excel)…** reads CSV or `.xlsx`:

- units are read from the header (`Wy [cm³]`, `h (mm)`, also `cm3`); an unknown unit is reported, never guessed;
- a picture placed over a row in Excel becomes that record's image (a section drawing, say);
- a table can name its source (catalogue, standard), printed beside every value taken from it.

The tables of a sheet are in the **Tables** pane and in the full-window table editor (**View → Table editor (whole window)**).

## Using a table in the calculation

```text
section := pick(IPE, "IPE 200")                  ' a row by its key; in the editor a list with pictures
W := section.W_y                                 ' a column's value, with its unit
lightest := find_min(IPE, by: G, where: M_Ed/r.W_y ≤ f_y)
suitable := filter(IPE, where: r.A < 30 cm²)
χ := interpolate(Curve, λ: 0.4).χ               ' linear interpolation between rows
```

Inside `where`, `r` is the row being tried. The print shows the chosen row with its table and source, so a checker sees where each value comes from.

## Measured points

**Insert → Fit a curve…** fits the points of a table by a line, polynomial, exponential or power (`fit`), with its equation and coefficient of determination; `steps: true` writes out the least squares method. MATLAB-style shortcuts: `polyfit`, `polyval`, `interp1`, `spline`, `pchip`.

[Česká verze](Tabulky-a-data)
