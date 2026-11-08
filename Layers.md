# Layers of a sheet

A calculation is divided into layers. Their tabs are below the sheet, an overview is in the **Layers** pane. **Insert → Auxiliary calculation / Data / Sources** adds one.

| Layer | What it is for |
|---|---|
| **Sheet (print)** | the calculation itself, printed |
| **Auxiliary calculation** | a calculation whose results the sheet uses without printing it (or printed as an appendix); the print tells where a taken value comes from |
| **Database** | catalogue tables (see [Tables and data](Tables-and-data)) |
| **Sources** (Podklady) | theory, requirements, citations, PDF crops, pictures; notes as in a word processor |
| **Check in Python** | an independent recalculation in Python, compared with the sheet value by value |
| **AI notes** | notes and proposals of the AI assistant; only the AI writes them, people read them and decide (see [AI assistant](AI-assistant)) |

A layer can be hidden, locked against accidental changes and printed as an appendix.

## Sources: theory the core verifies

Sources are written as in a word processor (headings, bold, lists, pictures). Formulas in a `kalk` block are recalculated by Kalketa's core and marked whether they hold:

````text
```kalk
relation Q == m·c·(t_2 - t_1)
c := 4180 J/(kg·K)
check "specific heat of water": c > 4000 J/(kg·K)
```
````

A derivation (`derive a == b`) is checked step by step. A crop of a PDF page can be inserted (**Cut-out from PDF**), its text cleaned and a formula read into Kalketa's notation. Sources can be saved as a theory library and used in other calculations.

## Check in Python

A `python` block recalculates the task another way and reports results with `result`:

````text
```python
from math import pi
q, L = 12.0, 5.0            # kN/m, m
result("M", q * L**2 / 8, "kN·m")
```
````

The **Run in Python** button runs the script, and a table puts each result beside the sheet's value with the difference and ✓/✗. The default is the **built-in Python** (inside the program, no access to files or network, with NumPy). **Tools → Settings → Python for checks** can choose the Python installed on the computer (with SciPy and the like); the program then asks before every run.

The sample calculations keep their check in Python in a layer of its own, Check in Python. A check an AI wrote that agrees with the sheet is kept in the same layer by the button under it, numbered and named after what it checks.

## Canvas

**Insert → Canvas…** opens a drawing area for sketches of your own: lines, dimensions, arrows, supports and loads, text with formulas. A canvas can show live values of the calculation. It goes into the sheet as a picture and is edited by a double click.

A dimension can be bound to a name of the sheet (a driving dimension): when `L` changes, the drawing is redrawn in scale. **Insert → Beam scheme** and **Insert → I section in scale** put in a ready drawing with such a dimension.

## Two pages side by side

The sheet is shown as pages of the print, by default two side by side. **View → Second page** chooses what the right one shows: the sheet going on, or another layer, say the Sources with the theory beside the calculation.

[Česká verze](Vrstvy)
