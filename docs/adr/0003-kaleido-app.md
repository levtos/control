# ADR 0003: Kaleido – gemeinsame App für Einhörner, Cosmo und Umbrella-UX

- Status: beschlossen
- Datum der Entscheidung: 2026-12-06 (Benni)
- Aktives Tracking: [Levtos/control#76](https://github.com/Levtos/control/issues/76)
- Bezug: [ADR 0001](0001-ux-frontend-standard.md) (teilweise abgelöst),
  [ADR 0002](0002-github-only-governance.md)
- Name: „Kaleido“ (Entscheidung 06.12.2026; Arbeitsname war „Gehege“). Bild: Prisma zerlegt das Licht in Farben, Kaleido setzt die farbigen Einhörner zu einem Bild zusammen. Kaleido ist ein Ort, kein eigenes Einhorn.

## Kontext

- Eigene Integrationen laufen im Prozess und in der Event-Loop von Home
  Assistant Core. Ein hängendes oder blockierendes Einhorn bremst ganz Home
  Assistant aus.
- Jedes Update einer Integration erfordert einen Core-Neustart, der alle
  Integrationen mit neu startet. Laut Supervisor-Log startete Core vom
  26.11. bis 06.12.2026 26-mal (ca. 2,5-mal pro Tag, gehäuft in
  Arbeitssitzungen). Jedes Mal hätten integrationsbasierte Einhörner ihre
  Timer, Rampen und Sperrzeiten verloren.
- Apps laufen in eigenen Containern. Sie überstehen Core- und
  Supervisor-Updates; nur ein OS-Update oder ein Neustart des Hosts startet
  alles neu.
- Prisma (App plus Brücke Traber) hat das Muster „Logik in der App, dünne
  Brücke in Core“ bereits im Betrieb bewährt.

## Entscheidung

1. **Kaleido-App.** Alle fachlichen Einhörner (u. a. Pinsel, Funkel, Schlummer,
   Kuschel, Träller) laufen gemeinsam in einer eigenständigen
   Home-Assistant-App. Jedes Einhorn ist ein eigenes Modul (eigener Ordner)
   mit klarer Grenze; Änderungen und Tests betreffen nur das jeweilige Modul.
   Eine App pro Einhorn bleibt ausgeschlossen.
2. **Prisma bleibt getrennt.** Prisma ist die eigenständige App für die
   Wahrheit und wird nicht um Einhörner, Cosmo oder die Umbrella-UX erweitert.
3. **Cosmo lebt in Kaleido.** Der Ausführer existiert als Code einmal und läuft
   je Einhorn als benannte Instanz (z. B. „Funkel-Cosmo“), damit Logs und
   Diagnose die beteiligte Fachlogik zeigen. Cosmo löst Home-Assistant-Aktionen
   direkt über die Core-API der App aus (Supervisor-Proxy). Während eines
   Core-Neustarts sammelt Cosmo keine Befehle, um sie nachzuholen; nach der
   Rückkehr von Core setzt er einmal den aktuellen Sollzustand.
4. **Traber bleibt Integration und ist Postbote.** Traber ist der einzige
   eigene Code in Core. Er spiegelt die Entitäten von Prisma und Kaleido nach
   Home Assistant und meldet Änderungen an diesen Entitäten zurück. Er
   entscheidet nichts, führt keine Aktionen aus und hat keine eigene UX. Es
   gibt einen Traber für beide Apps, keinen Zwilling.
5. **Umbrella-UX in Kaleido.** Die gemeinsame Oberfläche der Einhörner wird
   von Kaleido über Ingress bereitgestellt und wie Prisma mit React gebaut.
   Prisma behält seine eigene Oberfläche; die Umbrella-UX verlinkt darauf und
   baut sie nicht nach.

## Abgelöste Regeln

- Die Regel „eine Integration pro Fachbereich“ (Chat vom 15.11.2026) wird
  ersetzt durch „ein Modul pro Fachbereich in Kaleido“.
- ADR 0001 gilt für Kaleido nicht in den Punkten „fachliche Backends als
  eigenständige native Integrationen“, „kein gemeinsamer Docker- oder
  LXC-Backend-Ersatz“ und „eingefrorener Svelte-Stack“. Für die übrigen
  Integrationen bleibt ADR 0001 unverändert gültig.

## Folgen und Kosten

- Kaleido braucht eine eigene Websocket-Verbindung zu Home Assistant, die
  Verbindungsabbrüche ruhig verkraftet (kein Neuverbinden in Schleifen).
- Jedes Kaleido-Update startet alle Einhörner neu (Sekunden), danach setzt
  Cosmo den Sollzustand.
- Die Umbrella-UX ist während eines Core-Neustarts nicht erreichbar, weil
  Ingress über Core läuft; die Einhörner laufen weiter.
- Ein Fehler in Traber betrifft die Entitäten beider Apps.
- Gegen das Risiko einer wachsenden Sammel-App („Bennys Toolbox“) schützen nur
  harte Modulgrenzen und modulbezogene Tests.

## Offen

- Verbindung Kaleido ↔ Prisma: Prisma-API oder lesende Datenbankrolle. Fest
  steht nur, dass sie nicht über Home-Assistant-Entitäten läuft.
- Vor dem Cosmo-Lastenheft klären, ob der Core-Proxy der Apps vom Ende der
  SUPERVISOR_TOKEN-Nutzung über das Netzwerk in Home Assistant 2027.6.0
  betroffen ist.
- Interner Aufbau von Traber (getrennte Postfächer je App, gebündeltes Senden)
  gegen den heutigen Traber-Code prüfen.
- Zeitpunkt des Umzugs von Pinsel (heute `benni_scene_presets`) nach Kaleido.
