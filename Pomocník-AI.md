# Pomocník AI

Bez AI funguje v Kalketě všechno. AI je volitelný pomocník: vysvětlí, zkontroluje a navrhne změny, ale **výpočet sám nemění**. O každé změně rozhoduje člověk.

AI se dá připojit dvěma způsoby:

- **Rozhovor v Kalketě** (tato stránka): Kalketa se ptá zvoleného modelu sama, v bočním panelu AI.
- **[AI zvenku (MCP)](AI-zvenku-MCP)**: vaše AI aplikace (Claude Code, Claude Desktop, Strata, Cursor…) se připojí ke Kalketě a pracuje s otevřeným listem, na vaše předplatné, bez API klíče.

## Zapnutí rozhovoru

1. **Nástroje → Nastavení… → AI (volitelné)**.
2. Zvolte **Poskytovatele AI**:
   - **Claude (Anthropic)**: potřebuje API klíč (odkaz **Jak získat klíč** vede na stránku Anthropic). Klíč zůstává v tomto počítači, do souboru výpočtu se neukládá; lze ho zapamatovat šifrovaně.
   - **LM Studio**, **Ollama**, nebo **Jiný server** s rozhraním kompatibilním s OpenAI: model běžící ve vašem počítači nebo ve firmě. Vlastní server může chtít API klíč; zadá se stejně jako u Clauda.
3. Vyberte model a klikněte na **Vyzkoušet připojení**. Kalketa zjistí i **kontext modelu** (kolik tokenů pojme), když ho server hlásí; jinak ho vyplňte sami (např. 262144 pro model s kontextem 256K).
4. **Nástroje → Zapnout AI**; okno rozhovoru otevře **Zobrazení → Rozhovor s AI**.

## Co umí

- **Ptát se na výpočet:** „Proč vychází průhyb tak velký?“, „Odkud je součinitel 0,85?“. Model vidí text listu, výsledky, posudky, Podklady i Pomocné výpočty.
- **Návrhy změn:** každý návrh je karta s rozdílem řádků a dopadem na výsledky; **Přijmout** nebo **Odmítnout**, případně přijmout do kopie listu. Číslo řádku, za který se návrh vloží, lze před přijetím změnit. Kalketa navržený list hned přepočítá a chyby vrátí modelu, který návrh opraví sám; opravený návrh nahradí původní, takže se nic nevloží dvakrát. Po přijetí jednoho návrhu se ostatní posunou se svými řádky.
- **Ověření v Pythonu:** model ověří výsledek jinou cestou (simulací, energetickou bilancí) ve vestavěném Pythonu bez přístupu k souborům a síti. Kalketa výsledky postaví vedle hodnot listu; skript, který souhlasí, se dá uložit do vrstvy **Ověření v Pythonu** s číslem a názvem.
- **Knihovna vzorců a vzory:** model má seznam [knihovny vzorců](Knihovna-vzorců) a [vzorových výpočtů](Vzorové-výpočty) a vyžádá si obsah, jen když se hodí.
- **Nový výpočet ze záměru:** **Nástroje → Nový výpočet ze záměru (AI)…**. Popíšete, co chcete spočítat; AI se doptá a sestaví návrh výpočtu, označený jako návrh, dokud ho nezkontrolujete. Vstupní data si nevymýšlí.
- **Podklady:** čtení výřezů z PDF, převod vzorců do zápisu Kalkety, popis obrázků.

Řádky, které přišly od AI a nikdo je neprověřil, mají u čísla značku **AI**; zmizí po **Označit jako prověřené**. Dokud takové řádky v listu jsou, Kalketa se před tiskem zeptá a v tisku je označí.

## AI z obyčejného chatu

Bez připojení v Kalketě jde použít i ChatGPT, Claude.ai nebo Gemini v prohlížeči:

- Do chatu přiložte soubor [`llms.txt`](https://raw.githubusercontent.com/janvanik123456789-del/kalketa/main/llms.txt): je to návod jazyka Kalkety pro AI, i s kontrolním seznamem.
- **Soubor → Exportovat pro AI…** uloží výpočet i se zadáním, hláškami a pravidly jazyka do jednoho souboru a otevře malé okno, ze kterého ho stačí přetáhnout myší do chatu.
- Odpověď vložte do Kalkety přes **Ctrl+V**: výpočet jako řádky (se stejným nadpisem se nabídne nahrazení celého výpočtu), tabulku do datové vrstvy nebo do buňky tabulky, skript v Pythonu do vrstvy Ověření v Pythonu.

## Dlouhý rozhovor a místní model

- **Okno rozhovoru:** když rozhovor přeroste asi 60 % kontextu modelu, Kalketa starší část jednou shrne a dál posílá shrnutí a nové zprávy. Proužek v hlavičce panelu ukazuje, jak je okno plné.
- **Nezměněný list se neposílá znovu,** takže rozhovor neroste s každou otázkou o celý list a server čte jen to, co přibylo.
- **Indikátor běhu:** tečka v hlavičce a řádek pod odpovědí říkají, co model dělá (čte zadání, přemýšlí, píše) a jak dlouho; když dlouho nic nepošle, zoranžoví.

## Soukromí

Data odcházejí jen tehdy, když se AI na něco zeptáte, a jen ke zvolenému poskytovateli. S místním modelem neopouští počítač nic. Poznámky a rozhovory AI jsou ve vrstvě Poznámky AI a ukládají se s výpočtem; **Soubor → Uložit kopii bez rozhovorů s AI…** uloží výpočet bez nich, například pro předání zákazníkovi. Do souboru se zapíše, který model navrhl přijatou změnu a kdy.

[English version](AI-assistant)
