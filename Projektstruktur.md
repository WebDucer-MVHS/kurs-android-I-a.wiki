## Android-Projekt Ordnerstruktur

### `src`
Java-Quellcode der App (Activities, Business-Logik, usw.)

### `assets`
Unverwaltete Ressourcen der App (Musik, eigene Bilder usw. - Ordnerstruktur ist dem Benutzer überlassen)

### `libs`
Externe Bibliotheken (`JAR`Dateien, die in der App verwendet werden, z.B. Kompabilitätsbibliothek)

### `res`
Von Android verwaltete Ressourcen (Layouts, Bilder, Menüs, Werte, usw. - Ordnerstruktur ist vorgegeben).

#### `drawable-xxx`
Ordner mit Bildern in angepasster Auflösung für unterschiedliche Pixeldichten (`mdli`, `hdpi`, `xhdpi`, `xxhdpi` und `xxxhdpi`).

### `mipmap-xxx`
Ordner für das App-Icon im Launcher. Da das Icon in der App-Ansicht größer ist, als die normalen Menü-Icons, werden diese in einen eigenen Ordner verwaltet.

#### `layout`
XML-Dateien der Layouts (Activities, Fragmente, Views usw.)

#### `menu`
XML-Dateien für Definition von Menüs / Action Bars und Kontextmenüs.

#### `values-xxx`
XML-Dateien mit Wertedaten. Dazu gehören:

- Strings (übersetzbare Texte)
- StringArray (Text-Auflistungen)
- Color (Farben)
- Dimension (Dimensionen, Größen, wie z.B. Textgröße usw.)
- IntegerArray (Integer-Auflistungen)

#### `xml`
Weitere XML-Dateien, wie App-Einstellungen oder Widgets.

### `AndroidManifest.xml`
Datei für die Beschreibung der App. Diese enthält unter anderem Angaben, welche

- Activities
- Services
- BroadCast Receiver
- Widgets
- Permissions (App Berechtigungen)
- Content Provider (Externe API für Datenzugriff)
- usw.

von der App bereitgestellt werden, und somit von Android angesteuert werden können.