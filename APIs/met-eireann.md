### Met Éireann (Open Data)

Ireland's national meteorological service, publishing the same point-forecast API that powers met.ie and its apps. A single lat/long request returns about nine days of XML: high-resolution HARMONIE output for roughly the first two days over the island of Ireland, then ECMWF. Free and keyless, under a CC BY 4.0-based licence with one extra condition about displaying warnings.

- **Based in:** Glasnevin, Dublin, Ireland (Met Éireann)
- **Access model:** No key required — `GET https://openaccess.pf.api.met.ie/metno-wdb2ts/locationforecast?lat={lat};long={long}` (note the semicolon separator). Plain HTTP is also served. The older `metwdb-openaccess.ichec.ie` host was retired in favour of this one
- **Pricing model:** Free (open public-service data; no paid tiers)
- **Coverage / data types:** **Point forecast** by coordinate only, with `<time>` blocks alternating between instant values and precipitation periods. Instant values: temperature, dew point, humidity, pressure, wind direction and speed (m/s and Beaufort), wind gust, global radiation, and total, low, medium and high cloud cover. Precipitation periods: amount with minimum and maximum, probability, and a weather symbol (e.g. `LightRain`, `PartlyCloud`). A `<meta>` block lists which model covers which time range. Met Éireann also publishes separate text-forecast, warnings and latest-observations feeds (XML/JSON) on data.gov.ie, but those are regional products, not point queries
- **Free tier:** the whole service is free with no key
- **Paid tiers:** none
- **Rate limits:** none published
- **Output formats:** XML only (Met Éireann's `weatherapi-0.4.xsd` schema; the `metno-wdb2ts` URL path indicates it runs on MET Norway's WDB2TS software)
- **Geographic strength:** Ireland. Tested on 2026-12-19: Dublin and Belfast received HARMONIE for the first ~48 hours and ECMWF after that; Edinburgh, London and a point at 53°N 15°W received ECMWF only. Brest, A Coruña, Amsterdam, Brussels, Copenhagen, Bergen, Tórshavn, Reykjavik, Paris and Toronto all returned nothing. The boundary is not published
- **Notable limitations:** **points outside the domain return HTTP 200 with an empty `<product>` element and no error message**, so clients must check for an empty response rather than rely on status codes. Time steps thin out from hourly in the HARMONIE period to about three-hourly later, and some later steps omit cloud-layer fields. The only technical documentation is a set of `.odt` files on met.ie (notes on the XML, API changes) linked from data.gov.ie, which did not load during verification. The data.gov.ie listing carries a disclaimer that the service was scheduled for an upgrade from Q1 2024 and would be provided "on a best effort basis" during that period, and there is no SLA. **Licence:** Met Éireann's custom open data licence matches CC BY 4.0 with one addition — if you use the API to display forecast data on a public website, you must also display Met Éireann's warnings. Attribution to Met Éireann is required
- **Built on:** Met Éireann's HARMONIE-AROME for the short range (named `harmonie` in the response metadata), followed by ECMWF medium-range data (named `ecmwf`) out to about nine days ahead
- **Docs:** https://data.gov.ie/dataset/met-eireann-forecast-api
- **Last verified:** 2026-12
