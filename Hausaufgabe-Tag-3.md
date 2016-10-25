Hausaufgabe zu Tag 3
--------------------

1. Erstellen eines Layouts für die Darstellung einer Zeile in der Auflistung

2. Auflistung-Layout so anpassen, dass beim Scrollen der Liste oben immer die Spaltenüberschriften angezeigt werden.

	![Beispieldesign](listview.png)

3. Implementierung der `Home` Funktion für die Bearbeitung-Activity

4. Beim Start der App bestimmen, ob ein Datensatz existier, das keine Endzeit hat
	- ID des offenen Datensatzes bestimmen
	- Startzeit des offenen Datensatzes ausgeben
	- Status der Buttons einstellen (aktiv/inaktiv)
	
5. Speichern der Endzeit, wenn auf `Beenden` geklickt wird

### Tipps

- Daten in der überschriebenen Methode `onStart()` auslesen / ausgeben

- Leeres Element kann mit `IFNULL(spaltenName,'') = ''` bestimmt werden

### Hilfreiche Links
- [Android Guide: Menus](http://developer.android.com/guide/topics/ui/menus.html)
- [Trutorial von Lars Vodel: OptionMenu and ActionBar](http://www.vogella.com/articles/Android/article.html#menu)
- [Android Guide: List View](http://developer.android.com/guide/topics/ui/layout/listview.html)
- [Tutorial von Lars Vogel: Android ListView and ListActivity - Tutorial
](http://www.vogella.com/articles/AndroidListView/article.html)