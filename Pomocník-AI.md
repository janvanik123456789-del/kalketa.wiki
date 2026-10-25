# Pomocník AI

Bez AI funguje v Kalketě všechno. AI je volitelný pomocník: vysvětlí, zkontroluje a navrhne změny, ale **výpočet sám nemění**. O každé změně rozhoduje člověk.

## Zapnutí

1. **Nástroje → Nastavení… → AI (volitelné)**.
2. Zvolte **Poskytovatele AI**:
   - **Claude (Anthropic)**: potřebuje API klíč (odkaz **Jak získat klíč** vede na stránku Anthropic). Klíč zůstává v tomto počítači, do souboru výpočtu se neukládá; lze ho zapamatovat šifrovaně.
   - **LM Studio**, **Ollama**, nebo **Jiný server** s rozhraním kompatibilním s OpenAI: model běžící ve vašem počítači nebo ve firmě, bez klíče a bez odesílání dat ven.
3. Vyberte model a klikněte na **Vyzkoušet připojení**.
4. **Nástroje → Zapnout AI**; okno rozhovoru otevře **Zobrazení → Rozhovor s AI**.

## Co umí

- **Ptát se na výpočet:** „Proč vychází průhyb tak velký?“, „Odkud je součinitel 0,85?“. Model vidí text listu, výsledky, posudky a Podklady.
- **Kontrola výpočtu:** najde chyby v jednotkách, zapomenuté součinitele, nesouhlas s normou v Podkladech. Výsledky ověřuje v Pythonu a porovná s listem.
- **Návrhy změn:** každý návrh je karta s rozdílem řádků a dopadem na výsledky; **Přijmout** nebo **Odmítnout**, případně přijmout do kopie listu.
- **Nový výpočet ze záměru:** **Nástroje → Nový výpočet ze záměru (AI)…**. Popíšete, co chcete spočítat; AI se doptá a sestaví návrh výpočtu, označený jako návrh, dokud ho nezkontrolujete. Vstupní data si nevymýšlí.
- **Podklady:** čtení výřezů z PDF, převod vzorců do zápisu Kalkety, popis obrázků.

Poznámky a rozhovory AI jsou ve vrstvě Poznámky AI a ukládají se s výpočtem. **Soubor → Uložit kopii bez rozhovorů s AI…** uloží výpočet bez nich, například pro předání zákazníkovi. Do souboru se zapíše, který model navrhl přijatou změnu a kdy.

## Soukromí

Data odcházejí jen tehdy, když se AI na něco zeptáte, a jen ke zvolenému poskytovateli. S místním modelem (LM Studio, Ollama) neopouští počítač nic.

[English version](AI-assistant)
