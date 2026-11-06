# Import from SMath

**File → Import → SMath (.sm)…** turns an SMath Studio worksheet into a new Kalketa sheet. It is a draft: the original file stays as it was and goes into the new sheet as an attachment, so the conversion can be checked later. The new sheet is unsaved until you save it.

From the command line: `node packages/cli/dist/main.js import worksheet.sm --out worksheet.kalk`.

## What is converted

- formulas, units with the unit of a result, texts in the language of the program (Czech or English, else the first one);
- functions of the sheet, `if`, sums, integrals, derivatives also of a higher order, matrices and indices;
- a matrix with text in it (names beside numbers) becomes a table of the sheet; an assignment over a range (`result[k, 2] := …`) a series;
- a loop that only fills a vector by its index becomes a vector;
- pictures, and charts of curves in the view they have in SMath;
- a function that reads a name defined further down is moved under it, as SMath reads the page.

Names with a sign Kalketa cannot hold are renamed (`ripple_%` → `ripple_pct`), and the report says so.

## The report and the check against SMath

An SMath file keeps the results SMath showed. After the import a report shows how many of them agree with what Kalketa calculates, to the digits stored, and lists each one that differs. Under that it lists what stays as text and why.

## What stays as text

Kalketa has no loops and no overwriting of a variable, on purpose: every value has one origin. A real program of SMath (`while`, `for` with a variable step) therefore stays in the sheet as text, with its reason.

What such a program assigned is not read at its value from before the program. When SMath shows its result, the value is taken over as a marked input, `GCD := 55 ' value from SMath, not recalculated, not verified`, so the rest of the sheet goes on calculating and is compared. It is not verified, because the file may have been saved without recalculating.

Also left as text with a reason: units that differ from Kalketa's in a way the number would change, a difference in degrees (`ΔT := 5 °C` is a temperature of 278.15 K in SMath, a difference here), functions of plug-ins such as Maxima, and charts drawn by a script.

[Česká verze](Import-ze-SMathu)
