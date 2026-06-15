# FrostQuorum API Reference

> **v0.9.4** — last updated June 2026 by me (Søren), probably at an unreasonable hour
> Base URL: `https://api.frostquorum.coop/v1`
> auth header: `Authorization: Bearer <token>` on everything. yes everything. don't ask.

<!-- TODO: get Priya to proof this before we actually publish it, she's better at words than me -->
<!-- also: the /pools endpoint is still half-broken on staging, see #CR-2291 -->

---

## Authentication

We use JWT tokens scoped to cooperative IDs. Get one from `/auth/token`. Tokens expire after 24h. There's no refresh flow yet — I know, I know. Adding it is JIRA-8827 and has been "in progress" since March.

```
POST /auth/token
Content-Type: application/json

{
  "coop_id": "string",
  "secret": "string"
}
```

Response includes `access_token`, `expires_at`, and `coop_scope`. The `coop_scope` field controls which pool IDs you can touch. Do not try to hit other pools. It will 403 and Dmitri's alerting will fire and he will be upset.

---

## Cooperative Onboarding

### POST /cooperatives

Register a new cooperative entity. This is the first thing you call. Everything downstream hangs off the `coop_id` you get back.

**Request body:**

| Field | Type | Required | Notes |
|---|---|---|---|
| `legal_name` | string | yes | Full registered name |
| `country_code` | string | yes | ISO 3166-1 alpha-2 |
| `tax_id` | string | yes | EIN, VAT, CIF, whatever applies |
| `contact_email` | string | yes | Goes to Mailchimp, please don't put a fake one |
| `member_count` | integer | no | Approximate is fine |
| `primary_crop_types` | string[] | no | See crop taxonomy below |

**Response `201`:**

```json
{
  "coop_id": "cq_coop_7f3a9b",
  "status": "pending_verification",
  "verification_eta_hours": 48,
  "onboarding_token": "..."
}
```

**Response `409`:** Tax ID already registered. If you think this is wrong, email ops@frostquorum.coop and put "DUPLICATE COOP" in the subject or it goes into the void.

<!-- nb: verification is manual right now. Ana does it. be nice to Ana. -->

---

### GET /cooperatives/{coop_id}

Returns cooperative profile + current verification status.

Status values: `pending_verification`, `active`, `suspended`, `under_review`

If you get `suspended` and you don't know why, that's a compliance thing and I can't help you, talk to legal.

---

### PATCH /cooperatives/{coop_id}

Update mutable fields. `tax_id` and `country_code` are immutable post-verification — if you need to change those, it's a whole process, open a ticket with us directly.

---

## Field Polygon Registration

<!-- this whole section was rewritten after the GeoJSON incident of Q1. don't ask. -->

### POST /fields

Register a field (parcel) and associate it with a cooperative member.

**Request body:**

| Field | Type | Required | Notes |
|---|---|---|---|
| `coop_id` | string | yes | |
| `member_ref` | string | yes | Your internal farmer ID, opaque to us |
| `field_name` | string | no | Human-readable, for your UX |
| `polygon` | GeoJSON Polygon | yes | See below |
| `crop_type` | string | yes | From taxonomy |
| `planted_date` | ISO8601 date | no | Best effort |
| `area_hectares` | float | no | We calculate it anyway, but helpful for sanity checks |

**GeoJSON polygon requirements:**

- Must be a valid `Polygon` feature, not `MultiPolygon` — split them if needed
- Coordinates in `[longitude, latitude]` order (yes this is backwards from what you expect, no I didn't design GeoJSON)
- Max vertices: 2048. If your field genuinely has more than 2048 vertices you need to simplify it first. We use Ramer–Douglas–Peucker with ε=0.0001 internally anyway.
- Must not self-intersect. We validate this server-side and will return `422` with details if it fails.
- Min area: 0.1 hectares. We're not insuring someone's back garden.

**Example:**

```json
{
  "coop_id": "cq_coop_7f3a9b",
  "member_ref": "farmer_0041",
  "field_name": "North pasture",
  "crop_type": "winter_wheat",
  "planted_date": "2025-10-12",
  "polygon": {
    "type": "Polygon",
    "coordinates": [[
      [-98.4832, 39.1147],
      [-98.4801, 39.1147],
      [-98.4801, 39.1121],
      [-98.4832, 39.1121],
      [-98.4832, 39.1147]
    ]]
  }
}
```

**Response `201`:**

```json
{
  "field_id": "cq_field_a1b2c3",
  "area_hectares": 7.84,
  "centroid": [-98.4816, 39.1134],
  "weather_station_id": "WS_KBRU_04",
  "eligible_pools": ["pool_frost_ks_2026", "pool_drought_ks_2026"]
}
```

The `weather_station_id` is what we'll use for trigger calculations. If it looks wrong (e.g. it's mapping to a station 300km away), please tell us — happens sometimes in areas with sparse NOAA coverage. Known issue #441, no ETA.

---

### GET /fields/{field_id}

Returns field detail, current pool enrollment, and whether there's an active coverage period.

---

### DELETE /fields/{field_id}

Soft-delete. Field is marked inactive and removed from future pool enrollment calculations. Existing coverage within the active season is NOT affected — talk to us before doing this mid-season.

<!-- vraiment, appeler nous avant. j'en peux plus des tickets "j'ai supprimé le champ et maintenant?" -->

---

### POST /fields/{field_id}/enroll

Enroll a field in an insurance pool for the coming season.

```json
{
  "pool_id": "pool_frost_ks_2026",
  "coverage_level": 0.75
}
```

`coverage_level` is the fraction of projected yield value to cover. Must be between 0.50 and 0.85 — we don't do 100% coverage, actuarially that's a disaster.

Premium is calculated automatically based on field location, historical frost frequency, and current pool capacity. We'll return a `premium_quote` in the response. Quote is valid for 72 hours. To confirm enrollment, call `/fields/{field_id}/enroll/confirm` with the `quote_id`.

---

## Insurance Pools

### GET /pools

List available pools. Filter params:

| Param | Type | Notes |
|---|---|---|
| `crop_type` | string | |
| `country_code` | string | |
| `peril` | string | `frost`, `drought`, `excess_rain` |
| `season_year` | integer | |
| `status` | string | `open`, `active`, `closed`, `settled` |

<!-- there's a bug where filtering by both peril and country_code returns 500 in some cases. -->
<!-- working on it. if you hit it, just filter one at a time. sorry. -->

---

### GET /pools/{pool_id}

Returns pool details:

- `trigger_definition`: the meteorological condition that triggers payout (e.g., "minimum temperature below -4°C for 3 or more consecutive days during flowering window")
- `oracle_source`: which weather data provider feeds this pool
- `total_capacity_usd`
- `enrolled_area_hectares`
- `payout_structure`: proportional vs binary
- `season_window`: start and end dates for coverage

---

## Payout Queries

### GET /payouts

Query payout history and pending events for your cooperative's enrolled fields.

Query params:

| Param | Type | Notes |
|---|---|---|
| `coop_id` | string | required |
| `field_id` | string | optional |
| `pool_id` | string | optional |
| `status` | string | `pending`, `approved`, `disbursed`, `disputed` |
| `from_date` | ISO8601 | |
| `to_date` | ISO8601 | |

**Response:**

```json
{
  "payouts": [
    {
      "payout_id": "cq_pay_99xz21",
      "field_id": "cq_field_a1b2c3",
      "pool_id": "pool_frost_ks_2026",
      "trigger_event_id": "evt_frost_20260314",
      "trigger_date": "2026-03-14",
      "payout_amount_usd": 4120.00,
      "status": "disbursed",
      "disbursed_at": "2026-03-21T09:14:22Z",
      "calculation_basis": {
        "observed_min_temp_c": -6.2,
        "trigger_threshold_c": -4.0,
        "consecutive_days": 4,
        "coverage_level": 0.75,
        "insured_value_usd": 5493.33
      }
    }
  ],
  "total": 1,
  "page": 1
}
```

### GET /payouts/{payout_id}

Full payout record including oracle attestation hash (for on-chain verification if you're using the L2 settlement track).

---

### POST /payouts/{payout_id}/dispute

Raise a dispute on a payout calculation. Must be within 30 days of `disbursed_at`.

```json
{
  "reason": "string",
  "supporting_evidence_url": "string (optional)"
}
```

Disputes go to manual review. Median resolution time is 9 days. We're working on making this faster but it involves humans looking at weather data and arguing about it, so.

---

## Trigger Events

### GET /trigger-events

List meteorological events that activated pool triggers. These are what cause payouts to be calculated.

```json
{
  "event_id": "evt_frost_20260314",
  "pool_id": "pool_frost_ks_2026",
  "event_type": "frost",
  "detected_at": "2026-03-17T06:00:00Z",
  "affected_station_ids": ["WS_KBRU_04", "WS_KSLN_02"],
  "oracle_attestation": "0xabc123...",
  "payout_calculation_status": "complete"
}
```

---

## Crop Taxonomy

Current valid `crop_type` values. This list changes seasonally.

`winter_wheat`, `spring_wheat`, `corn`, `soybeans`, `sorghum`, `sunflower`, `canola`, `cotton`, `potato`, `dry_beans`, `alfalfa`, `oats`, `barley`, `rye`, `chickpea`, `lentil`

<!-- más cultivos en Q3 — Valentina está agregando los tropicales, esperar para eso -->

If your crop isn't here, email us. We're adding more. Parametric triggers for perennials (orchards, vineyards) are on the roadmap but it's complicated and I don't have an ETA.

---

## Rate Limits

- 100 req/min per token for GET endpoints
- 20 req/min per token for POST/PATCH endpoints
- `429` response includes `Retry-After` header

---

## Errors

We try to return consistent error shapes:

```json
{
  "error": "validation_failed",
  "message": "polygon self-intersects at coordinate index 14",
  "request_id": "req_7f3k2m"
}
```

Always log `request_id` when reporting bugs to us. Without it we're guessing in the dark.

---

## Webhooks

<!-- TODO: document this properly. just email us what URL you want and we'll set it up manually for now -->
<!-- this is embarrassing but the webhook config UI isn't done. soon. probably. -->

Events we can push: `field.enrolled`, `trigger_event.detected`, `payout.approved`, `payout.disbursed`, `payout.disputed`

Payload format: see Notion doc (ask for access, it's not public yet, sorry)

---

## Changelog

**v0.9.4** — June 2026: added `planted_date` to field registration, fixed the polygon area calculation that was wrong for southern hemisphere fields (🤦)

**v0.9.3** — May 2026: dispute endpoint, trigger events listing

**v0.9.2** — April 2026: broke `/pools` filter briefly, fixed same day. sorry.

**v0.9.1** — March 2026: payout query endpoint, oracle attestation hashes

**v0.9.0** — February 2026: initial beta release

---

*Questions: dev@frostquorum.coop — we actually read it, response time is usually same day unless it's harvest season in which case priorities shift*