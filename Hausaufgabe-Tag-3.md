Hausaufgabe zu Tag 3
--------------------

1. Vervollständigen des Content Providers um die Methoden

	a. `update` und

	b. `query`

2. Beim Start der App bestimmen, ob ein Datensatz existier, das keine Endzeit hat

	a. ID des offenen Datensatzes bestimmen
	
	b. Startzeit des offenen Datensatzes ausgeben
	
	c. Status des Buttons einstellen
	
2. Speichern der Endzeit, wenn auf `Beenden` geklickt wird

### Tipps

- Daten in der überschriebenen Methode `onStart()` auslesen / ausgeben

- Leeres Element kann mit `IFNULL(spaltenName,'') = ''` bestimmt werden

### Hilfreiche Links
- [Guide zu "ContentProvider" von Goolge](http://developer.android.com/guide/topics/providers/content-providers.html)