# HSN TSN Datenbank – Fahrzeugdaten als SQL, CSV, XLSX

Diese HSN TSN Fahrzeugdatenbank enthält strukturierte Fahrzeugdaten zu über 35.000 Fahrzeugen und 80 Herstellern.  
Die Datenbank eignet sich für Entwickler, Shopsysteme und Fahrzeugkonfiguratoren.

## Features

- Suche nach HSN / TSN
- 35.000+ Fahrzeuge
- 80+ Hersteller
- SQL, CSV und XLSX Format
- Einfache Integration
- Ideal für Shop Filter
- Regelmäßige Updates

## Einsatzmöglichkeiten

- Fahrzeugauswahl im Shop
- Felgenkonfigurator
- Fahrzeugfilter
- Ersatzteilshops
- Entwicklerprojekte

## Demo & Informationen

Weitere Informationen zur HSN TSN Datenbank:  
https://www.pkwliste.com/de/hsn-tsn-datenbank

## Beispiel

HSN: 0603  
TSN: 764  

Ergebnis als JSON Ausgabe:  
```ruby
{
    "fahrzeugdaten": [
        {
            "hersteller_id": "22958",
            "hersteller_name": "VW",
            "modell_id": "24613",
            "modell_name": "Golf V",
            "fahrzeug_id": "111845",
            "fahrzeug_name": "Golf GTI",
            "fahrzeug_typ": "1K",
            "fahrzeug_form": "Schrägheck",
            "fahrzeug_eg_nummer": "E1*2001/116*0242*",
            "fahrzeug_antriebsachse": "Frontantrieb",
            "fahrzeug_achslast_va": "1050",
            "fahrzeug_achslast_ha": "900",
            "fahrzeug_zul_gesamtgewicht": "1920",
            "fahrzeug_laenge": "4319",
            "fahrzeug_breite": "1759",
            "fahrzeug_hoehe": "1505",
            "fahrzeug_stuetzlast": null,
            "fahrzeug_anhaengelast_gebremst": "1400",
            "fahrzeug_anhaengelast_ungebremst": "710",
            "fahrzeug_treibstoff": "Benzin",
            "fahrzeug_motor": "Ottomotor",
            "fahrzeug_motorcode": "AXX, BWA, CAWB",
            "fahrzeug_motor_oelmenge": "4,6",
            "fahrzeug_schaltgetriebecode": "02Q (MQ350) 6/1",
            "fahrzeug_schaltgetriebe_menge": "2,3",
            "fahrzeug_automatikgetriebecode": "DSG 02E (DQ250) 6/1",
            "fahrzeug_automatikgetriebe_menge": null,
            "fahrzeug_bremsfluessigkeits_menge": "1",
            "fahrzeug_kuehlfluessigkeits_menge": "8",
            "fahrzeug_ps": "200",
            "fahrzeug_kw": "147",
            "fahrzeug_leistung_bei_umdrehungen": "6000",
            "fahrzeug_hubraum": "1984",
            "fahrzeug_co2_emissions_wert": "191",
            "fahrzeug_leergewicht": "1558",
            "fahrzeug_max_kmh": "235",
            "fahrzeug_sitzanzahl": "5",
            "fahrzeug_tueranzahl": "3",
            "fahrzeug_prod_monat_von": "09",
            "fahrzeug_prod_monat_bis": "09",
            "fahrzeug_prod_jahr_von": "2004",
            "fahrzeug_prod_jahr_bis": "2008",
            "fahrzeug_hsn": "0603",
            "fahrzeug_tsn": "764",
            "fahrzeug_vsn": "001"
        }
    ]
}
```

## Formate

- SQL Datenbank
- CSV Datei
- XLSX Datei

## Integration

Die Datenbank kann lokal oder direkt in bestehende Webprojekte integriert werden.
