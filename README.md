# World phone codes

Country calling codes, area codes and mobile operator prefixes for **245 countries and territories**, as JSON and CSV.

- 23,238 area codes with the places they serve
- 1,537 mobile operators with their number prefixes
- trunk prefix (0, 8, 1 …) and exit code (00, 011, 810 …) for every country
- country names in English, Russian and German

Browse the same data with search, maps and dialling instructions on **[prefixkit.com/phone-codes](https://prefixkit.com/phone-codes/)**, or look up any number with the [phone number lookup](https://prefixkit.com/phone-lookup/).

## Files

| File | What |
|---|---|
| [`data/phone-codes.json`](data/phone-codes.json) | Everything in one file |
| [`data/countries.csv`](data/countries.csv) | `iso, name, calling_code, trunk_prefix, exit_code, url` |
| [`data/area-codes.csv`](data/area-codes.csv) | `iso, calling_code, area_code, place` |
| [`data/operators.csv`](data/operators.csv) | `iso, calling_code, operator, prefix` |

The same files are always available at `https://prefixkit.com/data/open/<file>`. This repository updates itself from there every Monday (see [`.github/workflows/sync.yml`](.github/workflows/sync.yml)).

## Free API

Look up a single number without downloading anything (no key, CORS open):

```
curl "https://prefixkit.com/api/v1/phone?number=%2B390612345678"
```

```json
{ "valid": true, "e164": "+390612345678", "international": "+39 06 1234 5678",
  "country": { "iso": "IT", "name": "Italy", "calling_code": "39" },
  "type": "fixed", "place": "Rome", "operator": null }
```

Details and limits: [prefixkit.com/api-docs](https://prefixkit.com/api-docs/). Embeddable widgets (country code search, “what is my IP”, world clock): [prefixkit.com/widgets](https://prefixkit.com/widgets/).

## Example (Germany, shortened)

```json
{
  "iso": "DE",
  "name": "Germany",
  "name_ru": "Германия",
  "name_de": "Deutschland",
  "calling_code": "49",
  "trunk_prefix": "0",
  "exit_code": "00",
  "area_codes": [
    {
      "code": "30",
      "places": [
        "Berlin"
      ]
    },
    {
      "code": "40",
      "places": [
        "Hamburg"
      ]
    }
  ],
  "operators": [
    {
      "name": "Vodafone",
      "prefixes": [
        "162",
        "172",
        "173",
        "174",
        "1520",
        "1522",
        "1523",
        "1525",
        "1526"
      ]
    },
    {
      "name": "Eplus",
      "prefixes": [
        "163",
        "177",
        "178",
        "1573",
        "1575",
        "1577",
        "1578"
      ]
    }
  ],
  "url": "https://prefixkit.com/phone-codes/de/"
}
```

Codes are written without the trunk prefix: Frankfurt is `69`, dialled `069` inside Germany and `+49 69` from abroad.

## Good to know

- Operators are shown by the **original allocation** of number ranges. Most countries allow number porting, so a number may now belong to another operator.
- Country codes are shared by some territories: +1 (US, Canada, Caribbean), +7 (Russia, Kazakhstan), +44 (UK, Guernsey, Jersey, Isle of Man) and others.
- Global codes that belong to no country (+870 Inmarsat, +881 Iridium, +882 international networks …) are listed at [prefixkit.com/satellite-phone-codes](https://prefixkit.com/satellite-phone-codes/).

## License

Apache License 2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE). The data is derived from [Google libphonenumber](https://github.com/google/libphonenumber). Use it in any project, including commercial ones; a link to [prefixkit.com](https://prefixkit.com/) is appreciated.

Generated 2026-11-30.
