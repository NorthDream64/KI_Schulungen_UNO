# UC-05 · Sammel Deinen Traum (SdT GmbH) — Kontext und Aufgabenpaket

> ⚠️ Fiktives Unternehmen — alle Namen, Kennzahlen und Personen sind für Schulungszwecke erstellt und dienen ausschließlich der Lehre. Vorbild und Inspiration ist das reale Auktionshaus [Heritage Auctions](https://www.ha.com/), Dallas; die dort öffentlich einsehbaren [Auktionsarchive](https://www.ha.com/c/ref/information-archive.zx) zeigen, wie eine solche Datenbasis in der Praxis aussieht.
> Die rechtlichen Hinweise sind allgemeine Information zu Schulungszwecken, keine Rechtsberatung im Einzelfall. Stand: 25.11.2026.

---

## 1 · Das Unternehmen

Du hast Dir mit zwei Freunden einen Traum erfüllt und Dein Hobby zum Beruf gemacht. Seit Jahren habt Ihr sogenannte **„Collectibles“** selbst gesammelt — Fußballbilder, Comics, Musikalben, Memorabilia. Dann habt Ihr Stücke von anderen Sammlern in Kommission genommen und verkauft, schließlich eine regelmäßige Online-Auktion eingerichtet. Auf Eurer Webseite versteigert Ihr **zweimal täglich**. Die Preise reichen von wenigen Euro für ein Comic-Heft bis zu vielen Tausend Euro, etwa für eine Originalgitarre von Bob Dylan.

**Kennzahlen (Geschäftsjahr 2025)**

| | |
|---|---|
| Gegründet | 2015, Sitz Berlin |
| Mitarbeitende | 34 fest, saisonal bis zu 20 Aushilfen (überwiegend Studierende) |
| Standorte | Büro Berlin - Chalottenburg, Hauptlager Berlin - Spandau, Kleinlager Falkensee |
| Lose pro Jahr | ca. 62.000 |
| Hammerpreisvolumen | ca. 41 Mio. EUR |
| Durchschnittlicher Zuschlag je verkauftem Los | ca. 810 EUR (Median 95 EUR — die Verteilung ist extrem schief). Auf alle eingestellten Lose gerechnet wären es rund 660 EUR; welcher Nenner gemeint ist, gehört zu jeder Kennzahl dazu. |
| Nicht verkaufte Lose | 18 % (werden meist wieder eingestellt) |

**Märkte.** In den ersten Jahren wart Ihr nur in Deutschland tätig. Heute reicht Euer Kundenkreis über die gesamte EU (Schwerpunkte Belgien, Frankreich, Spanien), Großbritannien und die USA, vereinzelt bis Japan und Südkorea. In den USA habt Ihr enge Geschäftsverbindungen zur Firma **[Heritage Auctions](https://www.ha.com/)**.

**Bestehende Systeme.** Microsoft 365 (Teams, SharePoint, Outlook — solide genutzt), eine selbst entwickelte Auktionsplattform auf Basis eines PHP-Shopsystems, DATEV für die Buchhaltung, ein Lagerverwaltungsmodul, das ein ehemaliger Werkstudent gebaut hat. Eure KI würde aller Voraussicht nach auf **Azure** betrieben werden.

**Kostenstruktur.** Lager- und Versicherungskosten sind ein bedeutender Kostenblock. Ihr wollt keine zu teuren Stücke zu lange im Regal haben, weil sie sich nicht verkaufen.

---

## 2 · Personen

### Du — Geschäftsführung Finanzen, Personal und Technik
Du bist kein Techniker, und Deine Kolleginnen und Kollegen sind es noch weniger. Was Du vorschlägst, muss klar, verständlich, möglichst in Bildern und „business-like“ kommuniziert werden. Du hast das Thema KI übernommen, weil es niemand sonst tut.

### Karl — Geschäftsführung Ankauf und Bewertung
Bewertet die Stücke und verhandelt mit den Einlieferern. Vertraut oft seinem Instinkt und ist überzeugt, dass sich seine Trefferquote mit KI und Machine Learning schlagen lässt: Bestimmte Collectibles steigen abhängig von Alterskohorten im Preis, weil Menschen Mitte 30 Sammlungen wieder aufnehmen, die sie als Jugendliche begonnen haben („Pokémon-Effekt“). Karl ist der lauteste Befürworter — und derjenige, der die Grenzen der Technik am wenigsten sieht.

### Vasili — Geschäftsführung Logistik
Transport, Einlagerung, Versand. Skeptisch gegenüber allem, was zusätzliche Arbeitsschritte im Lager erzeugt. Sein Einwand: „Jedes Foto, das Ihr zusätzlich haben wollt, kostet mich 40 Sekunden pro Stück — mal 62.000.“

### Nadine Beckmann — externe Beraterin
Hat mit Euch und fünf Teamleitern in zwei Workshops die Use-Case-Liste erarbeitet und priorisiert. Sie ist Wirtschaftsinformatikerin, keine Data Scientist. Ihr Mandat endet mit der Übergabe der Liste.

### Eure IT-Unterstützung
Eine örtliche IT-Beratung, die Euch seit Jahren zuverlässig betreut — aber kaum KI-Erfahrung und keine internationale Expertise besitzt.

---

## 3 · Eure Datenlage

Ihr habt in elf Jahren ein Archiv aufgebaut, das Euch niemand nachmacht: **rund 380.000 abgeschlossene Lose** mit Fotos, Beschreibungstexten, Kategorien, Kommissionspreis, Startpreis, Bietverlauf und Zuschlagspreis. Das ist Euer eigentlicher Vermögenswert.

Es ist allerdings über elf Jahre gewachsen, nicht geplant worden:

- **Fotos.** Von 2015 bis 2018 mit dem Privathandy wechselnder Mitarbeitender aufgenommen — unterschiedliche Hintergründe, Beleuchtung, Auflösung. 2019 bis 2020 mit einer Spiegelreflexkamera auf grauem Karton. Seit 2021 in einer Fotobox mit standardisiertem weißem Hintergrund und Ringlicht.
- **Zustandsangaben.** Erst seit 2019 in einem strukturierten Feld (Skala 1–10). Davor Freitext im Beschreibungstext oder gar nicht erfasst — rund 40 % der Altbestände haben keine verwertbare Zustandsangabe.
- **Kategorien.** Von wechselnden Aushilfen gepflegt. Im Archiv finden sich nebeneinander „Comics“, „Comic“, „Hefte“, „US-Comic“ und „Comicheft“ für dieselbe Warengruppe.
- **Währungen.** Zuschläge sind in der Währung des Käufers gespeichert (EUR, USD, GBP). Der Wechselkurs zum Zuschlagstag wurde nicht mitgespeichert; nachträglich umgerechnet wird zum Monatsmittel.
- **Dubletten.** Unverkaufte Lose werden in der Folgeauktion als **neues Los** angelegt. Ein Stück, das viermal durchgelaufen ist, steht viermal im Archiv — mit vier unterschiedlichen Startpreisen und einem einzigen echten Verkauf.
- **Zuordnung Bild zu Los.** Die Fotos liegen in SharePoint-Ordnern nach Auktionsnummer, nicht mit der Los-ID verknüpft. Die Zuordnung erfolgt über eine Dateinamens-Konvention, die 2019 einmal geändert wurde. Für etwa 9 % der Altbestände ist die Zuordnung unsicher.
- **Beschreibungstexte.** Enthalten häufig bereits eine Schätzung („Schätzpreis 400–600 EUR“, „Zustand sehr gut, vergleichbares Stück erzielte 2022 über 1.200 EUR“).

Externe Daten habt Ihr bisher nicht systematisch angebunden: Preise von Vergleichsplattformen zieht Karl manuell, wenn er unsicher ist.

---

## 4 · Das Use-Case-Portfolio

Ihr habt zusammen mit einer Beratung folgende Vorschläge zusammengetragen. Sie stehen unterschiedlich reif und unterschiedlich gut belegt nebeneinander.

### A · Wertermittlung — die Kernanwendung

**A1 · Abschätzung der voraussichtlichen Verkaufspreise.**
Je besser der mögliche Erlös in einer Auktion abgeschätzt werden kann, desto attraktiver kann der Mindestpreis sein, zu dem Ihr ein Stück in Kommission nehmt — und desto seltener bleibt teure Ware im Regal liegen. Datengrundlage ist Euer Archiv: Kommissionspreis, Startpreis, Zuschlag, Kategorie, Zustand, Saison, Käuferregion. Dies ist der Fall, an dem Karl hängt. Nicht alles davon taugt als Eingabe — welche Angaben stehen bei der Annahme eines Stücks überhaupt schon fest?

**A2 · Visuelle Ähnlichkeitssuche: „Zeig mir vergleichbare Lose“.**
Bevor man einen Preis schätzen kann, braucht man Vergleichsstücke. Ein Bild eines eingelieferten Objekts wird in einen numerischen Merkmalsvektor („Embedding“) übersetzt und gegen die Vektoren aller 380.000 Archivbilder verglichen. Ergebnis: die zehn ähnlichsten je verkauften Stücke samt erzielter Preise. Ein solches Verfahren muss nicht trainiert, wohl aber geprüft werden: an Fällen, für die Karl die richtigen Vergleichsstücke kennt, auch über die drei Foto-Epochen hinweg. Es lässt sich mit fertigen Modellen und einer Vektorsuche im Azure-Umfeld aufbauen. Dieselbe Technik trägt eine Empfehlungsfunktion für Bieter („Sammler, die dieses Los beobachtet haben, …“).

### B · Ware und Vertrauen

**B1 · Automatische Katalogisierung und Zustandsvorbewertung aus Fotos.**
Ein Foto aus der Fotobox soll erkennen, um welche Objektart, Serie und welches Erscheinungsjahr es sich handelt, einen Beschreibungsentwurf erzeugen und eine **Zustandsvorbewertung** vorschlagen — Zentrierung, Ecken, Kanten, Oberfläche. Für Sammelkarten ist genau das kommerziell verfügbar (siehe [AGS Robograding](https://agscard.com/) und [Ximilar — Visual AI for Collectibles](https://www.ximilar.com/services/visual-ai-for-collectibles/)); auch Auktionsplattformen bieten inzwischen automatische Katalogisierung an ([Bidsquare](https://www.bidsquarecloud.com/blog/how-ai-is-transforming-auction-house-operations/)). Für Euren gemischten Bestand ist offen, wie weit sich das übertragen lässt.

**B2 · Fälschungs- und Autogrammprüfung.**
Der Markt für Collectibles ist massiv von Fälschungen betroffen. Der Grading-Dienstleister PSA berichtet für 2025, über 200 Mio. USD an gefälschten oder manipulierten Stücken abgefangen zu haben, bei einem Anstieg der Fälschungseinreichungen um 45,3 % ([Sports Collectors Daily zum PSA-Bericht](https://www.sportscollectorsdaily.com/psa-report-details-increasing-card-counterfeit-attempts/)). Für die Prüfung von Unterschriften auf Memorabilia gibt es einen etablierten Forschungsstand: Zwei Signaturbilder werden von einem sogenannten Siamese Network direkt miteinander verglichen ([SigScatNet, arXiv](https://arxiv.org/pdf/2311.05579)). Die Besonderheit dieses Falls: Die Gegenseite lernt mit — bessere Drucktechnik und generative Bildmodelle verbessern auch die Fälschungen.

**B3 · Provenienz-, Sanktions- und Geldwäscheprüfung.**
Bei hochpreisigen Einlieferungen müsst Ihr wissen, woher ein Stück kommt und wer es einliefert. Interpol betreibt die einzige globale Datenbank zu gestohlenen Kulturgütern mit über 52.000 Objekten aus 134 Ländern; die zugehörige App ID-Art nutzt Bilderkennung für den Abgleich, und die Zeitstempel gespeicherter Suchen können als Nachweis der Sorgfaltspflicht dienen ([Interpol ID-Art](https://www.interpol.int/en/Crimes/Cultural-heritage-crime/ID-Art-mobile-app)). Parallel dazu zieht sich der Regulierungsrahmen an. Schon heute gilt in Deutschland das Geldwäschegesetz (GwG) für Güterhändler und Kunstvermittler, auch für Auktionshäuser; die Sorgfaltspflichten greifen je nach Geschäft ab bestimmten Schwellen, bei Kunstgegenständen ab 10.000 EUR. Sanktionslisten sind unabhängig von Schwellen zu beachten. Die EU-Geldwäscheverordnung (EU) 2024/1624 gilt ab dem **10. Juli 2027** unmittelbar in allen Mitgliedstaaten, ersetzt dann viele dieser nationalen Regeln und zählt unter anderem Händler mit hochwertigen Gütern zu den Verpflichteten ([Verordnung (EU) 2024/1624, EUR-Lex](https://eur-lex.europa.eu/eli/reg/2024/1624/oj/eng); [Zusammenfassung EUR-Lex](https://eur-lex.europa.eu/EN/legal-content/summary/preventing-abuse-of-the-financial-system-for-money-laundering-and-terrorism-purposes-from-2027.html)). Für den Kunst- und Sammlermarkt wird üblicherweise ein Schwellenwert von 10.000 EUR je Transaktion oder Transaktionskette genannt. Ob und ab wann Euer Sortiment darunter fällt, ist eine offene Frage, die Ihr klären müsst — Ihr versteigert vom 8-Euro-Comic bis zur Gitarre für 40.000 EUR.

**B4 · Erkennung manipulativer Bietmuster.**
Bei zwei Auktionen täglich fallen Bietverläufe in großer Zahl an. „Shill Bidding“ — das Hochtreiben des Preises durch Scheinbieter im Umfeld des Einlieferers — ist in der Forschung ein gut untersuchtes Erkennungsproblem, das mit Verfahren wie Random Forests und Support Vector Machines angegangen wird — Verfahren, die gelabelte Beispiele brauchen ([Springer: Online Detection of Shill Bidding Fraud](https://link.springer.com/chapter/10.1007/978-3-319-92058-0_29)). Der Reiz für Euch: Hier gibt es weder Bilder noch Texte, sondern nur Verhaltensdaten — und keine gesicherten Beispiele, weil niemand weiß, welche Gebote in der Vergangenheit manipuliert waren. Ohne Labels bleiben Anomalieerkennung oder der Weg, Labels erst zu erzeugen (etwa durch Clustering und manuelle Prüfung).

### C · Back-Office

**C1 · Automatisierte Einbuchung von Rechnungen und Belegen.**
Texterkennung, Plausibilitäts- und Betrugsprüfung, Kontierung, Berechnung der Wechselkurse. Ein großer Teil davon ist regelbasiert lösbar und braucht gar kein lernendes System.

**C2 · Scannen einschlägiger Sammlerforen in sozialen Medien.**
Sowohl Eure Kunden als auch die Leute, von denen Ihr Collectibles kauft, sind häufig auf Facebook oder Instagram unterwegs, aber auch in exotischen Foren und Chatgruppen. Ihr geht davon aus, dass die Teilnehmenden kein Problem damit haben werden, wenn Ihr als „stille Zuhörer“ ihren Austausch mitbekommt — die Foren sind öffentlich, beziehungsweise Ihr seid privat ohnehin schon Mitglied in den wichtigsten. Eine fachliche Meinung dazu habt Ihr Euch noch nicht eingeholt.

Karl hält die Sache für geklärt: „Wenn Meta selbst Schnittstellen anbietet, wird das Mitlesen ja wohl erlaubt sein.“ Eure IT-Beratung hat daraufhin den Einstieg in die [Entwicklerdokumentation von Meta](https://developers.facebook.com/docs?locale=de_DE) geschickt — kommentarlos, mit dem Hinweis „da steht alles drin“. Gelesen hat sie bei Euch bisher niemand. Drei Fragen bleiben damit offen, und sie liegen in dieser Reihenfolge: **Gibt es überhaupt eine Schnittstelle, die liefert, was Ihr Euch vorstellt?** — **Wenn ja: Wofür ist sie laut Plattformbedingungen gedacht, und deckt das Euren Zweck?** — **Und erst dann: Was sagt das Datenschutzrecht dazu?** Dass Ihr privat Mitglied in den Gruppen seid, beantwortet keine der drei.

---

## 5 · Didaktischer Rahmen

Didaktisch aufbereitet werden sollen:

Datenmanagement · Tool-Einsatz · Datenaufbereitung · Datenqualität · Datenintegration · MLOps-Konzepte · KI-Automatisierung im Betrieb · Training und Validierung von Modellen · Testverfahren · Monitoring · Integration von KI-Agenten in Projekte

Dabei gilt:

1. **Adressatengerecht.** Karl und Vasili sind keine Techniker. Was sie nicht in einem Bild verstehen, verstehen sie nicht.
2. **Ehrlich zur Datenlage.** Chris Ivy, Leiter der Sport-Auktionen bei Heritage Auctions, formuliert die Grundregel so: Damit Machine Learning sinnvoll hilft, braucht es Qualitäts-Inputs — sonst gilt „garbage in, garbage out“ ([cllct: The year in collectibles — How will AI impact the hobby?](https://www.cllct.com/sports-collectibles/memorabilia/the-year-in-collectibles-how-will-ai-impact-the-hobby)).
3. **Begründet priorisiert.** Nicht alles gleichzeitig. Welcher Fall zuerst, und woran messt Ihr, ob er funktioniert hat?
4. **Mit Betriebsperspektive.** Wer betreut das Modell in zwei Jahren, wenn der Werkstudent weg ist?

Der Fall ist so angelegt, dass er mehrere Themenfelder gleichzeitig trägt. Welche davon in welcher Reihenfolge und Tiefe aufgegriffen werden, entscheidet sich am Kurs — die folgende Tabelle ist eine Landkarte der Anknüpfungspunkte, kein Ablaufplan.

| Themenfeld | Anknüpfungspunkte im Fall |
|---|---|
| **Datenmanagement & Datenqualität** | Abschnitt 3 vollständig — die meisten Aufzählungspunkte bilden eine Qualitätsdimension ab: Vollständigkeit (Zustandsangaben vor 2019), Konsistenz (Kategoriebezeichnungen; Fotos aus drei Epochen), Eindeutigkeit (Dubletten durch Wiedereinlieferung), Richtigkeit (unsichere Bild-Los-Zuordnung; Währungsumrechnung zum Monatsmittel statt zum Tageskurs). Die Beschreibungstexte sind kein Qualitäts-, sondern ein Leakage-Thema (siehe unten). Das Ivy-Zitat aus Abschnitt 5 eignet sich als Einstieg. |
| **Tool-Einsatz, Datenintegration & Make-or-Buy** | A2 als Kaufargument: Embeddings und Vektorsuche erfordern kein eigenes Training, wohl aber einen eigenen Prüfbestand. B1 als Gegenbeispiel: Zukaufbare Dienste decken Sammelkarten ab, nicht den gemischten Bestand. Anbindung DATEV / Eigenplattform / M365 / Azure. |
| **MLOps & KI-Automatisierung im Betrieb** | C1 als Kontrast zwischen klassischer Automatisierung (RPA) und KI. Die Betreiberfrage „Wer betreut das Modell in zwei Jahren?“. Vasilis 40-Sekunden-Einwand als Prozesskostenrechnung. |
| **Training, Validierung & Testverfahren** | Vier Fallen stecken bewusst im Material: (a) Die Beschreibungstexte enthalten bereits Schätzpreise — wer sie als Eingabe für A1 nutzt, hat eine menschliche Schätzung oder spätere Information in den Eingaben: Das ist Data Leakage, wenn der Text zum Prognosezeitpunkt noch nicht vorliegt oder nach dem Verkauf ergänzt wurde; andernfalls lernt das Modell nur Karls Urteil nach und kann es nicht schlagen. (b) Die Foto-Historie korreliert mit dem Aufnahmejahr — ein Modell kann über den Hintergrund auf das Jahr und darüber auf das Preisniveau schließen, ohne das Objekt zu erkennen (Confounder bzw. Shortcut Learning). (c) Bei B1 ist die Referenz eine menschliche Zustandsbewertung, die selbst nicht reproduzierbar ist: Was heißt „richtig“, wenn das Label verrauscht ist? (d) Das Merkmalsset von A1 enthält die Käuferregion, die erst nach dem Zuschlag bekannt ist (Data Leakage), und mit Kommissions- und Startpreis genau die Größen, die A1 festlegen soll. Eingaben dürfen nur Merkmale sein, die bei der Annahme des Stücks feststehen. Dazu kommt die Aufteilung der Daten: nach Stück und nach Zeit, nicht nach Los — sonst landet dasselbe wieder eingestellte Stück in Training und Test. Unverkaufte Lose (18 %) haben keinen Zuschlag; wer nur auf Verkäufen trainiert, überschätzt schwer verkäufliche Ware, deshalb „verkauft ja/nein“ als eigenes Ergebnis modellieren. B4 liefert das Beispiel für stark unbalancierte Daten ohne gesicherte Beispiele. Karls „Pokémon-Effekt“ ist der Aufhänger für Overfitting an einen einmaligen Trend: Ein Modell, das die Pokémon-Welle aus wenigen Jahren lernt, muss an späteren Jahren validiert werden. |
| **Monitoring, Model Drift & KI-Agenten** | B2 zeigt Drift, die kein langsamer Verfall ist, sondern ein aktiver Gegner: Fälscher passen sich an das Prüfsystem an. B3 als Beispiel für KI in einer dokumentationspflichtigen Sorgfaltsprüfung inklusive Prüfpfad. Human-in-the-Loop bei allen Fällen der Gruppe B. |
| **Datenherkunft & Fremddaten-Beschaffung** | C2 trägt diesen Block allein. Die Entwicklerdokumentation von Meta ist dafür das Arbeitsmaterial: Teilnehmende sollen am Original nachsehen, welche Schnittstellen angeboten werden, wofür sie laut Plattformbedingungen gedacht sind und wer die strukturierte Variante derselben Daten bekommt. Der Lernertrag ist eine Reihenfolge, die in Projekten regelmäßig vertauscht wird: **technische Verfügbarkeit → vertragliche Zweckbindung → Datenschutzrecht.** Wer mit der dritten Frage beginnt, diskutiert womöglich über eine Datenquelle, die es für ihn gar nicht gibt. Fehlt eine Schnittstelle, ist die Frage aber nicht erledigt: Auch Scraping und manuelles Mitlesen müssen sich an Plattformbedingungen, Datenschutzrecht und Datenbankrecht messen lassen. Karls Fehlschluss („es gibt eine API, also ist es erlaubt“) und die Annahme, öffentliche Sichtbarkeit begründe eine Nutzungsbefugnis, sind die beiden Aufhänger. |
| **Priorisierung & Portfolio-Bewertung** | Gruppe D ist bewusst schwach: Beide Vorschläge sind reine Sprachmodell-Anwendungen ohne Trainings-, Validierungs- oder Monitoring-Substanz. Das Aussortieren gehört zur Übung. |

---

## 6 · Quellen

Alle Links wurden am 08.08.2026 geprüft.

**Vorbild und Branchenkontext**

- [Heritage Auctions — Startseite](https://www.ha.com/) — Kategorien, Standorte, Einlieferungs- und Schätzungs-Funnel
- [Heritage Auctions — Collecting Information Archive](https://www.ha.com/c/ref/information-archive.zx) — Auktionsarchive mit Beschreibungen, Bildern, Pedigrees und erzielten Preisen
- [cllct — The year in collectibles: How will AI impact the hobby?](https://www.cllct.com/sports-collectibles/memorabilia/the-year-in-collectibles-how-will-ai-impact-the-hobby) — Chris Ivy (Director of Sports Auctions, Heritage Auctions) zur Datenqualität als Voraussetzung für Machine Learning. *Wortlaut des Zitats vor Verwendung auf einer Folie am Original verifizieren.*

**Bilderkennung, Katalogisierung und Zustandsbewertung (B1)**

- [AGS — Robograding / AI Card Grading](https://agscard.com/) — kommerzielle Zustandsbewertung per Bildanalyse und Laserscan
- [Ximilar — Visual AI for Collectibles](https://www.ximilar.com/services/visual-ai-for-collectibles/) — Objekterkennung und Pre-Grading als zukaufbarer Dienst
- [Bidsquare — How AI Is Transforming Auction House Operations](https://www.bidsquarecloud.com/blog/how-ai-is-transforming-auction-house-operations/) — automatische Katalogisierung bei Auktionsplattformen

**Fälschungs- und Autogrammprüfung (B2)**

- [Sports Collectors Daily — PSA Report Details Increasing Card Counterfeit Attempts](https://www.sportscollectorsdaily.com/psa-report-details-increasing-card-counterfeit-attempts/) — über 200 Mio. USD abgefangene Fälschungen 2025, Anstieg der Einreichungen um 45,3 %
- [SigScatNet: A Siamese + Scattering based Deep Learning Approach for Signature Forgery Detection (arXiv)](https://arxiv.org/pdf/2311.05579) — Forschungsstand zur automatisierten Unterschriftenprüfung
- [Signature forgery detection using deep and machine learning (Sage, 2025)](https://journals.sagepub.com/doi/10.1177/18724981251330068) — Überblicksarbeit, ergänzend

**Provenienz, Sorgfaltspflicht und Geldwäsche (B3)**

- [Interpol — ID-Art mobile app](https://www.interpol.int/en/Crimes/Cultural-heritage-crime/ID-Art-mobile-app) — Bilderkennung gegen die Datenbank gestohlener Kulturgüter; Zeitstempel als Sorgfaltsnachweis
- [Interpol — Stolen Works of Art Database](https://www.interpol.int/en/Crimes/Cultural-heritage-crime/Stolen-Works-of-Art-Database) — über 52.000 Objekte aus 134 Ländern
- [Verordnung (EU) 2024/1624 (AMLR), EUR-Lex](https://eur-lex.europa.eu/eli/reg/2024/1624/oj/eng) — Volltext
- [EUR-Lex — Zusammenfassung: Verhinderung der Nutzung des Finanzsystems zu Geldwäschezwecken (ab 2027)](https://eur-lex.europa.eu/EN/legal-content/summary/preventing-abuse-of-the-financial-system-for-money-laundering-and-terrorism-purposes-from-2027.html) — Geltungsbeginn 10.07.2027, Kreis der Verpflichteten

**Erkennung manipulativer Bietmuster (B4)**

- [Springer — Online Detection of Shill Bidding Fraud Based on Machine Learning Techniques](https://link.springer.com/chapter/10.1007/978-3-319-92058-0_29) — Verfahren, Datenlage und Klassenungleichgewicht

**Soziale Medien als Datenquelle (C2)** — *diese Gruppe geprüft am 05.10.2026*

- [Meta-Dokumentation für Entwickler*innen](https://developers.facebook.com/docs?locale=de_DE) — Einstiegsseite und das eigentliche Arbeitsmaterial. Aufschlussreich ist, was unter „Soziale Integrationen“ **steht** und was **fehlt**: angeboten werden Pages API, Instagram Platform, Threads API, Sharing und Social Plugins — sämtlich für die eigene Seite und das eigene Konto. Eine Schnittstelle, die fremde Gruppen oder Sammlerforen mitliest, ist nicht darunter.
- [Graph API — Overview](https://developers.facebook.com/docs/graph-api/overview) — das Zugriffsmodell in einem Satz: „Almost all Graph API endpoints require an access token of some kind.“ Zugang entsteht durch Zustimmung der betroffenen Person oder durch Verwaltungsrechte an der abgefragten Seite, nicht durch öffentliche Sichtbarkeit eines Beitrags.
- [Meta Platform Terms](https://developers.facebook.com/terms) — Fassung vom 3. Februar 2026. Abschnitt 3.a *Prohibited Practices* trifft C2 an drei Stellen: Ziffer v untersagt die Verarbeitung von Plattformdaten **ohne wirksame Einwilligung, um Nutzerprofile aufzubauen oder anzureichern — zu jedem Zweck**; Ziffer iv untersagt Kauf, Verkauf und Lizenzierung von Plattformdaten (relevant beim Zukauf eines Social-Listening-Dienstes); Ziffer viii bindet jede Verarbeitung an die in der Entwicklerdokumentation festgelegten Zwecke. Die Bedingungen sind Vertragsrecht und gelten unabhängig vom Datenschutzrecht.
- [Meta — Entwicklungsrichtlinien](https://developers.facebook.com/devpolicy) und [Meta — Datenschutz & Einwilligung](https://developers.facebook.com/docs/privacy) — ergänzende Pflichtenlage für Betreiber einer App
- [Meta Content Library and API](https://transparency.meta.com/researchtools/meta-content-library/) — der didaktisch stärkste Punkt des Falls: Genau die Daten, die SdT sich wünscht, gibt es strukturiert und nahezu in Echtzeit — öffentliche Beiträge aus Seiten, Gruppen und Events sowie von Creator- und Business-Konten. **Nur bekommt SdT sie nicht.** Zugangsberechtigt sind ausschließlich Personen mit Anbindung an eine akademische Einrichtung oder eine gemeinnützige Organisation mit Forschung als Hauptzweck; die Anträge prüft das Centre d'Accès Sécurisé aux Données (CASD). Das Problem ist also nicht die Verfügbarkeit der Daten, sondern die Frage, wer sie haben darf. ([Überblick über alle Forschungswerkzeuge](https://transparency.meta.com/researchtools/))
- [Delegierte Verordnung (EU) 2025/2050 der Kommission vom 1. Juli 2025](https://eur-lex.europa.eu/legal-content/DE/TXT/PDF/?uri=OJ:L_202502050) — der Rechtsgrund dahinter: Art. 40 Abs. 4 DSA verpflichtet sehr große Plattformen, zugelassenen Forschenden Daten zur Untersuchung systemischer Risiken zugänglich zu machen. In Kraft seit 29.10.2025; Prüfung durch den Koordinator für digitale Dienste, Nachweis der **Unabhängigkeit von kommerziellen Interessen** ist Zugangsvoraussetzung. ([Mitteilung der Kommission](https://digital-strategy.ec.europa.eu/en/news/commission-adopts-delegated-act-data-access-under-digital-services-act) · [FAQ des ECAT](https://algorithmic-transparency.ec.europa.eu/news/faqs-dsa-data-access-researchers-2025-07-03_en))

**Sonstiges**

- [Amazon Connect Talent](https://aws.amazon.com/de/products/connect/talent/) — im Szenario als Vorbild für den Einstellungsprozess genannt (D1)

---

© 2026 Ulrich Nord · Alle Rechte vorbehalten. Teilnehmerinnen und Teilnehmer dürfen dieses Material für die eigene berufliche Nutzung sowie innerhalb ihres Unternehmens verwenden, speichern, ausfüllen, ausdrucken und weitergeben. Veröffentlichung und Verwendung in eigenen Schulungs- oder Beratungsangeboten bedürfen der schriftlichen Zustimmung.
