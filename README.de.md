# `mcp-data-source-probe` ist umgezogen

**Dieses Repository ist archiviert.** Der Skill liegt jetzt in
[`mcp-audit`](https://github.com/malkreide/mcp-audit-skill), unter
[`skills/mcp-data-source-probe/`](https://github.com/malkreide/mcp-audit-skill/tree/main/skills/mcp-data-source-probe).

```bash
git clone https://github.com/malkreide/mcp-audit-skill.git
cp -r mcp-audit-skill/skills/mcp-data-source-probe ~/.claude/skills/mcp-data-source-probe
```

Der Verzeichnisname muss `mcp-data-source-probe` lauten — die Skill-Erkennung nutzt ihn.

## Warum

Fünf Repositories trugen die MCP-Qualitätskette, jedes mit eigenem
Prüfgerüst: vier Kopien derselben Registry, desselben Runners, derselben
Ruff-Gates. Die Zusammenführung hat daraus **zwei** gemacht — `mcp-audit` für
den Katalog und alle vier Skills, `mcp-continuous-auditor` für die Laufzeit,
die sie immer wieder fährt.

Was der Zusammenzug gebracht hat, gemessen statt behauptet: ein Gerüst statt
vier, 53 Registrierungen auf 26 Implementierungen, und der
Katalog-Drift-Apparat (640 Zeilen Wochenabruf, gepinnter Commit,
Umgebungsvariablen) ist weg — die Tabelle und der Katalog, den sie
beschreibt, liegen jetzt im selben Commit, und damit ist die Abweichung eine
Eigenschaft des Diffs statt der verstrichenen Zeit.

Der vollständige Nachweis steht in
[`docs/consolidation/MERGE-PLAN.md`](https://github.com/malkreide/mcp-audit-skill/blob/main/docs/consolidation/MERGE-PLAN.md).

## Was hier bleibt

Die Geschichte — jeder Commit, jedes Release bis **v1.7.0**, jeder Tag.
Das Archivieren hält sie lesbar; genau deshalb wurde dieses Repository
archiviert und nicht gelöscht. Die `CHANGELOG.md` daneben endet bei
v1.7.0; ab dort laufen die Einträge dieses Skills weiter in
[`skills/mcp-data-source-probe/CHANGELOG.md`](https://github.com/malkreide/mcp-audit-skill/blob/main/skills/mcp-data-source-probe/CHANGELOG.md).

Seine Prüfungen laufen ebenfalls weiter, als Suite `probe` — `9`
Stück, gefahren von `python -m tools.harness --suite probe` neben den drei
anderen. Die, die in dieser Zahl fehlen, sind nicht gestrichen worden: Sie
fragten nach dem *Repository* statt nach dem Skill, und in einem Repository
gibt es sie einmal statt viermal. Jede Lücke steht mit ihrem neuen Ort in der
`ABSORBED`-Tabelle jener Suite.

## Issues und Pull Requests

Bitte bei [`mcp-audit`](https://github.com/malkreide/mcp-audit-skill/issues) eröffnen. Dieses Repository ist
schreibgeschützt.
