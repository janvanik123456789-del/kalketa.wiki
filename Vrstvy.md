# Vrstvy listu

Výpočet je rozdělený do vrstev. Záložky vrstev jsou pod listem, přehled je v panelu **Vrstvy**. Novou vrstvu přidá **Vložit → Pomocný výpočet / Datová vrstva / Podklady**.

| Vrstva | K čemu je |
|---|---|
| **List (tisk)** | vlastní výpočet, tiskne se |
| **Pomocný výpočet** | výpočet, jehož výsledky list používá, ale netiskne (nebo tiskne jako přílohu); v tisku je u převzaté hodnoty odkaz, odkud je |
| **Databáze** | katalogové tabulky (viz [Tabulky a data](Tabulky-a-data)) |
| **Podklady** | teorie, požadavky, citace, výřezy z PDF, obrázky; poznámky jako v textovém editoru |
| **Ověření v Pythonu** | nezávislý přepočet výpočtu v Pythonu, porovnaný s listem hodnotu po hodnotě |
| **Poznámky AI** | poznámky a návrhy pomocníka AI; píše je jen AI, člověk je čte a rozhoduje (viz [Pomocník AI](Pomocník-AI)) |

Vrstvu lze skrýt, zamknout proti náhodné změně a vytisknout jako přílohu.

## Podklady: teorie, kterou jádro ověřuje

V Podkladech se píše jako ve Wordu (nadpisy, tučně, odrážky, obrázky). Vzorce v bloku `kalk` jádro Kalkety přepočítá a označí, jestli platí:

````text
```kalk
relation Q == m·c·(t_2 - t_1)
c := 4180 J/(kg·K)
check "měrná tepelná kapacita vody": c > 4000 J/(kg·K)
```
````

Odvození (`derive a == b`) se kontroluje krok po kroku. Z PDF skript se dá vložit výřez stránky (**Výřez z PDF**), text vyčistit a vzorec z výřezu převést do zápisu Kalkety. Podklady lze uložit jako knihovnu teorie a použít v dalších výpočtech.

## Ověření v Pythonu

Blok `python` přepočítá úlohu jinou cestou a výsledky ohlásí funkcí `result`:

````text
```python
from math import pi
q, L = 12.0, 5.0            # kN/m, m
result("M", q * L**2 / 8, "kN·m")
```
````

Tlačítko **Spustit v Pythonu** skript spustí a tabulka postaví každý výsledek vedle hodnoty listu s rozdílem a ✓/✗. Výchozí je **vestavěný Python** (běží uvnitř programu, bez přístupu k souborům a síti, s NumPy). V **Nástroje → Nastavení → Ověřovací Python** lze zvolit Python nainstalovaný v počítači (se SciPy apod.); program se pak před každým spuštěním zeptá.

Vzorové výpočty mají kontrolu v Pythonu v samostatné vrstvě Ověření v Pythonu. Kontrolu, kterou napsala AI a která s listem souhlasí, uloží tlačítko pod ní do téže vrstvy, s číslem a názvem podle toho, co ověřuje.

## Plátno

**Vložit → Plátno…** otevře kreslicí plochu pro vlastní náčrty: čáry, kóty, šipky, podpory a zatížení, text se vzorci. Na plátně lze zobrazit i živé hodnoty z výpočtu. Plátno se do listu vloží jako obrázek a upravuje se dvojklikem.

Kótu lze svázat se jménem z listu (řídicí kóta): když se změní `L`, kresba se překreslí v měřítku. **Vložit → Schéma nosníku** a **Vložit → Průřez I v měřítku** vloží hotovou kresbu s takovou kótou.

## Dvě stránky vedle sebe

List se ukazuje jako stránky tisku, výchozí jsou dvě vedle sebe. **Zobrazení → Druhá stránka** vybere, co ukáže pravá: pokračování listu, nebo jinou vrstvu, třeba Podklady s teorií vedle výpočtu.

[English version](Layers)
