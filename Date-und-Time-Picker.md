Die Picker nehmen keine Date-Objekte entgegen, sondern müssen mit den Integer-Werten initialisiert werden. Bei `DatePicker` muss dabei beachtet werden, dass zum `.getYear()` aus dem Date-Objekt noch 1900 addiert werden müssen (und beim Auslesen wieder subtrahiert).

```java
dpEnd.init(
	endDate.getYear() + 1900,
	endDate.getMonth(),
	endDate.getDate(),
	null);
tpEnd.setCurrentHour(endDate.getHours());
tpEnd.setCurrentMinute(endDate.getMinutes());

Date endDate = new Date(
	dpEnd.getYear() - 1900,
	dpEnd.getMonth(),
	dpEnd.getDayOfMonth(),
	tpEnd.getCurrentHour(),
	tpEnd.getCurrentMinute());
```

### Links
- [Android Developers: Pickers](http://developer.android.com/guide/topics/ui/controls/pickers.html)