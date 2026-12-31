# Mini Taiwan Info

**Compare Taiwan's 22 cities and counties, one topic at a time.**

Pick a topic, and the map colors every county. Pick a county, and see the numbers behind the color.
It runs in your browser. It is free, and you don't need to sign in.

### [▶ Open the dashboard](https://mini-tw-info.itsmigu.com/)

The site is in Chinese.

**English** · [繁體中文](README.zh-TW.md) · [Report a problem](https://github.com/ianlkl11234s/mini-taiwan-info/issues)

[![Map of water use per person by county, next to figures on reservoirs and rivers](docs/images/water.jpg)](https://mini-tw-info.itsmigu.com/)

## What you can look up

| Topic | What it covers | Status |
|---|---|---|
| Basics | Administrative areas, land, population, age | Ready |
| Water | Reservoirs, rainfall, rivers, water use, flood risk | Ready |
| Fire | Fires, fire stations, hydrants, shelters | Ready |
| Population | Age and sex, aging, density, growth | Beta |
| Rail | Stations, services, passenger numbers | Beta |
| Shipping | Ports, fishing harbors, fisheries, routes | Beta |
| Health care | Hospitals, emergency care, long-term care | Beta |

Fisheries and forestry are planned.

## How to read it

1. **See all of Taiwan.** The map and the short chapters beside it show the big picture.
2. **Pick a county.** Its own dashboard shows how it compares with the others.
3. **Open a number.** Many figures expand to show change over time or a finer breakdown.

## Before you use the data

- **Only items marked LIVE update often.** The rest are published monthly, yearly or once.
- **Missing data is marked.** We don't fill gaps with made-up numbers.
- **Some figures are estimates.** The page says so where this applies.
- **Beta topics may change.** Check the original source before you quote a number.

The data comes from Taiwan's government open data, including the Ministry of the Interior, the Ministry of Transportation and Communications, the Water Resources Agency and the National Fire Agency.

## Looking for something else?

- **For live maps** of planes, ships, trains and weather, or data for all 368 townships, see [Mini Taiwan Pulse](https://github.com/ianlkl11234s/mini-taiwan-pulse).
- **For how we collect live data**, see [gis-data-collectors](https://github.com/ianlkl11234s/gis-data-collectors).

## Run it on your computer

You need [Node.js](https://nodejs.org) 22 or later, [pnpm](https://pnpm.io), and a [Mapbox access token](https://account.mapbox.com/access-tokens/). The figures come from a Supabase database that we don't share. **Without your own database, the dashboards will be empty.** If you just want to look around, use the [live site](https://mini-tw-info.itsmigu.com/).

```bash
git clone --depth 1 https://github.com/ianlkl11234s/mini-taiwan-info.git
cd mini-taiwan-info/frontend
pnpm install
pnpm dev
```

The [technical guide](docs/TECHNICAL.md) (in Chinese) lists the settings you need and explains the folder structure. Each topic is described by a file in [`themes/`](themes), and the [design documents](docs) explain the thinking behind the layout.

Built with React, TypeScript, Vite, Mapbox GL JS and Supabase.

## License

This repository doesn't have a license yet. You can read the code, but please [ask first](https://github.com/ianlkl11234s/mini-taiwan-info/issues) if you want to reuse it. The data follows each source's own terms.

---

A personal project by Migu. Say hello on [Threads](https://www.threads.com/@ianlkl1314).
