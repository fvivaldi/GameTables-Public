# BoardGameGeek XML API integration plan

## Purpose and status

GameTables is an independent board game meetup and table coordination application. API access is requested for optional game identification and metadata lookup during table creation. No API access is currently active. The integration will be enabled only after authorization.

## Requested data and endpoints

| Endpoint (XML API2) | Purpose |
|---|---|
| `search` | Find board games and expansions by title. |
| `thing` | Retrieve metadata for selected game or expansion IDs and linked expansions when available. |

Requested metadata: BGG item ID, title, publication year where useful for disambiguation, image/thumbnail, minimum and maximum player counts, playing time, and game-to-expansion relationships when available. No user collections, ratings, reviews, forum content, private APIs or bulk catalogue export are required for this initial scope.

## User workflow

1. A player creates a table for a scheduled event.
2. The player searches for a game or enters its title manually.
3. The application retrieves details only for selected results, using cached information when possible.
4. The player optionally selects expansions and sets the actual table capacity, duration and rules knowledge requirements.
5. The table displays game identification and relevant metadata alongside separately stored user-defined session settings.

Source metadata will remain distinct from user-entered session settings. BGG source data will not be edited to represent a custom table configuration. Expansion compatibility and actual player limits remain the organizer's responsibility.

## Technical approach

- All API calls originate from the Spring Boot server over HTTPS, using the authorized application token.
- The token is stored in server-side secrets, never in the frontend or public repository.
- Requests are user-driven, debounced, deduplicated and cached; no bulk crawling or background catalogue harvesting.
- Apply bounded retries and backoff, respect service limits and authorization conditions, and disable integration when needed.
- Manual entry remains available when the integration is unavailable.
- BGG data is displayed with attribution, a legible official Powered by BGG logo linked to BoardGameGeek, and links to relevant BGG item pages.
- No resale, public data export, third-party data proxy or AI/LLM training with BGG data is planned.
- Storage and display of images and metadata will follow applicable BGG authorization and rights restrictions.

## Scope

The initial project serves a small local community. Future community or convention use concerns table coordination only, not ticket sales or admission management. Any material change in scope or commercial model will be reviewed against the applicable BGG license before deployment.

## Official references

- [Using the XML API](https://boardgamegeek.com/using_the_xml_api)
- [XML API Terms of Use](https://boardgamegeek.com/wiki/page/XML_API_Terms_of_Use)
- [XML API2 documentation](https://boardgamegeek.com/wiki/page/BGG_XML_API2)
- [Application registration](https://boardgamegeek.com/applications)
