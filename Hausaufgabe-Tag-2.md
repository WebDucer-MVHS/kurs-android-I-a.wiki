Hausaufgabe zu Tag 2
--------------------

1. Erstellen Sie ein neues Design für die Editier-Activity (Hoch- und Quer-Format) mit den Zusatzfeldern `Pause` und `Kommentar`

	a. Umsetzung mit `LinearLayout`

	b. Wer es sich zutraut, kann das Querformat-Layout mit `RelativeLayout` und `GridLayou` realisieren
	
	c. Benutzerfreundlichkeit des Designs erhöhen

2. **Ressourcen für die Übersetzung bitte nicht vergessen (Deutsch UND Englisch)!**
3. Vervollständigen des Content Providers um die Methoden
	- `update`,
	- `delete` und
	- `query`

### Beispiel
![Beispiellayout](ha2_01.png)

![Beispiellayout](ha2_02.png)

### Tipps

- `GroupViews` können verschachtelt werden (ein `LinearLayout` kann ein weiteres `LinearLayout` enthalten)

- Für Querformat den Ressource-Spezifizierer `Orientation` mit dem Wert `Landscape` nutzen

- Drehen des Emulators kann mit `Strg` + `F11` erreicht werden


### Hilfreiche Links
- [Guide zu "Layouts" von Goolge](http://developer.android.com/guide/topics/ui/declaring-layout.html)
- [Guide zu "ContentProvider" von Goolge](http://developer.android.com/guide/topics/providers/content-providers.html)