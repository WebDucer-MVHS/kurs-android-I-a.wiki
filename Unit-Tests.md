# Unit Tests

Bei Android Entwicklung werden zwei unterschiedliche Testtypen verwendet.

1. Unit Tests: laufen direkt auf der JVM auf dem Entwicklerrechner und sind dadruch sehr schnell. Diese eigenen sich sehr gut, um eigene Business-Logic zu testetn, die keine Abhängigkeiten zu Android hat.
2. Android Tests: diese haben immer eine Abhängigkeit zu Android und laufen deshalb nur auf Android Emulatoren oder realen Geräten. Diese Tests sind langsamer, als reine Unit Tests.  
	- Tests, die nur Android Komponenten benötigen (z.B. `Context`), aber keine Oberfläche benötigen.
	- Espresso: UI (Oberflächen) Tests, die auf Knöpfe drücken, naviegeren usw.

## Monkey Runner

```bash
adb shell monkey -p de.mvhs.android.zeiterfassung -v 2000
```

- `-p` ist der Package-Name der App, die getestet werdeb soll
- `-v` gibt die Anzahl der Aktiones des _Affen_

## Links

- [JUnit4 - Getting Started](https://github.com/junit-team/junit4/wiki/Getting-started)
- [Tutorials zu Android (auch Testing von Lars Vogel)](http://www.vogella.com/tutorials/android.html)
- [Getting Started with Testing (Google)](https://developer.android.com/training/testing/start/index.html)
- [Building Local Unit Tests (Google)](https://developer.android.com/training/testing/unit-testing/local-unit-tests.html)
- [Testing Your Content Provider (Google)](https://developer.android.com/training/testing/integration-testing/content-provider-testing.html)
- [Testing UI for a Single App (Google)](https://developer.android.com/training/testing/ui-testing/espresso-testing.html)