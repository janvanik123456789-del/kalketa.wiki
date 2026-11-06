# Časté otázky

**Proč se definice píše `:=` a ne `=`?**
`=` by nerozlišilo definici, výpis hodnoty a rovnici pro řešič. `a := 5 m` definuje, `a =` vypíše, `x^2 == 8` je rovnice. Stačí ale napsat `=` za nové jméno, program z něj `:=` udělá sám.

**Proč program hlásí, že `L` v `2 L` je jednotka?**
Za číslem je vždy jednotka, takže `2 L` jsou dva litry, i když máte proměnnou `L`. Pište `2·L`. Program na takové místo jednou upozorní.

**Můžu definovat stejné jméno dvakrát?**
Ne. Každá hodnota má mít jeden zdroj, aby šel původ každého čísla dohledat. Pro výpočet rozdělený na části (Pos. 1 stropní deska, Pos. 2 průvlak…) jsou pozice: nadpis `## Průvlak {pos}` a jména pak platí jen v pozici; hodnota jiné pozice se čte jako `Pos1.A`.

**Co je v souboru `.kalk`?**
ZIP s otevřenými formáty: text výpočtu (`sheet.cc`), tabulky v CSV, obrázky, vrstvy a nastavení tisku. Dá se rozbalit a přečíst i bez Kalkety.

**Funguje Kalketa bez internetu?**
Ano, celá. Internet potřebuje jen pomocník AI s poskytovatelem v cloudu.

**Jak vytisknout výpočet do PDF?**
**Soubor → Export do PDF…**. Styl tisku, číslování oddílů a rovnic, záhlaví a jazyk tisku jsou v **Soubor → Vlastnosti výpočtu…**.

**Windows hlásí „Systém Windows ochránil váš počítač“.**
Program zatím není podepsaný certifikátem vydavatele. Klikněte na **Další informace → Přesto spustit**.

**Jsou vzorové výpočty i anglicky?**
Ano, všechny jsou česky i anglicky; program je ukáže v jazyce svého rozhraní. České zdroje si ponechávají původní názvy.

**Můžu otevřít výpočet ze SMath Studia?**
Ano: **Soubor → Import → SMath (.sm)…**. Výsledky uložené v souboru se porovnají s výsledky Kalkety a co převést nejde, zůstane jako text s důvodem. Viz [Import ze SMathu](Import-ze-SMathu).

**Jak se liší od Mathcadu nebo Calcpadu?**
Data (tabulky, obrázky, zdroje) jsou součástí výpočtu, každé číslo má dohledatelný původ, posudky mají souhrn a využití, teorie v Podkladech se ověřuje jádrem a výpočet lze přepočítat v Pythonu. Pomocník AI je volitelný a výpočet sám nemění. Kalketa je zdarma a otevřená (licence MIT).

**Našel jsem chybu nebo mám nápad.**
Napište ho do [Issues](https://github.com/janvanik123456789-del/kalketa/issues): co jste dělali, co jste čekali a co se stalo; nejlépe s výpočtem `.kalk` nebo jeho textem.

[English version](FAQ)
