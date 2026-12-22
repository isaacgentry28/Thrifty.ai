# Version one spec

## Goal

Someone in Nashville opens a link or scans a QR code, says what they want, and gets real stores that match. Success after launch is 50 weekly users and two paying shops.

## Users

- **Shoppers** want vintage or thrift stores that fit their taste and budget.
- **Resellers** want places to source: thrift, bins and rag houses.

## Screens

1. **Map and list**, with filters for store type, price level, best for and neighborhood
2. **Store page** with labels, address, hours, link, notes and last visited date
3. **Events**, showing upcoming confirmed markets and pop-ups
4. **Prompt box** that turns a request into filters

## Not in version one

User accounts, reviews, photo pricing, collection tracking, payments, a working city switcher and native mobile apps.

## Data model

### Market
`Id`, `Name`, `Slug`, `TimeZone`, `CenterLocation`, `IsLive`

Seed one: Nashville, `America/Chicago`. A market covers a metro area, so Franklin and Columbia stores belong to the Nashville market.

### Store
| Field | Notes |
|---|---|
| `Id`, `MarketId` | |
| `Slug` | Unique within a market, built from name and city |
| `Name`, `Neighborhood`, `Address`, `City` | Address may be blank until verified |
| `Location` | PostGIS point, nullable |
| `StoreType` | Nullable. See the values below |
| `PriceLevel` | Nullable, 1 to 3 |
| `BestFor` | Zero or more categories |
| `Status` | NeedsVisit, Verified, Closed, OutOfScope |
| `PickedOver` | Nullable: Low, Medium, High |
| `LastVisited` | Nullable date |
| `HoursText`, `Link` | Plain text in version one |
| `InternalNotes` | From the sheet's Notes column. Never public |
| `PublicNotes` | Written by the owner for shoppers. Blank at first |

### Event
`Id`, `MarketId`, `Slug`, `Name`, `NextDate`, `HowOften`, `TimeText`, `Venue`, `EntryText`, `Status` (NeedsDate, Confirmed, Ended), `City`, `SourceUrl`, `InternalNotes`

### Allowed values
- **Store type:** True thrift, Bins, Curated vintage, Resale or buy-sell-trade, Consignment, Antique mall, Rag house
- **Price level:** 1 = `$ mostly under $15`, 2 = `$$ mostly $15 to $50`, 3 = `$$$ mostly over $50`
- **Best for:** Denim, Workwear, Western, Tees, Dresses, Outerwear, Boots and shoes, Accessories, Home and furniture

## Importer

A command-line tool that reads the spreadsheet downloaded as `.xlsx`, using ClosedXML. The sheet is the source of truth for now.

- Read the `Stores` and `Events` tabs by header name, not column position. Ignore `Test prompts` and `Label guide`.
- Be safe to run repeatedly. Match on market and slug, then update or insert.
- Import every status, including Closed and Out of scope.
- Never delete. List records that are in the database but missing from the sheet, since a renamed store will look like a new one.
- Reject unknown dropdown values and report the row number.
- Report a Verified store that is missing a type, price level or address, and import it as NeedsVisit.
- Never overwrite `PublicNotes`.
- Geocode new or changed addresses with the US Census geocoder. Leave the location blank if there is no match, and report it.
- Offer a dry run that prints changes without saving.

On December 22, 2026, the sheet held 97 stores (89 Needs visit, 7 Out of scope, 1 Closed, 0 Verified) and 3 events. Use this to check the first import, and do not hardcode it.

## API

- `GET /api/markets/{market}/stores` with optional `type`, `price`, `bestFor`, `neighborhood`, `lat`, `lng` and `radiusMiles`
- `GET /api/markets/{market}/stores/{slug}`
- `GET /api/markets/{market}/events` for confirmed events dated today or later in the market's time zone
- `POST /api/markets/{market}/search` with a text prompt

Sort by distance when a location is given, otherwise by name. Stores with no location still appear in the list, but not on the map.

## Prompt search

1. Send the prompt to a language model with the allowed values and a structured output format.
2. Validate the result in code. Drop anything outside the allowed values.
3. Query the database with those filters.
4. Return the stores and the filters used, and show the filters as removable chips.

If nothing matches, say so and suggest which filter to remove. Never loosen filters silently. If the model call fails, fall back to the normal filters. Put the model behind one interface, cap prompt length and rate limit the endpoint.

"My area" and "near me" use the browser's location, with permission. If it is denied, ask for a neighborhood.

A request about events returns events rather than stores.

### Prompts it must handle
- Find me true second hand thrift stores in my area
- Find me a vintage resale shop
- Cheap workwear in East Nashville, nothing curated
- What vintage markets are on this weekend?
- Plan my Saturday with $100, looking for denim

"Vintage resale shop" is ambiguous. Return both curated vintage and resale stores. For the Saturday prompt, version one returns matching stores. Route planning comes later.

## Milestones

1. **Data:** solution setup, database, migrations, seed market, importer and tests. Done when the first import matches the counts above.
2. **API:** store and event endpoints, plus a test proving unverified stores never appear publicly.
3. **Web:** map, list, filters, store page and events page on a phone-sized screen.
4. **Prompt search:** the search endpoint, prompt box and filter chips.
5. **Launch:** hosting, analytics that count weekly users, a privacy page, page titles for search engines and a waitlist email form.

## Before launch

At least 10 stores verified in person, with 30 as the target.
