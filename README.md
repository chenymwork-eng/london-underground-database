# London Underground — Tap-Event Database and SQL Analytics

**Oracle SQL · Relational modelling · Constraints · Views · Aggregation**

A relational database prototype for analysing historical transport tap events across stations, lines and ticket types. It stores events rather than reconstructing journeys or calculating fares.

## Implementation

[`sql/transport_event_analysis.sql`](sql/transport_event_analysis.sql) contains the original complete implementation:

- Six tables: `LINE`, `STATION`, `CARD`, `HOLIDAY`, `LINE_STATION`, `CHECK_EVENT`.
- Primary/foreign keys and checks for event types, station zones and nonnegative amounts.
- Hand-crafted demonstration records and generated commuter events.
- Four views for detailed events, daily card activity, station usage and transport-mode usage.
- Twelve analytical queries covering daily taps, station and line usage, peak hours, daily spending, first/last taps, holidays, multimodal use and high-frequency activity.

The data uses fabricated card/event identifiers. Station names are real, but line assignments, routes, fares and events are simplified demonstration fixtures, not operational TfL data.

## Run

Use an isolated Oracle SQL environment with privileges to create tables and views. Run the script in order in a fresh schema, using a client that supports `SET DEFINE OFF`. The source includes commented-out drop statements; review before enabling them.

The original script is retained byte-for-byte. It uses Oracle-specific `VARCHAR2`, `TRUNC`, `TO_CHAR`, `NUMTODSINTERVAL` and `CONNECT BY`; it is not directly portable to SQLite/PostgreSQL. No Oracle instance was available for a fresh execution during portfolio preparation, so successful execution is not newly certified.

## Design boundaries

This is an event-analysis prototype, not a production ticketing system. It does not enforce all station/line-pair consistency rules, infer completed journeys or implement fare rules. The model separates master entities from event records and supports SQL analysis of incomplete tap sequences.

## Provenance

Developed as a collaborative MSc database project. This repository presents the team's database artifact and does not claim sole authorship of all components. The complete original script was selected over a partial views-only file. The original report and assessment brief are not redistributed; student identifiers and submission labels are omitted from the public presentation.
