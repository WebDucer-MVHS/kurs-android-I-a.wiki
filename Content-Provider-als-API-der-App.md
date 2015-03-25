Content Provider ist ein sehr oft in Android benutztes Mechanismus, um den Datenaustausch zwischen unterschiedlichen Apps zu ermöglichen. Google selbst mit eigenen Apps und Android Standard-Apps (Calendar, Contacs, Galery usw.) bieten eigene Inhalte / Daten über Content Provider an.

Zu den Content Providern gehören oft auch die Contracts. Diese statischen Klassen entsprechen im Grunde einer Beschreibung der eigenen App API für externe Entwickler. So finden sich unter Android folgende oft benutzte Contracts:

- CalendarContract

- ContactsContract

Content Provider werden immer über eine eindeutige URI angesprochen, die auch als Authority bezeichnet wird. diese URI ist innerhalb des Android Betriebssystems eindeutig (z.B.: `content://de.mvhs.android.zeiterfassung.provider`). Die einzelnen Ordner / Tabellen werden an diese URI angehängt und ermöglichen damit eine eindeutige Identifizierung der betroffenen Tabelle / Daten (z.B.: `content://de.mvhs.android.zeiterfassung.provider/zeit`). Die einzelnen Elemente der Daten werden dabei über dessen ID angesprochen (z.B.: `content://de.mvhs.android.zeiterfassung.provider/zeit/5`).


Eigene Content Provider leiten sich von der Android Klasse `ContentProvider` ab und implementieren (ausimplementiert oder mit `NotImplementedException`) insgesamt vier Methoden:

- `insert`, liefert als Ergebnis die URI zum neuen Element

- `delete`, liefert die Anzahl der gelöschten Elemente

- `update`, liefert die Anzahl der aktualisierten Elemente

- `quert`, liefert einen Zeiger auf die Ergebnismenge der Abfrage


### Vorteile eines ContentProviders auf einen Blick

- Zugriff auf den ContentProvider können über Berechtigungen (Permissions) eingegrenzt werden

	- Für den gesamten Content Provider
	
	- Für einen bestimmten Ordner (Tabelle) des Content Providers
	
	- Einen Bereich des Content Providers
	
- Hintergrundoperationen mit Datenbank können durch Content Provider sehr einfach mit Loader-Klassen implementiert werden

- Content Provider bieten die Möglichkeit die eigenen Daten zu teilen (z.B. um eigene App zu modularisieren -> Widgets usw.)

- SQL ähnliche Syntax der Abfragen gegen den Content Provider

- Nicht alle Methoden müssen nach außen implementiert sein (z.B. für nur lesenden Zugriff die Methoden für `insert`, `delete`, und `update` nicht implementieren).

### Links

- [Android Developers: Content Providers (Guide)](http://developer.android.com/guide/topics/providers/content-providers.html)

- [Android Developers: Content Providers (API Reference)](http://developer.android.com/reference/android/content/ContentProvider.html)

- [Vogella: ContentProvider and sharing data](http://www.vogella.com/articles/AndroidSQLite/article.html#contentprovider)

- [Vogella: Activities, Loader and ContentProvider](http://www.vogella.com/articles/AndroidSQLite/article.html#loader)