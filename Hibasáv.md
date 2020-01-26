A kiszámított középérték köré különböző hibasávokat állapíthatunk meg, amelyeket a diagramjainkon is feltüntethetünk.

## Hibasáv típusok

* [[Szórás]]
  * Ha a szórást hibasávként egy diagramra szeretnénk felhelyezni, akkor a kiszámított szórás értéket nem kell kettővel elosztani, ha az átlagtól felfelé és lefelé is jelezni szeretnénk a szórást.
  * A konfidencia intervallum és a standard hiba függ az elemszámtól, míg a szórás nem.
* [Átlag standard hibája](http://en.wikipedia.org/wiki/Standard_error_(statistics)) ([lásd még McDonald fejezetét](http://udel.edu/~mcdonald/statstderr.html))
  * Ez a mutató egyszerűen a minta szórása elosztva az elemszám négyzetgyökével
* [Konfidencia intervallum](http://en.wikipedia.org/wiki/Confidence_interval)
  * A konfidencia intervallum kiszámitása [Excellel](http://office.microsoft.com/en-us/excel/HP052090211033.aspx)
  * A konfidencia intervallum jobban értelmezhető, mint a standard hiba: a konfidencia intervallum az esetek 95%-ban tartalmazza az elméleti átlagot
  * A standard hiba és a konfidencia intervallum összevetésére jó forrás John H. McDonald ingyenesen elérhető kitűnő könyvének [konfidencia határ fejezete](http://udel.edu/~mcdonald/statconf.html)
  * A standard hibához képest ez tartalmaz egyfajta korrekciót. Ezt a korrekciót többféleképp ki lehet számolni ([lásd Dana Lee Ling jegyzetét](http://www.comfsm.fm/~dleeling/statistics/notes009.html))
    * [McDonald leírása t-eloszlással korrigál](http://udel.edu/~mcdonald/statconf.html)
    * [Az Excel és a Calc normál eloszlással korrigál](http://support.microsoft.com/kb/828124)
  * Nem normál eloszlású változókra más eljárást kell használni
  * Nominális változókra [lásd ismét McDonald leírását](http://udel.edu/~mcdonald/statconf.html)

## Hibasáv felhelyezése táblázatkezelővel

Sokaknak problémát megtalálni, hogy táblázatkezelők esetében hogyan tudjuk a hibasávot felhelyezni. Íme két programhoz a leírás.

### Excel 2003
* Dupla kattintás a diagramon a diagram szerkesztéséhez
* Dupla kattintás arra az adatsorra, amelyre a hibasávot fel szeretnénk helyezni
  * Fontos, hogy ha két szimpla kattintást végzünk (a két kattintás közt túl hosszú a szünet), akkor nem a teljes adatsort fogjuk kijelölni
* A megjelenő párbeszéd ablakon válasszuk ki az Y hibasávok fület
* A fülön belül a hiba mértékénél válasszuk ki Beállítást, majd válasszuk ki a szóródási értéket tartalmazó cellatartományt

### Calc 3.0
* Dupla kattintás a diagramon a diagram szerkesztéséhez
* Jobb gombbal kattintás az adatsorra, és a menüből az Y hibasávok beszúrása pontot válasszuk ki
* Az Y hibasávok fülön válasszuk ki a Cellatartományt, majd a paramétereknél válasszuk ki a szóródási értéket tartalmazó cellatartományt


----
Az oldalt összeállította: Krajcsi Attila
