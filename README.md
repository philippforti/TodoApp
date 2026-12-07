# Meine TodoApp TodoApp – Aufgabenverwaltung
Eine einfache Aufgabenverwaltung zum Üben von Git.


## Antworten zu den Fragen

### Szenario 1: Ein neues Projekt erstellen

**Was ist der Unterschied zwischen Working Directory, Staging Area und Repository?**
Das Working Directory ist der normale Projektordner, in dem man Dateien bearbeitet. In der Staging Area sammelt man die Änderungen, die in den nächsten Commit sollen. Im Repository speichert Git alle Commits dauerhaft.

**Warum müssen Dateien vor einem Commit mit git add vorgemerkt werden?**
So entscheidet man selbst, welche Änderungen in einen Commit kommen. Man kann also nur einen Teil der Änderungen speichern und den Rest später committen.

**Welche Informationen werden in einem Commit gespeichert?**
Der Stand aller Dateien, Autor mit E-Mail, Datum, die Commit-Nachricht, eine eindeutige ID (Hash) und ein Verweis auf den vorherigen Commit.

### Szenario 2: Änderungen nachvollziehen

**Was zeigt git diff an?**
Die Änderungen in den Dateien, die noch nicht vorgemerkt sind. Neue Zeilen sind mit + markiert, gelöschte mit -.

**Worin unterscheiden sich git diff und git diff --staged?**
git diff vergleicht den Projektordner mit der Staging Area. git diff --staged vergleicht die Staging Area mit dem letzten Commit, zeigt also, was gerade committet würde.

**Warum sind aussagekräftige Commit-Nachrichten wichtig?**
Man sieht in der Historie sofort, was wann und warum geändert wurde. Das hilft beim Fehlersuchen und bei der Zusammenarbeit im Team.

### Szenario 3: Einen Fehler rückgängig machen

**Was ist der Unterschied zwischen git restore und git restore --staged?**
git restore setzt eine Datei im Projektordner auf den letzten Commit zurück. git restore --staged nimmt eine Änderung nur aus der Staging Area heraus, die Datei selbst bleibt unverändert.

**Welche Änderungen gehen beim Wiederherstellen einer Datei verloren?**
Alle Änderungen seit dem letzten Commit, die noch nicht vorgemerkt wurden. Sie sind danach endgültig weg.

### Szenario 4: Ein neues Feature entwickeln (Branching)

**Warum verwendet man Branches?**
Damit man an etwas Neuem arbeiten kann, ohne die funktionierende Hauptversion zu verändern.

**Was passiert mit den Dateien beim Wechsel zwischen Branches?**
Git ändert die Dateien im Projektordner so, dass sie dem Stand des gewählten Branches entsprechen. Die Arbeit auf dem anderen Branch bleibt dabei gespeichert.

**Welche Vorteile bietet die Entwicklung neuer Funktionen in eigenen Branches?**
Die Hauptversion bleibt stabil, mehrere Features können parallel entstehen, und ein misslungenes Feature kann man einfach verwerfen.

### Szenario 5: Das neue Feature integrieren (Merge)

**Was passiert bei einem Merge?**
Die Änderungen eines Branches werden in einen anderen Branch übernommen und zusammengeführt.

**Was versteht man unter einem Fast-Forward-Merge?**
Wenn sich der Zielbranch seit dem Abzweigen nicht verändert hat, schiebt Git ihn einfach nach vorne auf den neuesten Commit. Ein zusätzlicher Merge-Commit ist dann nicht nötig.

**Warum kann ein Branch nach einem erfolgreichen Merge gelöscht werden?**
Alle seine Commits sind jetzt im Zielbranch enthalten. Es wird nur der Name gelöscht, die Arbeit geht nicht verloren.

### Szenario 6: Einen Merge-Konflikt lösen

**Wann entsteht ein Merge-Konflikt?**
Wenn auf zwei Branches dieselbe Stelle in einer Datei unterschiedlich geändert wurde und Git nicht weiß, welche Version stimmt.

**Wie kennzeichnet Git widersprüchliche Änderungen?**
Git schreibt beide Versionen in die Datei und markiert sie mit <<<<<<<, ======= und >>>>>>>.

**Wie kann ein Merge-Konflikt aufgelöst werden?**
Man öffnet die Datei, entscheidet sich für eine Version oder kombiniert beide und entfernt die Markierungen. Danach folgen git add und git commit.

### Szenario 7: Einen Fehler in der Versionsgeschichte korrigieren

**Wie funktioniert git revert?**
git revert erstellt einen neuen Commit, der die Änderungen eines früheren Commits genau umkehrt.

**Warum wird beim Revert ein neuer Commit erzeugt?**
Damit die Historie erhalten bleibt. Man sieht weiterhin, dass es einen Fehler gab und dass er korrigiert wurde. Das ist vor allem wichtig, wenn andere die Commits schon haben.

**Was ist der Unterschied zwischen git revert und git reset?**
git revert macht etwas rückgängig, indem ein neuer Commit hinzukommt. git reset springt auf einen früheren Commit zurück und entfernt die späteren Commits aus der Historie.

### Szenario 8: Änderungen vorübergehend sichern (Stashing)

**Wozu dient git stash?**
Damit legt man unfertige Änderungen kurz beiseite, ohne sie zu committen. Der Projektordner ist danach wieder sauber.

**Wann ist Stashing sinnvoll?**
Wenn man schnell auf einen anderen Branch wechseln muss, zum Beispiel für einen dringenden Fehler, die aktuelle Arbeit aber noch nicht fertig ist.

**Was ist der Unterschied zwischen git stash apply und git stash pop?**
Beide holen die Änderungen zurück. pop löscht sie danach aus dem Stash, apply lässt sie dort.

### Szenario 9: Mit einem Remote-Repository arbeiten

**Was ist der Unterschied zwischen einem lokalen und einem Remote-Repository?**
Das lokale Repository liegt am eigenen Rechner. Das Remote-Repository liegt auf einem Server wie GitHub, damit andere darauf zugreifen können.

**Worin unterscheiden sich git fetch und git pull?**
git fetch lädt nur die neuen Änderungen vom Server herunter, übernimmt sie aber noch nicht in die eigenen Dateien. git pull lädt sie herunter und übernimmt sie gleich.

**Was passiert bei git push?**
Die eigenen lokalen Commits werden auf das Remote-Repository hochgeladen.

### Szenario 10: Zusammenarbeit im Team (Pull- bzw. Merge-Requests)

**Wie können mehrere Entwickler gleichzeitig an einem Projekt arbeiten?**
Jeder arbeitet auf seinem eigenen Branch und lädt ihn auf das gemeinsame Remote-Repository hoch. Danach werden die Branches in main zusammengeführt.

**Welche Aufgabe haben Pull Requests bzw. Merge Requests?**
Mit einem Pull Request fragt man an, ob ein Branch in main übernommen werden darf. Andere können die Änderungen vorher ansehen, kommentieren und freigeben.

**Warum sollte der Hauptbranch möglichst stabil bleiben?**
main ist die Version, auf die sich alle verlassen. Wenn dort Fehler landen, sind alle im Team betroffen.