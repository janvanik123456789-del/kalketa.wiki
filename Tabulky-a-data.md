# Tabulky a data

Tabulky jsou součástí výpočtu, ne programu: uloží se do souboru `.kalk` a výpočet je tak úplný i u kolegy, který tabulku nemá.

## Tabulka přímo v listu

Pro naměřené hodnoty a krátké přehledy. **Vložit → Tabulka v listu**, nebo zápisem:

```text
table Mereni:
    | t [s] | T [°C] {0.0} | poznamka |
    | 0     | 20.1         | start    |
    | 10    | 25.3         |          |
```

- První řádek je záhlaví: jméno sloupce, jednotka v `[ ]`, formát čísel v `{ }`.
- Klik na tabulku ji otevře jako mřížku buněk (Enter dolů, Tab doprava).
- Ve výpočtu: `Mereni.T` je řada v °C, `Mereni.t[2]` jedna hodnota.
- **Počítaný sloupec** má vzorec v záhlaví a **součty** buňku `Σ`:

```text
γ_G := 1.35
table Stale:
    | polozka | h [mm] | ρ [kN/m³] | g_k [kN/m²] = h·ρ | g_d [kN/m²] = g_k·γ_G |
    | dlažba  | 10     | 22        |                   |                       |
    | beton   | 150    | 25        |                   |                       |
    | Celkem  |        |           | Σ                 | Σ                     |
```

- `{across}` za hlavičkou vytiskne tabulku na šířku (hodnoty vedle sebe), `{variants}` z ní udělá tabulku variant (viz [Jazyk výpočtu](Jazyk-vypoctu#varianty-výpočtu)).

## Katalogové tabulky (vrstva Databáze)

Pro profily, materiály a další katalogy. **Vložit → Import tabulky (CSV, Excel)…** načte CSV nebo `.xlsx`:

- jednotky se čtou ze záhlaví (`Wy [cm³]`, `h (mm)`, i `cm3`); neznámá jednotka se ohlásí, nehádá se;
- obrázek vložený v Excelu nad řádkem se stane obrázkem toho záznamu (např. průřez profilu);
- k tabulce lze uvést zdroj (katalog, norma); tiskne se u každé vybrané hodnoty.

Tabulky listu jsou v panelu **Tabulky** a v celookenním editoru tabulek (**Zobrazení → Editor tabulek (celé okno)**).

## Práce s tabulkou ve výpočtu

```text
profil := pick(Profily_IPE, "IPE 200")          ' řádek podle klíče; v editoru výběr ze seznamu s obrázkem
W := profil.W_y                                 ' hodnota sloupce s jednotkou
nejlehci := find_min(Profily_IPE, by: G, where: M_Ed/r.W_y ≤ f_y)
vhodne := filter(Profily_IPE, where: r.A < 30 cm²)
χ := interpolate(Krivka, λ: 0.4).χ              ' lineární interpolace mezi řádky
```

Uvnitř `where` je `r` zkoušený řádek. V tisku je u vybraného řádku tabulka a zdroj, takže kontrolor vidí, odkud hodnota je.

## Naměřené body

**Vložit → Proložit křivku…** proloží body tabulky přímkou, polynomem, exponenciálou nebo mocninou (`fit`), s rovnicí a koeficientem determinace; `steps: true` vypíše postup metody nejmenších čtverců. Zkratky jako v MATLABu: `polyfit`, `polyval`, `interp1`, `spline`, `pchip`.

[English version](Tables-and-data)
