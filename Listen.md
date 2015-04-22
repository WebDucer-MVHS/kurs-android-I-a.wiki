Anlegen einer neuen Activity
----------------------------

1. Anlegen einer Klasse, die von einer der Activity-Klassen erbt (Activity, ListActivity …). Die Klasse nach eigenen Vorstellungen ausprogrammieren.
	
	```java
	public class RecordListActivity extends ListActivity { … }
	```
	
2. Anlegen einer Layout-Datei für diese Activity (im Verzeichnis `res/layout`).

	```xml
	<?xml version="1.0" encoding="utf-8"?>
	<LinearLayout
		xmlns:android="http://schemas.android.com/apk/res/android"
		android:orientation="vertical"
		android:layout_width="fill_parent"
		android:layout_height="fill_parent">
		<ListView
			android:id="@android:id/list"
			android:layout_height="fill_parent"
			android:layout_width="fill_parent">
		</ListView>
	</LinearLayout>
	```

3. Bekanntmachung der Activity für die App in der Android-Manifest-Datei.

	```xml
	<activity android:name=".RecordListActivity" android:label="@string/record_list"/>
	```

4. Definition einer Aufrufstelle (Button, Option- oder Kontext-Menü).

	```java
	final Intent listRecordActivity = new Intent(this, RecordListActivity.class);
	this.startActivity(listRecordActivity);
	```

### Listen-Ansicht

Für eine Listenansicht erbt die Activity-Klasse statt von der `Activity`, von der `ListActivity`. Diese bietet zusätzliche Funktionalität, um mit Listen umzugehen. In der Layout-Datei muss dabei eine Liste mit der ID `@android:id/list` vorhanden sein. Der SimpleCursorAdapter (oder eine eigene Adapter-Klasse) steuert den Cursor der DB-Ergebnisse und definiert, in welchen Element eines Listeneintrages eine bestimmte Spalte angezeigt werden soll. Der Cursor des DB-Ergebnisses muss dabei immer die `_id`-Spalte mitführen.

Mit dem Aufruf der ListActvity-Methode `setListAdapter` mit dem Adapter als Parameter wird der Liste der Activity der Adapter zugewiesen und die Liste somit gefüllt.

Links
-----
- [Android Guide: List View](http://developer.android.com/guide/topics/ui/layout/listview.html)
- [Adroid Guide: Loaders](http://developer.android.com/guide/components/loaders.html)
- [Tutorial von Lars Vogel: Android ListView and ListActivity - Tutorial
](http://www.vogella.com/articles/AndroidListView/article.html)