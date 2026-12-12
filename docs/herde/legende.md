# Die Legende von Kaleido

Es war einmal eine Sonne, die hieß Home Assistant. Sie schien jeden Tag über das ganze Land, und ihr Licht kam überall hin. Aber es war weißes Licht. Man sah ihm nicht an, was es bedeutete: Ob jemand zu Hause war, ob es Abend wurde, ob ein Fenster offen stand – alles steckte darin, aber durcheinander.

Mitten im Land stand ein Berg, der hieß Prisma. Jeden Abend wurde das Licht des Tages im Berg zu Stein, und so wuchs der Berg ein kleines Stück. Tief in seinem Inneren lagen Kristalle in allen Farben. Und selbst wenn die Sonne einmal hinter Wolken verschwand, fiel Regen auf den Berg und ließ ihn weiterwachsen.

Am Fuß des Berges arbeitete Professor Talpa mit seinem Team. Talpa war Archäologe. Mit Pinsel, Hammer und viel Geduld grub er die Kristalle aus, und sein Team schliff sie, bis jeder Stein klar war. Jeder geschliffene Stein trug eine Wahrheit in sich: „Benni ist zu Hause.“ „Es ist Abend.“ „Das Fenster ist offen.“

Damit die Sonne und der Berg sich verstehen, gibt es Orbis. Orbis kreist wie ein Mond unermüdlich zwischen der Sonne und dem Berg hin und her. Er bringt die Neuigkeiten der Sonne zum Berg und erzählt der Sonne, was der Berg weiß.

Rund um den Berg liegt das Land Kaleido, mit Wiesen, Feldwegen und Straßen. Das Land hat auch eine Gestalt: Wer Kaleido begegnet, trifft eine ruhige Frau mit einem Kaleidoskop. Darin sieht sie alles, was im Land geschieht, als schönes Muster. In ihrer dunklen Mähne funkeln kleine Splitter aus dem Berg Prisma.

Im Land liegt die kleine Stadt Cosmo. Dort wohnt die Herde, und jedes Einhorn hat sein eigenes Haus. Wer die Stadt besucht, kann bei jedem Einhorn hineinschauen, sehen, was es gerade tut, und ihm sagen, wie man es gern hätte. Jeden Tag bringt Talpas Team die geschliffenen Steine in die Stadt. Die Einhörner lesen darin, was in der Welt los ist, und entscheiden, was zu tun ist.

Jedes Einhorn hat eine Aufgabe, eine eigene Farbe und einen Edelstein, der in seinem Werkzeug steckt:

- Anima spürt, wer zu Hause ist. Ein Karneol glüht in ihrer Lupe.
- Calora sorgt für Wärme. Ein Rubin sitzt mitten im Drehknopf seines Thermostats.
- Luma macht Licht. In ihrer Glühbirne leuchtet ein Citrin.
- Umbra schenkt Schatten, wenn die Sonne zu grell ist. Ein Peridot schmückt seine Sonnenbrille.
- Somnus bringt alle ins Bett und weckt sie wieder. Im Wecker funkelt ein Saphir.
- Fabula erzählt Geschichten: Musik, Filme, Serien und Spiele. Ein Amethyst steckt in den Kopfhörern.
- Porta wacht über die Tür. Im großen Schlüssel sitzt ein Tigerauge.
- Mira zeigt allen an der Wand, was los ist. Ein Aquamarin ziert sein Tablet.
- Voltus prüft jede Steckdose, gewissenhaft wie ein alter Elektromeister. Im Schalter seiner Steckdosenleiste glitzert ein Sonnenstein.
- Kalenda kennt jeden Termin. Ein Stück Jade hält ihren Kalender zusammen.

Am Rand der Stadt steht ein Leuchtturm. Wenn ein Einhorn etwas entschieden hat, bringt es seinen Stein dorthin. Der Leuchtturm hält ihn vor seine Flamme, und ein Lichtstrahl in der Farbe des Steins steigt zur Sonne auf. Die Sonne sieht den Strahl und tut, worum sie gebeten wird: Sie macht Licht, dreht die Heizung auf oder öffnet die Tür. An der Farbe des Strahls erkennt jeder, welches Einhorn ihn geschickt hat. Und alles, was geschieht, schreibt der Leuchtturmwärter in sein Logbuch.

So arbeiten alle zusammen: Die Sonne scheint, der Berg wächst, Talpa gräbt Wahrheiten aus, Orbis hält Sonne und Berg verbunden, die Einhörner in Cosmo entscheiden, und der Leuchtturm sagt es der Sonne.

Und wenn eines Tages ein neues Einhorn nach Kaleido kommt, sucht es sich eine Farbe, einen Edelstein für sein Werkzeug und eine Aufgabe, die noch niemand hat, und bekommt ein eigenes Haus in Cosmo.

---

## Was das in echt bedeutet

| In der Geschichte | In echt |
|---|---|
| Sonne | Home Assistant, die Smart-Home-Zentrale mit allen Geräten und Sensoren |
| Berg Prisma | Prisma, die App, die alle Messwerte sammelt und speichert |
| Regen | Zigbee-Sensoren funken direkt an Prisma, auch wenn Home Assistant gerade neu startet |
| Professor Talpa und sein Team | Prismas Logik, die aus Messwerten klare Wahrheiten macht (Talpa = die Figur von Prisma, das Team = interne Verarbeiter, nur Statisten) |
| geschliffener Stein | eine Wahrheit, z. B. „jemand ist zu Hause“ |
| Orbis | die Brücke zwischen Home Assistant und Prisma (bisher Traber) |
| Land Kaleido + Figur Kaleido | Kaleido, die Plattform, auf der alle Einhörner laufen |
| Stadt Cosmo | die Oberfläche von Kaleido, in der man jedes Einhorn ansehen und einstellen kann |
| Einhörner | die einzelnen Module, die entscheiden (Heizung, Licht, Rollos …) |
| Leuchtturm + Logbuch | der Kaleido-Kern: schickt die Entscheidungen an Home Assistant und protokolliert alles |
| Farbe des Lichtstrahls | woran man erkennt, welches Modul eine Aktion ausgelöst hat |

---

## Anhang für die Umsetzung

### Die Herde

| Name | bisher | Aufgabe | Stein | Mähnenfarbe | Werkzeug (mit Stein) |
|---|---|---|---|---|---|
| Professor Talpa | Wuschel/Prisma-Figur | Archäologe am Berg Prisma | Bergkristall | Regenbogen | Pinsel und kleiner Hammer; legt Kristalle frei |
| Kaleido | – | Avatar des Landes | Splitter aus allen Farben | tiefes Dunkelpetrol mit Kristallsplittern | Kaleidoskop aus Messing |
| Orbis | Traber | HA-Brücke | Mondstein | Silber mit buntem Schimmer `#A7B1B8` | Kuriertasche mit Nachrichten |
| Anima | Schnüffel | Anwesenheit | Karneol | Orange `#E8893A` | Lupe |
| Calora | Kuschel | Klima | Rubin | Himbeerrot `#B8396B` | Thermostat-Drehknopf |
| Luma | Funkel + Pinsel | Licht | Citrin | Zitronengelb `#D9CB2E` | Glühbirne |
| Umbra | Blinzel | Rollos | Peridot | Moos-/Olivgrün `#74873A` | Sonnenbrille |
| Somnus | Schlummer | Schlaf/Wecken | Saphir | Blau `#4A78C2` | Wecker (dazu Kissen) |
| Fabula | Träller | Media (Musik, Film, Serie, Gaming) | Amethyst | Violett `#8E6CC8` | Kopfhörer (dazu Popcorn-Eimer) |
| Porta | Pförtchen | Tür | Tigerauge | Braun `#9A6B45` | großer alter Schlüssel |
| Mira | Tabby | Wandtablet | Aquamarin | Aqua `#45BFC2` | Tablet |
| Voltus | Pluggy | Steckdosen | Sonnenstein | Kupfer | Steckdosenleiste (dazu Klemmbrett) |
| Kalenda | Callie | Kalender | Jade | Silber mit jadegrünen Strähnen, Jade `#3FA98C` | Terminkalender mit Stift |

Orte ohne Figur: Berg Prisma, Stadt Cosmo, Leuchtturm. Cosmo als Hund ist entfallen; der Name lebt als Stadt weiter. Pinsel geht in Luma auf.

### Bestehende Figuren (Aussehen übernehmen, nur Name, Stein und Werkzeug anpassen)

| Name | Ausstrahlung / Alter | Statur | Frisur | Outfit / Pose |
|---|---|---|---|---|
| Professor Talpa | dezent männlich, ca. 30 | mittelgroß | wild, voluminös, fluffig, Regenbogen | **neu:** Archäologe – Arbeitsweste mit Taschen, hochgekrempelte Ärmel, robuste Hose; legt mit dem Pinsel einen Kristall im Fels frei. Kein breitkrempiger Hut, keine Peitsche (sonst Indiana Jones). Für Szenenbilder optional sein Team (kleine Einhörner, die Steine schleifen) |
| Kaleido | weiblich, elegant, ca. 45 | mittelgroß, anmutig | kinnlanger Bob mit zwei dünnen Zöpfen, an den Enden Kristallsplitter | anthrazit Strickjacke, dunkle Bluse, dunkle Hose, Mosaik-Schal; schaut durch ein Kaleidoskop, andere Hand einladend geöffnet. Vorhandenes Bild gut, nur die Perlen werden Kristallsplitter |
| Orbis | dezent weiblich, Anfang 20 | groß, lange Beine, sportlich | hoher Pferdeschwanz | Laufshirt petrol, Laufshorts über Tights; rennt nach rechts |
| Anima | androgyn, ca. 40 | mittelgroß, schlank | zurückgekämmt, Seitenscheitel | dunkelsandfarbener Trenchcoat mit orangem Futter; späht nach links durch die Lupe |
| Calora | dezent männlich, ca. 50, väterlich | mittelgroß, gemütlich-kräftig | kurz, leicht zerzaust | dunkler Bordeaux-Strickpulli, Petrol-Schal, braune Cordhose; hält den Drehknopf mit beiden Händen |
| Luma | dezent weiblich, Ende 20 | groß, kräftig, anpackend | dicker Zopf über der Schulter | anthrazit T-Shirt und Arbeitshose, Lederschürze mit Werkzeuggürtel; hält die Glühbirne hoch (nur die Birne leuchtet) |
| Umbra | dezent männlich, Mitte 20 | mittelgroß | mittellang, Pony über einem Auge | dunkelsandfarbene Jacke, dunkle Jeans; schirmt die Augen mit der Hand gegen die Sonne ab |
| Somnus | androgyn, junger Erwachsener ca. 20 | groß, schlaksig | verstrubbelt unter der Schlafmütze | Petrol-Schlafanzug mit Monden, Schlafmütze; Kissen und Wecker, reibt sich ein Auge |
| Fabula | androgyn, Anfang 20 | klein, schlank | kurz, asymmetrisch | anthrazit Bomberjacke mit violettem Futter, Kopfhörer um den Hals, Popcorn-Eimer; wiegt sich zur Musik |
| Porta | dezent weiblich, über 60, Lesebrille | groß, sehr aufrecht | Dutt unter der Mütze | Petrol-Portiersuniform mit Messingknöpfen, knielanger Rock; dreht den Schlüssel in der Luft |
| Mira | Junge | – | – | spielt mit einem Tablet |
| Voltus | Opa-Elektromeister, graue Strähnen, Bart | korpulent, gemütlich | ordentlich gekämmt | Kupferhorn (Ausnahme); Klemmbrett, Brief von Orbis, Steckdosenleiste |
| Kalenda | weiblich, Mitte 30 | groß, kräftig, kurvig | lange volle Wellen, Seitenscheitel | anthrazit Blazer, Petrol-Bluse mit bunter Blumenstickerei, goldene Creolen; kreist im Kalender einen Tag ein |

### Regeln für alle Figuren

- Menschenähnlicher Körper mit Händen, Einhornkopf, cremeweißes Fell, golden gedrehtes Horn (Ausnahme Voltus: Kupfer), braune Augen, sichtbare Hufe (keine Schuhe), Hose oder Rock.
- Moderner Animationsfilm-Stil, sauber, weiches Licht; Erwachsenen-/Jugendproportionen, nicht chibi.
- Kleidung in ruhigen Grundtönen (Petrol, Anthrazit, Lederbraun, dunkles Sand), Mähnenfarbe nur als kleiner Akzent. Nie Creme, Weiß oder Hellbeige in der Kleidung. Keine Streifen, keine markenähnlichen Logos.
- Gestickter Patch links auf der Brust = das Icon des Einhorns.
- Der Edelstein sitzt **im Werkzeug**, nicht lose in der Hand.
- Ganzkörper, freigestellt (PNG mit Transparenz), kein Boden, kein Schatten, kein Leuchten um die Figur, kein Text.
- Stilvorlage ist jeweils ein vorhandenes Herdenbild.

### Regeln für die Icons

- Petrol-Kachel `#0F5C66` mit abgerundeten Ecken, 1254 × 1254 px, flacher, sauberer Stil, kein Leuchten, kein Text.
- Motiv: das cremefarbene Werkzeug mit dem eingesetzten Edelstein in dessen Farbe.
- Prisma (App): ein Berg, aus dessen Fels farbige Kristalle ragen.
- Kaleido: Sechseck aus sechs farbigen Dreiecken (Rot, Orange, Gelb, Grün, Blau, Violett) mit cremefarbenen Stegen und Punkt in der Mitte (vorhanden).
- Cosmo (Oberfläche): eine kleine Stadtsilhouette aus bunten Häusern, optional mit Leuchtturm.

### Hinweise aus der Erfahrung mit ChatGPT

- Prompts auf Englisch, je Figur ein vollständiger Prompt, keiner baut auf einem anderen auf.
- Nicht nachbessern lassen, lieber neu erzeugen; beim Nachbessern geht oft der transparente Hintergrund verloren.
- Keine Namen echter Personen oder bekannter Figuren in Prompts (Bildfilter).
- Junge Figuren nie als Teenager in Schlafkleidung beschreiben (Filter); Somnus ist ein junger Erwachsener.
- Kein Dreiecksprisma mit Lichtstrahl und Regenbogen auf schwarzem Grund (bekanntes Albumcover).

### Bewusst offen (nicht umsetzen)

- Reine Datenquellen-Integrationen (CMP, Media Art Wrapper, PSN, Stash, Nintendo, Discord, Fluxer-Status, evtl. Kalenda): Idee „Fundstellen“ ohne Einhorn, Entscheidung folgt separat.
- Ob die Einhornzentrale umbenannt wird.
- Ob Mira ein Kaleido-Plugin oder eine eigene Integration wird.
- Archivierung des alten Repos `Levtos/cosmo` (Shepherd-Entwurf).
