Android-Projekt Ordnerstruktur
------------------------------
### `src`
Java-Quellcode der App (Activities, Business-Logik, usw.)

### `gen`
Automatisch generierte Klassen von Android (unter anderem die Ressource-Klasse, die alle abgelegen Ressourcen aus dem Ordner `res` verwaltet)

### `bin`
Kompilierte Daten der App (`.apk`, `.dex`, usw)

### `assets`
Unverwaltete Ressourcen der App (Musik, eigene Bilder usw. - Ordnerstruktur ist dem Benutzer überlassen)

### `libs`
Externe Bibliotheken (`JAR`Dateien, die in der App verwendet werden, z.B. Kompabilitätsbibliothek)

### `res`
Von Android verwaltete Ressourcen (Layouts, Bilder, Menüs, Werte, usw. - Ordnerstruktur ist vorgegeben).

#### `drawable-xxx`
Ordner mit Bildern in angepasster Auflösung für unterschiedliche Pixeldichten (`mdli`, `hdpi`, `xhdpi`, `xxhdpi` und `xxxhdpi`).

#### `layout`
XML-Dateien der Layouts (Activities, Fragmente, Views usw.)

#### `menu`
XML-Dateien für Definition von Menüs / Action bars und Kontextmenüs.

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