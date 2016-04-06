Oberflächenelemete
------------------

Android trennt das Layout komplett von der Oberfläche, in dem das Layout in XML definiert wird und die App-Logik in einer Java-Klasse beschrieben wird.

Die Oberfläche unter Android besteht aus mehreren Schichten.

- Activity
	- (Fragments) – optional
		- ViewGroup – können verschachtelt werden
			- (ViewGroup) - optional
			- View

### Activity
Eine Activity unter Android ist ein Bildschirminhalt / Seite. Jede Java-Klasse, die mit einen Layout verbunden wird, leitet sich von Activity-Basisklasse ab. Diese stellt Basisfunktionalitäten einer Android App zur Verfügung (wie Lebenszyklus, Menüverwaltung usw.)

### Fragments
Fragmente wurden mit Android 3 (Version für Tablets) eingeführt. Diese beschreiben einen Teil der Activity, der komplett eigenständig arbeitet (eigenes Layout, eigene Logik, eigene Java-Klasse) und somit auch mehrfach wiederverwendet werden kann, auch innerhalb von unterschiedlichen Activities. Das beliebteste Beispiel ist Master-Detail-Ansicht. Dabei stellt ein Fragment die Liste dar und der zweite die Details zu dem gerade ausgewählten Abschnitt. Bei einen Smartphone werden beide Fragments in jeweils eigenen Activity platziert. Bei einen Tablet dagegen in einer einzigen Activity nebeneinander.

### ViewGroup
Alle UI-Elemente leiten sich von der Basisklasse View ab. Unter Android gibt es zwei Ausprägungen der Views.

1. ViewGroups
2. Views

ViewGroups stellen dabei einen Container dar, der weitere Views enthalten kann (sowohl einfache Views als auch ViewGroups) und dient der Positionierung der einfachen Views. Folgende ViewGroups sind geläufig (Lise nicht vollständig):

- `LinearLayout`: Ordnet die enthaltenen Views neben- oder untereinander an.
- `RelativeLayout`: Ordnet die enthaltenen Viws relativ zueinander und sich selbst (Elternelement) an.
- `TableLayout`: Ordnet die enthaltenen Views Zeilenweise an.
- `GridLayout`: Ordnen die enthaltenen Views in einer Matrix an.

### View
Views sind die sichtbaren Elemente einer Oberfläche. Folgende sind die wichtigsten:

- `ViewText`: nicht editierbarer Text
- `EditText`: Eingabefeld, dem unterschiedliche Eingabefilter (wie für E-Mail-Adresse, Internetadresse, Telefonnummer, Zahlen usw.) vorgegeben werden können.
- `Spinner`: Auswahlbox, die die Liste entweder aus einer Auflistung oder aus der Datenbank beziehen kann
- `ListView`: Scrollbare Liste, die die Liste entweder aus einer Auflistung oder aus der Datenbank beziehen kann
- `Button`: Aktionknopf
- `RadioButton`: Einfach-Auswahl
- `CheckBox`: Mehrfachauswahl
- usw.

### Links
- [vogella.de: Android Development Tutorial (englisch)](http://www.vogella.de/articles/Android/article.html)
- [Anroid-Tutorial zu Views (englisch)](http://developer.android.com/resources/tutorials/views/index.html)