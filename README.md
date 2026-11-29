# Datenblätter der Softano-Hardware

Technische Datenblätter zu den Hardwareprodukten von [softano.eu](https://softano.eu),
je Modell in Deutsch, Englisch und Griechisch.

**83 Modelle × 3 Sprachen = 249 Blätter.** Dateiname: `Softano_<Modell>_<Sprache>.pdf`,
Leerzeichen im Modellnamen als Unterstrich — zum Beispiel `Softano_PowerVault_MD1200_de.pdf`.

## Wofür dieses Repo da ist

Die Blätter werden über jsDelivr ausgeliefert und auf den Produktseiten verlinkt:

```
https://cdn.jsdelivr.net/gh/Softano/softano-datenblaetter@<commit>/Softano_<Modell>_<Sprache>.pdf
```

Sie liegen bewusst **nicht** im Repo `Softano/softano-shop`. Dort stehen 1,5 MB Code; die
Blätter wiegen 78 MB, und bei jedem Neubau kämen weitere 78 MB dauerhaft in die Historie.

## Inhalt eines Blattes

Zwei A4-Seiten: Kopf mit Modell, Hersteller und Zustandsklasse · Kennzahlen · vollständige
technische Daten · maßstäbliche Schemazeichnung der Laufwerksschächte je Gehäusevariante ·
Zustandsklassen · Garantie- und Versandbedingungen · Herstellerhinweise nach GPSR.
Gekacheltes Wasserzeichen „softano.eu" auf jeder Seite.

Alle technischen Angaben stammen aus Herstellerunterlagen. Was dort nicht steht, bleibt leer.

## Erzeugt von

`cards/hardware/datenblatt.py` über `cards/hardware/drucken.py`.
Verlinkt durch `softano_datenblatt.js` im Repo `Softano/softano-shop`.
