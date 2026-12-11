# Kerstkaarten 2026

Overzicht van wie dit jaar een kerstkaart van Blom krijgt, met of zonder geschenk, en van wie de kaart komt. Per relatie staan het adres voor de envelop, de handgeschreven tekst, de toelichting en de kosten.

De pagina is overgezet uit een Claude-artifact (stand 25 november 2026). Werking en vormgeving zijn gelijk gebleven.

## Inloggen

Inloggen gaat met het centrale Blom-account, hetzelfde als op de startpagina (blominterieurs.github.io) en in de Collectiekeuze. Staat de pagina op hetzelfde adres als de startpagina, dan deelt ze de inlog: wie op de startpagina is ingelogd, is hier automatisch ingelogd, en andersom.

Toegang heeft wie een account heeft én bij wie het vinkje "Kerstkaarten 2026" aan staat; beheerders zien altijd alles. Per persoon is ook in te stellen of die mag bewerken of alleen mag lezen; bij alleen lezen ontbreken de knoppen voor aanpassen en toevoegen en weigert de database het opslaan. Accounts en vinkjes beheer je in de Collectiekeuze (Menu, Gebruikers). De vinkjes staan in Supabase in het schema `gebruikersbeheer` (tabellen `apps` en `zichtbaarheid`); de database controleert ze via `public.mag_app`.

## Waar de gegevens staan

In deze repo staan geen relatiegegevens. Alles staat in Supabase, project **Database V1**, schema **`kerstkaarten_2026`**:

| Tabel | Inhoud |
| --- | --- |
| `kerstkaarten_2026.gegevens` | De lijst zelf: rij `kaarten` (alle relaties), `uitleg` (de tekst onder "Hoe is deze selectie gemaakt?"), `prijs` en `donatie` |
| `kerstkaarten_2026.aangepaste_kaarten` | Per aangepaste relatie één rij. `data.cur` bevat de velden die nu afwijken van het origineel, `data.hist` de geschiedenis: wie, wanneer, oud, nieuw en toelichting |
| `kerstkaarten_2026.toegevoegde_kaarten` | Per toegevoegde kaart één rij met alle velden. `data.deleted = true` betekent dat de kaart weer is verwijderd |

De rijen met aanpassingen hebben ook `bijgewerkt_op` en `bijgewerkt_door` (het e-mailadres waarmee is ingelogd). Het `id` van een aangepaste kaart is het `id` van de relatie in de rij `kaarten`.

De pagina praat alleen met drie functies: `public.kerstkaarten_2026_gegevens` (de lijst), `public.kerstkaarten_2026_lees` (aanpassingen) en `public.kerstkaarten_2026_zet` (opslaan). De tabellen zelf zijn van buitenaf niet te benaderen. De pagina haalt elke 20 seconden de laatste aanpassingen op, zodat je die van collega's ziet.

## Batches

De kaarten gaan in drie batches de deur uit.

- **Batch 1** is verstuurd. Welke kaarten dat zijn staat in de rij `batch1` van `gegevens` (een lijst met het `id` van elke kaart). De pagina vergrendelt die kaarten: geen "Pas kaart aan" en geen terugzetten. De database zelf controleert dit nog niet.
- **Batch 2** is elke andere kaart die verstuurd wordt: een relatie die van "Geen kaart" op versturen is gezet (knop "Toevoegen aan batch 2") of een toegevoegde kaart.
- **Batch 3** zijn kaarten voor collega's, toegevoegd met "+ Kaart toevoegen" en de keuze "Collega (batch 3)". Die hebben `batch: "3"` in `toegevoegde_kaarten`, geen adres, de Nederlandse kerstmanvideo en geen kalender.

De deadline voor batch 2 en 3 (14 december 2026, 15.00 uur) staat bovenaan in `js/app.js`.

## Kerstmanvideo en kalender

De QR-code op de kaart verwijst naar een kerstmanvideo in het Nederlands of het Duits, en bij de kaart gaat een Nederlandse of een Oostenrijkse kalender. De pagina bepaalt dit zelf: een Duitse groet of een adres in Oostenrijk geeft de Duitse video en de Oostenrijkse kalender, al het andere (ook een Engelse groet) de Nederlandse. Per kaart is dit aan te passen in "Pas kaart aan" (video: Nederlands of Duits; kalender: Nederlands, Oostenrijks of Geen kalender); een keuze die afwijkt van de regel staat als `vt` (video) en `kt` (kalender) in `data.cur` van de aangepaste kaart. Zonder die velden geldt de regel.

De rij `donatie` in `gegevens` wordt niet meer gebruikt: de donatie staat niet meer in de begroting.

## Opbouw

| Pad | Inhoud |
| --- | --- |
| `index.html` | Inlogscherm en de pagina: kop, selectie en de vensters voor aanpassen |
| `css/stijl.css` | Opmaak in de Blom-huisstijl |
| `js/opslag.js`, `js/config.js` | Inloggen, gegevens ophalen en aanpassingen opslaan |
| `js/app.js` | Filters, kaartweergave in 3D, begroting, aanpassen en Excel-download; start na het inloggen |
| `js/vendor/` | Supabase-bibliotheek (zelfde versie als de startpagina) |
| `supabase/migrations/` | De tabellen en functies in de database |
| `img/` | Voor-, binnen- en achterkant van de kaart en de foto's van de geschenken |

## Lokaal bekijken

Start een server in deze map en ga naar http://localhost:8765:

```
python -m http.server 8765
```

Lokaal log je apart in: de gedeelde inlog geldt alleen op het adres van de startpagina.
