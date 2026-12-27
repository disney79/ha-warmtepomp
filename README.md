# 🔥 Warmtepomp slim regelen met Home Assistant

De automatisering en het dashboard waarmee Han zijn hybride warmtepomp (Remeha) laat meebewegen met de dynamische stroomprijs. Goedkope stroom? Dan stookt hij iets vooruit. Dure stroom? Dan gaat hij een graadje omlaag.

Een slim huis, niet ingewikkeld. Of toch wel? 😄

## 🎬 Bekijk eerst de video

[![Warmtepomp slim regelen met Home Assistant en... een curve?](https://img.youtube.com/vi/ldzGzlFKWRE/maxresdefault.jpg)](https://youtu.be/ldzGzlFKWRE)

**[▶️ Warmtepomp slim regelen met Home Assistant en... een curve?](https://youtu.be/ldzGzlFKWRE)**

| Direct naar | |
|---|---|
| [2:40](https://youtu.be/ldzGzlFKWRE?t=160) | Wat is een stooklijn en hoe reken je hem uit? |
| [5:27](https://youtu.be/ldzGzlFKWRE?t=327) | Remeha koppelen aan Home Assistant |
| [8:22](https://youtu.be/ldzGzlFKWRE?t=502) | Slim stoken op de stroomprijs |

> 💡 **Begin met je stooklijn.** Daar zit de grootste winst en je hebt er geen Home Assistant voor nodig. Deze automatisering komt daarna pas.

## 📦 Wat zit erin?

| Bestand | Wat is het? |
|---|---|
| [`automatisering.yaml`](automatisering.yaml) | Alleen de automatisering |
| [`dashboard.yaml`](warmtepomp-dashboard/warmtepomp-dashboard/dashboard.yaml) | Het dashboard, met samenvatting in gewone taal, grafieken en gasverbruik |
| [`warmtepomp.yaml`](warmtepomp-dashboard/warmtepomp-dashboard/packages/warmtepomp.yaml) | Package met dezelfde automatisering, plus de helpers voor de vakantiemodus |

## 🧠 Hoe werkt het?

Elk kwartier berekent Home Assistant één getal: de gewenste temperatuur voor je thermostaat.

| Situatie | Thermostaat |
|---|---|
| Stroom is duur (meer dan 5% boven het daggemiddelde) | 19° |
| Stroom is goedkoop (meer dan 5% onder het daggemiddelde) | 20° |
| Dure piek binnen 3 uur | 20°, alvast vooruit stoken |
| Koude nacht op komst en de prijs is 's middags gunstig | 20° tot 20,5° |
| Normale prijs, of geen prijzen beschikbaar | 19,5° |

Vooruit stoken gebeurt alleen als de woonkamer onder 20,2° is. Daarbovenop:

- **Zacht weer:** 0,5° lager vanaf 4° buiten, 1° lager vanaf 8°
- **Vangnet:** woonkamer onder 19,5°? Dan gaat hij altijd omhoog, ook als stroom duur is
- **Rem:** woonkamer boven 20,5°? Dan gaat hij omlaag
- **Vakantie:** omlaag als je weg bent, en op tijd weer warm als je thuiskomt

De automatisering verandert je stooklijn niet, alleen de ingestelde temperatuur op de thermostaat.

## ✅ Wat heb je nodig?

- Home Assistant
- Een warmtepomp met een thermostaat (`climate`) in Home Assistant. Voor Remeha: [Remeha Home](https://github.com/msvisser/remeha_home) (HACS)
- Een temperatuursensor in je woonkamer en een buitentemperatuur
- Een weerintegratie met dagverwachting
- Een dynamisch energiecontract en een sensor met de stroomprijzen, zie [hieronder](#-de-sensor-met-stroomprijzen)

Alleen voor het dashboard:

- [apexcharts-card](https://github.com/RomRider/apexcharts-card) (HACS)
- [Tibber Prices](https://github.com/jpawlowski/hass.tibber_prices) (HACS), voor de prijskaart

## 🚀 Installeren

Kies **één** van de twee. De automatisering zit namelijk in allebei, en twee keer dezelfde automatisering wil je niet.

### Optie 1: alleen de automatisering

1. Ga naar **Instellingen → Automatiseringen & scènes** en maak een nieuwe, lege automatisering.
2. Kies via de drie puntjes voor **Bewerken in YAML**.
3. Plak de inhoud van [`automatisering.yaml`](automatisering.yaml) erin.
4. Vervang de entiteiten door die van jezelf en sla op.

De vakantiemodus heeft de helpers uit de package nodig. Zonder die helpers doet hij gewoon niets.

### Optie 2: automatisering, vakantiemodus en dashboard

Volg de stappen in de [README van het dashboard](warmtepomp-dashboard/warmtepomp-dashboard/README.md).

### Deze entiteiten vervang je

| In de automatisering | Wat het is |
|---|---|
| `climate.thermostaat` | De thermostaat van je warmtepomp |
| `sensor.woonkamer_temperatuur` | Temperatuur in je woonkamer |
| `sensor.buitentemperatuur` | Buitentemperatuur |
| `sensor.stroomprijzen` | Stroomprijzen van vandaag en morgen |
| `weather.thuis` | Je weerintegratie (staat er meerdere keren in) |

Voor het dashboard zijn het er meer, die staan in de README van het dashboard.

## ⚡ De sensor met stroomprijzen

De automatisering verwacht een sensor met een attribuut `prices`: een lijst met `time` en `price` (euro per kWh), op volgorde van tijd.

Gebruik je de standaard [Tibber-integratie](https://www.home-assistant.io/integrations/tibber/) van Home Assistant? Dan kun je die sensor zo maken in `configuration.yaml`:

```yaml
template:
  - triggers:
      - trigger: time_pattern
        minutes: /15
      - trigger: homeassistant
        event: start
    actions:
      - action: tibber.get_prices
        data:
          start: "{{ now().strftime('%Y-%m-%d 00:00:00') }}"
          end: "{{ (now() + timedelta(days=1)).strftime('%Y-%m-%d 23:59:59') }}"
        response_variable: tibber
    sensor:
      - name: Stroomprijzen
        state: "{{ now().isoformat() }}"
        attributes:
          prices: >
            {% set ns = namespace(l=[]) %}
            {% for p in tibber.prices.values() | first %}
              {% set ns.l = ns.l + [{'time': p.start_time | string | replace(' ', 'T'), 'price': p.price}] %}
            {% endfor %}
            {{ ns.l }}
```

> Dit is een voorbeeld en niet de sensor van Han zelf. Check in **Ontwikkelhulpmiddelen → Statussen** of `sensor.stroomprijzen` gevuld is voordat je de automatisering aanzet.

Andere energieleverancier? Kan ook, zolang je sensor hetzelfde formaat heeft. Zonder prijzen draait alles door op 19,5°, inclusief vangnet, rem en weercorrectie.

## ⚠️ Let op

- De temperaturen zijn afgestemd op het huis van Han, met vloerverwarming. Elk huis is anders, dus pas ze aan.
- Pas in kleine stapjes aan en kijk een paar dagen wat het doet.
- Gebruik is op eigen risico.

## 💬 Vragen of een beter idee?

Zet het in de [reacties onder de video](https://youtu.be/ldzGzlFKWRE) of maak hier een issue aan. Heb jij al een warmtepomp met BSB-LAN draaien? Laat het zeker weten, want daar kan ik je hulp goed bij gebruiken!

## 🙏 Met dank aan

**Han**, voor al het uitzoekwerk en het delen van zijn setup.

Meer over Home Assistant en smart energy:
[YouTube](https://www.youtube.com/@denievankleef) · [denievankleef.nl](https://denievankleef.nl) · [Steun het kanaal via Ko-fi](https://ko-fi.com/denievankleef)
