# Index

An at-a-glance table of every provider in the catalog. For the full detail on any entry — free-tier specifics, rate limits, output formats, limitations, and what it's built on — open its file in [`APIs/`](./APIs/).

There are no category folders by design; these tables are how you slice the catalog. The list is split into two by **operator type** — independent/commercial providers versus official government and public-service met offices — because that's the most stable dividing line (a national service that later adds a global tier is still government-run, so nothing ever has to be re-filed). To narrow further, use your browser or editor's text search (e.g. `Norway`, `free`, `no key`, `single-country`, `USA`). Pricing and access details change often — each entry file carries its own `Last verified` date.

**A note on the two columns that sound similar.** **Scope** is *what the API returns* — `global`, `multi-country`, or `single-country`. It is not the same as **Geographic strength** (where a provider is most accurate), which lives in the entry files: MET Norway, for example, is global in scope but strongest over the Nordics and Arctic. Scope is kept here as a filterable column rather than as a section, so a coverage change is a one-cell edit and a service that does both can stay in one place.

---

## Commercial & independent providers

| Provider | Based in | Scope | Access | Pricing | Data types |
|---|---|---|---|---|---|
| [AccuWeather](./APIs/accuweather.md) | State College, Pennsylvania, USA | Global | Instant self-serve | Paid | current, forecast, MinuteCast, alerts, imagery |
| [Ambee](./APIs/ambee.md) | Bengaluru, India (Ambee Inc., Princeton, NJ, USA) | Global | Free self-serve / sales contact | Custom | current, forecast, air quality, pollen, wildfire, disasters |
| [Apple WeatherKit](./APIs/weatherkit.md) | Cupertino, California, USA | Global | Paid account, instant | Paid | current, forecast, alerts, minute precip, historical |
| [Azure Maps Weather](./APIs/azure-maps-weather.md) | Redmond, Washington, USA | Global | Instant self-serve / sales contact | Freemium | current, forecast, alerts, air quality, tropical, climatology |
| [Bright Sky](./APIs/brightsky.md) | Germany | Global | No key (anonymous, free) | Free | forecast, observations, radar, alerts, solar |
| [CustomWeather](./APIs/customweather.md) | Mill Valley, California, USA | Global | Self-serve / sales contact | Paid | current, forecast, marine, severe, map tiles |
| [DTN](./APIs/dtn.md) | Bloomington, Minnesota, USA (TBG AG, Zurich) | Global | Sales contact | Custom | forecast, observations, lightning, radar, tropical, renewables |
| [Foreca](./APIs/foreca.md) | Espoo, Finland | Global | Instant self-serve / sales contact | Freemium | forecast, maps, air quality, marine, warnings |
| [Frogcast](./APIs/frogcast.md) | Le Bourget-du-Lac, Savoie, France | Global | Instant self-serve | Paid | forecast, polygon, historical, probabilistic |
| [Google Weather API](./APIs/google-weather.md) | Mountain View, California, USA | Multi-country | Instant self-serve / sales contact | Freemium | current, forecast, history, alerts, map tiles |
| [GribStream](./APIs/gribstream.md) | Not disclosed | Global | Instant self-serve / sales contact | Freemium | model data, forecast archive, reanalysis actuals, ensembles |
| [Infoplaza](./APIs/infoplaza.md) | Houten, Utrecht, Netherlands | Global | Instant self-serve / sales contact | Freemium | forecast, model data, marine, warnings (Europe), observations, maps |
| [meteoblue](./APIs/meteoblue.md) | Basel, Switzerland | Global | Free self-serve / sales contact | Freemium | forecast, historical, maps, climate, warnings |
| [Meteomatics](./APIs/meteomatics.md) | St. Gallen, Switzerland | Global | Sales contact (trial available) | Custom | forecast, historical, marine, air quality, climate |
| [Meteosource](./APIs/meteosource.md) | Czech Republic | Global | Instant self-serve / sales contact | Freemium | current, forecast, historical, air quality, maritime |
| [Open-Meteo](./APIs/open-meteo.md) | Bürglen, Switzerland | Global | No key (free) / self-serve (paid) | Freemium | forecast, historical, marine, air quality |
| [OpenWeather](./APIs/openweather.md) | London, UK | Global | Instant self-serve / sales contact | Freemium | current, forecast, historical, air quality, maps |
| [Pelmorex Weather Source](./APIs/pelmorex-weather-source.md) | Oakville, Ontario, Canada | Global | Free self-serve / sales contact | Freemium | forecast, historical, air quality, alerts, nowcast |
| [Pirate Weather](./APIs/pirate-weather.md) | Ontario, Canada | Global | Instant self-serve | Freemium | forecast, minute precip, alerts, air quality, historical |
| [QWeather](./APIs/qweather.md) | Beijing, China | Global | Instant self-serve / sales contact | Freemium | current, forecast, warnings, air quality, tides, solar |
| [Rainbow Weather](./APIs/rainbow-weather.md) | Warsaw, Poland (Weather Forecast Technologies Ltd, Cyprus) | Global | Instant self-serve / sales contact | Freemium | precipitation nowcast, map tiles, forecast |
| [Solcast](./APIs/solcast.md) | Sydney, Australia (DNV, Norway) | Global | Free self-serve / sales contact | Custom | irradiance, PV power, forecast, live, historical, TMY |
| [Spire Global (Spire Weather)](./APIs/spire-global.md) | Vienna, Virginia, USA | Global | Sales contact (trial available) | Custom | forecast, current, marine/route, tides, lightning, storm tracks |
| [Stormglass](./APIs/stormglass.md) | Degerhamn, Öland, Sweden | Global | Instant self-serve / sales contact | Paid | weather, marine, tide, solar, bio-ocean, elevation |
| [Tempest (WeatherFlow-Tempest)](./APIs/tempest.md) | Santa Cruz, California, USA | Global | Hardware purchase (personal) / sales contact | Custom | observations, forecast, lightning, statistics, radar, tides |
| [The Weather Company](./APIs/the-weather-company.md) | Brookhaven, Georgia, USA | Global | Trial form / Buy now / sales contact | Paid | current, forecast, alerts, historical, imagery |
| [Tomorrow.io](./APIs/tomorrow-io.md) | Boston, Massachusetts, USA | Global | Free self-serve / sales contact | Freemium | real-time, forecast, historical, air quality, alerts |
| [Visual Crossing](./APIs/visual-crossing.md) | Reston, Virginia, USA | Global | Instant self-serve / sales contact | Freemium | current, forecast, historical, maps, air quality |
| [WeatherAPI.com](./APIs/weatherapi.md) | London, UK | Global | Instant self-serve / sales contact | Freemium | realtime, forecast, historical, marine, air quality |
| [Weatherbit](./APIs/weatherbit.md) | Clayton, North Carolina, USA | Global | Instant self-serve / sales contact | Freemium | current, forecast, historical, air quality, lightning |
| [Weathernews (WxTech®︎ Data)](./APIs/weathernews-wxtech.md) | Chiba, Japan | Multi-country | Sales contact (trial available) | Custom | forecast, observations, historical, radar, indices, aviation |
| [Weatherstack](./APIs/weatherstack.md) | Vienna, Austria | Global | Instant self-serve / sales contact | Freemium | current, forecast, historical, marine, astronomy |
| [WillyWeather](./APIs/willyweather.md) | Bondi Junction, New South Wales, Australia | Single-country | Instant self-serve / sales contact | Freemium | forecast, observations, tides, swell, warnings, maps |
| [Windy API](./APIs/windy.md) | Prague, Czech Republic | Global | Instant self-serve / by agreement | Freemium | point forecast, map tiles, webcams |
| [WorldWeatherOnline](./APIs/worldweatheronline.md) | London, UK | Global | Instant self-serve / sales contact | Freemium | current, forecast, historical, marine, ski |
| [Xweather](./APIs/xweather.md) | Eden Prairie, Minnesota, USA (Vaisala, Finland) | Global | Instant self-serve / sales contact | Freemium | conditions, forecast, lightning, hail, road weather |

---

## Government & public services

Official met offices and public-service providers. Most are free or low-cost, government-funded, and licensed under terms like CC BY / NLOD with attribution required rather than a commercial SLA. Many are **single-country** in scope — this is the section to check first for your country's authoritative API. Note that some (e.g. the Met Office) sell their data commercially; that's recorded in the entry rather than moving them to the other table.

| Provider | Based in | Scope | Access | Pricing | Data types |
|---|---|---|---|---|---|
| [DMI (Open Data)](./APIs/dmi.md) | Copenhagen, Denmark | Multi-country | No key (anonymous, free) | Free | model forecast, ensemble, waves, storm surge |
| [Environment and Climate Change Canada (MSC GeoMet)](./APIs/eccc-geomet.md) | Gatineau, Quebec, Canada (CMC in Dorval) | Single-country | No key (anonymous, free) | Free | forecast, alerts, observations, radar, climate, hydrometric, air quality |
| [FMI (Open Data)](./APIs/fmi.md) | Helsinki, Finland | Multi-country | No key (anonymous, free) | Free | point forecast, model data, air quality, observations, warnings |
| [GeoSphere Austria (Dataset API)](./APIs/geosphere-austria.md) | Vienna, Austria | Multi-country | No key (anonymous, free) | Free | forecast, nowcast, ensemble, air quality, observations, historical grids |
| [LVĢMC (Latvian Environment, Geology and Meteorology Centre)](./APIs/lvgmc.md) | Riga, Latvia | Single-country | No key (anonymous, free) | Free | forecast, observations, lightning, warnings, hydrological forecast |
| [Met Éireann (Open Data)](./APIs/met-eireann.md) | Dublin, Ireland | Multi-country | No key (anonymous, free) | Free | point forecast |
| [MET Norway (Yr)](./APIs/met-norway.md) | Oslo, Norway | Global | No key (User-Agent required) | Free | forecast, nowcast, marine, sunrise/sunset |
| [Met Office (Weather DataHub)](./APIs/met-office.md) | Exeter, Devon, UK | Global | Instant self-serve | Freemium | site-specific forecast, observations, model data (GRIB2), map images |
| [Meteo.lt (LHMT)](./APIs/meteo-lt.md) | Vilnius, Lithuania | Single-country | No key (anonymous, free) | Free | forecast, observations, hydrological |
| [MeteoLux](./APIs/meteolux.md) | Findel (Luxembourg Airport), Luxembourg | Single-country | No key (anonymous, free) | Free | forecast, current, alerts, UV, sun/moon |
| [National Weather Service (NWS)](./APIs/nws.md) | Silver Spring, Maryland, USA | Single-country | No key (User-Agent required) | Free | forecast, alerts, observations, marine, text products |
| [SMHI (Open Data)](./APIs/smhi.md) | Norrköping, Sweden | Multi-country | No key (anonymous, free) | Free | point forecast, observations, analysis, fire weather |

*This section is seeded with MET Norway, the US National Weather Service, Environment and Climate Change Canada, the UK Met Office, the Lithuanian Hydrometeorological Service, and MeteoLux (Luxembourg). Other national services — DWD, Météo-France, and more — will land here too. Note that several met offices also sell commercial tiers (the Met Office does so by default); they stay here (still government-run), with the commercial product noted in the entry rather than split across both tables.*

---

*Rows in each table are kept alphabetical by provider name (case-insensitive). When adding an entry, drop it into the correct table by operator type and set its `Scope` to what the API actually returns — `global`, `multi-country`, or `single-country` — not where it forecasts best.*
