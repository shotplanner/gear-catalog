# ShotPlanner maintained gear catalog

This public repository publishes maintained gear identity data for ShotPlanner. It contains no app source, user gear, personal notes, photographs, accounts or private signing keys. App and user storage remain separate.

`catalog-v1.json` is a data-only signed envelope. Its `payload` is an exact JSON string with schemaVersion, revision and maintained entries; `signature` is an Ed25519 signature over the UTF-8 payload. Apps trust a pinned public key, validate supported schemas and activate only newer compatible revisions atomically. A signature establishes publisher provenance; it does not establish photographic capabilities or suitability. These initial entries describe model identity only.

Revision 2 adds Canon EOS R5 Mark II identity, checked against https://www.usa.canon.com/support/p/eos-r5-mark-ii. No capability or exposure data is inferred.

Revision 1 contains Canon EOS R50 and Canon RF-S 18–45mm F4.5–6.3 IS STM identities. Model names are factual identifiers; no manufacturer text, images or manuals are redistributed. This repository makes no claim of manufacturer affiliation or endorsement. Catalog publication and source review are maintained separately from app releases.

Catalog schema v1: stable unique lowercase identifiers, camera/lens kinds, bounded identity text, and camera construction (interchangeable, integrated, multi-module or unknown; null for lenses). Each complete snapshot has a monotonically increasing positive revision. Removed identifiers are retained locally for existing inventory references. Identifiers must never be repurposed for a different model.

No executable content or personal data belongs in a catalog package. No license for app source is granted by publication of this data repository.
