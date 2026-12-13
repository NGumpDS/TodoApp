# TodoApp – Aufgabenverwaltung
Eine einfache Anwendung zur Verwaltung von Aufgaben. Als Übung für git Commands.


Szenario 1: Ein neues Projekt erstellen

Was ist der Unterschied zwischen Working Directory, Staging Area und Repository?
Das Working Directory ist der Projektordner mit den Dateien, die gerade bearbeitet werden. Änderungen dort sind von Git noch nicht gesichert. Die Staging Area ist ein Zwischenbereich. Mit „git add“ werden dort die Änderungen gesammelt, die in den nächsten Commit kommen sollen. Das Repository ist der versteckte Ordner „.git“. Dort speichert Git alle Commits und damit die gesamte Versionsgeschichte.

Warum müssen Dateien vor einem Commit mit git add vorgemerkt werden?
Mit „git add“ wird gezielt festgelegt, welche Änderungen in den nächsten Commit kommen. So lassen sich zusammengehörige Änderungen in einem Commit bündeln, während andere Änderungen vorerst ausgelassen werden. Jeder Commit bleibt dadurch klein und nachvollziehbar.

Welche Informationen werden in einem Commit gespeichert?
Ein Commit speichert einen Schnappschuss aller vorgemerkten Dateien. Dazu kommen Name und E-Mail-Adresse des Autors, Datum und Uhrzeit sowie die Commit-Nachricht. Außerdem verweist jeder Commit auf seinen Vorgänger, wodurch die Versionsgeschichte entsteht. Erkennbar ist ein Commit an seinem eindeutigen Hash, der zum Beispiel in „git log“ angezeigt wird.


Szenario 2: Änderungen nachvollziehen

Was zeigt git diff an?
„git diff“ zeigt Zeile für Zeile die Änderungen, die gemacht, aber noch nicht mit „git add“ vorgemerkt wurden. Hinzugefügte Zeilen sind mit einem Plus markiert, gelöschte Zeilen mit einem Minus. Ist nichts vorgemerkt, entspricht das dem Vergleich mit dem letzten Commit.

Worin unterscheiden sich git diff und git diff --staged?
„git diff“ zeigt die Änderungen, die noch nicht vorgemerkt sind. „git diff --staged“ zeigt dagegen die bereits vorgemerkten Änderungen, die mit dem nächsten Commit gespeichert werden. Nach einem „git add“ verschwindet eine Änderung deshalb aus „git diff“ und erscheint in „git diff --staged“.

Warum sind aussagekräftige Commit-Nachrichten wichtig?
Gute Commit-Nachrichten zeigen auf einen Blick, was in einem Commit geändert wurde und warum. Dadurch lassen sich bestimmte Änderungen später leichter wiederfinden, Fehler einfacher auf ihre Ursache zurückführen und Commits gezielt rückgängig machen.


Szenario 3: Einen Fehler rückgängig machen

Was ist der Unterschied zwischen git restore und git restore --staged?
„git restore“ setzt eine Datei im Working Directory zurück und verwirft alle Änderungen, die noch nicht vorgemerkt sind. „git restore --staged“ entfernt eine Datei dagegen nur aus der Staging Area und macht damit das „git add“ rückgängig. Der Inhalt der Datei bleibt dabei unverändert, die Änderung ist also nur nicht mehr vorgemerkt.

Welche Änderungen gehen beim Wiederherstellen einer Datei verloren?
Es gehen alle Änderungen verloren, die weder vorgemerkt noch committet wurden. Da Git diese Änderungen nie gespeichert hat, lassen sie sich nicht wiederherstellen. Vorgemerkte Änderungen und alle früheren Commits bleiben erhalten.


Szenario 4: Ein neues Feature entwickeln (Branching)

Warum verwendet man Branches?
Mit Branches kann gleichzeitig an verschiedenen Ständen eines Projekts gearbeitet werden, ohne dass sich die Änderungen gegenseitig beeinflussen. Ein Branch zweigt von einem bestimmten Commit ab und wird danach unabhängig weitergeführt.

Was passiert mit den Dateien beim Wechsel zwischen Branches?
Beim Wechsel mit „git switch“ passt Git die Dateien im Working Directory an den letzten Commit des neuen Branches an. Dateien werden dabei geändert, hinzugefügt oder gelöscht. Noch nicht committete Änderungen werden mitgenommen, solange sie nicht mit dem neuen Branch kollidieren. Gibt es einen Konflikt, verweigert Git den Wechsel, damit keine Änderungen verloren gehen.

Welche Vorteile bietet die Entwicklung neuer Funktionen in eigenen Branches?
Unfertige oder fehlerhafte Änderungen gelangen nicht in den funktionierenden Hauptbranch. Mehrere Personen können gleichzeitig an verschiedenen Funktionen arbeiten, ohne sich zu stören. Eine Funktion wird erst in den Hauptbranch übernommen, wenn sie fertig und geprüft ist. Funktioniert eine Idee nicht, kann der Branch einfach gelöscht werden.


Szenario 5: Das neue Feature integrieren (Merge)

Was passiert bei einem Merge?
Bei einem Merge werden die Änderungen eines Branches in einen anderen übernommen. Git sucht dazu den gemeinsamen Ausgangspunkt beider Branches und kombiniert die Änderungen, die seitdem auf beiden Seiten entstanden sind. Haben sich beide Branches weiterentwickelt, entsteht ein neuer Merge-Commit mit zwei Vorgängern. Wurde dieselbe Stelle einer Datei unterschiedlich geändert, entsteht ein Merge-Konflikt, der manuell gelöst werden muss.

Was versteht man unter einem Fast-Forward-Merge?
Ein Fast-Forward-Merge ist möglich, wenn der Ziel-Branch seit dem Abzweigen keine neuen Commits bekommen hat. Git muss dann nichts zusammenführen, sondern setzt den Ziel-Branch einfach auf den neuesten Commit des anderen Branches. Es entsteht kein Merge-Commit, und die Historie bleibt eine gerade Linie.

Warum kann ein Branch nach einem erfolgreichen Merge gelöscht werden?
Ein Branch ist nur ein Zeiger auf einen Commit. Nach dem Merge sind alle seine Commits bereits im Ziel-Branch enthalten, sodass beim Löschen nichts verloren geht. Das Löschen hält die Branch-Übersicht übersichtlich. Mit „git branch -d“ verhindert Git außerdem, dass ein noch nicht gemergter Branch gelöscht wird.

Szenario 6: Einen Merge-Konflikt lösen

Wann entsteht ein Merge-Konflikt?
Ein Merge-Konflikt entsteht, wenn zwei Branches dieselbe Stelle einer Datei unterschiedlich geändert haben. Git kann dann nicht selbst entscheiden, welche Version gilt. Ein Konflikt entsteht auch, wenn eine Datei auf einem Branch geändert und auf dem anderen gelöscht wurde. Betreffen die Änderungen verschiedene Dateien oder verschiedene Stellen, führt Git sie automatisch zusammen.

Wie kennzeichnet Git widersprüchliche Änderungen?
Git unterbricht den Merge und schreibt beide Versionen mit Markierungen in die Datei. „<<<<<<< HEAD“ leitet die Version des aktuellen Branches ein, „=======“ trennt die beiden Versionen, und „>>>>>>> feature-layout“ beendet die Version des anderen Branches. Zusätzlich zeigt „git status“ die betroffenen Dateien unter „Unmerged paths“ als „both modified“ an.

Wie kann ein Merge-Konflikt aufgelöst werden?
Die betroffene Datei wird in einem Editor geöffnet. Dort wird entschieden, welche Version bleibt oder wie beide kombiniert werden. Danach werden alle Konfliktmarkierungen entfernt. Mit „git add“ wird die Datei als gelöst markiert, und mit „git commit“ wird der Merge abgeschlossen. Alternativ bricht „git merge --abort“ den Merge ab und stellt den vorherigen Zustand wieder her.


Szenario 7: Einen Fehler in der Versionsgeschichte korrigieren

Wie funktioniert git revert?
„git revert“ macht einen Commit rückgängig, indem es die genau gegenteiligen Änderungen als neuen Commit speichert. Hat der ursprüngliche Commit eine Zeile hinzugefügt, entfernt der Revert-Commit sie wieder, und umgekehrt. Der Commit wird über seinen Hash oder über HEAD angegeben und muss nicht der letzte sein.

Warum wird beim Revert ein neuer Commit erzeugt?
So bleibt die bisherige Historie vollständig erhalten. Es ist weiterhin sichtbar, dass es einen fehlerhaften Commit gab und wann er rückgängig gemacht wurde. Das ist besonders wichtig, wenn der Commit bereits mit anderen geteilt wurde. Würde er nachträglich entfernt, passten deren Repositories nicht mehr zusammen. Einen zusätzlichen Commit können sie dagegen problemlos übernehmen.

Was ist der Unterschied zwischen git revert und git reset?
„git revert“ fügt einen neuen Commit hinzu und lässt die bisherige Historie unverändert. „git reset“ setzt den Branch dagegen auf einen früheren Commit zurück und entfernt die späteren Commits aus seiner Historie. Je nach Option bleiben die Änderungen in der Staging Area („--soft“) oder im Working Directory („--mixed“) erhalten oder werden ganz verworfen („--hard“). „git revert“ eignet sich daher für bereits geteilte Commits, „git reset“ nur für lokale Commits.


Szenario 8: Änderungen vorübergehend sichern (Stashing)

Wozu dient git stash?
„git stash“ legt noch nicht committete Änderungen vorübergehend in einem Zwischenspeicher ab. Danach entspricht das Working Directory wieder dem letzten Commit, ohne dass die Änderungen verloren gehen. Später können sie wiederhergestellt werden, auch auf einem anderen Branch.

Wann ist Stashing sinnvoll?
Stashing ist sinnvoll, wenn eine unfertige Arbeit kurz unterbrochen werden muss, etwa um einen dringenden Fehler auf einem anderen Branch zu beheben. Die halbfertigen Änderungen sollen dann noch nicht committet werden, damit kein unvollständiger Stand in der Historie landet. Außerdem verhindert Git einen Branch-Wechsel, wenn offene Änderungen mit dem Ziel-Branch kollidieren. Auch vor einem „git pull“ hilft Stashing, wenn lokale Änderungen das Übernehmen der Remote-Änderungen blockieren.

Was ist der Unterschied zwischen git stash apply und git stash pop?
Beide Befehle stellen die gesicherten Änderungen wieder her. „git stash apply“ behält den Eintrag im Stash, sodass er erneut verwendet werden kann, etwa auf einem weiteren Branch. „git stash pop“ löscht den Eintrag nach dem Wiederherstellen automatisch. Tritt dabei ein Konflikt auf, bleibt der Eintrag aber auch bei „git stash pop“ erhalten.


Szenario 9: Mit einem Remote-Repository arbeiten

Was ist der Unterschied zwischen einem lokalen und einem Remote-Repository?
Das lokale Repository liegt auf dem eigenen Rechner. Dort wird gearbeitet und committet, auch ohne Internetverbindung. Ein Remote-Repository liegt auf einem Server, etwa auf GitHub oder GitLab, und dient als gemeinsame Ablage für alle Beteiligten. Die beiden Repositories gleichen sich nicht automatisch ab. Änderungen müssen mit „git push“ hochgeladen und mit „git fetch“ oder „git pull“ heruntergeladen werden. Mit „git remote add“ wird ein Remote-Repository verbunden, und „git remote -v“ zeigt die verbundenen Remote-Repositories an.

Worin unterscheiden sich git fetch und git pull?
„git fetch“ lädt neue Commits vom Remote-Repository herunter, ändert aber weder den lokalen Branch noch die Dateien im Working Directory. Die Änderungen können so zuerst angesehen werden, bevor sie übernommen werden. „git pull“ führt dagegen ein „git fetch“ aus und übernimmt die Änderungen danach direkt per Merge in den aktuellen Branch. Dabei kann auch ein Merge-Konflikt entstehen.

Was passiert bei git push?
„git push“ überträgt die lokalen Commits des aktuellen Branches auf das Remote-Repository. Danach entspricht der Branch auf dem Server dem lokalen Stand. Beim ersten Push wird mit „git push -u origin main“ zusätzlich festgelegt, mit welchem Remote-Branch der lokale Branch verbunden ist. Enthält das Remote-Repository Commits, die lokal noch fehlen, lehnt Git den Push ab. Diese Änderungen müssen dann zuerst mit „git pull“ übernommen werden.


Szenario 10: Zusammenarbeit im Team (Pull- bzw. Merge-Requests)

Wie können mehrere Entwickler gleichzeitig an einem Projekt arbeiten?
Alle Entwickler arbeiten mit einem gemeinsamen Remote-Repository, das jeder mit „git clone“ auf den eigenen Rechner kopiert. Jede neue Funktion wird auf einem eigenen Branch entwickelt, sodass sich die Arbeiten nicht gegenseitig stören. Die Branches werden mit „git push“ auf den Server übertragen und nach einer Prüfung in den Hauptbranch übernommen. Mit „git pull“ halten alle ihr lokales Repository auf dem aktuellen Stand.

Welche Aufgabe haben Pull Requests bzw. Merge Requests?
Ein Pull Request (GitHub) bzw. Merge Request (GitLab) ist eine Anfrage, die Änderungen eines Branches in einen anderen Branch, meist „main“, zu übernehmen. Andere Teammitglieder können die Änderungen vorher ansehen, kommentieren und Verbesserungen verlangen. Oft laufen dabei auch automatische Tests. Erst nach der Freigabe wird der Branch zusammengeführt. So wird die Qualität geprüft, und alle wissen, welche Änderungen in das Projekt kommen.

Warum sollte der Hauptbranch möglichst stabil bleiben?
Der Hauptbranch ist die gemeinsame Grundlage für alle Entwickler. Neue Branches zweigen von ihm ab, und oft wird aus ihm die ausgelieferte Version erstellt. Enthält er Fehler, sind alle davon betroffen, und es ist schwer festzustellen, ob ein Problem von der eigenen Arbeit oder vom Hauptbranch kommt. Deshalb sollen nur fertige und geprüfte Änderungen in den Hauptbranch gelangen.


