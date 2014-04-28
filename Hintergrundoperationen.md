Bei zeit- und rechenintensiven Berechnungen oder Aufgaben sollte man die Aufgabe in einen eigenen `Thread` auslagern. Dadurch bleibt die Anwendung weiterhin durch den Benutzer bedienbar. Man sollte dem Benutzer zumindest auch eine Rückmeldung geben, wie weit die Aufgabe fortgeschritten ist (Fortschrittsanzeige).

Dazu bietet Android mehrere Meglichkeiten:

- Loader
- AsyncTask
- Threads

Wenn man die volle Kontrolle haben möchte und man mit den in Java bekannten `Threads` gut auskennt, kan man die `Threads` selbst implementieren.

Für die Zugriffe auf die Datenbank bieten sich `Loader` an. Der `CursorLoader` ist bereits implementiert und kann sehr einfach verwendet werden. Näheres dazu im Kurs 2.

Die einfachste Möglichkeit eine Hintergrundoperation zu starten stellt die abstrakte `AsyncTask` Klasse vor. Dabei bietet die Klasse folgende Möglichkeiten:

- Ausführen einer Hintergrundoperation (`doInBackground(params…)`)
- Ausführen einer Operation vor dem Hintergrundprozess, um z.B. die Oberfläche für diese vorzubereiten (`onPreExecute()`). Dieses Callback läuft direkt im UI-Thread und kann somit ohne Probleme auf die Views zugreifen.
- Ausführen einer Operation nach dem Beenden des Hintergrundprozesses, um z.B. die berechneten Ergebnisse auf der UI auszugeben (`onPostExecute(result…)`). Auch dieser Callback läuft im UI-Thread und erlaubt den direkten Zugriff auf die Views.
- Ausführen eines Callback, der den Fortschritt der Hintergrundoperation meldet, um z.B. ProgressBar zu aktualisieren (`onProgressUpdate()`). Auch dieser Callback läuft im UI-Thread und erlaubt den direkten Zugriff auf die Views. Aus dem `doInBackground` kann durch den Aufruf der Methode `progressUpdate()` der Fortschritt gemeldet werden
- Durch das setzen von `setCancel(bool)` kann dem Hintergrundprozess jederzeit mitgeteilt werden, dass dieser abgebrochen werden soll. Dieser Wert kann jederzeit in `doInBackground` ausgewertet werden.

### Beispiel

```java
public class ExportHelper extends AsyncTask<Cursor, Integer, Void> {
	// Klassenvariablen
	private final ProgressDialog				_ProgressDialog;
	private final String						_DestinationURL;

	public ExportHelper(ProgressDialog dialog, String destinationURL) {
		_ProgressDialog = dialog;
		_DestinationURL = destinationURL;
	}

	@Override
	protected Void doInBackground(Cursor... data) {
		// Im Hintergrund ausgeführte Arbeit
		// ...
		_ProgressDialog.setMax(data[0].getCount() + 1);

		// Wenn nicht abgebrochen
		if (!isCancelled()) {
			// ..
			// Senden des Fortschritts
			publishProgress(new Integer[] { data.getPosition() + 1 });
			// ...
		}

		return null;
	}

	@Override
	protected void onProgressUpdate(Integer... values) {
		if (_ProgressDialog != null && values.length > 0) {
			_ProgressDialog.setProgress(values[0]);
		}
		super.onProgressUpdate(values);
	}

	@Override
	protected void onPostExecute(Void result) {
		super.onPostExecute(result);
		// Dialog schließen
		if (_ProgressDialog != null) {
			_ProgressDialog.dismiss();
		}
	}

	@Override
	protected void onPreExecute() {
		if (_ProgressDialog != null) {
			_ProgressDialog.show();
		}
		super.onPreExecute();
	}

	@Override
	protected void onCancelled() {
		super.onCancelled();
		// Löschen der unvollständigen Datei
		File deleteFile = new File(_DestinationURL);
		if (deleteFile.exists()) {
			deleteFile.delete();
		}
		// Dialog schließen
		if (_ProgressDialog != null) {
			_ProgressDialog.cancel();
		}
	}

	@Override
	protected void onCancelled(Void result) {
		super.onCancelled(result);
		// Löschen der unvollständigen Datei
		File deleteFile = new File(_DestinationURL);
		if (deleteFile.exists()) {
			deleteFile.delete();
		}
		// Dialog schließen
		if (_ProgressDialog != null) {
			_ProgressDialog.dismiss();
		}
	}
}
```