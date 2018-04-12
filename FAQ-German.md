
 1) [Allgemeines](https://github.com/strohne/Facepager/wiki/FAQ-German/_edit#allgemeines)
 2) [Facebook](https://github.com/strohne/Facepager/wiki/FAQ-German/_edit#facebook)
3) [Twitter](https://github.com/strohne/Facepager/wiki/FAQ-German/_edit#twitter)

## Allgemeines

**Q: Auf welchen Betriebssystemen kann Facepager laufen?**

A: Facepager kann sowohl auf Mac und Windows-Geräten verwendet werden. Es existiert noch keine installationsbereite Linux-Version, jedoch findest du unter https://github.com/strohne/Facepager/tree/master/src eine Anleitung, um Facepager auch über Linux nutzen zu können.

**Q: Muss ich bei Facebook oder anderen Plattformen registriert sein, damit ich Facepager nutzen kann?**

A: Ja, bei Facebook, Twitter und YouTube musst du ein Benutzerkonto besitzen. Du loggst dich über Facepager auf den entsprechenden Seiten ein. Facepager selbst erhält dabei keine Daten von dir. Anschließend bekommst du einen Access Token zugeordnet, der dir den Zugang zu Facebook, Twitter und YouTube so lange ermöglicht, bis du ihn selbst löschst oder ein Häkchen bei „Clear settings when closing“ setzt. Dieses Verfahren nennt sich Open Authorization. Greifst du hingegen auf andere Seiten, wie z. B. Wikipedia über den Generic-Tab im Query Setup, zu, ist eine Anmeldung nicht nötig.

**Q: Was ist ein Access Token?**

A: Ein Access Token ist der Anmeldeschlüssel/ein generiertes Passwort, den du vom Betreiber einer API erhältst, also zum Beispiel wenn du dich über Facepager bei Facebook, Twitter oder YouTube einloggst. Im Query Setup wird dein Access Token verschlüsselt dargestellt, in der Status View hingegen ist er sichtbar. Um einen Missbrauch deines Access Token zu verhindern, solltest du ihn unbedingt in deinen Screenshots/ oder kopierten Status-View-Meldungen schwärzen, wenn du um Hilfe bittest (per Mail oder in der Facebookgruppe). Wenn du an freizugänglichen Computern arbeitest, solltest du deinen Access Token vor dem Schließen des Programms löschen oder ein Häkchen bei „Clear settings when closing“ setzen. Denn der Zugang über den Access Token bleibt solange bestehen, bis du ihn selbst löschst.

**Q: Ist es möglich, das Extrahieren der Daten zeitlich zu automatisieren?**

A: Neben dem „Fetch“-Button findet sich eine Timerfunktion, die dies ermöglicht.

**Q: Ich möchte Informationen über Personen herunterladen. Wieso bekomme ich bei einigen Personen mehr Informationen als bei anderen?**

A: Du kannst nur genauso so viele Daten von anderen herunterladen, wie dir als Nutzer von Facebook, Twitter oder YouTube ersichtlich ist. Facepager gibt dir keine erweiterten Berechtigungen, welche die Privatsphäre-Einstellungen anderer Nutzer umgeht.

**Q: Ist es möglich eine Abfrage seitenweise (paginated query) durchzuführen?**

A: Ja, ist es. Verändere dafür die Höhe des Limit-Parameter und erhöhe außerdem die Anzahl der „maximum pages“. Allerdings ist es hier wieder von der genutzten API abhängig, wie hoch du den Limit-Parameter pro Seite setzen kannst. Z. B. beim Extrahieren von Feed-Posts von einer Facebook-Seite ist das derzeitige Limit bei 100. Schaue daher immer auch in die Dokumentation der genutzten API, um nach zu lesen, was möglich ist.

**Q: Ist es möglich, den Download Prozess für Daten zu beschleunigen, wenn eine Menge an Daten heruntergeladen werden?**

A: Ja, das ist möglich, in dem die „Parallel Threads“ und die „Request per minute“ im Query Setup erhöht werden. Doch beachte, dass die Anfragen an eine API begrenzt sind.

**Q: Bisherige Settings, Parameter oder Presets funktionieren nicht mehr wie bisher. Woran liegt das?**

A: Entweder hat sich die jeweilige API der genutzten Seite verändert oder du verwendest eine veraltete Version von Facepager. Schaue in die Dokumentation der API. Hier findest du immer die aktuellste Version von Facepager: https://github.com/strohne/Facepager/releases

**Q: Ich erhalte Fehlermeldungen. Wie finde ich heraus, was diese bedeuten?**

A: Diese Fehlermeldungen sind gängige HTTP Status Codes der genutzten Provider und keine spezifischen Facepager-Fehler. Diese sind nicht nur in der Status View sichtbar, sondern auch ausführlicher in der Data View zu sehen. Klicke dafür auf die entsprechende Node und du erhältst eine Erklärung über den Fehlercode hinaus. Falls diese nicht komplett lesbar ist, kopiere die Zeile einfach in ein gängiges Text-Programm.
Neben den allgemeinen Codes (siehe z. B. https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) helfen dabei auch die Dokumentationen der Provider die Fehlermeldungen zu verstehen:

Facebook: https://developers.facebook.com/docs/

Twitter: https://developer.twitter.com/en/docs

YouTube: https://developers.google.com/youtube/v3/

**Q: Warum ist das Löschen so langsam?**

A: Der Fokus von Facepager liegt auf der Erhebung und nicht auf dem Löschen von Daten. ;) Im Zweifelsfall: Solltest du die komplette Datenbank über deinen Windows Explorer löschen oder die erstellte SQLite-Datenbank mit anderen Programmen bearbeiten (z. B. SQLiteBrowser).

## Facebook

**Q: Ist es möglich, Daten über Gruppenmitglieder aus privaten Gruppen zu extrahieren?**

A: Nein ist nicht. Es ist generell nicht mehr möglich Daten über Gruppenmitglieder zu erhalten, egal ob private oder offene Gruppe. Siehe hier: https://developers.facebook.com/docs/graph-api/reference/v2.12/group/members

**Q: Kann ich auch E-Mailadressen von Nutzern herunterladen?**

A: Nein, das lässt die API nicht zu.

**Q: Ist es möglich, Daten aus Facebook nur über Key-Words zu extrahieren?**

A: Leider nein, da es die Facebook Graph API nicht zulässt. Stattdessen kannst du z. B. Posts mit Facepager herunterladen, exportieren und anschließend innerhalb der CSV-Datei nach Key-Words filtern. Siehe auch hier: https://developers.facebook.com/docs/graph-api/reference

**Q: Ist es möglich, alle Posts und Kommentare innerhalb einer Seite oder Gruppe zu extrahieren?**

A: Es gibt keine Möglichkeit, die maximale Seitenzahl auf unendlich zu setzen. Dies ist aber in der Regel auch weder notwendig noch sinnvoll, denn die API lässt das Extrahieren von sehr alten Posts und Kommentaren nicht wirklich zu bzw. kann die Wartezeit bis zum Abschluss des Vorgangs eine unbestimmte Zeit dauern. Zwar kann die Geschwindigkeit verändert werden, hier gibt es aber ebenso ein Limit.

**Q: Kann man neben den Likes auch die Reaktionen auf einen Facebook-Posts oder Kommentar extrahieren?**

A: Ja. Siehe hierfür: https://developers.facebook.com/.../v2.11/object/reactions. Wichtig ist dabei, dass das „Resource“-Feld entsprechend angepasst wird: „<Object Id>/reactions“. Wenn eine Übersicht der gesamten Anzahl der jeweiligen Reaktionen erwünscht ist, musst du einen „summary“-Parameter hinzufügen und auf „total_count“ setzen.

**Q: Kann man ebenso das Datum des Likes oder der Reaktion extrahieren?**

A: Leider nein, da es die API nicht zulässt.

**Q: Beim Extrahieren von Kommentaren werden Emoticons nicht richtig angezeigt. Woran liegt das?**

A: Da nicht alle Webseiten und Geräte dieselben Zeichencodes für Emoticons verwenden, werden diese beim Extrahieren eventuell nicht richtig dargestellt. Folgende Links können dabei helfen, die Darstellung der Emoticons zu verstehen:
https://stackoverflow.com/questions/41541138/translation-and-mapping-of-emoticons-encoded-as-utf-8-code-in-text und 
https://github.com/today-is-a-good-day/emojis

## Twitter:

**Q: Wieso funktioniert das Extrahieren von Daten bei Twitter anders als bei Facebook, trotz gleicher Parameter?**

A: Das liegt an den Unterschieden der API von Twitter im Vergleich zu Facebook. Diese lässt nicht die zwingend die gleichen Abfragen zu. Beachte außerdem, dass es neben der kostenlosen API auch kostenpflichtige APIs mit mehr Möglichkeiten gibt. Siehe dazu: https://developer.twitter.com/en/docs








