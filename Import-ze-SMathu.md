# Import ze SMathu

**Soubor → Import → SMath (.sm)…** převede list programu SMath Studio na nový list Kalkety. Je to koncept: původní soubor zůstane beze změny a uloží se do nového listu jako příloha, aby šel převod později zkontrolovat. Nový list je neuložený, dokud ho neuložíte.

Z příkazové řádky: `node packages/cli/dist/main.js import list.sm --out list.kalk`.

## Co se převede

- vzorce, jednotky i s jednotkou výsledku, texty v jazyce programu (česky nebo anglicky, jinak první, který list má);
- funkce listu, `if`, součty, integrály, derivace i vyšších řádů, matice a indexy;
- matice s textem (názvy vedle čísel) se stane tabulkou listu, přiřazení přes rozsah (`result[k, 2] := …`) řadou;
- smyčka, která jen plní vektor podle indexu, se stane vektorem;
- obrázky a grafy křivek v pohledu, jaký mají ve SMathu;
- funkce, která čte jméno definované níž, se přesune pod něj, jak SMath čte stránku.

Jména se znakem, který Kalketa ve jméně mít nemůže, se přejmenují (`ripple_%` → `ripple_pct`) a zpráva to uvede.

## Zpráva a porovnání se SMathem

Soubor SMathu obsahuje výsledky, které SMath ukázal. Po importu zpráva ukáže, kolik z nich souhlasí s tím, co spočítá Kalketa, na uložené číslice, a vypíše každý, který se liší. Pod tím je, co zůstalo jako text a proč.

## Co zůstane textem

Kalketa záměrně nemá smyčky ani přepisování proměnných: každá hodnota má jeden původ. Skutečný program ze SMathu (`while`, `for` s proměnným krokem) proto zůstane v listu jako text s důvodem.

To, co takový program přiřadil, se nečte s hodnotou před programem. Když SMath výsledek ukazuje, převezme se jako označené zadání, `GCD := 55 ' hodnota ze SMathu, nepřepočítává se, neověřeno`, takže zbytek listu počítá dál a porovná se. Neověřeno je proto, že soubor mohl být uložen bez přepočtu.

Textem s důvodem zůstanou také jednotky, které se od Kalkety liší tak, že by se změnilo číslo, rozdíl ve stupních (`ΔT := 5 °C` je ve SMathu teplota 278,15 K, tady rozdíl), funkce doplňků jako Maxima a grafy kreslené skriptem.

[English version](Import-from-SMath)
