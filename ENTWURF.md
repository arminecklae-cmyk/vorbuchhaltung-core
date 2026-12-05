# Entwurf: Vorbuchhaltung Test (Phase 0 + KI-Kontierung)

Stand: 05.12.2026 · Status: **Entwurf zur Entscheidung, noch kein Code**
Offene Punkte, Annahmen und Widersprüche stehen in [OFFEN.md](OFFEN.md). Verweise darauf als `[O-xx]`.

---

## 1. Ziel und Umfang

Ein schlankes Werkzeug für **einen Buchhalter und einen Kunden** (Testbetrieb):

1. Buchhalter legt den Kunden an und pflegt dessen Kontenplan (Konten der letzten Jahre).
2. Kunde lädt eine Rechnung hoch, wählt Eingangs- oder Ausgangsrechnung, gibt das Rechnungsdatum an, optional eine Beschreibung.
3. Das System prüft deterministisch (Pflichtangaben, Dublette, Datum) und lässt eine KI einen Buchungssatz vorschlagen.
4. Ergebnis in drei Stufen: **sehr sicher**, **unsicher**, **kein Konto gefunden** (dann Kontoanfrage an den Buchhalter).
5. Der Buchhalter gibt **jede** Buchung frei.
6. Freigegebene Buchungen gehen als Importdatei nach BMD NTCS.

**Nicht im Umfang:** Zahlungen, Kontoauszüge, Bank, Mahnwesen, E-Mail-/Scanner-Eingang, Seitentrennung, DATEV/RZL, mehrstufige Freigabe, SSO.

**Phasen** (Auflösung des Widerspruchs „Phase 0 ohne KI“ vs. „KI-Call“, siehe [O-01]):

| Phase | Inhalt | Kosten |
|---|---|---|
| 0 | Gerüst laut Auftrag: Datenmodell, Mandantentrennung, Upload, ZUGFeRD/XRechnung-Parser, Prüfregeln, Audit, BMD-Export, **KI nur als Stub** („unbekannt“). Screens für Buchhalter und Kunde. Budgetzähler und Kosten-Popup bereits eingebaut, laufen gegen den Stub. | 0 $ |
| 1 | Echter Claude-Adapter hinter Schalter `AI_PROVIDER=claude`. Aktivierung **nur** nach deiner ausdrücklichen Freigabe, mit API-Key, den **du** anlegst. | max. 7 $ gesamt |

---

## 2. Rollen und Screens

| Rolle | Darf |
|---|---|
| `accountant` (Buchhalter) | Kunden anlegen, Kontenplan pflegen, Einstellungen (Ist/Soll, Sammelkonten), alle Belege des eigenen Büros sehen, Vorschläge ändern, freigeben/ablehnen, Kontoanfragen bearbeiten, Export erzeugen, Budget sehen |
| `client_user` (Kunde) | Nur eigene Belege hochladen und deren Status sehen, Kontoanfrage auslösen |

### Kunde (ein Screen, bewusst minimal)
- Upload-Feld **„Rechnung reinziehen“** (PDF, PNG, JPG, XML; max. 10 MB, 1 Datei pro Vorgang)
- Auswahl **Eingangsrechnung / Ausgangsrechnung** (Pflicht, keine Vorauswahl, damit niemand versehentlich falsch bucht)
- **„Rechnung beschreiben“** (optional, max. 500 Zeichen)
- **„Datum der Rechnung wählen“** (Pflicht)
- Button **„Rechnung übermitteln“** → bei aktivierter KI zuerst Kosten-Popup (Abschnitt 8)
- Darunter: Liste „Meine Rechnungen“ mit Status (eingereicht / in Prüfung / beim Buchhalter / gebucht / Rückfrage)
- Bei „kein Konto gefunden“: Hinweis und Button **„Neues Konto beim Buchhalter anfragen“** (Freitext: wofür war die Ausgabe?)

Der Kunde sieht **keine** Konten, Steuercodes oder Konfidenzwerte. Das hält die Ansicht einfach und vermeidet, dass er Buchhaltungsentscheidungen trifft.

### Buchhalter
1. **Kunden**: anlegen, Stammdaten (Name, UID, Ist-/Sollbesteuerung, Sammel-Kreditor/-Debitor, Kontenplan-Stelligkeit).
2. **Kontenplan je Kunde**: Konto-Nr., Bezeichnung, Typ (Aufwand/Erlös/sonstig), Standard-Steuercode, optional Stichworte (z. B. „Reinigung, Putzmittel“). CSV-Import für die Erstbefüllung.
3. **Eingangskorb** (Hauptarbeitsliste): alle Belege mit Stufe, Markierungen (Datum weicht ab, Dublettenverdacht, Pflichtangabe fehlt, älter als 180 Tage) und Filter. Sammelfreigabe für „sehr sicher“ ohne Markierung, Einzelprüfung für den Rest.
4. **Belegdetail**: Belegvorschau links, Buchungssatz rechts (editierbar), Prüfergebnisse, Audit-Historie.
5. **Kontoanfragen**: Anfrage des Kunden → Konto anlegen oder bestehendes zuweisen → Beleg wird neu bewertet.
6. **Export**: Zeitraum wählen, Vorschau, Datei erzeugen, als „exportiert“ markieren.
7. **KI-Budget**: verbraucht / Rest von 7 $, Liste aller Aufrufe.

---

## 3. Ablauf und Statusmodell

```
uploaded ──► checking ──► proposed ──► approved ──► exported
                │            │   ▲         
                │            │   └── (Buchhalter korrigiert)
                │            ├─► rejected  (Buchhalter lehnt ab, Begründung Pflicht)
                │            └─► account_missing ──► (Konto angelegt) ──► checking
                └─► failed  (Datei unlesbar, KI-Fehler, Budget erschöpft) ──► manuell
```

- **Stufe** (`confidence_level`) ist ein Attribut des Vorschlags, kein eigener Status: `high` („sehr sicher“), `low` („unsicher“), `no_account` („kein Konto gefunden“, führt zu `account_missing`).
- **Markierungen** (`flags`) sind unabhängig von der Stufe: `date_mismatch`, `duplicate_suspect`, `missing_mandatory_field`, `older_than_180_days`, `xml_pdf_mismatch`.
- Jeder Statuswechsel und jede Änderung am Buchungssatz erzeugt ein **Audit-Event** (append-only, Nutzer, Zeitstempel, alter/neuer Wert).
- `approved` und `exported` sind für Änderungen gesperrt. Korrektur nach Export nur über Storno-Beleg ([O-14]).

### Wann ist ein Vorschlag „sehr sicher“?
Nicht allein die Selbsteinschätzung der KI, die ist erfahrungsgemäß schlecht kalibriert. Vorschlag:

`high` nur wenn **alle** gelten:
1. KI-Konfidenz ≥ Schwelle `T_HIGH` (Wert offen, [O-05]; Startwert zum Testen 0,85),
2. Konto existiert im Kontenplan des Kunden,
3. Summen stimmen (Netto + Steuer = Brutto, je Steuersatz ±0,01 €),
4. keine Markierung gesetzt.

Sonst `low`. Damit hängt „sehr sicher“ an prüfbaren Fakten und nicht nur an einer Zahl.

### Datumsabgleich
- Kunde gibt `date_entered` ein, Parser/KI liest `date_extracted` aus.
- Gleich → nichts. Ungleich oder nicht auslesbar → Markierung `date_mismatch`, im Eingangskorb sichtbar. Der Buchhalter wählt das gültige Datum, das wird auditiert.
- Für den Export gilt das vom Buchhalter bestätigte Datum, ohne Abweichung das gemeinsame.

---

## 4. Datenmodell

Begriffe: **Tenant** = Buchhaltungsbüro (im Test: eines). **Client** = Kunde des Büros (entspricht dem Mandanten in BMD). Jede Tabelle hat `tenant_id`, alle kundenbezogenen Tabellen zusätzlich `client_id`.

| Tabelle | Wichtige Felder |
|---|---|
| `tenant` | id, name |
| `user` | id, tenant_id, email, name, role_id, client_id (nur bei `client_user`) |
| `role` | id, tenant_id, code (`accountant`, `client_user`) |
| `client` | id, tenant_id, name, vat_id, tax_basis (`accrual` = Soll / `cash` = Ist), collective_creditor_account, collective_debtor_account, account_digits |
| `account` | id, tenant_id, client_id, number, name, kind (`expense`/`revenue`/`other`), default_tax_code_id, keywords, active |
| `tax_code` | id, tenant_id, code, label, rate_percent, direction (`input`/`output`), bmd_tax_code, kind (`standard`/`reverse_charge`/`ic_acquisition`/`ic_supply`/`exempt`) |
| `cost_center` | id, tenant_id, client_id, number, name (im Test ungenutzt, laut Phase-0-Auftrag aber angelegt) |
| `business_partner` | id, tenant_id, client_id, name, vat_id, iban, bmd_account (optional, sonst Sammelkonto) |
| `document` (Beleg) | id, tenant_id, client_id, direction (`incoming`/`outgoing`), status, file_ref, file_sha256, mime_type, description, date_entered, date_extracted, date_final, invoice_number, partner_id, gross_total, currency, uploaded_by, uploaded_at, flags[] |
| `document_line` (Position) | id, tenant_id, document_id, description, net, tax_rate, tax, gross (nur aus E-Rechnung, [O-09]) |
| `posting_proposal` | id, tenant_id, document_id, version, source (`ai`/`stub`/`manual`), confidence, confidence_level, reasoning, created_at |
| `posting_line` | id, tenant_id, proposal_id, account_id, partner_account, tax_code_id, net, tax, gross, text (Split = mehrere Zeilen) |
| `approval` | id, tenant_id, document_id, proposal_id, decision (`approved`/`rejected`), comment, user_id, decided_at |
| `account_request` | id, tenant_id, client_id, document_id, requested_by, note, status (`open`/`done`/`declined`), resolved_account_id |
| `export_batch` | id, tenant_id, client_id, period_from, period_to, file_ref, created_by, created_at |
| `ai_usage` | id, tenant_id, document_id, model, input_tokens, cache_read_tokens, cache_write_tokens, output_tokens, estimated_usd, actual_usd, confirmed_by, created_at |
| `audit_event` | id, tenant_id, entity, entity_id, action, before (JSON), after (JSON), user_id, created_at. **Nur INSERT** (DB-Rechte + Trigger blockieren UPDATE/DELETE) |

### Mandantentrennung
- Jede Abfrage läuft über ein `TenantSession`-Objekt, das `tenant_id` (und bei Kunden `client_id`) aus dem eingeloggten Nutzer setzt. Ein SQLAlchemy-Event (`do_orm_execute`) hängt den Filter an jede Abfrage; ohne gesetzten Kontext wirft es eine Exception.
- Zusätzlich **PostgreSQL Row-Level-Security** auf `tenant_id` als zweite Sicherung.
- Tests: Abfrage ohne Kontext schlägt fehl; Nutzer aus Tenant A sieht keine Daten von B; Kunde X sieht keine Belege von Kunde Y desselben Büros.

---

## 5. Buchungslogik

Grundsatz: Der Export wird aus dem **Personenkonto** heraus gebucht (Konto = Kreditor/Debitor, Gegenkonto = Sachkonto). So arbeitet der BMD-Buchungsimport (Abschnitt 7).

| Fall | Buchungssatz (fachlich) | Steuer |
|---|---|---|
| Eingangsrechnung Inland | Aufwand (netto) + Vorsteuer **an** Kreditor (brutto) | VSt 20/10/13 % |
| Ausgangsrechnung Inland | Debitor (brutto) **an** Erlös (netto) + Umsatzsteuer | USt 20/10/13 % |
| Eingangsrechnung Reverse Charge (z. B. Leistung ausländischer Unternehmer) | Aufwand **an** Kreditor (netto, Rechnung ohne USt); USt und VSt erzeugt BMD über den Steuercode | Steuercode RC |
| Innergemeinschaftlicher Erwerb | Aufwand/Wareneinsatz **an** Kreditor (netto); Erwerbsteuer und VSt über Steuercode | Steuercode igE |
| Ausgangsrechnung ig. Lieferung / EU-Dienstleistung | Debitor **an** Erlös (netto, steuerfrei) | Steuercode igL bzw. sonstige Leistung EU |

Bank kommt nicht vor: gebucht wird die Rechnung, nicht die Zahlung.

### Splitbuchung (mehrere Steuersätze)
Gesamtbetrag auf das Personenkonto, aufgeteilt in **eine Buchungszeile je Steuersatz**, alle mit derselben Belegnummer. Summe der Zeilen = Rechnungsbrutto.

Beispiel Eingangsrechnung Bewirtung 34,00 € brutto:

| Zeile | Gegenkonto | Netto | Satz | Steuer | Brutto |
|---|---|---|---|---|---|
| Speisen | Bewirtung | 20,00 | 10 % | 2,00 | 22,00 |
| Getränke | Bewirtung | 10,00 | 20 % | 2,00 | 12,00 |
| **Summe** | | 30,00 | | 4,00 | **34,00** |

Prüfregel: Summe der Split-Zeilen muss auf den Cent dem Rechnungsbrutto entsprechen, sonst `low`.
Wie BMD die Zeilen zusammenführt (Buchcode, GegenbuchKz), ist teilweise belegt, siehe Abschnitt 7 und [O-08].

### Ist-/Sollbesteuerung
Einstellung je Kunde (`client.tax_basis`). Die **Rechnungsbuchung selbst ist bei beiden gleich**; der Unterschied ist, *wann* die USt in der UVA fällig wird (Soll: Rechnungsmonat, Ist: Zahlungsmonat). Da wir keine Zahlungen buchen, übernimmt BMD die Ist-Logik. Wir speichern die Einstellung und schreiben sie in das Exportfeld zur Versteuerungsart, falls der Buchhalter-Import es nutzt ([O-07]).

### Prüfregeln (deterministisch, vor der KI)
Rechtsgrundlage für Österreich ist **§ 11 UStG 1994**, nicht § 14 (das ist das deutsche UStG), siehe [O-02].

| Regel | Logik |
|---|---|
| Pflichtangaben | Gestaffelt: Kleinbetragsrechnung bis 400 € brutto (reduzierte Angaben), darüber volle Angaben inkl. UID des Lieferanten, über 10.000 € brutto zusätzlich UID des Empfängers (WKO-Checkliste, RIS § 11 UStG 1994). Bei Bildern/PDF ohne XML kann das erst nach der Extraktion geprüft werden. |
| Dublette | Gleiche Rechnungsnummer + gleicher Geschäftspartner + gleicher Bruttobetrag beim selben Kunden; zusätzlich gleicher Datei-Hash. Ergebnis: Markierung, **keine** automatische Ablehnung. |
| Datum älter als 180 Tage | Plausibilitätsregel aus dem Auftrag, kein gesetzliches Kriterium ([O-03]). Nur Markierung. |
| Summen | Netto + Steuer = Brutto je Steuersatz, Toleranz 0,01 €. |
| XML vs. Eingabe | Bei E-Rechnung Werte aus dem XML gegen Kundeneingabe abgleichen. |

---

## 6. KI-Schnittstelle

```python
class AiProvider(Protocol):
    def extract(self, doc: DocumentInput) -> ExtractionResult: ...
    def propose_posting(self, doc: ExtractionResult, ctx: ClientContext) -> PostingSuggestion: ...
    def estimate_cost(self, doc: DocumentInput, ctx: ClientContext) -> CostEstimate: ...
```

- **`StubProvider`** (Default, Phase 0): `extract` liefert alle Felder „unbekannt“, `propose_posting` liefert `confidence_level = low` ohne Konto, `estimate_cost` liefert 0 $.
- **`ClaudeProvider`** (Phase 1, erst nach Freigabe): ein einziger Aufruf pro Rechnung, der Extraktion und Kontierung zusammen erledigt (spart einen Call). Antwort als strukturiertes JSON (Tool-Use mit festem Schema), keine Freitext-Auswertung.
- **E-Rechnungen (ZUGFeRD/XRechnung)** werden deterministisch geparst. Die KI bekommt dann nur noch die geparsten Felder als Text (kein PDF/Bild), das ist deutlich billiger.

### „Die KI kennt den Kunden“: was technisch geht
Die API ist **zustandslos**: Es gibt kein Gedächtnis zwischen Aufrufen. Der Kontenplan muss bei jedem Aufruf mitgeschickt werden. Effizient wird es durch:
1. **Kompaktes Format**: nur `Nummer|Bezeichnung|Stichworte|Standard-Steuercode`, eine Zeile je Konto. 100 Konten ≈ 1.500 Token.
2. **Prompt-Caching**: Systemanweisung + Kontenplan als fester, gecachter Block vorne, die Rechnung dahinter. Cache-Treffer kosten 5 % (Sonnet 5.5) bzw. 10 % (Haiku 5.5) des normalen Eingabepreises. Mindestlänge 512 Token, Lebensdauer 5 Minuten (Standard) oder 1 Stunde.
3. **Ehrliche Einschätzung:** Im Testbetrieb mit vereinzelten Uploads läuft der Cache meist ab, bevor die nächste Rechnung kommt. Die Ersparnis liegt dann bei ca. 0,5 Cent pro Rechnung (Sonnet). Caching lohnt sich vor allem, wenn mehrere Rechnungen am Stück hochgeladen werden. Wir bauen es ein, rechnen in der Schätzung aber **ohne** Cache-Treffer (Worst Case).
4. **Lernen aus Freigaben** (später, [O-11]): Korrekturen des Buchhalters je Lieferant speichern und als „bisher so gebucht“ mitschicken. Das verbessert die Treffer mehr als jedes Modell-Upgrade und kostet kaum Token.

---

## 7. BMD-Export

### Quellenlage
BMD veröffentlicht die Feldbeschreibung des NTCS-Buchungsimports nicht frei. Die folgenden Angaben stammen aus öffentlichen Dokumentationen von Drittanbietern, die dieses Format erzeugen oder lesen:
- dvo Software: *Handbuch BuErf-Import Fibu (BMD BuErf-Modul)*, 05.10.2021, https://dvo.at/PDF/ReleaseNotes/Handbuch_BuErf_Import_Fibu_(BMD_BuErf-Modul)_05102021.pdf
- COSMO CONSULT, BMD-NTCS-Schnittstelle, Export Einkaufsbelege / Verkaufsbelege: https://docs.cosmoconsult.com/de-de/business-central/bmd-ntcs-interface/3_Features/Export_Import_Documents/PurchaseDocuments.html und .../SalesDocuments.html
- finHero, BMD NTCS Buchungsimport (Trennzeichen, Zahlen-/Datumsformat, Kodierung): https://fin-hero.de/knowledge/bmd-ntcs-buchungsimport/

**Pflicht vor Echtnutzung:** eine Testdatei mit 5 Belegen vom Buchhalter in einen BMD-Testmandanten einspielen lassen ([O-08]). Erst danach gilt das Format als bestätigt.

### Format (Stand der Recherche)
- CSV, Trennzeichen **Semikolon**, Dezimalkomma, Datum `TT.MM.JJJJ`, Kodierung Windows-1252 oder UTF-8 (finHero). Kopfzeile mit Feldnamen. Keine Semikolons in Texten (dvo).
- Eine Zeile je Buchungszeile, bei Split mehrere Zeilen mit gleicher Belegnummer.

| Feld | Inhalt bei uns | Beleg |
|---|---|---|
| `satzart` | `0` (Fibu-Buchung) | dvo, COSMO |
| `konto` | Personenkonto: Kreditor (ER) / Debitor (AR); im Test Sammelkonto des Kunden | COSMO |
| `gkonto` | Sachkonto (Aufwand/Erlös) | COSMO |
| `belegnr` | interne laufende Nummer, nur Ziffern, max. 9 Stellen | dvo |
| `belegdatum` | `date_final` | dvo |
| `buchdatum` | wie Belegdatum [ANNAHME O-08] | dvo |
| `buchsymbol` | `ER` Eingangsrechnung, `AR` Ausgangsrechnung (Gutschriften `EG`/`AG` später) | COSMO |
| `buchcode` | ER: `2` (Haben), AR: `1` (Soll) | COSMO |
| `betrag` | **Brutto** je Zeile, weil führendes Konto ein Personenkonto ist; ER negativ, AR positiv | COSMO, dvo |
| `prozent` | Steuersatz (20, 10, 13, 0) | dvo, COSMO |
| `steuer` | Steuerbetrag, Vorzeichen umgekehrt zu `betrag` (für AR belegt, für ER [ANNAHME]) | COSMO |
| `steuercode` | Code aus der MWST-Buchungsmatrix des BMD-Mandanten, siehe unten | COSMO, dvo |
| `text` | max. 40 Zeichen: Partnername + Kurzbeschreibung | dvo |
| `extbelegnr` | Rechnungsnummer des Lieferanten / eigene Rechnungsnummer, max. 35 Zeichen | dvo, COSMO |
| `dokument` | Dateiname des PDFs (wird mitgeliefert, optional) | dvo, COSMO |

### Steuercodes
Die Codes sind **mandantenabhängig konfigurierbar** in BMD (COSMO: „lt. NTCS Tabelle und Einrichtung in der MWST Buchungsmatrix“). Deshalb pflegen wir sie als Tabelle `tax_code.bmd_tax_code` und befüllen sie mit diesen Startwerten aus dem dvo-Handbuch:

| Fall | Code | Prozent |
|---|---|---|
| Vorsteuer 20/10/13 % | 2 | 20/10/13 |
| Umsatzsteuer 20/10/13 % | 1 | 20/10/13 |
| Innergemeinschaftlicher Erwerb (Erwerbsteuer) | 9 | 20/10/13 |
| Reverse Charge, ausländische Unternehmen | 19 | 20 |
| Innergemeinschaftliche Lieferung | 7 | 0 |
| Sonstige Leistung EU (Ausgang, ZM-pflichtig) | 77 | 0 |
| Aufwand sonstige Leistung EU mit VSt-Abzug | 79 | 20 |

Reverse Charge im Inland (z. B. Bauleistungen) ist im dvo-Auszug nicht eindeutig zugeordnet: [O-08].

### Beispiel Eingangsrechnung (erfundene Testdaten)
Reinigung 120,00 € brutto (100,00 netto, 20 % VSt), Sammelkreditor 33000, Aufwandskonto 7200:
```
satzart;konto;gkonto;belegnr;belegdatum;buchsymbol;buchcode;betrag;prozent;steuer;steuercode;text;extbelegnr
0;33000;7200;1;03.12.2026;ER;2;-120,00;20;20,00;2;Musterreinigung GmbH Büroreinigung;R-2026-0815
```
Kontonummern sind Beispiele, die echten kommen aus dem Kontenplan des Kunden.

---

## 8. Kosten-Schutz

### Aktuelle Preise (Claude API, geprüft 05.12.2026, platform.claude.com/docs/en/about-claude/pricing)

| Modell | Eingabe / 1 Mio. Token | Cache-Treffer | Ausgabe / 1 Mio. Token |
|---|---|---|---|
| Haiku 5.5 (Prompt ≤ 100k) | 0,10 $ | 0,01 $ | 0,50 $ |
| Sonnet 5.5 | 2,00 $ | 0,10 $ | 10,00 $ |
| Opus 5.5 | 4,00 $ | 0,20 $ | 20,00 $ |

### Kosten pro Rechnung (Schätzung, 1-seitiges PDF)
Annahmen: PDF-Seite bis 3.000 Text-Token + max. 1.568 Bild-Token (PDF-Doku), Anweisung + Kontenplan 2.500 Token, Beschreibung 50 Token, Antwort bis 800 Token.

| Modell | ohne Cache | mit Cache-Treffer | Rechnungen für 7 $ (Worst Case) |
|---|---|---|---|
| Haiku 5.5 | 0,11 Cent | 0,09 Cent | ca. 6.300 |
| **Sonnet 5.5** | **2,2 Cent** | 1,75 Cent | ca. 310 |
| Opus 5.5 | 4,5 Cent | 3,5 Cent | ca. 155 |

Jede weitere PDF-Seite: Sonnet +0,9 Cent, Haiku +0,05 Cent. Ein Foto (JPG) ist billiger als ein PDF, weil keine Textschicht dazukommt. E-Rechnungen (nur geparste Felder als Text, ca. 1.500 Token): Sonnet ca. 1,6 Cent.

**Empfehlung:** Start mit **Sonnet 5.5** (Kontierung ist die Kernleistung, 2 Cent sind für einen Test unkritisch). Dieselben 20 Testbelege einmal mit Haiku 5.5 laufen lassen (Kosten < 0,05 $) und vergleichen. Wenn Haiku gleich gut kontiert, auf Haiku umstellen.

### Mechanik
1. **Schätzung vor jedem Aufruf**, lokal und ohne API-Call: Seitenzahl bzw. Bildgröße (Formel ⌈Breite/28⌉ × ⌈Höhe/28⌉), Kontenplanlänge, maximale Ausgabe-Token. Immer Worst Case (kein Cache-Treffer).
2. **Popup** nach Klick auf „Rechnung übermitteln“: „KI-Auswertung kostet geschätzt höchstens 0,03 $. Bisher verbraucht: 1,24 $ von 7,00 $. [Abbrechen] [Kostenpflichtig auswerten]“. Ohne Bestätigung kein Call. Bestätigung wird mit Nutzer und Zeit in `ai_usage` gespeichert.
3. **Harter Deckel serverseitig**: Vor dem Call wird `Summe(actual_usd) + Schätzung` gegen 7,00 $ geprüft, in derselben Datenbanktransaktion mit Sperre (kein Doppelklick-Rennen). Reicht das Budget nicht, wird der Call verweigert und der Beleg geht an den Buchhalter zur manuellen Kontierung.
4. **Ist-Kosten** werden nach jedem Call aus den Token-Angaben der API-Antwort (`usage`) berechnet und gespeichert.
5. **Sicherheitsabstand**: interner Deckel 6,50 $, damit Abweichungen zwischen Schätzung und Abrechnung nie über 7 $ führen.
6. **Zweite Sicherung außerhalb der App** (empfohlen): API-Guthaben in der Anthropic Console nur als Prepaid aufladen, automatisches Nachladen aus. Dann ist bei leerem Guthaben technisch Schluss, auch wenn die App einen Fehler hat ([O-04]).
7. Preise liegen in einer Konfigurationsdatei mit Datum und müssen vor Aktivierung erneut geprüft werden.

Wichtig: Dein Claude-Max-Abo deckt API-Aufrufe **nicht** ab. Für Phase 1 brauchst du ein separates Konto in der Anthropic Console mit Guthaben. Das lege ich nicht an.

---

## 9. Technik (Phase 0)

- Python 3.12, FastAPI, PostgreSQL, SQLAlchemy 2, Alembic, pytest (laut Auftrag).
- Dateispeicher über Interface `FileStorage` (`put`, `get`, `delete`), Implementierung lokal (`LocalFileStorage`), Dateiname = SHA-256.
- E-Rechnung: ZUGFeRD 2.x (XML aus PDF/A-3 extrahieren) und XRechnung (UBL und CII) mit `lxml`, Testdateien selbst erzeugt.
- Oberfläche: serverseitig gerenderte Seiten (Jinja2 + etwas HTMX), kein eigenes Frontend-Projekt. Für 2 Nutzer reicht das und spart Aufwand ([O-12]).
- Login: einfache Sitzung mit Passwort-Hash, 2FA erst vor Echtbetrieb.
- Alles läuft lokal per `docker compose` (Postgres + App). Keine Cloud, keine Kosten.

---

## 10. Vor Echtbetrieb (für den Test bewusst ausgeklammert)

Für den Test laut deiner Vorgabe egal, vor echten Kundendaten aber Pflicht:
- **DSGVO**: AV-Vertrag mit Anthropic (Art. 28), Verarbeitungsort klären, Löschkonzept, Verarbeitungsverzeichnis.
- **Aufbewahrung**: 7 Jahre nach § 132 BAO, unveränderbare Ablage.
- **Sicherheit**: 2FA, Backups, Hosting in der EU.
- **Haftung**: Vorschläge sind Vorschläge, die Freigabe bleibt beim Buchhalter (ist im Ablauf so umgesetzt).

---

## 11. Entscheidungen, die ich getroffen habe

| Entscheidung | Grund |
|---|---|
| KI in Phase 0 nur als Stub, echter Adapter in Phase 1 nach Freigabe | Löst den Widerspruch zwischen Auftrag und Vorstellung; null Kosten bis zur Freigabe |
| Ein KI-Call pro Rechnung (Extraktion + Kontierung) | Halbiert Grundkosten, Kontenplan wird nur einmal gesendet |
| „Sehr sicher“ = KI-Konfidenz **und** prüfbare Fakten | KI-Selbsteinschätzung allein ist unzuverlässig |
| Buchen über Personenkonto (Sammelkreditor/-debitor) | So erwartet der BMD-Import die Buchung (COSMO, dvo) |
| Steuercodes als pflegbare Tabelle | Codes sind in BMD je Mandant einstellbar |
| Kunde sieht keine Konten | Einfachheit, Verantwortung beim Buchhalter |
| Dublette nur markieren, nie automatisch ablehnen | Fehlalarme (z. B. Teilrechnungen) dürfen nichts verschwinden lassen |
| Kostenschätzung lokal statt per API | Schätzung selbst darf nichts kosten und kein Netz brauchen |
