# ADR 0003: Kaleido – gemeinsame App für Einhörner und Umbrella-UX

- Status: beschlossen
- Datum der Entscheidung: 2026-12-06 (Benni)
- Aktives Tracking: [Levtos/control#76](https://github.com/Levtos/control/issues/76)
- Bezug: [ADR 0001](0001-ux-frontend-standard.md) (teilweise abgelöst),
  [ADR 0002](0002-github-only-governance.md)
- Name: „Kaleido“ (Entscheidung 06.12.2026; Arbeitsname war „Gehege“). Bild: Prisma zerlegt das Licht in Farben, Kaleido setzt die farbigen Einhörner zu einem Bild zusammen. Kaleido ist ein Ort, kein eigenes Einhorn.
- Änderung 07.12.2026: Punkt 3 neu gefasst (Cosmo entfällt, gemeinsamer Sendeweg im Kaleido-Kern).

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
   Home-Assistant-App. Jedes Einhorn ist ein eigenes Modul mit klarer
   Grenze, umgesetzt als Plugin mit eigenem Repo (Punkt 7); Änderungen und
   Tests betreffen nur das jeweilige Modul.
   Eine App pro Einhorn bleibt ausgeschlossen.
2. **Prisma bleibt getrennt.** Prisma ist die eigenständige App für die
   Wahrheit und wird nicht um Einhörner, den Sendeweg oder die Umbrella-UX erweitert.
3. **Gemeinsamer Sendeweg im Kaleido-Kern, kein eigener Ausführer.** Jedes
   Modul schickt Home-Assistant-Aktionen ausschließlich über einen gemeinsamen
   Sendeweg im Kern von Kaleido. Er löst die Aktion direkt über die Core-API der
   App aus (Supervisor-Proxy), meldet jede automatische Aktion bei Prisma an
   (Herkunft Automatik/manuell, Prisma#176), protokolliert sie mit dem Namen
   des Moduls und prüft nach einer Frist die Wirkung anhand der Prisma-Fakten.
   Abweichungen meldet er dem Modul; was daraus folgt, entscheidet das Modul.
   Abläufe (Rampen, Farbwechsel, Lautstärkeverläufe) spielt jedes Modul selbst
   ab. Gemeinsamer Code entsteht erst, wenn ein zweites Modul denselben
   Baustein wirklich braucht. Ein Testmodus ist der Modulschalter des
   jeweiligen Moduls. Während eines Core-Neustarts sammelt der Sendeweg keine
   Befehle; nach der Rückkehr von Core setzen die Module einmal ihren
   aktuellen Sollzustand. Die frühere eigene Komponente „Cosmo“ entfällt
   (Entscheidung 07.12.2026, Levtos/cosmo#2).
4. **Traber bleibt Integration und ist Postbote.** Traber ist der einzige
   eigene Code in Core. Er spiegelt die Entitäten von Prisma und Kaleido nach
   Home Assistant und meldet Änderungen an diesen Entitäten zurück. Er
   entscheidet nichts, führt keine Aktionen aus und hat keine eigene UX. Es
   gibt einen Traber für beide Apps, keinen Zwilling.
5. **Umbrella-UX in Kaleido.** Die gemeinsame Oberfläche der Einhörner wird
   von Kaleido über Ingress bereitgestellt und wie Prisma mit React gebaut.
   Prisma behält seine eigene Oberfläche; die Umbrella-UX verlinkt darauf und
   baut sie nicht nach.
6. **Sprache Python** (Entscheidung Benni 07.12.2026). Kaleido wird wie Prisma
   und Traber in Python (asyncio) gebaut. Grundlage: Home Assistant Core
   (Python 3.14) verarbeitet alle 1.894 Entitäten der Wohnung mit im Mittel
   ≈ 2,6 % eines CPU-Kerns (gemessen 07.12.2026 über ≈ 5,5 Stunden); Kaleidos
   Last, auch mit 20–26 Modulen, liegt weit darunter. Grenzen setzen eher die
   Funknetze und das Design als die Sprache. Verbindliche Bauregeln ab dem
   ersten Modul:
   1. Auf der Event-Loop wird nicht lange gerechnet; rechenintensive Arbeit
      läuft in einem eigenen Prozess. Schwere Wahrheiten berechnet Prisma.
   2. Nur Änderungen werden verarbeitet; kein Neuberechnen oder Speichern
      ganzer Bestände.
   3. Jedes Modul hat eine eigene Aufgabe mit begrenzter Warteschlange
      (neuester Wert gewinnt); der Sendeweg drosselt und bündelt.
   4. Die Latenz wird je Modul von Anfang an gemessen und in der Diagnose
      angezeigt.
   5. Speichern nach den Prisma-Learnings: Kaleido nutzt PostgreSQL (wie
      Prisma). Jedes Modul besitzt seine eigenen Tabellen (eigenes Schema bzw.
      Präfix), keine gemeinsame Sammeltabelle. Gespeichert wird zeilenweise:
      ein Eintrag ist eine Zeile, eine Änderung schreibt nur die geänderte
      Zeile. Keine ganzen Zustände oder Kataloge als JSON-Block, kein
      Neuschreiben ganzer Bestände. Laufende Werte werden gebündelt
      geschrieben, nicht bei jeder Zustandsänderung einzeln. Der Start lädt
      nur, was das Modul braucht, ohne lange Migrationsläufe.
   Wird ein Modul rechenintensiv, bekommt es einen eigenen Prozess. Die
   Sprachfrage wird nur neu geöffnet, wenn diese Regeln eingehalten sind und
   gemessene Latenzen die Ziele trotzdem verfehlen. Go und Rust wurden
   erwogen und für jetzt verworfen.
7. **Plugin-Plattform** (Entscheidung Benni 08.12.2026, gegengeprüft mit
   ChatGPT). Kaleido ist Infrastruktur; Fachlogik liegt ausschließlich in
   Plugins, der Kern enthält keine.
   - Jedes Plugin hat ein eigenes Repo mit eigener CI, Version und eigenem
     Release. Funkel und Pinsel starten in neuen Repos;
     `benni_light_policy` und `benni_scene_presets` bleiben bis zur
     verifizierten Ablösung wartbar und werden danach archiviert.
   - Plugins bauen gegen ein versioniertes SDK (eigenes Paket im
     Kaleido-Repo) und importieren nur dieses. Gemeinsame Bibliotheken legt
     das Runtime-Profil des Kerns fest; alle aktiven Plugins müssen
     zueinander kompatibel sein, weil sie in einem Prozess laufen.
   - Installation und Update laufen über Kaleido mit kontrolliertem
     Neustart. Ein fehlgeschlagenes Update wird automatisch zurückgerollt,
     auch wenn Kaleido dadurch nicht mehr vollständig startet.
     Datenbankmigrationen sind nur rückwärtskompatibel erlaubt.
   - Fehlerisolierung ist ein Ziel, keine Garantie: interner Monitor,
     Stall-Wächter in eigenem Thread, Supervisor-Watchdog. Nicht eindeutig
     zuzuordnende Ursachen gelten als `unknown`.
   - Rechenintensive Plugins erhalten bei Bedarf einen Unterprozess im
     Kaleido-Container, keine eigenen Container oder Apps.
   - Gemeinsamer React-Rahmen; Plugins liefern deklarative Oberflächen oder
     eigene Ansichten.
   - PostgreSQL wie bei Prisma: derselbe Server, eigene Datenbank und Rolle,
     Sicherung per `pg_dump` mit Restore-Test.

   Details regelt das Lastenheft Grundgerüst. Maßstab für den Bau: zügig zu
   einer nutzbaren Version, Qualität über Tests und Messwerte, keine
   Absicherung gegen sehr unwahrscheinliche Fälle.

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
- Jedes Kaleido-Update startet alle Einhörner neu (Sekunden), danach setzen
  die Module ihren Sollzustand.
- Die Umbrella-UX ist während eines Core-Neustarts nicht erreichbar, weil
  Ingress über Core läuft; die Einhörner laufen weiter.
- Ein Fehler in Traber betrifft die Entitäten beider Apps.
- Gegen das Risiko einer wachsenden Sammel-App („Bennys Toolbox“) schützen nur
  harte Modulgrenzen und modulbezogene Tests.

## Offen

- Verbindung Kaleido ↔ Prisma: Prisma-API oder lesende Datenbankrolle. Fest
  steht nur, dass sie nicht über Home-Assistant-Entitäten läuft.
- Vor dem Bau des Sendewegs klären, ob der Core-Proxy der Apps vom Ende der
  SUPERVISOR_TOKEN-Nutzung über das Netzwerk in Home Assistant 2027.6.0
  betroffen ist.
- Interner Aufbau von Traber (getrennte Postfächer je App, gebündeltes Senden)
  gegen den heutigen Traber-Code prüfen.
- Zeitpunkt der Ablösung von `benni_scene_presets` und `benni_light_policy`
  durch die Plugins Pinsel und Funkel.
