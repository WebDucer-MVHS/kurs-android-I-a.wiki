Hausaufgabe zu Tag 1
--------------------

1. Implementierung der Funktion für den `Stop`-Button

2. Erstellen Sie ein neues Design, das für das Querformat besser geeignet ist.

	a. Umsetzung mit `LinearLayout`

	b. Wer es sich zutraut, kann das Querformat-Layout mit `RelativeLayout` realisieren

3. Deaktivieren / Aktivieren der Button, abhängig vom aktuellen Zustand.

### Beispiel
![Beispiellayout](quer_layout.png)

### Tipps

- Text aus den Ressourcen kann mit der Funktion `getRessurce().getString(R.string.string_name)` abgerufen werden

- `GroupViews` können verschachtelt werden (ein `LinearLayout` kann ein weiteres `LinearLayout` enthalten)

- Für Querformat den Ressource-Spezifizierer `Orientation` mit dem Wert `Landscape` nutzen

### Hilfreiche Links
- [Guide zu "Layouts" von Goolge](http://developer.android.com/guide/topics/ui/declaring-layout.html)