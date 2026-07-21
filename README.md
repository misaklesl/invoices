# Vytěžování faktur → Helios

Jednostránková webová pomůcka pro účetní/fakturanty, která zrychluje ruční
přeťukávání přijatých faktur do Helios ERP.

## Co dělá

- **Vytěžení** – po vložení textu faktury (z PDF, e-mailu nebo OCR) rozpozná
  dodavatele, IČO (s kontrolou kontrolního součtu), DIČ, variabilní symbol,
  číslo faktury, datum vystavení / DUZP / splatnosti, základ daně, sazbu a
  výši DPH, celkovou částku a formu úhrady.
- **Kontrola** – u každého pole je vidět, jestli bylo rozpoznáno automaticky,
  nebo je potřeba ho doplnit ručně; před přidáním do dávky lze vše opravit.
- **Dávkové zpracování** – rozpoznané faktury se sbírají do editovatelné
  tabulky; řádky s chybějícím povinným polem, neplatným IČO nebo duplicitním
  VS jsou označené.
- **Export pro Helios** – tlačítko vyexportuje CSV se sloupci odpovídajícími
  standardnímu importu faktur přijatých (`Cislo_dokladu`, `Dodavatel`, `ICO`,
  `DIC`, `Variabilni_symbol`, `Datum_vystaveni`, `Datum_zdanitelneho_plneni`,
  `Datum_splatnosti`, `Zaklad_DPH`, `Sazba_DPH`, `DPH`, `Celkem_s_DPH`,
  `Mena`, `Forma_uhrady`, `Stredisko`, `Poznamka`).

## Spuštění

Otevři `index.html` v prohlížeči. Aplikace běží celá na straně klienta
(žádný backend, žádné externí volání), dávka faktur se ukládá do
`localStorage` prohlížeče.

## Poznámka

Vytěžení textu je založené na rozpoznávání typických vzorů v české faktuře
(regulární výrazy), ne na skutečném čtení PDF/obrázků. Pro reálné nasazení
by šlo doplnit např. extrakci textu z PDF přes `pdf.js` nebo napojení na
OCR službu.
