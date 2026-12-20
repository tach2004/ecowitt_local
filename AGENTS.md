# Anweisungen für diesen Fork

Vor Änderungen **CLAUDE.md und AGENT_SYSTEM_PROMPT.md vollständig lesen und als
zusätzliche Anweisungen beachten**. Sie beschreiben die bestehende Architektur,
Entwicklungsabläufe, Prüfungen und das Changelog-Format. Bestehende Lösungen
weiterverwenden; keine parallelen Verfahren oder abgeschwächten Prüfungen aufbauen.
Ausdrückliche neuere Nutzeranweisungen haben Vorrang, insbesondere diese
vereinbarten Ausnahmen für den Fork:

- Arbeitsrepository und einziges PR-Ziel sind `tach2004/ecowitt_local`, Basis `main`.
  `origin` vor Schreibzugriffen prüfen. Neue Änderungen beginnen auf einem eigenen
  Branch vom frisch abgerufenen `origin/main`; laufende Änderungen auf ihrem
  vorhandenen Branch abschließen. Lokale Änderungen erhalten. Cloud-Tasks sind
  isoliert; zusätzliche Git-Worktrees nur auf ausdrücklichen Wunsch erstellen.
- Niemals PRs, Pushes, Issues, Kommentare, Reviews oder Releases im Originalrepo
  von Alex erstellen oder an Alex senden, sofern der Nutzer keine ausdrückliche
  Ausnahme erteilt. Den Branch mit dem unveränderten Originalcode nicht anfassen;
  Upstream-Änderungen nur auf Auftrag übernehmen.
- Bei GitHub-Befehlen das Fork-Ziel ausdrücklich angeben: `--repo
  tach2004/ecowitt_local`, wenn unterstützt, sonst vollständige API-Pfade unter
  `repos/tach2004/ecowitt_local`. Keine automatischen Reviewer an Alex anfordern.
- Neue Branches tragen immer die zugehörige Zielversion im Namen:
  `<typ>/<version>-<kurze-beschreibung>`, beispielsweise
  `feat/1.11.3.2-neue-funktion` oder `fix/1.11.3.3-fehlerbeschreibung`.
  Bei einer geänderten Zielversion auch den Branchnamen entsprechend anpassen.
  Reine Dokumentationsänderungen ohne Versionssprung werden der aktuellen
  Version zugeordnet, beispielsweise `docs/1.11.3.1-branch-naming`.
  PRs offen zur
  Prüfung lassen; nicht eigenständig mergen, taggen oder veröffentlichen. Damit
  gelten die abweichenden Bot-Vorgaben zu `claude/release-*`, automatischem Merge
  und sofortiger Veröffentlichung hier nicht.
- **Versionsschema des Forks:** `MAJOR.MINOR.PATCH.REVISION` (vier Zahlen,
  ohne führende Nullen). Die ersten drei Zahlen entsprechen der tatsächlich
  in den Fork übernommenen Originalversion von Alex (`original_main`).
  Bei eigenen Änderungen ausschließlich die vierte Zahl erhöhen, z. B.
  `1.11.3.1` → `1.11.3.2`. Bei Übernahme einer neuen Originalversion
  die vierte Zahl wieder auf `1` setzen, z. B. `1.11.4.1`; bisherige eigene
  Änderungen bleiben erhalten. Manifest-Version, Changelog-Abschnitt und
  Release-Tag (`v1.11.3.1`) müssen zusammenpassen. Die neue Regel ersetzt
  die bisherige SemVer-Vorgabe in den Original-Anweisungsdateien nur für
  diesen Fork. Keine Fork-Versionsnummern in das Originalprojekt übernehmen.
  `original_main` bleibt eine unveränderte Kopie des Originals.
  Die einmalige Umstellung von `1.13.1` auf `1.11.3.1` ist beabsichtigt;
  anschließend keine Versionsrückschritte zulassen.
- **Alle Änderungen in der vorhandenen CHANGELOG.md dokumentieren und denselben
  Changelog zusätzlich in den PR aufnehmen.** Keine zweite Changelog-Struktur.
- Die vorhandenen GitHub Actions weiterverwenden. Die vorgeschriebenen Prüfungen
  aus den beiden Anweisungsdateien ausführen, einschließlich **100 % Coverage**;
  lokale Python-Befehle aus `.venv` ausführen. Unter Linux an der bestehenden
  CI-Konfiguration mit Python 3.13 orientieren, nicht an macOS-Pfaden.
- Nur tatsächlich verifizierte Ergebnisse berichten; fehlgeschlagene,
  übersprungene und noch laufende Prüfungen klar unterscheiden. Nichts erfinden;
  bei entscheidenden fehlenden Informationen nachfragen.

Diese Datei bewahrt die Vereinbarungen im Repository; sie ist kein globaler
Erinnerungsspeicher. Bei künftigen Repositories ebenfalls das vom Nutzer gewählte
Fork-Ziel prüfen und Änderungen im bestehenden Changelog sowie PR dokumentieren.
