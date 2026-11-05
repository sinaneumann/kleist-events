# SPEC.md · Kleist Events

Stand: v2 nach Meeting 1 und 2 mit K3 – Sabine Kleist.
Quelle: eigener Kundendialog, 20 Nachrichten. N1–N12 = Meeting 1; N13–N20 = Meeting 2. Quellen verweisen jeweils auf die zugehörige Kundenantwort. IDs und ausdrücklich bezeichnete Modellierungsentscheidungen stammen aus der Modellierung, nicht aus wörtlichen Kundenangaben.

## Ziel und Umfang

Die App führt Events, Dienstleisteraufträge und Budgetstände zusammen. Sabine soll rechtzeitig erkennen, welche Zusagen, Zahlungen und Aufgaben fehlen. Sie verwaltet keine fremden Parallelaufträge oder Ressourcen eines Dienstleisters (N1, N6).

## Entitäten

| Entität | Schlüssel und wesentliche Attribute | Quelle |
|---|---|---|
| Auftraggeber | auftraggeber_id; name; art (Firma/Privatperson); ansprechpartner; email; telefon; stammkunde | N2, N18 |
| Event | event_id; titel; beschreibung; datum; location; gaesteanzahl; eventtyp; status (Anfrage/Planung/Live/Abschluss/Storniert); budget_geplant_brutto; vereinbarter_kundenbetrag; kundenvertrag_unterschrieben; anzahlung_eingegangen; dokumentierte_freigaben | N1–N2, N10, N16, N20 |
| Dienstleister | dienstleister_id; firmenname; gewerke (mehrere möglich); kontaktdaten; qualitaetsbewertung (z. B. 5/5); stammkontakt | N4, N6 |
| Buchung | buchung_id; leistung; preis_brutto_aktuell; preisveraenderungen (alter/neuer Betrag, Datum); zahlungstermin; status (angefragt/zugesagt/bestätigt/durchgeführt/bezahlt/storniert); stornokosten_brutto | N4, N6–N7, N17 |
| Planungseintrag | eintrag_id; art (Aufgabe/Termin); titel; bei Aufgaben: deadline, status (offen/erledigt/blockiert), prioritaet, verantwortlichkeit; bei Terminen: datum_uhrzeit, dauer, ort | N8, N15, N18 |
| Mitwirkende Person | person_id; name; rolle (Inhaberin/Buchhaltung/Eventhilfe); zugeordnete_events für Eventhilfe | N12, N15; Rollennamen als Modellierung |
| Dokument | dokument_id; art (Vertrag/Rechnung/Angebot); dateiverweis; original_vorhanden; original_ablageort; bei Verträgen: vertragsseite, unterzeichnet_am; bei Rechnungen: richtung, betrag_netto, mehrwertsteuer, rechnungsdatum, bezahlt, sammelzuordnung_begruendung | N9, N18 |
| Eventvorlage | vorlage_id; titel; eventtyp_beschreibung; budget_orientierung; dienstleister_vorauswahl; standardaufgaben (Titel, relativer Deadline-Abstand zum Eventdatum) | N11, N13–N14 |

**Modellierungsentscheidungen:** Aufgaben und Termine werden als zwei fachlich getrennte Varianten des gemeinsamen Oberbegriffs „Planungseintrag“ modelliert. Eine Aufgabe benötigt zwingend ein Event und genau eine Zuständigkeit; ein Termin kann ohne Event bestehen. Aufgabenstatus und Terminzeit sind verschiedene Eigenschaften. Vorlagenbausteine und Freigaben sind strukturierte Attribute dieses konzeptionellen Modells; ihre spätere Speicherung ist keine Vorgabe für eine Datenbank. Die Vorlage enthält eine wiederverwendbare Vorauswahl, keine bestehenden verbindlichen Aufträge.

Eine Freigabe enthält im Modell mindestens Anlass, Entscheidung durch Sabine und Zeitpunkt; bei Zahlungsausnahmen zusätzlich die verlangte Begründung. Anlass und sichtbare Dokumentation sind bestätigt, der genaue technische Nachweis ist eine Modellierungsentscheidung (N16, N19–N20).

## Beziehungen und Kardinalitäten

Die folgende Liste zählt neun Hauptbeziehungen. Abgeleitete n:m-Beziehungen werden nicht zusätzlich gezählt. Die internen Vorlagenbausteine werden als strukturierte Konfiguration beschrieben. Ihre Dienstleistervorauswahl und Standardaufgaben sind damit enthalten, aber noch nicht als eigene Verbindungstypen ausmodelliert. Auch die Eventzuordnung von Eventhilfe ist hier ein strukturiertes Attribut. Das ist eine bewusste Grenze dieses kompakten Modells; neun Hauptbeziehungen sind keine Behauptung, dass die spätere vollständige Datenbank nur neun Beziehungen hat.

| Nr. | Beziehung | Bedeutung / Quelle |
|---|---|---|
| B1 | Auftraggeber 1:n Event | Ein Auftraggeber hat 0..n Events; jedes Event genau einen zahlenden Vertragspartner. Keine Ausnahme (N18). |
| B2 | Event 1:n Buchung | Ein Event hat 0..n Buchungen; jede Buchung gehört genau einem Event (N1, N6). |
| B3 | Dienstleister 1:n Buchung | Ein Dienstleister hat 0..n Buchungen; jede Buchung betrifft genau einen Dienstleister. Mehrere getrennte Leistungen desselben Dienstleisters im selben Event sind zulässig (N6). |
| B4 | Event 1:n Planungseintrag | Event hat 0..n Einträge. Aufgabe hat genau ein Event; Termin 0..1 Event (N8, N18). |
| B5 | Mitwirkende Person 1:n Planungseintrag | Eine Person verantwortet 0..n Aufgaben; eine Aufgabe hat 0..1 interne verantwortliche Person, alternativ B6. Diese Beziehung gilt nur für die Variante Aufgabe; Terminverantwortung wurde nicht festgelegt (N15). |
| B6 | Dienstleister 1:n Planungseintrag | Dienstleister verantwortet 0..n Aufgaben; eine Aufgabe hat 0..1 verantwortlichen Dienstleister, alternativ B5. Diese Beziehung gilt nur für die Variante Aufgabe. Genau eine der beiden Zuständigkeitsarten muss für Aufgaben gesetzt sein (N8, N15). |
| B7 | Event 1:n Dokument | Ein Event hat 0..n Dokumente; jedes Dokument gehört zwingend genau einem Event (N9). |
| B8 | Dokument n:m Buchung | Eine Vendor-Rechnung kann mehrere Buchungen umfassen; eine Buchung kann im Modell mehrere Dokumente tragen, z. B. Vertrag und Rechnung. Standard: Rechnung für eine Buchung; Sammelzuordnung bewusst begründen. Vendor-Vertrag einer konkreten Buchung zuordnen. Kundenunterlagen benötigen keine Vendor-Buchung (N9, N18). |
| B9 | Eventvorlage 1:n Event | Eine Vorlage kann für mehrere neue Events verwendet werden; ein Event entsteht optional aus einer Vorlage. Herkunftsbezug ist eine Modellierungsentscheidung; Änderungen sollen nicht rückwirkend andere Events verändern (N13–N14). |

Aus B2/B3 ergibt sich außerdem **Event n:m Dienstleister über Buchung**. Preis, Leistung, Status und Zahlungstermin beschreiben den einzelnen Auftrag, nicht den Dienstleister allgemein (N6).

## Business Rules

### BR1 – Budgetkontrolle und persönliche Freigabe

- Budgetverbrauch = Summe der aktuellen Bruttobeträge aller Buchungen mit Status zugesagt, bestätigt, durchgeführt oder bezahlt, plus tatsächliche Stornokosten stornierter Buchungen. Jede Buchung wird einmal gezählt. Angefragte Buchungen zählen nicht (N5, N17).
- Ab einschließlich 85 % des geplanten Eventbudgets erfolgt eine Warnung: bei 25.000 € ab 21.250 € (N5, N17).
- Bevor eine neue Buchung eine Überschreitung verursachen würde, ist Sabines ausdrückliche, sichtbar dokumentierte Freigabe nötig. Dasselbe gilt erneut für budgetüberschreitende Preiserhöhungen und kurzfristigen Ersatz. Andere Personen dürfen diese Entscheidung nicht treffen (N5, N15, N17, N20).
- Stornierte Buchungen bleiben erhalten; ihr ursprünglicher Gesamtpreis wird nicht zusätzlich zu den Stornokosten gezählt. Preisänderungen speichern alten Betrag, neuen Betrag und Änderungsdatum (N17).

### BR2 – Kundenvertrag, Zahlung und Buchungssperre

- Regulär: 30 % Anzahlung des vereinbarten Kunden-Gesamtbetrags bei Angebotsannahme und Unterschrift; Restzahlung 14 Tage vor dem Event. Kundenbetrag und internes Kostenbudget werden als unterschiedliche Größen geführt (N10; Trennung als Modellierungsentscheidung).
- Solange die Kundenunterschrift oder die reguläre Anzahlung fehlt, bleibt das Event im Status Anfrage; die im nächsten Punkt beschriebene, ausdrücklich freigegebene Anzahlungsabweichung ist die einzige bestätigte Ausnahme. In diesem Status sind nur angefragte Vendor-Buchungen erlaubt; Wechsel auf zugesagt oder bestätigt wird verweigert (N2, N10, N16).
- Ausschließlich Sabine darf für Aufträge **unter 3.000 €** eine Zahlungsabweichung ausdrücklich freigeben und begründen. Ein unterschriebener Kundenvertrag bleibt zwingend; bei entsprechend freigegebener Anzahlungsabweichung ist Planung und verbindliches Buchen möglich (N16, N20).

### BR3 – Bestätigungsfrist und kurzfristige Änderungen

- Alle beauftragten Dienstleister müssen spätestens 21 Tage vor dem Event final bestätigt sein; die App unterstützt dies mit den nachfolgenden Warnungen statt einer pauschalen Sperre. Zugesagt bedeutet mündliche oder kurze informelle Zusage; bestätigt setzt unterschriebenen Vertrag oder schriftliche Auftragsbestätigung mit fixierter Leistung und Preis voraus (N7).
- 30 Tage vorher erstmals auf fehlende Bestätigungen hinweisen; genau 21 Tage vorher jede noch offene Bestätigung deutlich warnen. Am Stichtag keine pauschale Buchungssperre (N19).
- Bei Neuanlage weniger als 21 Tage vorher sofort warnen und Sabines bewusste Annahmefreigabe verlangen. Kurzfristiger Ausfall erlaubt Storno und Ersatzanlage mit Warnung; Vertrags-/Zahlungsvoraussetzungen und Budgetfreigabe bleiben zu beachten (N19–N20).
- Bei Eventstorno nach dem Cutoff trägt der Kunde die tatsächlich anfallenden Vendor-Stornogebühren. Gebühren richten sich nach den Verträgen; Kulanz ist eine bewusste Einzelfallentscheidung. Kein pauschaler Prozentsatz wurde vereinbart (N7).

### BR4 – Stammkontakte und Hochzeitsleistungen

- Bei vergleichbarem Preis bevorzugt Sabine Stammkontakte (N6).
- Bei Hochzeiten laufen Floristik und Torte grundsätzlich über ihre Stammkontakte; die App soll dies mindestens als Hinweis kennen. Bei anderen Eventtypen ist diese Vorgabe weniger streng (N3–N4, N12).
- „Selbst mitbringen“ bedeutet Organisation über externe Kontakte, keine eigene Herstellung. Es sind reguläre Buchungen und reguläre Budgetkosten (N4).

### BR5 – Aufgabenverantwortung und Erinnerungen

- Jede Aufgabe gehört genau einem Event und hat genau eine verantwortliche interne Person oder einen Dienstleister (N15, N18).
- Aufgaben unterscheiden offen, erledigt und blockiert; blockiert bezeichnet Warten auf einen Dritten und ist nicht erledigt (N8).
- Spätestens drei Tage vor Deadline erinnern, bei Überschreitung sofort deutlich hinweisen; keine täglich wiederholte Erinnerung. Für Vendor-Bestätigungen gilt zusätzlich die frühere 30-Tage-Erinnerung aus BR3 (N8, N19).

## Rollen und Berechtigungen

| Rolle / Person | Bestätigter Zugriff | Grenzen |
|---|---|---|
| Inhaberin / Sabine | Vollzugriff auf Events, Buchungen, Budget, Aufgaben, Verträge, Rechnungen | Budgetüberschreitungen und Zahlungsabweichungen ausschließlich persönlich freigeben. |
| Buchhaltung / Walter | Rechnungen einsehen und erstellen | Keine Buchungen ändern, keine Budgets freigeben. |
| Eventhilfe / Lena | Aufgabenliste des jeweiligen zugeordneten Events und Tagesablauf | Keine Finanzzahlen und keine Verträge. |

Quelle: N15. Dienstleister können Aufgabenverantwortliche sein; daraus folgt kein bestätigter eigener App-Zugang. Weitere Zugriffsrechte werden nicht vorausgesetzt.

## Zwei aufgelöste Widersprüche

### W1 – „Ich mache alles allein“ und Mitarbeit der Familie

N8 beschreibt Sabine als allein arbeitende Einzelunternehmerin. N12 nennt ihren Mann für Buchhaltung und Kundenrechnungen sowie die Tochter als Eventhilfe. In N15 wurde der Gegensatz ausdrücklich angesprochen: Formal Einzelunternehmen, operativ drei Mitwirkende. **Auflösung:** Personen und Rollen getrennt abbilden; Zuständigkeiten und eingeschränkte Zugriffe nach obiger Tabelle. Freigaberecht bleibt allein bei Sabine.

### W2 – Zahlungsregel „ohne Ausnahme“ und flexible Kleinaufträge

N10 nennt feste Zahlungsfristen ohne Ausnahme, erlaubt im selben Zusammenhang aber Ermessen bei kleinen Aufträgen. N16 räumt den Widerspruch ausdrücklich ein; N20 präzisiert die Grenze. **Auflösung:** Standardregel für alle Eventtypen; unter 3.000 € nur eine dokumentierte, ausdrücklich durch Sabine freigegebene Zahlungsabweichung. Eine fehlende Unterschrift darf nie durch diese Ausnahme ersetzt werden. Bei zulässiger Anzahlungsabweichung darf das Event in Planung wechseln.

## Neue Anforderung in Meeting 2 – Eventvorlagen

In N11 zunächst als Zukunftsidee erwähnt, in N13 auf die erneute Zukunftsfrage bestätigt und in N14 konkretisiert:

- Vorlage enthält Titel, Beschreibung des Eventtyps, Budgetorientierung, Dienstleistervorauswahl und Standardaufgaben mit relativen Fristen.
- Bei Nutzung müssen Datum, konkrete Location, genaue Gästezahl, tatsächlicher Auftraggeber samt Ansprechpartner und ausgehandeltes Budget neu festgelegt werden. Der Richtwert ist kein verbindliches Budget.
- Übernommene Buchungen beginnen ausschließlich als angefragt. Aufgaben beginnen offen; Deadlines werden anhand des neuen Eventdatums berechnet.
- Bestehende Bestätigungen oder Zahlungen dürfen nicht als neue Zusagen übernommen werden. Die Vorlage ersetzt keine Freigabe.

## Prioritäten

1. **v1:** Events mit Dienstleisterbuchungen und Budgettracking, einschließlich 85%-Warnung, Budgetfreigaben und der für verbindliche Buchungen nötigen Kundenfreigabeprüfung.
2. **Danach:** Aufgaben mit Deadlines und Zuständigkeiten.
3. **Anschließend:** Vertrags- und Rechnungsablage.
4. **Bei stabiler Basis:** Eventvorlagen.

Quelle: N12, N20. Termine und Tagesablauf sind fachlich erfasst (N8, N15); ihre genaue Ausbaustufe wurde nicht abschließend priorisiert. Bis zur Dokumentenablage muss der unterschriebene Kundenvertrag für die Buchungsprüfung zumindest als prüfbarer Status erfasst werden; das ist eine Umsetzungsvoraussetzung, kein vorgezogener Dokumenten-Upload.

## Offene Fragen und bewusste Grenzen

- Eventstatus: Beginn von Live sowie Abgrenzung zwischen Nachbereitung und abgeschlossenem Event sind nicht vollständig definiert. N2 verbindet Abschluss mit Eventende und letzter Lieferantenrechnung; daraus wird kein automatisch vollständig bezahlter Abschluss abgeleitet.
- 85%-Warnung bei Budgetänderung, Budget gleich null oder erneuter Unterschreitung/Überschreitung: Verhalten noch festzulegen. Gleichheit mit 100 % ist nach der Formulierung „überschreiten“ keine Überschreitung.
- Zeitberechnung der Tagesfristen, Benachrichtigungskanal und genaue Behandlung blockierter Aufgaben bleiben offen.
- Vorvertragliche, unverbindliche Alternativanfragen dürfen nicht am Cutoff irrtümlich wie tatsächlich ausgewählte Dienstleister behandelt werden; genaue Kennzeichnung der Auswahl fehlt noch.
- Umfang einer Kleinauftrags-Zahlungsabweichung (Ersatzbetrag, Ersatzfrist, ggf. Restzahlung) muss je Entscheidung dokumentiert werden; keine automatische zweite Zahlungsregel erfinden.
- Stornokosten vor/am Cutoff, Kulanzbeträge und Gebühren bei einzelnen Vendor-Stornos ergeben sich aus dem konkreten Vertrag bzw. der Entscheidung. Keine generelle kostenlose Stornierung zusagen.
- Eine Sammelrechnung wurde für mehrere Buchungen bestätigt, nicht ausdrücklich für mehrere Events. Wegen zwingender Eventzuordnung bleibt die hier modellierte Rechnung innerhalb eines Events; eventübergreifende Rechnungen sind offen.
- Die Möglichkeit mehrerer Rechnungen je Buchung sowie Erhalt/Änderung von Vorlagenbausteinen ist eine Modellannahme, nicht vollständig im Interview entschieden.
- Zugriffe auf einzelne Rechnungsarten für Walter, Lenas Bearbeitungsrechte und Verwaltung ihrer Eventzuordnung sind nicht abschließend festgelegt. Bis dahin nur die ausdrücklich bestätigten Rechte gewähren.
- Keine zusätzliche Interviewnachricht ist eingeplant: Das Budget von 20 Nachrichten ist ausgeschöpft.
