# Louisiana AI Signals — Public Ledger

Official versioned public distribution of the **Louisiana AI Signals — Public Ledger**, published by **Louisiana AI Hub, LLC**.

**Authoritative current system of record:** [LouisianaAIHub.com/ledger](https://louisianaaihub.com/ledger)

## Dataset identity

* **Dataset:** Louisiana AI Signals — Public Ledger
* **Dataset ID:** `louisiana-ai-signals-public-ledger`
* **Publisher:** Louisiana AI Hub, LLC
* **Canonical Ledger:** https://louisianaaihub.com/ledger
* **Current snapshot date:** 2026-12-16
* **Current dataset version:** `2026-12-16-r1`
* **Current record range:** `LAIS-0001` through `LAIS-0355`
* **Current record count:** 333
* **Current status composition:** 326 `LOGGED` / 7 `CORRECTED`

The December 16 dataset adds five accepted source-dated signals (LAIS-0351–0355), preserves all 328 previously published records and seven corrections, and retains the non-contiguous identifier history. The latest accepted source date is December 16. The only new monetary treatment is $15,000 in two institutional awards; no additional private investment is accepted.

Website release `2026-12-16-r1` was published with Cloudflare build 294 and includes 1,120 preserved source files, including 426 SourceReference PDFs. Build 295 optimized the shared header image. Build 296 updated research pages, email draft controls and the citation dialog. After the cache purge, all four public distribution files still matched the approved package byte for byte.

Website release `2026-12-20-r1` (Cloudflare build 297) updates the Cleco hearing schedule and New Orleans zoning coverage. The Evidence archive now contains 1,127 files, including 428 SourceReference PDFs. All 333 Ledger records and the four dataset files remain unchanged. See [Verified Changes](https://louisianaaihub.com/louisiana-ai-news), [Evidence](https://louisianaaihub.com/evidence), and the [dataset changelog](CHANGELOG.md).

## Authority and scope

This repository is an official public distribution of Louisiana AI Signals.

It is **not** an independent system of record. The Public Ledger at LouisianaAIHub.com remains the authoritative current source. If this repository differs from the current Ledger, the current Ledger controls.

Louisiana AI Signals records use stable `LAIS-####` identifiers. The same LAIS identifier is retained across LouisianaAIHub.com and approved external distributions.

Identifiers are stable and may be non-contiguous. The current snapshot contains 333 occupied historical records within the range `LAIS-0001` through `LAIS-0355`; record count must not be inferred from the highest identifier.

This repository is limited to the **Louisiana AI Signals / Public Ledger** dataset.

It does not distribute:

* the Louisiana AI Hub Source Register as a dataset;
* preserved source PDFs or source-reference PDFs;
* project-profile datasets;
* parish or Parish Intelligence datasets;
* Power & Grid datasets;
* Water & Utility datasets;
* commercial or Project Intelligence data;
* internal research or unpublished intelligence.

## Public distribution files

The official snapshot package includes:

* `louisiana-ai-signals-public-ledger.csv`
* `louisiana-ai-signals-public-ledger.json`
* `louisiana-ai-signals-public-ledger-manifest.json`
* `SHA256SUMS.txt`

The CSV and JSON contain the governed Public Ledger records and approved provenance metadata.

The manifest identifies the publisher, dataset version, snapshot date, canonical authority, record range, distribution files, and integrity information.

`SHA256SUMS.txt` provides SHA-256 hashes for the canonical CSV, JSON and manifest distribution files. The manifest supplies release metadata and repeats the CSV and JSON file hashes.

## Record provenance

Each distributed LAIS record carries a provenance spine including:

* stable `signal_id`;
* publisher;
* dataset name;
* dataset version;
* canonical Ledger URL;
* canonical record URL;
* Citation & Use URL.

Example canonical record:

`https://louisianaaihub.com/ledger#lais-0150`

Source-document locations carried by the governed Public Ledger are expressed as absolute LouisianaAIHub.com URLs where applicable.

## Corrections and supersession

Louisiana AI Signals preserves stable LAIS identifiers and supports correction and supersession treatment within the governed Public Ledger.

Do not renumber LAIS records in downstream use.

For the authoritative current status of any record, consult:

https://louisianaaihub.com/ledger

## Citation and use

Citation, attribution, republication, redistribution, and other use are governed by the current Louisiana AI Hub Citation & Use policy:

https://louisianaaihub.com/citation-use

This repository does **not** grant a separate blanket open-source or open-data license.

Modified, filtered, transformed, merged, or derived copies should be clearly identified as modified or derived and should not be represented as the official Louisiana AI Signals dataset.

Availability through GitHub does not make GitHub the canonical publisher or system of record.

## Integrity

SHA-256 hashes provide a way to determine whether a downloaded file matches an official Louisiana AI Hub snapshot.

They do not prevent a third party from modifying a downloaded copy.

A modified file that no longer matches the published SHA-256 value should not be represented as an unmodified official Louisiana AI Hub release.

## Current authority

For the latest records, corrections, supersessions, methodology, and governing use terms, use LouisianaAIHub.com.

**Public Ledger:** https://louisianaaihub.com/ledger

**Citation & Use:** https://louisianaaihub.com/citation-use

**Louisiana AI Hub:** https://louisianaaihub.com/
