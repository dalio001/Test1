# Template: Monatliche Nachbestellung

- **An:** `supplier-rep` — aus `state/contacts.json` (Adresse NIE von Hand tippen — frühere Bestellungen sind an Tippfehlern gescheitert)
- **Betreff:** Nachbestellung Versorgung – {{MONAT}}

---

Sehr geehrter Herr {{ANSPRECHPARTNER}},

ich möchte gerne folgende Produkte nachbestellen:

{{PRODUKTLISTE}}
<!-- Pro Produkt: Artikelbezeichnung, Artikelnummer (falls bekannt), Menge.
     WICHTIG: Verbrauchsrate explizit angeben (z. B. "1 Stück pro Tag"),
     damit die Reichweite der Lieferung korrekt kalkuliert wird —
     das wurde in der Vergangenheit falsch angenommen. -->

Mein Verbrauch: {{VERBRAUCHSRATE}}

Bitte senden Sie mir eine kurze Versandbestätigung mit voraussichtlichem
Lieferdatum, sobald das Paket verschickt wurde.

Vielen Dank und freundliche Grüße
{{NAME}}

<!-- Nach dem Senden: /follow-up anbieten — Eintrag in state/open-loops.json
     mit chase_after = Sendedatum + 5 Werktage. -->
