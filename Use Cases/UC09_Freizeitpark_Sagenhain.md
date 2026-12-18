# UC-09 · Freizeitpark Sagenhain — Kontext und Datenlage

> ⚠️ Fiktives Unternehmen — alle Namen, Kennzahlen und Personen sind für Schulungszwecke erstellt. Anregung für den Fall ist ein Bericht des *Economist* über Walt Disney World (siehe Abschnitt 8); der Park, seine Daten und seine Vorhaben sind erfunden.
> Die rechtlichen Hinweise sind allgemeine Information zu Schulungszwecken, keine Rechtsberatung im Einzelfall. Stand: 18.12.2026.
> ✏️ **Entwurf** — Werte mit *(Vorschlag)* und Stellen mit **[ergänzen]** sind Platzhalter.

---

## 1 · Das Unternehmen

**Freizeitpark Sagenhain GmbH** *(Arbeitstitel)*, Standort: ländliche Region in Deutschland **[ergänzen]**
Familienunternehmen in dritter Generation, gegründet 1974 *(Vorschlag)* als Märchenwald mit Streichelzoo.

| Kennzahl | Wert |
|---|---|
| Besuche pro Jahr | rund 1,9 Mio. *(Vorschlag)* |
| Attraktionen | 42 Fahrgeschäfte und Shows *(Vorschlag)*, dazu zwei Themenhotels mit 420 Zimmern *(Vorschlag)* |
| Beschäftigte | 380 fest angestellt, in der Saison bis zu 1.400 *(Vorschlag)* |
| Umsatz | rund 110 Mio. EUR *(Vorschlag)* |
| Saison | April bis Anfang November, dazu ein Wintermarkt |

**Zielgruppe:** Familien mit Kindern zwischen 4 und 14 Jahren. Kinder sind die Hauptnutzer der Attraktionen, Erwachsene kaufen und planen.

**Was sich in drei Jahren geändert hat:**

- **2023:** Die Park-App geht an den Start (Lageplan, Wartezeiten, Reservierungen).
- **2024:** Der Eintrittspreis hängt vom Datum ab. Dazu kommt der „Schnellpass“: Wer zahlt, bucht für einzelne Attraktionen ein Zeitfenster mit kurzer Wartezeit.
- **2025:** Die Achterbahn „Lindwurm“ eröffnet, die größte Investition der Firmengeschichte.

**Strategische Lage:** Die Besucherzahl liegt leicht unter dem Wert von 2019, der Umsatz je Gast deutlich darüber. Die gemessenen Wartezeiten sind gesunken. Trotzdem fallen die Bewertungen im Netz schlechter aus: voller, teurer, komplizierter. Die Geschäftsführerin will den Park „datengetrieben“ führen und hat fünf KI-Vorhaben auf dem Tisch. Niemand im Haus kann sagen, welche Daten es gibt, wem sie gehören und was sie taugen.

---

## 2 · Personen

### Friederike von Thal — Geschäftsführerin
41 Jahre, hat den Park 2022 von ihrem Vater übernommen. Hat App, Preisstaffel und Schnellpass durchgesetzt. Erwartet, dass die Daten „endlich arbeiten“.

### Ole Brandt — Leiter Parkbetrieb
58 Jahre, seit 27 Jahren im Haus. Seine Schichtleiter stellen die angezeigten Wartezeiten von Hand ein. Er vertraut ihrem Blick mehr als jedem Sensor.

### Selin Aydın — Leiterin Vertrieb und Preisgestaltung
36 Jahre, kam aus der Hotellerie. Hat die datumsabhängigen Preise eingeführt und möchte in der App persönliche Angebote ausspielen.

### Dr. Matthias Reuter — Technischer Leiter Fahrgeschäfte und Sicherheit
52 Jahre, Maschinenbauingenieur. Verantwortet Wartung und Prüfungen. Seine Anlagen stammen von sechs Herstellern aus vier Jahrzehnten.

### Jana Kowalczyk — IT-Leiterin
44 Jahre, Team von sechs Personen. Die App baut eine Agentur, das Ticketsystem läuft als Software als Dienst bei einem Anbieter. Ihr Satz: „Wir betreiben die Systeme. Was drin steht, wissen die Fachbereiche.“

### Datenschutzbeauftragter (extern)
Wird einbezogen, wenn jemand daran denkt.

### Betriebsratsvorsitzende **[Name ergänzen]**
Vertritt auch die Saisonkräfte. Beobachtet die Pläne zur Schichtplanung genau.

### Du — Leitung „Daten und KI“ (neu geschaffene Stelle)
Du berichtest an die Geschäftsführerin. Dein erster Auftrag: ein Bild der Datenlage, bevor über die Vorhaben entschieden wird. **[Rolle je nach Einsatz anpassen]**

---

## 3 · Die Datenlage

### 3.1 Die Datenlandkarte

| Datenquelle | Was drin steht | Auffälligkeit |
|---|---|---|
| **Ticket- und Buchungssystem** (externer Anbieter) | Tickets nach Datum und Preisstufe, Schnellpässe, Saisonkarten, Käuferkonto | Ein Konto kauft für die ganze Familie. Das System kennt Käufer, nicht Gäste. |
| **Park-App** (Agentur) | Standort im Park, Routenvorschläge, Reservierungen, Einwilligungen | Rund 55 % der Besuchergruppen nutzen die App *(Vorschlag)*. Die übrigen hinterlassen dort keine Spur. |
| **Drehkreuze** | Zeitstempel je Ticket beim Eintritt; im Pilot: Gesichtsabgleich für Saisonkarten | Der Austritt wird nicht erfasst. Wie lange jemand bleibt, weiß niemand. |
| **Wartezeiten** | Angezeigte Wartezeit, Sensorzählung, Stichproben mit Messkarten | Drei Quellen, drei Wahrheiten (siehe 3.2). |
| **Steuerungen der Fahrgeschäfte** | Fahrzyklen, Störungen, Sensorwerte | 31 Anlagen liefern digitale Daten, 11 nur Papierprotokolle *(Vorschlag)*. |
| **Kassen, Gastronomie, Läden** | Umsätze je Kasse und Uhrzeit | Die Pächter der Gastronomie liefern Tagesumsätze als Tabelle, keine Einzelbons. |
| **Hotelsystem** | Buchungen, Aufenthalte, Sonderwünsche | Eigenes System mit eigenen Kundennummern. |
| **Personal** | Schichtpläne, Zeiterfassung, Qualifikationen (wer welche Anlage bedienen darf) | Die Qualifikationsnachweise liegen teils in Tabellen der Abteilungen. |
| **Begleitpass** für Gäste mit Behinderung | Nachweis, Pass, Nutzung an den Attraktionen | Die Daten lassen auf die Gesundheit schließen. |
| **Externe Daten** | Wetter, Ferienkalender der Bundesländer, Veranstaltungen im Umland | Der Wetterdienst wurde 2022 gewechselt; das Raster ist seitdem ein anderes. |

### 3.2 Was mit den Daten nicht stimmt

- **Drei Wartezeiten.** Die *angezeigte* Wartezeit stellt die Schichtleitung von Hand ein, im Zweifel aufgerundet. Die *Sensorzählung* gibt es an 14 von 42 Attraktionen *(Vorschlag)*. Die *Messkarte* wird einem Gast am Eingang der Schlange mitgegeben und am Einstieg ausgelesen, etwa zwanzigmal am Tag *(Vorschlag)*. Die angezeigte Zeit liegt im Mittel 20 % über der gemessenen *(Vorschlag)*. Das bisherige Prognosemodell der Agentur wurde mit den angezeigten Zeiten trainiert.
- **Wer die App nicht nutzt, kommt nicht vor.** App-Nutzende sind jünger, übernachten häufiger im Hotel und kaufen häufiger Schnellpässe *(Vorschlag)*. Großeltern mit Enkeln und Tagesgäste ohne Konto fehlen in den Bewegungsdaten.
- **Käufer ist nicht Gast.** Dieselbe Familie kann vier Kundennummern haben: im Ticketsystem, in der App, im Hotel und auf der Saisonkarte. Verknüpft sind sie nicht. Kinder haben kein eigenes Profil; ihr Verhalten steckt in den Daten der Eltern.
- **Automaten im Bestand.** Seit 2025 bieten Dritte einen Dienst an, der frei werdende Schnellpass-Zeitfenster automatisch für zahlende Kunden bucht. Geschätzt 8 % der Buchungsanfragen stammen von solchen Automaten *(Vorschlag)*. Dieselben Dienste lesen die angezeigten Wartezeiten im Minutentakt aus und veröffentlichen eigene Prognosen.
- **Brüche in der Zeitreihe.** 2020 und 2021 galten Kapazitätsgrenzen. 2023 kam die App, 2024 die neue Preisstruktur, 2025 der „Lindwurm“. Jede Änderung hat das Verhalten der Gäste verschoben. Die Preise verändern außerdem die Nachfrage, aus der das Preismodell lernen soll.
- **Lücken bei den Anlagen.** Sensorwerte gibt es nur für die neueren Fahrgeschäfte. Störungen der älteren stehen in handschriftlichen Protokollen, die Ursache als freier Text.
- **Sensible Daten ohne Frist.** Standortverläufe aus der App werden „bis auf Weiteres“ gespeichert. Für die Gesichtsvorlagen im Pilot gibt es keine festgelegte Löschfrist. Die Daten zum Begleitpass liegen im selben System wie die übrigen Ticketdaten.
- **Niemand ist zuständig.** Es gibt kein Dateninventar und keine benannten Verantwortlichen für einzelne Datenbestände. Die IT betreibt, die Fachbereiche nutzen, die Agentur und der Ticketanbieter halten Kopien.

---

## 4 · Die fünf KI-Vorhaben

| Vorhaben | Was geplant ist | Die Datenfrage dahinter |
|---|---|---|
| **A · Wartezeitprognose und Routenvorschlag** | Die App sagt Wartezeiten für den Tag voraus und schlägt jeder Gruppe eine Reihenfolge vor. | Welche der drei Wartezeiten ist die Zielgröße? Woran wird die Prognose geprüft? |
| **B · Preise und Angebote** | Datumsabhängige Preise laufen bereits. Neu: persönliche Angebote in der App, etwa ein Schnellpass zum Sonderpreis. | Ab wann ist ein Preis personalisiert? Welche Daten über Familien und Kinder fließen ein? |
| **C · Einlass per Gesichtsabgleich** | Saisonkarten sollen nicht mehr weitergegeben werden können. Der Pilot läuft an zwei Drehkreuzen. | Zweck, Speicherdauer und Zugriff auf die Gesichtsvorlagen; ein Weg ohne Biometrie. |
| **D · Personaleinsatzplanung** | Ein System schlägt Schichten für Saisonkräfte vor, abhängig von der erwarteten Besucherzahl. | Welche Daten über einzelne Beschäftigte gehen ein: nur Qualifikation oder auch Leistung? |
| **E · Vorausschauende Wartung** | Sensorwerte sollen Störungen ankündigen, bevor eine Anlage ausfällt. | Reichen Daten von 31 Anlagen für Aussagen über alle 42? Wie kommen die Papierprotokolle hinein? |

Nicht jede Verbesserung braucht ein Modell. Ole Brandt hat im Sommer Gruppen mit gerader und ungerader Personenzahl in getrennte Reihen geschickt, damit jeder Sitz besetzt wird. Die Auslastung an zwei Achterbahnen stieg dadurch um gut ein Prozent *(Vorschlag, angelehnt an eine Angabe im Economist-Bericht)*.

---

## 5 · Zwei Spannungsfelder

**Agenten von außen.** Die meisten Regeln für KI-Agenten gehen davon aus, dass ein Unternehmen eigene Agenten einsetzt. Hier kommen die Agenten von den Kunden: Sie buchen, lesen aus und handeln schneller als ein Mensch am Telefon. Gäste ohne solchen Dienst bekommen die schlechteren Zeitfenster. Der Park muss entscheiden, ob er das unterbindet, duldet oder selbst anbietet.

**Messwert gegen Wahrnehmung.** Die gemessene Wartezeit ist seit 2019 um 12 % gesunken *(Vorschlag)*, die Durchschnittsnote auf den Bewertungsportalen im selben Zeitraum von 4,4 auf 3,9 *(Vorschlag)*. Eine Vermutung im Haus: Wer in der normalen Schlange steht, sieht nebenan die Gäste mit Schnellpass vorbeigehen. Die Daten des Parks können diese Vermutung bisher weder stützen noch widerlegen, weil Zufriedenheit nur über freiwillige Bewertungen erfasst wird.

---

## 6 · Regulatorischer Rahmen (Auswahl)

| Regelwerk | Bezug im Fall |
|---|---|
| **EU AI Act** | Der Park ist in der Regel Betreiber zugekaufter Systeme. **Verbotene Praktiken:** Art. 5 Abs. 1 lit. b verbietet es, eine Schutzbedürftigkeit aufgrund des Alters so auszunutzen, dass sich das Verhalten wesentlich verändert und ein erheblicher Schaden entsteht oder wahrscheinlich ist; bei Kindern als Hauptzielgruppe betrifft das die Gestaltung von App und Angeboten (Vorhaben A und B). **Biometrie:** Anhang III Nr. 1 lit. a stuft biometrische Fernidentifizierung als Hochrisiko ein, nimmt aber die Verifizierung aus, deren einziger Zweck die Bestätigung ist, dass jemand die Person ist, für die er sich ausgibt (Vorhaben C). **Beschäftigung:** Anhang III Nr. 4 lit. b erfasst Systeme, die Aufgaben aufgrund individuellen Verhaltens oder persönlicher Merkmale zuweisen oder Leistung beobachten und bewerten (Vorhaben D, je nach Ausgestaltung). **Daten:** Art. 10 verlangt Daten-Governance nur für Hochrisiko-Systeme, taugt aber als Maßstab für alle fünf Vorhaben. Art. 4a regelt, unter welchen Bedingungen besondere Kategorien personenbezogener Daten verarbeitet werden dürfen, um Verzerrungen zu erkennen, etwa bei der Frage, ob der Routenvorschlag Gäste mit Begleitpass benachteiligt. |
| **Maschinenrecht** | Die Maschinenverordnung (EU) 2023/1230 gilt nicht für „spezielle Einrichtungen für die Verwendung auf Jahrmärkten oder in Vergnügungsparks“ (Art. 2 Abs. 2 lit. b). Welche Sicherheitsregeln für die Fahrgeschäfte gelten und was das für Vorhaben E bedeutet: **[zu prüfen]** |
| **DSGVO** | Rechtsgrundlagen für Standort- und Verhaltensdaten (Art. 6), Einwilligung von Kindern (Art. 8), besondere Kategorien: Gesichtsvorlagen und Daten zum Begleitpass (Art. 9), Zweckbindung, Datenminimierung und Speicherbegrenzung (Art. 5), automatisierte Entscheidungen (Art. 22), Auftragsverarbeitung durch Agentur und Ticketanbieter (Art. 28), Verzeichnis der Verarbeitungstätigkeiten (Art. 30), Datenschutz-Folgenabschätzung (Art. 35). |
| **Verbraucherrecht** | Wird ein Preis auf der Grundlage einer automatisierten Entscheidungsfindung personalisiert, muss der Unternehmer darauf hinweisen (Art. 246a § 1 Abs. 1 Nr. 6 EGBGB). Preise, die nur vom Datum abhängen und für alle gleich sind, fallen nicht darunter. |
| **BetrVG** | Mitbestimmung bei technischen Einrichtungen, die Verhalten oder Leistung überwachen können (§ 87 Abs. 1 Nr. 6): Schichtplanung, Zeiterfassung, Leistungsdaten der Anlagenbediener. |
| **Vertrags- und Wettbewerbsrecht** | Darf der Park das automatisierte Auslesen und Buchen durch Dritte in seinen Nutzungsbedingungen untersagen, und lässt sich das durchsetzen? **[zu prüfen]** |

---

## 7 · Anknüpfungspunkte

Der Fall trägt mehrere Themenfelder. Die Tabelle ist eine Landkarte, kein Ablaufplan.

| Themenfeld | Anknüpfungspunkte im Fall |
|---|---|
| **Datenqualität** | Abschnitt 3.2 bildet die Qualitätsdimensionen ab: Richtigkeit (drei Wartezeiten), Vollständigkeit (Gäste ohne App, Anlagen ohne Sensoren), Eindeutigkeit (vier Kundennummern je Familie), Konsistenz (Wetterraster, Tabellen der Pächter), Aktualität (Tagesumsätze statt Einzelbons). |
| **Zielgröße und Validierung** | Ein Modell, das mit angezeigten Wartezeiten trainiert wird, lernt die Schätzung der Schichtleitung, nicht die Wartezeit. Als Prüfbestand taugen nur die Messkarten, und davon gibt es wenige. Wer die Schnellpass-Verkäufe des laufenden Tages als Eingabe nutzt, um morgens den Tag vorherzusagen, verwendet Wissen, das zu diesem Zeitpunkt noch nicht vorliegt (Leakage). |
| **Repräsentativität und Verzerrung** | Bewegungsdaten gibt es nur von App-Nutzenden. Ein Routenvorschlag, der darauf beruht, passt für sie und womöglich schlecht für alle anderen. Ob Gäste mit Begleitpass benachteiligt werden, lässt sich nur mit Daten prüfen, die besonders geschützt sind. |
| **Drift und Rückkopplung** | Vier Brüche in sechs Jahren. Das Preismodell verändert die Nachfrage, aus der es lernt; die Automaten Dritter verändern die Buchungsdaten. |
| **Daten-Governance** | Inventar, Verantwortliche je Datenbestand, Löschfristen, Verträge mit Agentur und Ticketanbieter. Der Satz der IT-Leiterin ist der Einstieg. |
| **Fremdzugriff auf eigene Daten** | Gegenstück zu UC-05: Dort will das Unternehmen fremde Daten nutzen, hier nutzen Fremde die eigenen. |
| **Einstufung nach EU AI Act** | Fünf Vorhaben, fünf verschiedene Antworten; bei C hängt alles am Unterschied zwischen Verifizierung und Identifizierung. |
| **Wirtschaftlichkeit** | Preisstaffel und Schnellpass als Erlösquelle; die Sitzplatz-Regel von Ole Brandt als Verbesserung ohne Modell. |
| **Akzeptanz und Kommunikation** | Messwert gegen Wahrnehmung; Agenten von außen als Gerechtigkeitsfrage. |

---

## 8 · Quellen

**Anregung.** The Economist: „Disney World and the paradox at the heart of America’s economy“, 15.12.2026 (Bezahlschranke). Der Bericht handelt von Preisstaffeln, Warteschlangen und Planungsaufwand, nicht von KI. Übernommen sind Motive: der Abstand zwischen gemessener und empfundener Wartezeit, Dienste Dritter, die Zeitfenster automatisch buchen, und die Aufteilung der Gruppen nach gerader und ungerader Personenzahl.

**Der reale Markt, zur Einordnung.**

- Für die vier Parks von Walt Disney World schätzt der Branchenverband TEA für 2025 rund 49 Mio. Besuche ([WDWMagic zum TEA-Bericht 2025](https://www.wdwmagic.com/attractions/magic-kingdom/news/27oct2026-tea-2025-disney-holds-steady-universal-makes-its-move-with-epic-universe.htm)). Disney selbst veröffentlicht keine Besucherzahlen je Park.
- Das Segment „Experiences“ trug im Geschäftsjahr 2025 rund 10,0 von 17,6 Mrd. US-Dollar zum Segmentgewinn bei ([The Walt Disney Company, Ergebnisse des Geschäftsjahres 2025](https://thewaltdisneycompany.com/press-releases/the-walt-disney-company-reports-fourth-quarter-and-full-year-earnings-for-fiscal-2025/)).
- Disneyland in Kalifornien setzt laut Presseberichten seit April 2026 an den Eingängen einen Gesichtsabgleich ein und hält Spuren ohne Abgleich bereit ([Washington Times](https://www.washingtontimes.com/news/2026/apr/30/disneyland-deploys-facial-recognition-park-gates-raising-privacy/), [ID Tech](https://idtechwire.com/disneyland-rolls-out-facial-recognition-at-park-entry-with-opt-out-lanes-available/)).
- Wer 15 Stationen in beliebiger Reihenfolge besuchen kann, hat rund 1,3 Billionen Möglichkeiten (15! = 1.307.674.368.000).

**Rechtsquellen.**

- EU AI Act: [Art. 4a](https://dejure.org/gesetze/KI-Verordnung/4a.html), [Art. 5](https://dejure.org/gesetze/KI-Verordnung/5.html), [Art. 10](https://dejure.org/gesetze/KI-Verordnung/10.html), [Anhang III](https://dejure.org/gesetze/KI-Verordnung/Anhang_III.html) (dejure.org, Fassung nach der Digital-Omnibus-Verordnung zur KI)
- Maschinenverordnung: [Art. 2 VO (EU) 2023/1230](https://gesetze.legal/eu/vo_eu_2023_1230/2)
- Hinweis bei personalisierten Preisen: [Art. 246a § 1 EGBGB](https://www.gesetze-im-internet.de/bgbeg/art_246a__1.html); zur Abgrenzung von dynamischen Preisen: [CMS, Hinweispflicht bei Personalized Pricing](https://cms.law/de/deu/legal-updates/kuenftig-hinweispflicht-bei-personalized-pricing)
- DSGVO: [dejure.org](https://dejure.org/gesetze/DSGVO)

**Quellenkritischer Hinweis.** Die Besucherzahlen des Branchenverbands sind Schätzungen. Die Angabe zur Sitzplatz-Regel stammt im Economist-Bericht von einem Unternehmer, der Planungshilfen für Parkbesuche verkauft. Der Bericht stützt die Deutung „Vergleich verdirbt die Freude“ auf eine Studie über Wutausbrüche in Flugzeugen mit erster Klasse; diese Studie ist methodisch angegriffen worden ([Crede, Gelman und Nickerson, PNAS](https://sites.stat.columbia.edu/gelman/research/published/CredeGelmanNickersonPNAS.pdf); [Gelman, Nachtrag 2017](https://statmodeling.stat.columbia.edu/2017/09/22/air-rage-update/)). Im Fall bleibt die Deutung deshalb eine Vermutung.

---

## Verwendung in der Schulung

**[offen]**

---
*Letzte Aktualisierung: Dezember 2026 (Entwurf) — Ulrich Nord / Claude (Anthropic)*

---

© 2026 Ulrich Nord · Alle Rechte vorbehalten. Teilnehmerinnen und Teilnehmer dürfen dieses Material für die eigene berufliche Nutzung sowie innerhalb ihres Unternehmens verwenden, speichern, ausfüllen, ausdrucken und weitergeben. Veröffentlichung und Verwendung in eigenen Schulungs- oder Beratungsangeboten bedürfen der schriftlichen Zustimmung.
