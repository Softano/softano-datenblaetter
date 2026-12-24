# Datenblätter der Softano-Hardware

Technische Datenblätter zu den Hardwareprodukten von [softano.eu](https://softano.eu),
je Modell in Deutsch, Englisch und Griechisch.

**223 Modelle × 3 Sprachen = 669 Blätter** (Stand 24.12.2026). Dateiname: `Softano_<Modell>_<Sprache>.pdf`,
Leerzeichen im Modellnamen als Unterstrich — zum Beispiel `Softano_PowerVault_MD1200_de.pdf`.

## Wofür dieses Repo da ist

Die Blätter werden über jsDelivr ausgeliefert und auf den Produktseiten verlinkt:

```
https://cdn.jsdelivr.net/gh/Softano/softano-datenblaetter@<commit>/Softano_<Modell>_<Sprache>.pdf
```

Sie liegen bewusst **nicht** im Repo `Softano/softano-shop`. Dort stehen 1,5 MB Code; die
Blätter wiegen 112 MB, und bei jedem Neubau kämen sie dauerhaft in die Historie.

**Wichtig — ausgeliefert wird aus drei Zweigen, nicht aus `main`:** jsDelivr liefert nur
Pakete bis 50 MB, alle Sprachen zusammen sind 112 MB (am 20.12.2026 gemessen: mit einem
gemeinsamen Stand kamen nicht zwischengespeicherte Blätter als 403 zurück). Deshalb
enthalten `blaetter-de`, `blaetter-en` und `blaetter-el` je nur ihre Sprache (37–39 MB);
`softano_datenblatt.js` nennt je Sprache den Commit seines Zweigs. `main` ist die
Gesamtablage. Nach einem Neubau alle drei Zweige neu schreiben und die Commits in
`softano_datenblatt.js` umstellen.

## Inhalt eines Blattes

Höchstens zwei A4-Seiten im Softano-CI (dunkles Kopfband, Roboto): Kopf mit Modell, Hersteller und Zustand · sechs Kennzahlen ·
Schemazeichnung der Laufwerksschächte · vollständige technische Daten · Zustand und
Herkunft mit Klasse A · Garantie und Lieferzeit · Herstelleradresse EU (GPSR) · Quelle ·
Fußzeile mit Logo und Kontakt je Sprache. Kleines schräges Wasserzeichen „softano.eu"
wie auf den Softwarekarten.

Alle Inhalte kommen aus dem Live-Produkttext im Shop, damit Blatt und Produktseite nie
auseinanderlaufen. Was dort nicht steht, steht auch hier nicht.

## Erzeugt von

`werkzeug/datenblatt/` im Repo `Softano/softano-shop`: `alle.py` (HTML aus dem Shop),
`render.js` (PDF mit Chromium, Schrift aus `schrift/`), `pruefen.py` (Abgleich jedes
Blattes mit dem Produkttext). Verlinkt durch `softano_datenblatt.js` im selben Repo.
