<a href="https://bootstrap.duneify.com"><img src="docs/screenshots/banner.webp" alt="Bootstrap Dashboard, a live data dashboard on public APIs" width="100%"></a>

<p align="center">
  <a href="https://bootstrap.duneify.com"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="#highlights">Highlights</a> &nbsp;·&nbsp;
  <a href="#getting-started">Getting started</a>
</p>

<br>

A live data dashboard built with plain HTML, Bootstrap 5.3 and jQuery. It combines five public APIs (cats, Bitcoin, weather, EV charging stations and maps) with Swiss public transport in a single page, with no build step and no framework.

**Tiago Cevallos** · Programmier Kurs Oberle

<img src=".github/assets/screens.webp" alt="The dashboard on a desktop browser and on a phone" width="100%">

## Contents

- [Highlights](#highlights)
- [Features](#features)
- [Assignment coverage](#assignment-coverage)
- [Tech stack](#tech-stack)
- [Data sources](#data-sources)
- [Getting started](#getting-started)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Project structure](#project-structure)
- [Known limitations](#known-limitations)
- [Credits](#credits)

## Highlights

- **No framework, no build step.** One HTML file, one stylesheet, one jQuery script. External libraries come from CDNs.
- **Live data from public APIs.** None of them needs an API key.
- **Swiss public transport.** A departures and arrivals board styled as a PowerShell terminal, plus an SBB-style platform display.
- **Google-Maps-style map layers.** Six map types, seven overlays and a 3D view with terrain and buildings.
- **Polished UI.** Liquid glass surfaces, a split-flap hero board, a live sky in the weather card, dark and light themes, a command palette and a responsive layout from phone to desktop.
- **Haptic feedback.** Taps on buttons and toggles give a system tick on iPhone and a short vibration on Android, and scrubbing a chart ticks evenly along the line: on touch devices the chart marker snaps to exactly the points that tick, on every time range.

## Features

### Random cat, Bitcoin price and Zurich weather

| Random cat | Bitcoin price | Weather |
|:---:|:---:|:---:|
| ![Random cat card](docs/screenshots/cat.webp) | ![Bitcoin price card](docs/screenshots/bitcoin.webp) | ![Weather card](docs/screenshots/weather.webp) |

- **Random cat:** loads a random image from The Cat API, shows its resolution and keeps a history of the last four images. The "Google-Bilder" button opens a Google image search for cats in a new window.
- **Crypto price:** Bitcoin by default; the search button next to the name opens quick picks (ETH, SOL, XRP, DOGE, ADA) and a search across all coins on CoinGecko, and the choice is remembered. Shows the current price in USD and CHF, the 24-hour change and a price chart with ranges from one hour to one year. The chart is green where the price is above its level at the start of the time range and red where it is below (like a baseline chart), with a dashed line at the starting price; high, low and the scrub readout are measured from that start too. Scrubbing the chart shows the price at that moment. On phones, a switch shows or hides the chart.
- **Weather:** current conditions from the MeteoSwiss ICON-CH2 model, for Zurich by default. The search button next to the city name switches to any Swiss town or postcode, with quick picks such as Bern, Basel and Geneva, and remembers the choice.
  - **Hourly chart:** temperature and rain for five days. The hour under its center pointer drives the header, the live sky and the detail tiles. You can swipe freely through all five days; the Live switch locks the chart to the current time instead, and swiping turns it off again.
  - **Live sky:** clear, clouds, fog, rain, thunder and snow, day and night, rendered on canvas. Rain and snow fall from the clouds themselves, low cloud settles into the Alps, and the mountains change with the scene and the temperature. The page background follows the sky subtly.
  - **Five-day forecast:** day icons are based on cloud cover and weather codes. Tapping a day jumps to noon of that day, or to the current hour while Live is on.
  - **Detail tiles:** the arrow next to the forecast opens bento tiles for the hour under the pointer: wind with a compass, humidity and dew point, precipitation and its probability, feels-like temperature, UV index, pressure trend, visibility, air quality with pollen (European AQI, PM2.5, birch, alder, grass, mugwort and ragweed from Open-Meteo Air Quality) and the sun. The sun tile shows a realistic sun at its real height for that time, on a path with hour marks whose height follows the season, plus a sunrise-to-sunset timeline.

### EV charging stations and map

| Charging stations | Map layers | 3D view |
|:---:|:---:|:---:|
| ![Nearest EV charging stations](docs/screenshots/charging-stations.webp) | ![Map with the layer picker open](docs/screenshots/map-layers.webp) | ![3D aerial view of Zurich](docs/screenshots/map-3d.webp) |

- **Charging stations:** the five nearest public charging stations to Winterthur, or to any Swiss postcode. Each card shows an aerial photo of the location and its distance. Clicking a station opens its details and centers the map on it.
- **Map:** Leaflet with a place search powered by the swisstopo geocoder.
- **Layer picker:** works like the one in Google Maps.
  - Map types: Monochrome, Dark, National Map (grey), National Map, Terrain and Aerial.
  - Overlays: charging stations, public transport stops, rail network, cycling routes, mountain bike routes, hiking trails and relief shading.
  - The choice is remembered between visits. Switching between dark and light mode also swaps the Dark and Monochrome map types.
- **3D view:** drapes any map type over real terrain and adds extruded buildings. It runs on MapLibre GL, which is loaded only when 3D is first opened.

### Public transport

![Departures board styled as a terminal window](docs/screenshots/transit-board.webp)

Type a stop name into the terminal on the page and press Enter. The full board then opens:

- **Departures and arrivals:** for any Swiss stop, with platform, delay, travel time and every intermediate stop.
- **Arrivals:** routes back to the origin are loaded in the background. Skeleton placeholders show until each route arrives.

![SBB-style platform display with sector bar](docs/screenshots/train-display.webp)

Selecting a train opens a platform display modelled on the SBB screens:

- the line, departure time and destination
- the next stops and the platform
- a sector bar that shows where first class and the dining car stop

### Internship application form

A Bootstrap form for internship applications in a calm settings-style layout (inspired by a shadcn form layout): each section has its title and a short description on the left and its fields on the right, and every field has a label and a short help text.

- **Personal details:** first name, last name, gender (select) and date of birth.
- **Address:** street and number, postcode and town. Typing a street suggests real Swiss addresses from the official building address register (swisstopo); picking one fills in all four fields. The postcode must match the town and the street must exist there.
- **Contact:** email, Swiss mobile number and the preferred way to be contacted (radio group).
- **Application:** cover letter with a character counter, CV as a PDF upload (max. 5 MB) and an optional portfolio link.
- **Privacy:** a required consent checkbox with a link to an external privacy policy.

The form opens step by step so it never shows everything at once: only the first section is visible at first, and "Weiter" checks the current section and expands the next one below it on the same page (Enter works too). Five thin segments in the card header show the progress, and the send button appears with the last step.

Every field is also checked for plausibility: names and towns without digits, email addresses with a real domain ending, portfolio links as full web addresses, and a cover letter of real sentences (at least 150 characters and 25 words). Fields and buttons use the site's liquid glass look.

Fields are checked with HTML5 validation and Bootstrap's validation classes; only errors are highlighted, with short German messages. The send button carries a mail icon. **Sending:** the form posts (`POST`, `multipart/form-data`, including the PDF) to a [webhook.site](https://webhook.site/) endpoint set in its `action` attribute. The server's response loads in a panel below the form, so you can see how different response types are displayed: plain text, an HTML page, JSON or an SVG image, each with the matching `Content-Type`. The panel is a sandboxed `iframe` without script permission, so scripts in a returned page never run (*never trust user input*). The webhook.site URL is public to anyone who knows it, so it is only meant for testing.

### Command palette and mobile layout

| Command palette | Mobile |
|:---:|:---:|
| ![Command palette with search results](docs/screenshots/command-palette.webp) | ![Mobile layout](docs/screenshots/mobile.webp) |

The command palette (`Ctrl+K`) jumps to any section, runs actions such as reloading the weather, and searches places on the map or departures from a stop. The layout adapts down to phone width, with full-width cards and a compact header.

The theme follows the system or the toggle in the header. In light mode the hero board, the Bitcoin card and the terminal switch to light versions, and the weather card uses a lighter sky with dark text.

## Assignment coverage

| Task | Requirement | Implementation |
|---|---|---|
| a | Random cat image | The Cat API, with image history |
| b | Bitcoin price in USD and CHF | CoinGecko, with 24-hour change and price chart |
| c | Current weather in Zurich and a 5-day chart | Open-Meteo (MeteoSwiss model), Highcharts |
| d | Five nearest EV charging stations from Winterthur, search by postcode | data.geo.admin.ch, api3.geo.admin.ch |
| e | Map section with place search | Leaflet, swisstopo |
| f | Button that opens a Google image search for your favourite animal in a new window | "Google-Bilder" button in the cat card (`window.open`, query "Katzen", image search) |
| Advanced | Clicking a charging station centers the map | Done, with marker and popup |
| Form 1 | Internship application form with Bootstrap form elements, headings and labels | "Bewerbung für ein Praktikum" card: five sections (personal details, address, contact, application, privacy), PDF upload, consent checkbox and a send button with mail icon |
| Form 2 | Connect the form to a webhook service and try different HTTP responses | Posts to webhook.site (with the PDF); the response (text, HTML, JSON, SVG) is shown in a sandboxed panel below the form |
| Extras | Beyond the assignment | Public transport board, map layers and 3D view, command palette, scroll animations |

## Tech stack

| Area | Technology |
|---|---|
| Markup and layout | HTML5, [Bootstrap 5.3](https://getbootstrap.com/docs/5.3/) grid |
| Styling | Custom CSS with design tokens for light and dark themes, in the style of [shadcn/ui](https://ui.shadcn.com/) |
| Logic | [jQuery 3.7](https://jquery.com/) (`$.getJSON`, Deferreds) |
| Charts | [Highcharts 11](https://www.highcharts.com/) |
| Maps | [Leaflet 1.9](https://leafletjs.com/), [MapLibre GL JS 4.7](https://maplibre.org/) for the 3D view |
| Animation | [GSAP 3](https://gsap.com/) with ScrollTrigger |
| Icons | [Streamline Core Solid](https://www.streamlinehq.com/icons/core-solid), inlined as an SVG sprite |
| Font | [Ubuntu](https://fonts.google.com/specimen/Ubuntu) and Ubuntu Mono |

The glass effect uses an SVG displacement filter as a `backdrop-filter`. Browsers that cannot do this get a frosted-glass fallback.

## Data sources

All sources are public and need no API key.

| Data | Source |
|---|---|
| Cat images | [The Cat API](https://thecatapi.com/) |
| Crypto prices, history and coin search | [CoinGecko](https://www.coingecko.com/en/api) |
| Air quality and pollen | [Open-Meteo Air Quality](https://open-meteo.com/en/docs/air-quality-api) |
| Weather forecast | [Open-Meteo](https://open-meteo.com/) (MeteoSwiss ICON-CH2) |
| EV charging stations | [Swiss Federal Office of Energy via data.geo.admin.ch](https://data.geo.admin.ch/) |
| Geocoding (places, postcodes) | [swisstopo SearchServer](https://api3.geo.admin.ch/) |
| National maps, aerial photos, overlays | [swisstopo WMTS](https://www.geo.admin.ch/) |
| Grey base maps | [Esri World Light and Dark Gray Canvas](https://www.esri.com/) |
| Terrain heights (3D) | [AWS Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) |
| Buildings (3D) | [OpenFreeMap](https://openfreemap.org/), OpenStreetMap data |
| Public transport | [timetable.search.ch](https://timetable.search.ch/api/help), with [transport.opendata.ch](https://transport.opendata.ch/) as a fallback |

## Getting started

The page is static, but it has to be served over HTTP. Opening `index.html` from the file system blocks some API requests.

1. Clone the repository.
2. Start a local server in the project folder:

   ```bash
   npx http-server -p 5500 -c-1
   ```

3. Open <http://localhost:5500> in a Chromium-based browser (Chrome, Edge) for the full liquid glass effect.

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+K` / `Cmd+K` / `/` | Open the command palette |
| Arrow keys, `Enter` | Navigate and run commands in the palette or the departures board |
| `Esc` | Go back one step or close the palette, departures board or map layers |

## Project structure

```
bootstrap-frontend/
├── index.html            Page markup, SVG icon sprite, CDN scripts
├── styles.css            All styles, including light and dark themes
├── app.js                API calls, rendering and interactions (jQuery)
├── wireframe.drawio      Initial wireframe
├── docs/
│   └── screenshots/      Images used in this README
├── img/
│   └── sun-surface.jpg   Sun texture for the weather detail view
└── README.md
```

## Known limitations

- **Haptics on iPhone:** since iOS 26.5, websites can no longer trigger haptics from code. The page places an invisible native switch inside tappable elements, so a real tap still produces the system tick. For ticks while scrubbing a chart, a switch covers each chart and is moved to the other side of the finger whenever a tick is due, so the next finger movement flips it. The first fraction of a second of a swipe cannot tick, and the glide after lifting the finger has no ticks. Open the page with `?haptics=test` to check a device.
- **Liquid glass outside Chromium:** Safari does not render SVG filters in `backdrop-filter` yet ([WebKit bug 245510](https://bugs.webkit.org/show_bug.cgi?id=245510)), so Safari and Firefox show a drawn glass look (blur, rim light, sheen) instead of real refraction.
- **Train formation:** the free timetable APIs do not include car order, so the sector bar is schematic. It is based on the train type and number, and the display labels it that way.
- **CoinGecko rate limits:** the free CoinGecko API limits requests. Rapid repeated clicks can briefly return no data.
- **3D view:** needs WebGL.

## Credits

- **Sun in the detail view:** based on the sun by [reyrojo2 on uiverse.io](https://uiverse.io/reyrojo2/afraid-horse-8) (MIT, also credited to Lakshay-art).
- **iPhone haptics:** switch technique from [@haptics](https://github.com/howdoiusekeyboard/haptics) (taps) and [haptick](https://github.com/jcruzfff/haptick) (chart scrubbing), both MIT.
- **Terminal windows:** based on components by [mihocsaszilard on uiverse.io](https://uiverse.io/mihocsaszilard) (MIT).
- **Hero board and content card:** inspired by [Aceternity UI](https://ui.aceternity.com/).
- **Liquid glass parameters:** based on the [Liquid Glass CSS Generator](https://hiredigital.com/tools/liquid-glass-css-generator) by Hire Digital.
- **Icons:** [Streamline Core Solid](https://www.streamlinehq.com/icons/core-solid), licensed under CC BY 4.0.
- **Map data:** swisstopo, Esri, OpenStreetMap contributors, OpenFreeMap and Mapzen.
