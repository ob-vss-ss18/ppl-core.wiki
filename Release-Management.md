Für das Release Management bitte folgendes einführen:

* Jedes Repo erstellt einen Branch `release`, auf welchen nur die Releases (Pre-Release 1, Pre-Release 2, Release) commited werden.
* Die Commits der einzelnen Releases bekommen den jeweiligen Tag `pre-release-1`, `pre-release-2` bzw. `release`.

Für die Services:
* Auf Heroku läuft unter `ppl-[team].herokuapp.com` immer nur das letzte (Pre-)Release. Für die Entwicklung den Service unter `ppl-[team]-dev.herokuapp.com` einrichten, auf welchem der aktuelle Stand des `master`/`dev` Branches zu finden ist.

Der Client muss nicht auf Heroku deployed werden.