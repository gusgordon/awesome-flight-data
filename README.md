# Awesome Flight Data [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A careful list of APIs for flight prices, booking links, ticketing, flight status, tracking, schedules, and adjacent travel inventory.

Maintained by Gus Gordon, founder of Ignav. The flight search, partner access and award API updates were checked against public sources on December 28, 2026. Other entries date to June 2026. Verify rates and permissions with each provider.

## Contents

- [Live self-serve / public-ish APIs](#live-self-serve--public-ish-apis)
- [Live partner, contract, or enterprise APIs](#live-partner-contract-or-enterprise-apis)
- [Dead, deprecated, or closing APIs](#dead-deprecated-or-closing-apis)
- [Choosing an API by use case](#choosing-an-api-by-use-case)
- [Contributing](#contributing)
- [License](#license)

## Live self-serve / public-ish APIs

| API | Offers | Access model | Indicative pricing/status | Notes |
| --- | --- | --- | --- | --- |
| [Ignav](https://ignav.com/pricing) | Cash fares, award flights, date calendars, airports, booking links | Self-serve | 1,000 successful requests free once, then $2 per 1,000 in the first paid band, with volume discounts | A search and a successful link lookup count separately. Travelers check out with the seller. |
| [SerpApi Google Flights API](https://serpapi.com/google-flights-api) | Fare search, price insights, booking options | Self-serve | [250 searches per month free, paid plans from $25](https://serpapi.com/pricing) | Budget separate searches for the outbound, return and booking options. |
| [Parallel Flights API](https://parallel.ai/articles/flight-search-api) | Itineraries, fares and links to airline sites | Self-serve | [$5 per 1,000 requests](https://docs.parallel.ai/getting-started/pricing) | Up to 20 results per request. Check carrier coverage before comparing routes. |
| [Amadeus Travel Builder](https://github.com/AmadeusITGroup/amadeus-travel-toolkit/tree/main/plugins/amadeus-travel-builder) | Flight offers and merchant links when available | Request an API key | Free within content and usage limits | Covers a subset of airlines. Uses its own API and credentials. |
| [Seats.aero](https://developers.seats.aero/reference/getting-started-p) | Award availability and cached searches | Pro access for personal use | Up to 1,000 calls per day for eligible Pro users | Commercial use requires written permission. |
| [FlightLabs](https://www.goflightlabs.com/) | Status/tracking, schedules, routes, airport data, advertised flight prices | Self-serve | Public site lists a 7-day/50-request trial and paid plans starting at Starter tier | Broad aviation-data API with a price endpoint; verify fare coverage for your markets. |
| [aviationstack](https://aviationstack.com/pricing) | Status/tracking, historical flights, schedules, routes, airport/airline data | Self-serve | Free plan available; commercial and advanced features require paid plans | Better fit for flight status and aviation reference data than fare shopping. |
| [Travelpayouts / Aviasales Data API](https://travelpayouts.github.io/slate/) | Cached prices, popular destinations, route trends | Affiliate registration and token | [Data API terms](https://support.travelpayouts.com/hc/en-us/articles/203956163-Aviasales-Data-API) | Prices come from earlier searches. Live search has separate access requirements. |
| [RapidAPI flight data APIs](https://rapidapi.com/collection/flight-data-apis) | Marketplace entries for fare search, status, schedules, and scrapers | Public-ish marketplace | Varies by provider | Treat third-party scraper listings carefully: uptime, provenance, rights, and source-site ToS vary. |
| [FlightAware AeroAPI](https://www.flightaware.com/commercial/aeroapi) | Flight status, tracking, historical tracks, alerts, predictive data | Self-serve tiers plus commercial terms | Personal has no monthly minimum and limited free monthly credit; Standard/Premium list monthly minimums plus per-query fees | Mature operational tracking API; not a fare-search or ticketing API. |
| [AeroDataBox](https://aerodatabox.com/) | Flight status, schedules, airport displays, historical and aircraft data | Marketplace subscriptions | [API.Market from $7.50, RapidAPI from $8 per month](https://aerodatabox.com/pricing/) | Check credit usage by endpoint and the separate cost of licensing derived data. |
| [AirLabs](https://airlabs.co/) | Live flight data, schedules, routes, airports, airlines, IATA/ICAO data | Self-serve | Free and paid plans are advertised; check current plan limits before purchase | Lightweight aviation data hub, not a booking or ticketing system. |
| [Aviation Edge](https://aviation-edge.com/) | Flight tracker, real-time/future/historical schedules, routes, delays, ticket-price endpoint | Self-serve | Public pricing shows discounted first-month trials and higher renewal prices | Broad aviation datasets; read renewal pricing and coverage notes closely. |
| [WhatFliesWhere](https://whatflieswhere.com/api) | Airline routes, flight schedules, flight numbers, season dates and route changes | Self-serve | [Free plan for non-commercial projects, paid plans from $59 per month](https://whatflieswhere.com/api/pricing) | Schedules up to a year ahead. Flight numbers come with the paid plans. |
| [Flightradar24 API](https://fr24api.flightradar24.com/) | Aircraft positions, historical tracks and reference data | Self-serve subscription | [Explorer from $9 per month](https://fr24api.flightradar24.com/subscriptions-and-credits) | Endpoint access and credit costs vary by plan. |
| [OpenSky Network API](https://openskynetwork.github.io/opensky-api/) | Airspace state vectors and historical flight data | Research and personal use | [Contact OpenSky about commercial and ongoing operational use](https://opensky-network.org/about/faq) | Useful for aircraft research. Flight records cover past days and exclude airline schedules and delays. |

## Live partner, contract, or enterprise APIs

| API | Offers | Access model | Indicative pricing/status | Notes |
| --- | --- | --- | --- | --- |
| [Duffel](https://duffel.com/flights) | Flight search, orders, payments, servicing and ancillaries | Business onboarding | [$3 per confirmed order plus applicable fees](https://duffel.com/pricing) | Budget for Managed Content, paid extras and excess searches above 1,500 searches per order. |
| [Amadeus Enterprise APIs](https://developers.amadeus.com/enterprise) | Travel shopping, booking and ticketing | Enterprise agreement | [Request commercial terms](https://amadeus.com/en/travel-sellers/products/travel-platform-gds) | Separate from the retired Self-Service portal and the Travel Builder APIs. |
| [Sabre APIs](https://developer.sabre.com/) | Low-fare search, offers, booking management, PNR/ticketing, GDS/NDC workflows | Contract/developer credentials | Public pricing not clear; expect commercial agreement | Strong option for agencies and OTAs that need established GDS and ticketing workflows. |
| [Travelport TripServices / Universal API](https://developer.travelport.com/) | Air search, pricing, ticketing, servicing and payments | Trial access, then commercial onboarding | A trial is available without payment. Confirm production fees with sales. | Check both API access and the agreement for the content your agency needs. |
| [Skyscanner Travel APIs](https://www.partners.skyscanner.net/product/travel-api) | Live and indicative prices, routes and location search | [Apply with at least 100,000 monthly active users](https://www.partners.skyscanner.net/contact/travel-api) | [Free access with revenue sharing for approved partners](https://skyscannerpartnersupport.zendesk.com/hc/en-us/articles/4524639452573-How-much-does-it-cost-to-use-the-Skyscanner-Flights-API) | Meeting the traffic threshold does not guarantee approval. |
| [Aviasales Search API](https://support.travelpayouts.com/hc/en-us/articles/210995808-How-to-get-access-to-the-Aviasales-Search-API) | Live fare search and affiliate links | Apply with at least 50,000 monthly active users | Partner program | Requires a user-initiated search. Check the restrictions on caching and combining APIs. |
| [AwardTool](https://www.awardtool.com/enterprise-api) | Award flights, hotel calendars and aircraft seat data | Request enterprise access | Ask for a quote by program | Check the license for each loyalty program you plan to show. |
| [Award Travel Finder](https://awardtravelfinder.com/enterprise-api/) | Award availability, points and taxes where supplied | Enterprise API and MCP | Plan depends on volume and display rights | End-user display starts with Launch. Evaluation and Developer are for internal use. |
| [Kiwi.com Tequila / B2B platform](https://media.kiwi.com/articles-and-interviews/better-for-business-kiwi-com-takes-a-new-approach-to-partnerships/) | Travel search and booking services | New partnerships by invitation | Confirm commercial terms with Kiwi.com | Existing partners can check their account for the products they can still use. |
| [Expedia Group Rapid Flight API](https://developers.expediagroup.com/rapid/flights) | Flight shopping, price/details verification, seat maps, booking, itinerary retrieval | Expedia partner onboarding | Pricing not public | Useful when you want an Expedia Group booking path across flights and adjacent travel inventory. |
| [KAYAK Affiliate Network/API](https://affiliates.kayak.com/) | Deeplinks, widgets, search box, API, autocomplete, affiliate reporting | Affiliate approval/contact | Public pricing not shown; affiliate revenue model | Best fit for click-out and affiliate monetization, not owning ticketing operations. |
| [Booking.com Demand API](https://developers.booking.com/demand) | Stays, cars, attractions and orders | Managed Affiliate Partners | Confirm product access with Booking.com | The public overview marks flights as coming soon. Verify flight access before building against a reference example. |
| [OAG Flight Info API](https://www.oag.com/flight-info-api) | Schedules, status, connections, seats and operational flight data | Developer/enterprise access | Pricing not public | Longstanding aviation-data provider for schedule/status-heavy products and operations. |
| [Cirium Developer Studio](https://www.cirium.com/data/aviation-api/) | Status, tracking, alerts, schedules, connections, weather, fleet, NOTAMs, emissions | Evaluation account/contact-sales | Pricing not public | Deep aviation datasets for operations, analytics, and status/schedule use cases. |

## Dead, deprecated, or closing APIs

| API | Former offers | Access model | Status | Notes |
| --- | --- | --- | --- | --- |
| [Google QPX Express](https://duffel.com/blog/google-flights-api) | Airfare search | Dead | Shut down in 2018 | The old public Google/ITA airfare API is gone; current Google Flights does not offer the same public developer API. |
| [Amadeus Self-Service APIs](https://developers.amadeus.com/) | Flight Offers Search and other Self-Service APIs | Portal retired | Amadeus closed the portal on July 17, 2026 and [archived its Python SDK](https://github.com/amadeus4dev/amadeus-python) | Separate fare display from order creation when planning a migration. |
| [Kiwi.com Tequila self-serve access](https://media.kiwi.com/articles-and-interviews/better-for-business-kiwi-com-takes-a-new-approach-to-partnerships/) | API and white-label distribution | Closed to broad self-signup | New partnerships require an invitation | Selected partners can still have access. |

## Choosing an API by use case

- For cash fares and checkout links, compare the cost of a complete return trip. Parallel includes a link in the search. Ignav looks up the selected itinerary separately. SerpApi can require three searches to reach booking options.
- For award availability, check the loyalty programs, whether each result is cached or live, whether taxes are included and whether your plan lets you display or retain the data.
- To sell and service tickets, evaluate Duffel, Amadeus Enterprise, Sabre and Travelport. Confirm who handles exchanges, refunds and settlement.
- To earn referral fees, review the approval criteria and attribution rules at Skyscanner, KAYAK and Aviasales. Check whether the plan lets you save prices or run unattended searches.
- For delays, flight tracking and airport displays, compare coverage at FlightAware, OAG, Cirium, aviationstack, FlightLabs, AeroDataBox, AirLabs and Aviation Edge.
- For route and trend pages, look at cached Aviasales data and Skyscanner indicative prices. Show when prices were observed.
- For aircraft positions, compare OpenSky and Flightradar24. Use a status feed for delays and cancellations.
- Moving off Amadeus Self-Service? Separate the features you use. A shopping API can replace price search. Creating or changing an order requires a booking integration.

## Contributing

Factual PRs are welcome. Please cite official, current sources where possible; use conservative wording when access, pricing, or status is unclear. Keep entries concise, avoid affiliate spam and referral links, and do not add unverifiable pricing.

## License

CC0-1.0. See [LICENSE](LICENSE).
