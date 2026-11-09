# geschenkemanager
Geschenke Manager Projekt Softwareengineering 
Webanwendung zur Verwaltung von Anlässen, Geschenkideen und Geschenken (Projekt Softwareengineering, IU).
Diese README beschreibt, wie wir im Team arbeiten: Regeln, GitHub-Nutzung und Abläufe. Bitte vor dem ersten Beitrag vollständig lesen.
________________________________________
1.	Projektüberblick
•	Ziel: Geschenkemanager als mobil gut nutzbare Webanwendung mit Benutzerkonten deutscher Oberfläche und E-Mail-Benachrichtigungen.
•	Technologie: JavaScript, Entwicklung in VS Code, E-Mail-Versand über EmailJS, Datenbank und Hosting Supabase
•	Team: 4 Personen
•	Projektabschluss: Ende Dezember 2026

2.	 Grundregeln der Zusammenarbeit
1.	Kein Code ohne Issue. Jede Änderung gehört zu einem Issue.
2.	Kein direkter Push auf main. Änderungen kommen ausschließlich über Pull Requests.
3.	Jeder Pull Request wird von mindestens einer anderen Person geprüft, bevor er gemergt wird.
4.	Kleine Schritte. Lieber mehrere kleine Pull Requests als ein großer.
5.	Transparenz. Status im Board aktuell halten, Blockaden früh melden.

3.	Issues
Wir arbeiten mit drei Issue-Vorlagen:
Vorlage	Verwendung
Feature	Fachliche Anforderung aus der Anforderungsliste (FA-xx), z. B. „Eigene Anlässe anlegen“
Technik	Technische Aufgabe ohne direkten Nutzerbezug (Qualitätsanforderungen QA-xx, Randbedingungen RB-xx, Setup, Infrastruktur)
Bug	Fehler im Verhalten der Anwendung melden B-xx

Regeln beim Anlegen:
•	Vorlage passend wählen und alle Felder ausfüllen.
•	Titel kurz und eindeutig, mit Anforderungs-ID, z. B. FA-03: Eigene Anlässe anlegen.
•	Priorität (Muss/Soll/Kann): hoch / mittel / niedrig
•	Aufwand: S / M / L
•	Akzeptanzkriterien so formulieren, dass jemand anderes sie prüfen kann.
•	Große Issues in Teilaufgaben aufteilen (Faustregel: ein Issue sollte in wenigen Tagen erledigt sein).
•	Ein Issue hat genau eine verantwortliche Person (Assignee).

4.	GitHub Project (Board)
Der Status eines Issues wird im Board gepflegt:
Spalte	                Bedeutung
Product Backlog     	Angelegt, noch nicht eingeplant
Sprint Backlog	        Eingeplant, kann begonnen werden
In Progress	            Wird aktuell bearbeitet 
In Review	            Pull Request ist offen und wartet auf Review, Issue liegt hier bis Testfälle überprüft und Mängel behoben wurden
Done	                Gemergt und Akzeptanzkriterien erfüllt. Für Issues alles Testfälle erfolgreich abgeschlossen

Ablauf: Wer ein Issue übernimmt, setzt sich als Assignee und zieht es nach In Progress. Beim Öffnen des Pull Requests wandert es nach In Review, nach dem Merge wandert der Pull Request nach Done, ein ISsue bleibt in In Review bis alle Testfälle erfolgreich waren.

5. Branches
•	main: stabiler Stand, immer lauffähig, wird nur über Pull Requests verändert.
•	Pro Issue ein eigener Branch, abgeleitet von main.
Namensschema: 	<Bearbeiter>/<issue-nr>-<kurzbeschreibung>
MW-FA-12-eigene-anlaesse

6. Commits
•	Kurze, aussagekräftige Commit-Nachrichten, im Imperativ oder Präsens, auf Deutsch.
•	Issue-Nummer referenzieren.
Anlass-Formular ergänzt (#12)
•	Commits möglichst klein halten und thematisch trennen.

7. Pull Requests
Vor dem Öffnen:
•	Branch ist auf aktuellem Stand von main.
•	Anwendung läuft lokal, Änderung wurde selbst getestet.
Beim Öffnen:
•	Titel beschreibt die Änderung; ! im Text das Issue nicht verknüpfen mit Closes #<Nr>, damit es beim Merge offen bleibt zur Qualitätstestung.
•	Kurz beschreiben: Was wurde geändert? Wie kann man es testen?
•	Issue-Status auf In Review setzen.
Review:
•	Prüfen: Erfüllt die Änderung die Akzeptanzkriterien des Issues? Ist der Code verständlich? Gibt es offensichtliche Fehler oder Sicherheitsprobleme?
•	Feedback sachlich und konkret, Rückfragen als Kommentar am PR.
•	Der Autor setzt Anmerkungen um oder begründet, warum nicht. Gemergt wird erst nach Freigabe (Approve).
Merge:
•	Branch nach dem Merge löschen.

8. Definition of Done
Ein Issue gilt als erledigt, wenn:
•	alle Akzeptanzkriterien erfüllt sind
•	der Pull Request geprüft und gemergt wurde
•	die Funktion auf dem Smartphone-Format getestet wurde (bei Oberflächenänderungen)
•	keine Zugangsdaten oder personenbezogenen Daten im Code stehen
•	Die Qualitätstestung durchgeführt wurde
•	das Issue im Board auf Done steht

9. Einmaliges Setup
Installation:
Git installieren: git-scm.com → Download für Windows bzw. macOS. Alle Standardeinstellungen im Installer beibehalten.
Visual Studio Code installieren: code.visualstudio.com.
Danach VS Code einmal neu starten, damit es Git erkennt.
Git mit Namen verbinden:
In VS Code das Terminal öffnen (Terminal → Neues Terminal) und die Zeile ausführen. 
git config --global user.name "Vorname Nachname"
Repository klonen:
1.	Das Repository auf GitHub öffnen.
2.	Auf den grünen Button Code klicken, Reiter HTTPS wählen und den Link über das Kopier-Symbol kopieren. Er sieht aus wie https://github.com/NAME/REPO.git.
3.	In VS Code F1 drücken (oder Strg+Shift+P), Git: Clone eintippen und auswählen.
4.	Den kopierten Link einfügen und mit Enter bestätigen.
5.	Einen Zielordner wählen, z. B. C:\Projekte\. Nicht in OneDrive oder Google Drive ablegen.
6.	Bei der Frage „Möchten Sie das geklonte Repository öffnen?“ auf Öffnen klicken.
Beim ersten Mal öffnet sich ein Browserfenster zur Anmeldung bei GitHub. Dort einloggen und bestätigen.
Extensions zum lokalen Testen in VSCODE:
Unter Erweiterungen Live Server (Autor: Ritwick Dey) installieren.
Index.html Datei mit Rechtsklick -> Open Live Server starten
Browser öffnet unter http://127.0.0.1:5500 und jede gespeicherte Änderung lädt die Seite automatisch neu.
Server stoppen über Port 5500 !!



10. Workflow pro Issue:
Schritt 1: main aktualisieren
Vor jedem neuen Arbeitspaket den aktuellen Stand holen:
1.	Unten links auf den Branch-Namen klicken und main auswählen.
2.	Das Synchronisieren-Symbol (Kreispfeile) unten links anklicken. 
Schritt 2: Neuen Branch anlegen
1.	Unten links auf main klicken.
2.	Neuen Branch erstellen... wählen.
3.	Einen sprechenden Namen eingeben, z. B. MW-FA-01-geschenkideen und bestätigen.
VS Code wechselt automatisch in den neuen Branch.
Schritt 3: Programmieren und testen
1.	Code ändern und speichern.
2.	Mit Live Server im Browser testen (siehe Abschnitt 4).
3.	Fehler findet ihr mit F12 im Browser: Reiter Konsole zeigt JavaScript-Fehler, Reiter Netzwerk die Anfragen an Supabase.
Schritt 4: Änderungen speichern (Commit)
Ein Commit ist ein lokaler Speicherpunkt. beliebig oft committen.
1.	Links auf Quellcodeverwaltung klicken (das Symbol mit den Verzweigungen).
2.	Geänderte Dateien mit dem + zur Übernahme vormerken.
3.	Eine kurze, verständliche Nachricht eintragen, z. B. Geschenkideen anlegen und anzeigen (#12). Die Nummer des Issues am Ende hilft bei der Zuordnung.
4.	Auf Commit klicken.
Schritt 5: Auf GitHub hochladen (Push)
•	Beim ersten Mal: Branch veröffentlichen klicken.
•	Danach: Änderungen synchronisieren (bzw. Sync/Push).
Schritt 6: Pull Request erstellen
1.	Auf GitHub erscheint im Repository ein Banner Compare & pull request. Darauf klicken.
2.	In die Beschreibung schreiben, was geändert wurde
3.	Create pull request klicken.
Schritt 7: Review und Merge
1.	Das Teammitglied prüft den Code und testet idealerweise den Branch kurz lokal.
2.	Wenn alles passt: Merge pull request → Confirm merge.
3.	Danach den Branch auf GitHub löschen (Button Delete branch).
4.	Der Hoster veröffentlicht den neuen Stand automatisch nach ein bis zwei Minuten.
Schritt 8: Lokal aufräumen
Nach dem Merge lokal wieder auf main wechseln, pull ausführen und mit dem nächsten Issue bei Schritt 1 beginnen. Der alte lokale Branch kann gelöscht werden:
11. Lokal testen
Im Browser mit Live Server
Die Seite verhält sich lokal wie online. Für die Anmeldung gilt:
•	Für Tests einen eigenen Test-Account anlegen und nur damit arbeiten. Jeder Account sieht dank der Zugriffsregeln (Row Level Security) nur seine eigenen Daten, Testeinträge stören die anderen also nicht.
•	Testdaten können nach dem Test im Supabase-Dashboard unter Table Editor wieder gelöscht werden.
•	Wichtig: Lokal und online sprechen dieselbe Datenbank an. Änderungen am Tabellenaufbau im Dashboard sind sofort für alle live, auch für main. Solche Änderungen vorher im Team absprechen.
Mobile Ansicht testen
•	Im Browser: F12 drücken, dann Strg+Shift+M (Chrome/Edge). Gerät oder Breite auswählen und prüfen, ob das Layout sauber umbricht.
•	Online: Nach dem Deployment den echten Link am Handy öffnen.
