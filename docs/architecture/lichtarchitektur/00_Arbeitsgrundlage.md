# Lichtarchitektur – Arbeitsgrundlage für Pinsel und Funkel

Stand **4. Dezember 2026** · Architekturgespräch und Audit

## Was bereits belastbar ist

- **Pinsel.** Scene Presets besitzt heute den gestalterischen Katalog und die Ausführung. RGB/XY und Kelvin, Sweep, parallele disjunkte Szenen, Off-/Effekt-Bindings, Zielauflösung und Preview sind bestehende Funktionen. Für die Architekturrunde geht es um die Vollständigkeit des Looks und die Überführung der technischen Ausführung. [Pinsel-Inventar](01_Pinsel_Funktionsinventar.md), [Ist/Soll](05_Ist_Soll_Abgleich.md)
- **Funkel.** Light Policy besitzt bereits eine feste Prioritätskette, konfigurierbare Nebenregeln, Themen×Tagesphasen, Helligkeitsprofile, getrennte Ausführungsgates und eigene Flur-/Bad-/Ring-Controller. Die bestätigte Phase-4-Policy ändert unter anderem Pre-Sleep, TMC/manual_off, die Eltern-Presence und die Qualität der Eingänge. [Funkel-Inventar](02_Funkel_Funktionsinventar.md), [Regelmatrix](03_Funkel_Regelmatrix.md), [Entscheidungen](04_Bestaetigte_Architekturentscheidungen.md)
- **Architekturgrenze.** Prisma liefert Fakten, Traber projiziert, Pinsel definiert, Funkel entscheidet und Cosmo führt aus. Prisma #259 beschreibt die Katalogsynchronisierung noch mit Pinsel als Ausführer. Diese Übergabefrage ist offen und für Pinsel früh zu besprechen. [Prisma #259](https://github.com/levtos/prisma/issues/259), [Cosmo #2](https://github.com/levtos/cosmo/issues/2), [Ist/Soll](05_Ist_Soll_Abgleich.md)
- **Betriebsstand.** Scene Presets v0.1.5 und Light Policy v0.3.12 sind auf Produktivinstanz installiert und geladen. Ihre Release-Tags zeigen jeweils auf den aktuellen GitHub-main-Commit. Die installierten Fassungen beweisen keine positive Abnahme des PS5-Falls oder des Aqara-Stoppfalls. [Betriebsnachweis](08_Quellenverzeichnis.md#betriebsnachweis), [Fehler und Abnahmen](06_Bekannte_Fehler_und_Issues.md)

## Lesereihenfolge

| Dokument | Inhalt |
|---|---|
| [01 Pinsel](01_Pinsel_Funktionsinventar.md) | Szenen, Looks, Zielarten, Ausführung, Bedienung, Daten und technische Grenzen |
| [02 Funkel](02_Funkel_Funktionsinventar.md) | Eingänge, Helligkeit, Look-Auflösung, Persistenz, Flows, UI und Schnittstellen |
| [03 Funkel-Regelmatrix](03_Funkel_Regelmatrix.md) | Priorität, Bedingungen, Ziele, Ausnahmen, Gates und Reset |
| [04 Bestätigte Entscheidungen](04_Bestaetigte_Architekturentscheidungen.md) | Betreiberbeschlüsse und historisch belegte Zielgrenzen |
| [05 Ist/Soll](05_Ist_Soll_Abgleich.md) | Verhalten, notwendige Änderungen und ungelöste Widersprüche |
| [06 Fehler und Issues](06_Bekannte_Fehler_und_Issues.md) | Ursachen, Fixes, Regressionstests und verbleibende Live-Gates |
| [07 Offene Entscheidungen](07_Offene_Entscheidungen.md) | Gesprächspakete, zuerst Pinsel, anschließend Funkel und Cosmo-Schnitt |
| [08 Quellen und Vollständigkeit](08_Quellenverzeichnis.md) | Commit- und Betriebsstände, historische Grundlagen und Zugriffslücken |
| [09 Vorgangsindex](09_Vorgangsindex.md) | Vollständiger GitHub-REST-Index beider Integrationen und Release-Referenzen |

**Leseschlüssel.** **IST** ist belegter Bestand. **SOLL** ist ausdrücklich bestätigte Entscheidung. **DELTA** ist die notwendige Änderung gegenüber dem IST. **BUG** ist ein belegter technischer oder beobachteter Fehler. **OFFEN** erfordert eine Betreiberentscheidung. **VORSCHLAG** ist eine unbestätigte Option. **LEGACY** bezeichnet verworfene oder abzulösende Semantik. **UNGEKLÄRT** bezeichnet eine Evidenzlücke. Standortbezogene Konfiguration bleibt geschützt.

Für die erste Runde dient [P1 · Szenen, Palette und Kelvin](07_Offene_Entscheidungen.md) als Einstieg. Danach folgen Look/Targets/Referenzen und die technische Übergabe der dynamischen Funktionen. Diese Fassung liegt im Kontrollrepo. Historische Originale sind im separaten, zugriffsbeschränkten Quellenarchiv verlinkt. [GitHub-Quellenarchiv](https://github.com/levtos/licht-architektur-quellen)
