# FAQ

**Why is a definition written `:=` and not `=`?**
`=` would not tell a definition from showing a value or from an equation for the solver. `a := 5 m` defines, `a =` shows, `x^2 == 8` is an equation. Typing `=` after a new name is enough; the program makes it `:=`.

**Why does the program say the `L` in `2 L` is a unit?**
A unit always follows a number, so `2 L` is two litres, even when there is a variable `L`. Write `2·L`. The program points such a place out once.

**Can I define the same name twice?**
No. Each value has one source, so the origin of every number can be traced. For a calculation split into parts (Pos. 1 slab, Pos. 2 beam…) there are positions: a heading `## Beam {pos}`, after which names hold within the position; another position's value is read as `Pos1.A`.

**What is inside a `.kalk` file?**
A ZIP of open formats: the calculation text (`sheet.cc`), tables in CSV, pictures, layers and print settings. It can be unpacked and read without Kalketa.

**Does Kalketa work offline?**
Yes, all of it. Only the AI assistant with a cloud provider needs the internet.

**How do I print a calculation to PDF?**
**File → Export PDF…**. The print style, numbering of sections and equations, headers and the language of the print are in **File → Properties…**.

**Windows says "Windows protected your PC".**
The program is not signed with a publisher certificate yet. Click **More info → Run anyway**.

**Are the sample calculations in English?**
Yes, all of them are in Czech and in English; the program shows them in the language of its interface. Sources in Czech keep their original titles.

**Can I open a calculation from SMath Studio?**
Yes: **File → Import → SMath (.sm)…**. The results stored in the file are compared with Kalketa's, and what cannot be converted stays as text with its reason. See [Import from SMath](Import-from-SMath).

**How does it differ from Mathcad or Calcpad?**
Data (tables, pictures, sources) are part of the calculation, every number has a traceable origin, checks have a summary and utilization, the theory in Sources is verified by the core, and the calculation can be recalculated in Python. The AI assistant is optional and never changes the calculation by itself. Kalketa is free and open (MIT licence).

**I found a bug or have an idea.**
Write it in [Issues](https://github.com/janvanik123456789-del/kalketa/issues): what you did, what you expected and what happened; ideally with the `.kalk` calculation or its text.

[Česká verze](Časté-otázky)
