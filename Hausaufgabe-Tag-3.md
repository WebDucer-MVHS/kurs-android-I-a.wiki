Hausaufgabe zu Tag 3
--------------------

1. Vervollständigen des Content Providers um die Methoden
	- `update` und
	- `delete`

2. Beim Start der App bestimmen, ob ein Datensatz existier, das keine Endzeit hat
	- ID des offenen Datensatzes bestimmen
	- Startzeit des offenen Datensatzes ausgeben
	- Status der Buttons einstellen (aktiv/inaktiv)
	
3. Speichern der Endzeit, wenn auf `Beenden` geklickt wird

### Tipps

- Daten in der überschriebenen Methode `onStart()` auslesen / ausgeben

- Leeres Element kann mit `IFNULL(spaltenName,'') = ''` bestimmt werden

### Hilfreiche Links
- [Guide zu "ContentProvider" von Goolge](http://developer.android.com/guide/topics/providers/content-providers.html)