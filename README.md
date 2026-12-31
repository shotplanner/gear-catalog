# ShotPlanner maintained gear catalog

This public repository publishes maintained gear identity data for ShotPlanner. It contains no app source, user gear, personal notes, photographs, accounts or private signing keys. App and user storage remain separate.

`catalog-v1.json` is a data-only signed envelope. Its `payload` is an exact JSON string with schemaVersion, revision and maintained entries; `signature` is an Ed25519 signature over the UTF-8 payload. Apps trust a pinned public key, validate supported schemas and activate only newer compatible revisions atomically. A signature establishes publisher provenance; it does not establish photographic capabilities or suitability. These initial entries describe model identity only.

Revision 2 adds Canon EOS R5 Mark II identity, checked against https://www.usa.canon.com/support/p/eos-r5-mark-ii. No capability or exposure data is inferred.

Revision 1 contains Canon EOS R50 and Canon RF-S 18–45mm F4.5–6.3 IS STM identities. Model names are factual identifiers; no manufacturer text, images or manuals are redistributed. This repository makes no claim of manufacturer affiliation or endorsement. Catalog publication and source review are maintained separately from app releases.

Catalog schema v1: stable unique lowercase identifiers, camera/lens kinds, bounded identity text, and camera construction (interchangeable, integrated, multi-module or unknown; null for lenses). Each complete snapshot has a monotonically increasing positive revision. Removed identifiers are retained locally for existing inventory references. Identifiers must never be repurposed for a different model.

No executable content or personal data belongs in a catalog package. No license for app source is granted by publication of this data repository.

## Capability catalog (schema 2)

`catalog-v2.json`, revision 3, adds capability profile version 1. `catalog-v1.json` remains unchanged for schema1 consumers. Consumers must explicitly support schema2 before using the new endpoint. Capability absence in old identity-only data means unknown, not unsupported.

Camera profiles describe one stated capture context, ISO and timed-shutter ranges with separate user-adjustable/automatic-only/unsupported/unknown control availability, aperture control, native sensor crop factor, declared native mount and physical in-body stabilization. Shutter values are seconds; bulb timing is outside the timed range. Lens focal lengths are millimetres; aperture endpoints are f-numbers, recorded separately at wide and tele focal lengths. Intermediate zoom aperture values are unknown and must not be interpolated. Null quantities and unknown states are deliberate.

A declared native-mount match is not a claim about adapters, image coverage or photographic suitability. For example, an RF-S lens can require cropping on a full-frame camera. Model IDs are stable and may not be reused for different equipment.

### Revision 3 provenance (checked 2026-12-31)

- [EOS R50 manufacturer specification](https://cam.start.canon/en/C011/manual/html/UG-11_Reference_0090.html): Canon RF mount, native crop factor about1.6, normal still-photo ISO100–32000, electronic-first-curtain timed shutter1/4000–30seconds. Profile is manual still photography, EFCS, normal ISO with highlight-tone priority off. Aperture control presumes a compatible controllable lens. Body stabilization remains unknown in this data; it is not inferred from lens/digital stabilization.
- [EOS R5 Mark II manufacturer specification](https://cam.start.canon/en/C017/manual/html/UG-10_Reference_0110.html) and [manufacturer product description](https://www.usa.canon.com/shop/p/eos-r5-mark-ii): Canon RF mount, native full-frame crop factor1, normal still-photo ISO100–51200, mechanical timed shutter1/8000–30seconds, in-body stabilization supported. Profile is manual still photography, mechanical shutter, normal ISO with highlight-tone priority off, full frame. Other shutter modes and expanded ISO are outside this profile.
- [RF-S18–45 manufacturer specification](https://www.usa.canon.com/support/p/rf-s18-45mm-f4-5-6-3-is-stm):18–45mm, widest aperturesf/4.5 at18mm andf/6.3 at45mm, Canon RF mount, physical lens stabilization. [Canon Japan's endpoint specification](https://personal.canon.jp/product/camera/rf/rf-s18-45-f45-63/spec) supplies smallest aperturesf/22 at18mm andf/32 at45mm. A separate Canon Museum table disagrees on the wide-end smallest aperture; this package follows the current product specification, not the conflicting historical summary.

These are curated factual values with explicit limits, not redistributed manufacturer manuals or images. No expanded-ISO, electronic-shutter, flash, movie, adapter or exposure recommendation is implied. Reviewers should verify provenance when changing a value; a valid publisher signature establishes provenance, not factual accuracy.
