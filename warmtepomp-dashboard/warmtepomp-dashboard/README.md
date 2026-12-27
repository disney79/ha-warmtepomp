# Warmtepomp-dashboard voor Home Assistant

Een Nederlandstalig dashboard dat de warmtepomp stuurt op de stroomprijs, met een vakantiemodus.

## Wat zit erin

- **Samenvatting** in gewone taal: binnentemperatuur, sturing, stroomprijs en waterdruk
- **Prijssturing** op kwartierprijzen, met correctie voor zacht weer, een vangnet bij kou en een rem bij te warm
- **Vakantiemodus**: vul vertrek en thuiskomst in, het huis is weer warm als je terugkomt
- **Grafieken** van temperaturen, stroomverbruik, stroomprijs en gasverbruik

| Bestand | Inhoud |
|---|---|
| `dashboard.yaml` | Het dashboard |
| `packages/warmtepomp.yaml` | De helpers en de automatisering |

## Nodig

- Home Assistant met een thermostaat die een temperatuur accepteert (`climate`)
- [apexcharts-card](https://github.com/RomRider/apexcharts-card), via HACS
- Een Tibber-prijzenintegratie die de kaart `custom:tibber-prices-chart-card` levert. Gebruik je die niet, verwijder dan die kaart.
- Een weerintegratie met dagverwachting

## Installeren

1. Vervang in beide bestanden de entiteiten uit de tabel hieronder door die van jezelf.
2. Zet `packages/warmtepomp.yaml` in de map `packages` van je configuratie en voeg dit toe aan `configuration.yaml`, als het er nog niet staat:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

3. Controleer de configuratie en herstart Home Assistant. De automatisering is daarna meteen actief en past je thermostaat aan.
4. Maak een nieuw dashboard, open de Raw configuration editor en plak daar `dashboard.yaml` in.
5. Zet **Temperatuur tijdens vakantie** op bijvoorbeeld 16 °C en **Opwarmtijd per graad** op 4 uur. Na de eerste start staan ze op hun minimum (12 °C en 1 uur).

## Entiteiten om te vervangen

| In de bestanden | Wat het is |
|---|---|
| `climate.thermostaat` | Thermostaat van de warmtepomp |
| `sensor.woonkamer_temperatuur` | Temperatuur woonkamer, hierop wordt gestuurd |
| `sensor.familiekamer_temperatuur` | Temperatuur tweede kamer, alleen weergave |
| `sensor.buitentemperatuur` | Buitentemperatuur |
| `sensor.verwarming_waterdruk` | Waterdruk in bar |
| `sensor.huis_vermogen` | Stroomverbruik van het huis in W |
| `sensor.gasmeter` | Gasmeterstand in m³ |
| `sensor.stroomprijzen` | Prijzen van vandaag en morgen, zie hieronder |
| `sensor.mijn_huis_` | Voorvoegsel van je Tibber-prijssensoren |
| `weather.thuis` | Weerintegratie |
| `VUL_HIER_JE_DEVICE_ID_IN` | Apparaat-ID voor de Tibber-prijskaart |

### Formaat van `sensor.stroomprijzen`

Deze sensor zit niet in de bestanden. Hij heeft een attribuut `prices` nodig met een lijst op volgorde van tijd, prijs in euro per kWh:

```yaml
prices:
  - time: "2026-01-01T00:00:00+01:00"
    price: 0.25
  - time: "2026-01-01T00:15:00+01:00"
    price: 0.24
```

Zonder prijzen blijft de sturing werken op een vaste basisstand.

## Vakantiemodus

Het opwarmen begint `(20 − vakantietemperatuur) × opwarmtijd per graad` uur voor thuiskomst. Bij 16 °C en 4 uur per graad is dat 16 uur. Is het huis te laat warm, verhoog dan de opwarmtijd.

De automatisering moet aan blijven staan, want de vakantiemodus is daar onderdeel van.

## Let op

De temperaturen zijn afgestemd op één huis. Controleer ze voordat je dit gebruikt. Gebruik op eigen risico.
