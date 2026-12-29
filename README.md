<p align="center">
  <a href="https://scrapfly.io/scrapers/rightmove"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Rightmove Scraper for Python. Property listings and search." width="100%">
  </picture></a>
</p>

# Rightmove Scraper for Python

Resolve the place name with `find_locations` before searching. Use `scrape_properties` for saved listings.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-rightmove) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/rightmove-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [rightmove.py](rightmove.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `find_locations` | `query` | None |
| `scrape_properties` | `urls` | None |
| `scrape_search` | `location_name`, `location_id`, `scrape_all_properties` | `max_properties` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py find_locations '{"query": "QUERY"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `find_locations`

Each string combines a location type and ID, separated by `^`.

```json
{"type": "array", "items": {"type": "string"}}
```

<details>
<summary><code>scrape_properties</code> · id, available, archived, phone</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": "string"},
      "available": {"type": ["boolean", "null"]},
      "archived": {"type": ["boolean", "null"]},
      "phone": {"type": ["string", "null"]},
      "bedrooms": {"type": ["integer", "null"]},
      "bathrooms": {"type": ["integer", "null"]},
      "type": {"type": ["string", "null"]},
      "property_type": {"type": ["string", "null"]},
      "tags": {"type": ["array", "null"], "items": {"type": ["string", "null"]}},
      "description": {"type": ["string", "null"]},
      "title": {"type": "string"},
      "subtitle": {"type": ["string", "null"]},
      "price": {"type": ["string", "null"]},
      "address": {
        "type": ["object", "null"],
        "properties": {
          "displayAddress": {"type": ["string", "null"]},
          "countryCode": {"type": ["string", "null"]},
          "ukCountry": {"type": ["string", "null"]},
          "outcode": {"type": ["string", "null"]},
          "incode": {"type": ["string", "null"]}
        }
      },
      "latitude": {"type": ["number", "null"]},
      "longitude": {"type": ["number", "null"]},
      "features": {"type": ["array", "null"], "items": {"type": ["string", "null"]}},
      "history": {
        "type": ["object", "null"],
        "properties": {"listingUpdateReason": {"type": ["string", "null"]}}
      },
      "photos": {
        "type": ["array", "null"],
        "items": {
          "type": ["object", "null"],
          "properties": {
            "url": {"type": ["string", "null"]},
            "caption": {"type": ["string", "null"]}
          }
        }
      },
      "floorplans": {
        "type": ["array", "null"],
        "items": {
          "type": ["object", "null"],
          "properties": {
            "url": {"type": ["string", "null"]},
            "caption": {"type": ["string", "null"]}
          }
        }
      },
      "agency": {
        "type": ["object", "null"],
        "properties": {
          "id": {"type": ["integer", "null"]},
          "branch": {"type": ["string", "null"]},
          "company": {"type": ["string", "null"]},
          "address": {"type": ["string", "null"]},
          "commercial": {"type": ["boolean", "null"]},
          "buildToRent": {"type": ["boolean", "null"]},
          "isNew": {"type": ["boolean", "null"]}
        }
      },
      "industryAffiliations": {"type": ["array", "null"], "items": {"type": ["string", "null"]}},
      "nearest_stations": {
        "type": ["array", "null"],
        "items": {
          "type": ["object", "null"],
          "properties": {
            "name": {"type": ["string", "null"]},
            "distance": {"type": ["number", "null"]}
          }
        }
      },
      "brochures": {
        "type": ["array", "null"],
        "items": {
          "type": ["object", "null"],
          "properties": {
            "url": {"type": ["string", "null"]},
            "caption": {"type": ["string", "null"]}
          }
        }
      }
    }
  }
}
```

</details>

<details>
<summary><code>scrape_search</code> · id, bedrooms, bathrooms, numberOfImages</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": ["integer", "null"]},
      "bedrooms": {"type": ["integer", "null"]},
      "bathrooms": {"type": ["integer", "null"]},
      "numberOfImages": {"type": ["integer", "null"]},
      "numberOfFloorplans": {"type": ["integer", "null"]},
      "numberOfVirtualTours": {"type": ["integer", "null"]},
      "summary": {"type": ["string", "null"]},
      "displayAddress": {"type": "string"},
      "countryCode": {"type": ["string", "null"]},
      "location": {
        "type": ["object", "null"],
        "properties": {
          "latitude": {"type": ["number", "null"]},
          "longitude": {"type": ["number", "null"]}
        }
      },
      "propertyImages": {
        "type": ["object", "null"],
        "properties": {
          "images": {
            "type": ["array", "null"],
            "items": {
              "type": ["object", "null"],
              "properties": {
                "srcUrl": {"type": ["string", "null"]},
                "url": {"type": ["string", "null"]},
                "caption": {"type": ["string", "null"]}
              }
            }
          },
          "mainImageSrc": {"type": ["string", "null"]},
          "mainMapImageSrc": {"type": ["string", "null"]}
        }
      },
      "propertySubType": {"type": ["string", "null"]},
      "listingUpdate": {
        "type": ["object", "null"],
        "properties": {
          "listingUpdateReason": {"type": ["string", "null"]},
          "listingUpdateDate": {"type": ["string", "null"]}
        }
      },
      "premiumListing": {"type": ["boolean", "null"]},
      "featuredProperty": {"type": ["boolean", "null"]},
      "price": {
        "type": ["object", "null"],
        "properties": {
          "amount": {"type": ["integer", "null"]},
          "frequency": {"type": ["string", "null"]},
          "currencyCode": {"type": ["string", "null"]}
        }
      },
      "customer": {
        "type": ["object", "null"],
        "properties": {
          "amount": {"type": ["integer", "null"]},
          "brandPlusLogoURI": {"type": ["string", "null"]},
          "contactTelephone": {"type": ["string", "null"]},
          "branchDisplayName": {"type": ["string", "null"]},
          "branchName": {"type": ["string", "null"]},
          "brandTradingName": {"type": ["string", "null"]},
          "branchLandingPageUrl": {"type": ["string", "null"]},
          "development": {"type": ["boolean", "null"]},
          "showReducedProperties": {"type": ["boolean", "null"]},
          "commercial": {"type": ["boolean", "null"]},
          "showOnMap": {"type": ["boolean", "null"]},
          "enhancedListing": {"type": ["boolean", "null"]},
          "developmentContent": {"type": ["object", "null"]},
          "buildToRent": {"type": ["boolean", "null"]}
        }
      },
      "commercial": {"type": ["boolean", "null"]},
      "development": {"type": ["boolean", "null"]},
      "residential": {"type": ["boolean", "null"]},
      "students": {"type": ["boolean", "null"]},
      "auction": {"type": ["boolean", "null"]},
      "feesApply": {"type": ["boolean", "null"]},
      "feesApplyText": {"type": ["boolean", "null"]},
      "propertyUrl": {"type": "string"},
      "contactUrl": {"type": ["string", "null"]},
      "hasBrandPlus": {"type": ["boolean", "null"]},
      "displayStatus": {"type": ["string", "null"]},
      "addedOrReduced": {"type": ["string", "null"]},
      "formattedBranchName": {"type": ["string", "null"]},
      "propertyTypeFullDescription": {"type": ["string", "null"]},
      "heading": {"type": ["string", "null"]},
      "isRecent": {"type": ["boolean", "null"]}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/rightmove-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
