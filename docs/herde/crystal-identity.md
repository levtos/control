# Crystal Identity – Visuelles System für Kaleido

Version 1.0 · Arbeitskanon für Design-Pilotphase. Ergänzt [Weltenbuch](weltenbuch.md), [Legende](legende.md) und [Bildprompts](bildprompts.md). Keine Produktionsfreigabe für Assets.

## 1. Gestaltungsprinzip

Organischer Futurismus, ungefähr 2300: glaubwürdige außerirdische Biologie und elegant entwickelte Kristalltechnologie. Freundliche, ruhige, bewohnte Welt statt Cyberpunk, mittelalterlicher Fantasy oder glänzender Spielzeugästhetik. Die technische Funktion wird abstrakt dargestellt, nicht durch heutige Glühbirnen, Thermostate, analoge Wecker, Schlüssel oder Steckdosenleisten.

Drei unabhängige Identitäten: Herkunft und Körper (Fell, Horn, Gesicht), Beruf (Resonanzkristall und Symbol) und Persönlichkeit (Frisur, Kleidung, Pose, Lebensphase). Das Horn ist ein natürliches Körpermerkmal; Farbe und Form müssen nicht zur beruflichen Kristallfarbe passen. Damit bleiben Berufe wechselbar und Verwandtschaften glaubwürdig.

## 2. Markenebenen

- **Kaleido:** vorhandenes Sechseck mit sechs farbigen Dreiecken bleibt Ausgangspunkt; Avatar als eigenständige Personifikation. Nicht ungefragt ersetzen.
- **Kaleido-Kern:** sechs radial verbundene kristalline Segmente mit zentralem Knoten; internes Architekturmotiv, kein neues Produktlogo und kein weiteres Maskottchen.
- **Prisma:** eigenständiges Berg-/Kristallmotiv; produktiv vorhandene Assets zunächst inventarisieren und bewahren. Talpa bekommt ein separates Charakteremblem, nicht automatisch ein neues Prisma-App-Logo.
- **Orbis:** Mondstein mit verteilter Umlauf-/Signalstruktur; Bibliothekarin als Figur. Keine zusätzliche technische App aus dem Motiv ableiten.
- **Cosmo:** kreisförmiger Campus mit zentralem Berg und wenigen umliegenden Instituten, optionales Welt-/Oberflächenmotiv. Kein Leuchtturm.
- **Atlas:** planetengroße künstliche Raumstation mit segmentierter Hülle; Szenensymbol, kein Ersatz für das Home-Assistant-Logo. Kein eigener Avatar erforderlich.

## 3. Modulzeichen

Die Crystal Identity kombiniert facettierte Kristalle mit einer lesbaren, individuellen Funktionssilhouette. Die exakten Steinfarben sind Startwerte; sie müssen in Hell und Dunkel sichtbar sein und sind keine Statusfarben.

| Figur | Stein | Markenfarbe | Schliff / Form | Funktionszeichen |
|---|---|---|---|---|
| Talpa | Bergkristall | #BCCCDC | länglicher klarer Quarz, asymmetrisch | zwei offene Analyseklammern |
| Orbis | Mondstein | #9BA6C8 | ovaler Cabochon, milchig | zwei Umlaufbahnen mit Signalpunkten |
| Anima | Karneol | #D87436 | abgerundeter Dreiecksschliff | konzentrische unterbrochene Erfassungsringe |
| Calora | Rubin | #C63360 | breiter Kissenschliff | zwei gegenläufige warme und kühle Strömungsbögen |
| Luma | Citrin | #C6A426 | sechseckiger facettierter Schliff | aufgefächerte Lichtstrahlen |
| Umbra | Peridot | #77983A | länglicher rechteckiger Schliff | zwei unterschiedlich geöffnete Lichtlamellen |
| Somnus | Saphir | #4A78C2 | sanfter Tropfenschliff | Mondbogen und kleiner Tagesstern |
| Fabula | Amethyst | #9761CE | asymmetrischer Oktagonschliff | Klangwelle und zwei Bildrahmenecken |
| Porta | Tigerauge | #956637 | ovaler gebänderter Stein | geöffneter Portalrahmen |
| Mira | Aquamarin | #269AA8 | rechteckiger Stufenschliff | räumliches Projektionsfeld |
| Voltus | Sonnenstein | #B87333 | markanter Rautenschliff | zwei verzweigte Energiepfade |
| Kalenda | Jade | #3FA98C | rundlicher polierter Stein | Zeitbogen mit drei Markierungen |
| Kaleido | vielfarbig | bestehendes Logo | sechs Facetten | bestehendes Sechseck; kein neuer Einzelstein |

Der Grundaufbau ist ein Stein plus Funktionssilhouette. Keine zwei Module dürfen allein durch Farbe unterscheidbar sein. Kristalle brauchen keine einheitliche Schliffform; Mondstein und Tigerauge dürfen etwa glatte, polierte Oberflächen haben.

## 4. Logo-Dateien und UX

- Transparenter Hintergrund über die gesamte Fläche außerhalb des Motivs. Keine feste Petrol-Kachel, kein weißer oder schwarzer Hintergrund, keine eingebauten UI-Karten.
- Markenversion: dezente Facetten und kontrollierte Farbverläufe, saubere Konturen, keine Texte, keine externen Schatten oder Neonhalos. Ziel: quadratisches 1254 × 1254 PNG, tatsächliche Maße nach Erzeugung prüfen und ggf. sauber skalieren.
- Reduzierte Variante: klarer Pfadaufbau als echtes SVG (nicht eingebettetes Rasterbild), möglichst einfache Geometrie, optionale einfarbige Version per currentColor. Für Navigation auf 16/20/24/32 px prüfen; bei Bedarf vereinfachen, nicht nur verkleinern. Bildgenerator liefert keinen garantiert editierbaren SVG-Pfad; Vektorisierung separat.
- Markenlogos sind von Lucide-Bedienicons zu unterscheiden. Statusfarben bleiben semantische UX-Tokens. Poppy One, Graphit und individuell einstellbare Themes bleiben unverändert. Kein Eingriff in UX/Designsystem durch dieses Briefing.
- Hell-/Dunkelprüfung auf neutralen Flächen (z. B. #F5F6F9 und #14151B); bei Bedarf getrennte optische Varianten oder adaptive Konturen. Kein farbabhängiger Informationsverlust.
- Export: PNG mit echtem Alpha, saubere Randpixel ohne matte Hintergrundfarbe; SVG für reduzierte Zeichen nach Freigabe. Bestehende Assets nicht überschreiben. Namenskonvention Vorschlag `luma-brand.png`, `luma-mark.svg`, `luma-avatar.png`; keine technische Modul-ID ändern.

## 5. Maskottchen

- Aufrechter humanoider Körper mit anatomisch glaubwürdigen Armen, Händen (greiffähige Finger mit hufartigen Endgliedern als möglicher Speziesstandard), equinem Kopf, einem Horn, Schweif und sichtbaren Hufen. Keine Menschen in Kostümen, keine gewöhnlichen Vierbeiner. Realistische Fellstruktur, natürliche Augen, keine riesigen Cartoonaugen.
- Ein erwachsener, hochwertiger, semi-realistischer Sci-Fi-Concept-Art-Stil. Die vorhandenen sechs Referenzfiguren zeigen Rollen, Frisuren und Körpersprache; alter Glanz und uniforme Cremefarbe sind keine Vorlage für den neuen Renderstil. Kein plastischer Hochglanz, keine übertriebene Muskel- oder Sexualdarstellung.
- Fell, Mähne, Horn und Augen folgen dem Weltenbuch. Unterschiedliche individuelle Gesichter und Staturen; nicht alle dieselbe Anatomievorlage. Körperliche Vielfalt nicht an Herkunft oder Fachgebiet binden.
- Individuelle zeitlose zivile Arbeitskleidung, hochwertige matte Textilien, funktionale Schnitte, subtile organisch-technische Details. Keine einheitliche Raumflottenuniform, keine Pflicht zu Petrol, keine reinen Kostüme für den Beruf. Kleidung und Pose transportieren Persönlichkeit, nicht sexuelle Orientierung.
- Ein persönliches kristallines Instrument zeigt das Fachgebiet. Es darf in einer kleinen Fassung über der Hand schweben, als Armband getragen oder bedient werden. Keine großen Computer im freigestellten Porträt. Kleines Brust-/Kragenemblem entspricht dem freigegebenen Zeichen; keine Pflicht zu einer runden Kachel oder zu einem gestickten Patch.
- Freigestellte Ganzkörperansicht, 2:3 Zielverhältnis, Zielmaß 1024 × 1536 oder größer bei gleichem Verhältnis; Horn, Hufe, Schweif und Instrument komplett im Bild. Echtes Alpha, keine Bodenfläche, kein Schlagschatten, kein Text, keine Effekte außerhalb der Figurensilhouette. Lokale Projektion nur kompakt und klar. Szenenbilder separat.

## 6. Pilot und Abnahme

1. Talpa, Orbis und Luma: zuerst Markenlogo und reduzierte Silhouette. Luma ist Referenz für Fachmodule, Talpa für Prisma, Orbis für Informationstransport.
2. Dieselben drei Figuren: Logo als Emblemreferenz, vorhandene Altfigur nur für persönliche Merkmale. Wenn erforderlich gemeinsam eine Spezies-/Stilreferenz erzeugen. Danach Familien- und Körpervielfalt anhand Calora, Porta und Fabula als zweite Runde prüfen.
3. Kaleido-Avatar als eigene Markenebene prüfen; erst dann übrige Figuren. Atlas und Cosmo als eigenständige Weltszenen nach dem Figurenstil.
4. Check: erkennbare Rollen ohne Text, visuelle Unterschiede im Graustufentest, gleiche Spezies ohne Klonwirkung, natürliche Fellfarben, Hell/Dunkel, 24-px-Erkennung, transparenter Rand, vollständige Figur, Emblem passt zum Logo, keine unerwünschten Gegenwartsgeräte, keine Stereotypisierung.
5. Benni bestätigt Piloten; danach finaler Produktionscheckpoint und gesonderte Übernahme in die Repositories. Keine automatische Änderung von PR #80 oder produktiven Assets.
