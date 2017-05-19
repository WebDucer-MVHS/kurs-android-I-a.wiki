# Migration der Datenbank

Für die Migration müssen in den meisten Fällen, folgende Schritte Durchgeführt werden:

1. Anpassen des Kontraktes um neue oder entfernte Bereiche (Spalten, Uris, Tabellen usw.).
2. Anpassen der `CREATE`-Skripte für die Erstellung einen neuen Datenbank (Initialzustand) bei geänderten Tabellen.
3. Erstellen der Migrationssripts, um von der vorherigen Version auf die aktuelle zu kommen. Ausnutzen des **durchfallenden** `switch`, um nur die Migration von Version `x-1` auf `x` erstellen und testen zu müssen.
4. Erhöhen der Datenbankversion.
5. Testen der Migration **UND** der Neuinitialisierung der Datenbank.

## 1. Kontrakt
```diff
    String END = "end_time";

+    /*
+     * Pause in Minuten, Standard: 0
+     */
+    String PAUSE = "pause";
+
+    /*
+     * Notitz zur Arbeitszeit
+     */
+    String COMMENT = "comment";
}

```

## 2. `CREATE` anpassen
```diff
-            "CREATE TABLE [time] ([_id] INTEGER PRIMARY KEY  AUTOINCREMENT  NOT NULL , [start_time] TEXT NOT NULL , [end_time] TEXT)";
+            "CREATE TABLE [time] ([_id] INTEGER PRIMARY KEY  AUTOINCREMENT  NOT NULL , [start_time] TEXT NOT NULL ,"
+                    +"[end_time] TEXT,"
+                    + "[pause] INTEGER NOT NULL DEFAULT 0,"
+                    + "[comment] TEXT)";
```

## 3. Migrationsskript
```diff
+    private final static String _MIGRATE_1_TO_2 = "ALTER TABLE [time] ADD COLUMN [pause] INTEGER NOT NULL  DEFAULT 0";
+    private final static String _MIGRATE_2_TO_3 = "ALTER TABLE [time] ADD COLUMN [comment] TEXT";
...
    public static void onUpgrade(SQLiteDatabase db, int oldVersion){
+        switch (oldVersion){
+            case 1:
+                db.execSQL(_MIGRATE_1_TO_2);
+
+            case 2:
+                db.execSQL(_MIGRATE_2_TO_3);
+        }
    }
```

## 4. Version der Datenbank
```diff
-    private final static int _DB_VERSION = 1;
+    private final static int _DB_VERSION = 3;
```