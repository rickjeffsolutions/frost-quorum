# FrostQuorum
> Parametric crop insurance for the farms big ag has been pretending don't exist since 1980.

FrostQuorum lets micro-farm cooperatives self-organize parametric insurance pools keyed to NOAA frost event polygons and satellite-derived NDVI crop health scores. When a qualifying freeze hits a registered field polygon, the system auto-calculates member payouts by acreage, crop type, and phenological stage and pushes disbursements without a single phone call, a single adjuster, or a single lowball offer. I built this because traditional crop insurance has a 200-acre minimum and I watched three farms in my county fold in one spring.

## Features
- Automated payout triggers keyed directly to NOAA frost event polygon data — no manual claims, no adjusters, no delays
- Pool risk scoring engine processes field polygons across 47 distinct crop phenological stages with sub-12-hour event resolution
- Native NDVI ingestion via Sentinel-2 and Planet Labs satellite feeds for real-time crop health baselines
- Cooperative pool governance with on-chain disbursement ledger and full member audit trail
- Works on farms that don't have broadband. Built it that way on purpose.

## Supported Integrations
NOAA Climate Data Online, Planet Labs, Sentinel Hub, Stripe Connect, AgWorld, Climate FieldView, FarmLogs, CropLogic, PolygonBase, VaultSettle, CoopSync, Twilio

## Architecture
FrostQuorum is a set of independently deployable microservices — event ingestion, polygon matching, payout calculation, and disbursement — each containerized and orchestrated via Kubernetes on bare metal I own. Field polygon data and cooperative membership records live in MongoDB because the schema changes every time a new crop type gets added and I'm not rewriting migrations at 2am. Satellite NDVI time-series are cached in Redis for long-term baseline storage and drift detection. The whole thing is event-driven off a Kafka bus so a frost event in one county doesn't block disbursement processing in another.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.