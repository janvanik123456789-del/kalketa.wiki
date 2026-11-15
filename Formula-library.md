# Formula library

**Insert → Formula from the library… (Shift+F4)** opens a library of 149 formulas from all fields: tensile and bending stress, moment of inertia, beam deflection, hydrostatic pressure, pressure loss in a pipe, Reynolds number, heat transfer, reactance, annuity payment, measurement uncertainty and more.

## How a formula goes in

1. Find the formula by searching (diacritics optional; in its title, field or quantity) or in the list field → subfield → formula.
2. Click the **quantity you look for**. Kalketa rearranges the formula for it (σ == M/W can go in as M := σ·W too).
3. The preview shows the lines that go in: the inputs the sheet does not have yet, and the formula. A quantity the sheet has is used; another quantity of the same name is renamed.
4. **Insert** writes the lines after the line with the cursor.

The inputs get **example values** marked `{example}`, with a warning until you write your own. The source of the formula goes with the line and is printed (`source "Kalketa, sample R12"`).

## Favourites

The star at a formula makes it a favourite (15 at most). Favourites are offered by the **right button on a line** (the formula goes in right below it) and by **"/" on an empty line**.

## Where the formulas come from

Each formula has its source and the state of its verification: most come from Kalketa's [sample calculations](Sample-calculations), the others from textbooks and physical laws (Snell, Wien, Colebrook…). The check value of each formula is computed in Python another way than by its equation (a series summed term by term, a pendulum integrated, the peak of Planck's law found), and the program's tests recompute the formula, rearrange it for every quantity and check that all formulas work together in one sheet. The library is data (`packages/library/formulas/<field>/<id>.json`), so own and company formulas can be added.

[Česká verze](Knihovna-vzorců)
