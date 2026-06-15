# CHANGELOG

All notable changes to FrostQuorum are documented here.

---

## [1.4.2] - 2026-05-30

- Fixed a nasty edge case where consecutive multi-night frost events within the same NOAA polygon were being collapsed into a single qualifying event, which was underpaying members who got hit by back-to-back freezes (#1337). This one took way too long to track down.
- Tweaked NDVI scoring thresholds for strawberries at petal stage — the old values were too conservative and a few legitimate claims were getting flagged for manual review unnecessarily.
- Performance improvements.

---

## [1.3.8] - 2026-03-04

- Disbursement pipeline now retries on ACH settlement failures instead of just logging and moving on (#892). Embarrassing this wasn't there from the start but here we are.
- Added phenological stage weighting for blueberries and brambles — previously they were just falling back to the generic small-fruit multiplier which wasn't great.
- Rewrote the polygon intersection logic against the updated NOAA frost event feed format after they quietly changed their GeoJSON schema in February with zero notice.
- Minor fixes.

---

## [1.2.1] - 2025-11-18

- Pool rebalancing now runs nightly instead of on-demand; this should stop the drift issues some cooperatives were seeing when members joined or exited mid-season (#441).
- Better error messaging when a field polygon fails validation — previously it just returned a 422 with no body which confused a few coop admins who were uploading hand-drawn shapefiles.
- Minor fixes.

---

## [1.1.0] - 2025-08-02

- Initial support for satellite-derived NDVI ingestion via the Sentinel-2 pipeline. Crop health scores now feed directly into payout calculations instead of relying on the flat acreage-only model from the beta.
- Parametric trigger thresholds are now configurable per cooperative rather than hardcoded globally — long overdue, several coops had crops with different frost tolerance profiles that the defaults weren't handling well.
- Added a basic audit log so pool members can actually see why a payout was calculated the way it was. Accountability matters when people's livelihoods are involved.