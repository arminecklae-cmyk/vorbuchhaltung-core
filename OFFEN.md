# OFFEN: Annahmen, Widersprüche, offene Fragen

Stand: 05.12.2026. Jeder Punkt hat eine ID `[O-xx]`, auf die [ENTWURF.md](ENTWURF.md) verweist.
Legende: **[ANNAHME]** = nicht belegt, vorläufig so entschieden · **[WIDERSPRUCH]** = Vorgaben passen nicht zusammen · **[FRAGE]** = braucht Entscheidung von dir oder vom Buchhalter.

## A. Widersprüche

| ID | Thema | Problem | Vorschlag |
|---|---|---|---|
| O-01 | KI in Phase 0 | [WIDERSPRUCH] Phase-0-Auftrag: „keine echte KI-Anbindung“. Produktvorstellung: Rechnung „per API Call an AI“. | Phase 0 mit Stub, echter Claude-Adapter als Phase 1, nur nach deiner ausdrücklichen Freigabe. Kosten-Popup und Budgetzähler schon in Phase 0 bauen und testen. |
| O-02 | § 14 UStG | [WIDERSPRUCH] Der KONTEXT nennt „§ 14 UStG“. Das ist das **deutsche** UStG. Für Österreich gelten die Rechnungsmerkmale nach **§ 11 UStG 1994** (RIS: https://www.ris.bka.gv.at/eli/bgbl/1994/663/P11/NOR40254354; WKO: https://www.wko.at/vlbg/steuern/rechnung-richtig-ausstellen). | Regeln nach § 11 UStG 1994 umsetzen (Kleinbetragsrechnung bis 400 € brutto, UID des Empfängers über 10.000 € brutto). Deutsche Regeln nur, falls DE-Kunden dazukommen. |
| O-03 | 180-Tage-Regel | [WIDERSPRUCH] Im Auftrag als „Prüfung nach § 14 UStG“ geführt, ist aber keine gesetzliche Anforderung. | Als Plausibilitätsmarkierung umsetzen, nicht als Rechtsprüfung bezeichnen. Schwelle konfigurierbar. |
| O-13 | Umfang KONTEXT vs. Test | [WIDERSPRUCH] KONTEXT beschreibt den vollen Prozess (E-Mail, Scanner, Seitentrennung, DATEV/RZL, mehrstufige Freigabe). Deine Vorstellung ist viel schlanker. | Entwurf folgt deiner Vorstellung. Rest bleibt im KONTEXT als spätere Ausbaustufe. |
| O-15 | Steuerbetrag bei Personenkonto | [WIDERSPRUCH] dvo-Handbuch: Feld `steuer` nur bei nicht-personenkontenführenden Konten relevant. COSMO-Export: liefert `steuer` auch bei Buchung über Kreditor/Debitor. | Feld mitliefern; im BMD-Testimport (O-08) prüfen, ob BMD es nutzt oder aus `prozent` selbst rechnet. |

## B. Annahmen aus dem KONTEXT (dort als [ANNAHME] markiert)

| ID | Punkt | Entscheidung für den Test |
|---|---|---|
| O-09 | Positionsebene-Extraktion | [ANNAHME] Positionen nur aus E-Rechnungen (XML) übernehmen. Aus PDF/Bild extrahiert die KI nur Kopfdaten und Summen je Steuersatz. Das reicht für Split nach Steuersatz. |
| O-10 | Lieferantenkommunikation | [ANNAHME] Nicht im Test. Rückfragen laufen nur Buchhalter ↔ Kunde über die Kontoanfrage. |
| O-06 | LLM-/OCR-Wahl | [ANNAHME] Kein separates OCR. Claude liest PDF und Bild direkt. Start mit Sonnet 5.5, Vergleich mit Haiku 5.5 auf denselben Testbelegen. |
| O-16 | Hosting, Backup, Löschkonzept | [ANNAHME] Test läuft lokal per Docker, keine Cloud. Backup = `pg_dump` manuell. Löschkonzept erst vor Echtbetrieb. |
| O-11 | Kontierungsalgorithmus | [ANNAHME] Phase 1 rein KI-basiert. Später: Buchungshistorie je Lieferant als Regel vor der KI (gleicher Lieferant wie zuletzt → gleiches Konto) und als Kontext in den Prompt. Spart Kosten und verbessert die Treffer. |

## C. Offene Fragen

| ID | Frage | Wer | Stand |
|---|---|---|---|
| O-04 | API-Konto: Legst du ein Anthropic-Console-Konto mit **Prepaid-Guthaben und ausgeschaltetem Auto-Reload** an? Das ist die zuverlässigste Grenze bei 7 $. Mindestaufladebetrag habe ich nicht verifiziert. | du | [FRAGE] erst für Phase 1 |
| O-05 | Konfidenzschwelle „sehr sicher“ | du + Testdaten | [FRAGE] laut dir vorerst offen. Startwert 0,85 nur zum Testen. Nach 20–30 Testbelegen anhand der Trefferquote festlegen. |
| O-07 | Ist-/Sollbesteuerung im Export | Buchhalter | [ANNAHME] Rechnungsbuchung ist bei beiden gleich, BMD steuert die UVA-Zuordnung über die Mandanteneinstellung. Das Feld zur Versteuerungsart (COSMO: `ts-versteuerungsart`, 0 = sofort, 1 = bei Zahlung) liefern wir nur, wenn der Buchhalter-Import es braucht. |
| O-08 | **BMD-Importformat bestätigen** | Buchhalter | [ANNAHME] Format aus Drittanbieter-Dokus (dvo, COSMO, finHero), keine offizielle BMD-Feldbeschreibung öffentlich. Nicht belegt: Vorzeichen von `steuer` bei ER, ob `buchdatum` = `belegdatum` sein soll, Kodierung im konkreten Import, Zusammenführen von Split-Zeilen (`buchcode`/`gegenbuchkz`), Steuercode für **Reverse Charge Inland** (z. B. Bauleistungen § 19 Abs. 1a UStG). **Lösung:** Buchhalter spielt eine Testdatei in einen BMD-Testmandanten ein und schickt, falls vorhanden, seine Importdefinition. Steuercodes seiner MWST-Buchungsmatrix eintragen. |
| O-17 | Personenkonten | Buchhalter | [FRAGE] BMD bucht ER/AR über Kreditor/Debitor. Dein Ablauf kennt nur Sachkonten. Vorschlag für den Test: je Kunde **ein Sammelkreditor und ein Sammeldebitor**. Will der Buchhalter Einzel-Lieferantenkonten (für Offene Posten), müssen Personenkonten mitgepflegt werden. |
| O-12 | Oberfläche | du | [ANNAHME] Serverseitige Seiten (Jinja2/HTMX) statt eigener React-App. Reicht für 2 Nutzer. Einwand? |
| O-14 | Korrektur nach Export | Buchhalter | [ANNAHME] Exportierte Buchungen sind gesperrt. Korrektur in BMD oder per Storno-Beleg im Tool. |
| O-18 | Gutschriften | du | [FRAGE] Sollen Gutschriften (Eingangs-/Ausgangsgutschrift) schon im Test vorkommen? Brauchen eigene Buchungssymbole (`EG`/`AG`) und umgekehrte Vorzeichen. Vorschlag: nein, erst nach dem ersten Testlauf. |
| O-19 | Fremdwährung | du | [ANNAHME] Nur EUR im Test. Rechnungen in anderer Währung werden markiert und manuell gebucht. |
| O-20 | Mehrseitige / mehrere Rechnungen in einer Datei | – | [ANNAHME] Eine Datei = eine Rechnung. Keine Seitentrennung im Test. |
| O-21 | Kosten-Popup beim Kunden | du | [FRAGE] Im Test bist du beides. Im Echtbetrieb ist ein Kosten-Popup beim Endkunden ungewöhnlich. Später eher: Budget je Kunde, Popup nur beim Buchhalter. Für den Test bleibt es wie gewünscht vor **jedem** Call. |

## D. Vor Echtbetrieb (für den Test bewusst zurückgestellt)

- DSGVO: AV-Vertrag mit Anthropic nach Art. 28, Verarbeitungsort, Verarbeitungsverzeichnis, Löschkonzept.
- Aufbewahrung 7 Jahre nach § 132 BAO, unveränderbare Ablage (GoBD-analog).
- 2FA, EU-Hosting, Backups, Penetrationstest. ISO 27001 als Ziel.
- Haftung und AGB: KI-Vorschläge sind unverbindlich, Freigabe beim Buchhalter.
