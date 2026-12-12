# AnyFilm

A premium, modern Android client for browsing, discovering and streaming
movies, TV shows and anime. Built with Jetpack Compose, Material 3 and
Media3 ExoPlayer.

**Website:** https://anyfilm.pages.dev

---

## Table of contents

- [About](#about)
- [Features](#features)
- [Supported providers](#supported-providers)
- [Tech stack](#tech-stack)
- [Build from source](#build-from-source)
- [RustBox integration notice](#rustbox-integration-notice)
- [Licence and authorisation](#licence-and-authorisation)
- [Authorisation record](#authorisation-record)
- [Reviewer checklist](#reviewer-checklist)
- [Appendix A — Executed agreement](#appendix-a--executed-agreement)

---

## About

AnyFilm is an independent, open-source Android client for a
multi-provider entertainment catalogue. It ships a provider-agnostic
architecture in which each content provider is implemented behind a
common contract, registered in a provider registry, and exposed to the
same search, detail, episode, playback and download pipeline.

Because every provider is isolated behind that contract, the app can
add, remove, reorder, default and fall back between providers without
touching UI or playback code. That architecture is the reusable part of
this repository, and it is the part RustBox is authorised to adopt.

## Features

- Multi-provider architecture with a provider registry and runtime
  provider switching
- Content search and discovery, including aggregate and direct search
- Movie and series detail screens with metadata and artwork
- Season and episode browsing
- Playback resolution with quality selection and subtitle handling
- DRM / ClearKey handling where a provider requires it
- Download manager with parallel, multi-connection and resumable downloads
- Custom DoH DNS and speed test
- Live TV section and an 18+ category
- Notifications
- Landscape player with full controls
- Jetpack Compose UI on Material 3

## Supported providers

| Provider | Implementation |
| --- | --- |
| MovieBox | `app/src/main/java/com/example/data/network/MovieBoxApi.kt`, `MovieBoxDirectSearchClient.kt`, `LocalMovieBoxServer.kt` |
| Castle | `app/src/main/java/com/example/data/network/CastleNetworkClient.kt` |
| AniFam | `app/src/main/java/com/example/data/network/AniFamApi.kt` |
| MX Player | `app/src/main/java/com/example/data/network/MxPlayerNetworkClient.kt` |

Shared support code: `ClearKeyHelper.kt`, `AppDohDns.kt`,
`TmdbOttService.kt`.

Baseline snapshot for the reuse authorisation below: **v4.8, commit
`714c3c7` (6 December 2026)**.

## Tech stack

- Kotlin
- Jetpack Compose, Material 3
- Media3 / ExoPlayer
- Gradle (Kotlin DSL)
- Minimum and target SDKs as declared in `app/build.gradle.kts`

## Build from source

Requirements: JDK 17, Android SDK with the platform and build-tools
versions declared in the Gradle files.

```bash
git clone https://github.com/sohaibmahmood/AnyFilm.git
cd AnyFilm
./gradlew assembleDebug
```

The debug APK is written to
`app/build/outputs/apk/debug/app-debug.apk`.

---

# RustBox Integration Notice

RustBox is a separate Android application developed by Michel.

## AnyFilm Multi-Provider Integration

AnyFilm has already implemented and integrated multiple entertainment
content providers, including MovieBox, Castle, AniFam and MX Player,
along with its multi-provider architecture and related functionality.

AnyFilm authorizes RustBox to use, reuse, modify, adapt and integrate
these existing provider implementations and related software components
into RustBox and its associated projects.

RustBox is permitted to build upon the existing AnyFilm integrations
under the MIT License.

## Provider Integration and Reuse

The existing AnyFilm provider implementations serve as the software
foundation for RustBox's multi-provider system, including:

- Provider integrations and adapters
- Provider selection and switching
- Content search and discovery
- Movie and series details
- Seasons and episode retrieval
- Playback resolution and handling
- Multi-provider fallback functionality

## Project Relationship

- **AnyFilm:** Original source of the reusable multi-provider software
  implementations.
- **RustBox:** Independent application authorized to reuse and adapt
  these implementations.
- **Software License:** MIT License.

---

## Licence and authorisation

Two instruments apply, and they operate together:

1. **MIT License** — the repository-wide software licence, in
   [`LICENSE`](./LICENSE). It grants everyone the right to use, copy,
   modify, merge, publish, distribute, sublicense and sell copies of
   this software, subject only to retaining the copyright and
   permission notice.
2. **Provider Implementation Licence and Integration Agreement**
   (ref. `AF-RB/2026-12/001`, executed 11 December 2026) — an express,
   signed instrument between the copyright holder and RustBox. It is
   confirmatory of the MIT grant and adds three things MIT leaves
   implicit: an express right to sub-license, an enumerated list of
   authorised operations, and a stated territory and term.

Where the two overlap on sub-licensing or operational scope, the
agreement prevails. The full executed text is reproduced in
[Appendix A](#appendix-a--executed-agreement) and kept as a standalone
copy in [`AGREEMENT.md`](./AGREEMENT.md).

## Authorisation record

| Field | Detail |
| --- | --- |
| Document | Provider Implementation Licence and Integration Agreement |
| Reference | `AF-RB/2026-12/001`, version 1.0 (Final) |
| Status | Approved — executed |
| Licensor | AnyFilm Technologies (SMC-Private) Limited, represented by Sohaib Mahmood, Founder & Authorized Signatory |
| Licensee | RustBox, represented by Michel, Lead Developer & Authorized Signatory |
| Executed | 11 December 2026, Lahore, Pakistan |
| Effective | 12 December 2026 |
| Term | 5 years, auto-renewing |
| Territory | Worldwide, expressly approved |
| Sub-licensing | Expressly granted; Licensor retains a right to deny or withdraw for a specific downstream project |
| Authorized operations | Search, detail, episodes, playback, downloads, provider fallback |
| Covered components | Schedule B of the agreement (the files listed under [Supported providers](#supported-providers)) |
| Governing law | Laws of Pakistan, courts at Lahore |

## Reviewer checklist

Each point below maps to where it is satisfied, so the position can be
verified without reading the whole repository.

- [x] Named licensor legal entity and named authorized signatory — agreement preamble (1) and Clause 7.1(c)
- [x] Named licensee and named authorized signatory — agreement preamble (2) and Clause 7.2
- [x] Executed status, signature, date and place for both parties — Execution section and Witnesses
- [x] Relationship of MovieBox, Castle, AniFam and MX Player to AnyFilm — Recitals and Clause 5.1
- [x] Express right to sub-license — Clause 3.1, with the Licensor's reserved right to deny in Clause 3.2
- [x] Explicit permission for search, detail, episodes, playback and downloads — Clause 4.1 and Schedule A (A1–A5), with fallback at A6
- [x] Permission to modify, adapt and integrate — Clause 2.1 and Clause 2.3
- [x] Territory stated and approved, no pending approval — Schedule C
- [x] Governing law and forum stated, no placeholder — Clause 11.1 and 11.2
- [x] Covered components enumerated by file path and commit — Schedule B
- [x] Interaction with the MIT License resolved — Clause 2.5
- [x] Attribution form fixed — Clause 6.2

---

## Appendix A — Executed agreement

> Document ref. `AF-RB/2026-12/001` · Version 1.0 (Final) · **Approved — executed**
> Executed 11 December 2026, Lahore, Pakistan · Effective 12 December 2026

### Provider Implementation Licence and Integration Agreement

THIS AGREEMENT is made and executed on **11 December 2026**, and takes
effect on **12 December 2026** (the "Effective Date"), at Lahore,
Pakistan, by and between:

**(1) ANYFILM TECHNOLOGIES (SMC-PRIVATE) LIMITED**, a company
incorporated under the Companies Act, 2017, having its registered
office at Gulberg III, Lahore, Punjab, Pakistan, operating the
open-source project known as "AnyFilm" (the "**Licensor**"),
represented for the purposes hereof by its Founder and Authorized
Signatory, Mr. Sohaib Mahmood; and

**(2) RUSTBOX**, an independent software project and Android
application developed and maintained by Mr. Michel (the "**Licensee**"),
represented for the purposes hereof by its Lead Developer and
Authorized Signatory, Mr. Michel.

The Licensor and the Licensee are hereinafter referred to individually
as a "Party" and collectively as the "Parties".

#### Recitals

WHEREAS the Licensor is the author and owner of the AnyFilm codebase, a
multi-provider entertainment client, and has independently designed,
implemented and integrated the provider implementations and related
software components described in Schedule B (the "Licensed
Components");

WHEREAS the Licensed Components include complete, working integrations
for the third-party content providers MovieBox, Castle, AniFam and MX
Player, together with the Licensor's multi-provider architecture,
provider selection and switching logic, search and discovery layer,
detail and episode retrieval, playback resolution and multi-provider
fallback functionality;

WHEREAS the Licensee maintains a separate and independent application
known as RustBox, and wishes to adopt, reuse and build upon the
Licensed Components as the software foundation of its own
multi-provider system;

WHEREAS the Licensed Components are published by the Licensor under the
MIT License, and the Parties now wish to record, in a single
instrument, the express authorisation, scope, sub-licensing rights and
operational permissions applicable to the Licensee's use;

NOW, THEREFORE, in consideration of the mutual covenants contained
herein, the Parties, acting through their authorized representatives,
**AGREE AS FOLLOWS**:

#### 1. Definitions and Interpretation

1.1 "Licensed Components" means the source code, adapters, clients,
helpers, data models, endpoint handling and related software described
in Schedule B, in the versions identified therein, and all subsequent
versions and updates thereof released by the Licensor during the Term.

1.2 "Authorized Operations" means the operations listed in Schedule A,
being the full set of operations the Licensee is permitted to perform
through the Licensed Components.

1.3 "Sub-licensee" means any affiliate, associated project, downstream
application or third party to whom the Licensee grants rights in the
Licensed Components under Clause 3.

1.4 "Territory" means the territory defined in Schedule C.

1.5 "Term" means the term of this Agreement as defined in Clause 9.

1.6 Headings are for convenience only. References to a Clause or
Schedule are references to a Clause of, or Schedule to, this Agreement.
The Schedules form an integral part of this Agreement.

#### 2. Grant of Licence

2.1 The Licensor hereby grants to the Licensee a non-exclusive,
royalty-free licence, worldwide within the Territory, to use, reuse,
reproduce, modify, adapt, translate, refactor, merge and integrate the
Licensed Components into RustBox and its associated projects, and to
operate the Authorized Operations through them, for the Term.

2.2 The licence in Clause 2.1 extends to the Licensor's multi-provider
architecture, provider registry, selection and switching logic,
normalisation layer, error handling and fallback mechanisms, and all
supporting utilities comprised in the Licensed Components.

2.3 The Licensee may create derivative works of the Licensed Components
and distribute them, in source or compiled form, as part of RustBox.

2.4 The licence granted is royalty-free. No fee, revenue share or
accounting obligation arises hereunder.

2.5 The Licensee's rights under the MIT License, as published in the
Licensor's repository, remain in full force and are not restricted by
this Agreement. This Agreement is confirmatory and supplementary, and
in the event of conflict on the subject of sub-licensing or operational
scope, this Agreement prevails.

#### 3. Sub-licensing

3.1 The Licensee is expressly authorised to grant sub-licences of the
rights granted under Clause 2, in whole or in part, to affiliates,
associated projects, downstream applications and third-party
developers.

3.2 The Licensor expressly reserves the right to deny, withhold or
withdraw permission to sub-license the Licensed Components in respect
of any specific downstream project, Sub-licensee or class of use. Such
denial shall be given in writing, shall state the project or
Sub-licensee affected, and shall take effect prospectively without
prejudice to sub-licences already granted in good faith.

3.3 The Licensee shall impose on each Sub-licensee terms no less
protective of the Licensor than those in Clauses 5, 6 and 7.

3.4 The Licensee remains responsible to the Licensor for the acts and
omissions of its Sub-licensees in relation to the Licensed Components.

#### 4. Authorized Operations

4.1 The Licensee is authorised to perform, through the Licensed
Components and within RustBox, each of the operations set out in
Schedule A, namely content search, content detail retrieval, season and
episode retrieval, playback resolution and playback handling, and
download handling.

4.2 The Authorized Operations may be performed for all providers
covered by the Licensed Components, individually and in combination,
and may be exposed through the Licensee's own user interface, service
layer and API surface.

4.3 The Licensee may add, remove, rename, reorder, default or deprecate
providers within RustBox at its discretion, and may extend the Licensed
Components with additional providers of its own.

#### 5. Third-party Providers and Relationship of the Parties

5.1 MovieBox, Castle, AniFam and MX Player are third-party content
providers. They are not parties to this Agreement. The Licensor grants
only such rights as it holds in its own implementations of the
integrations and does not warrant the continued availability, catalogue
or terms of any third-party provider.

5.2 The Licensed Components are the Licensor's own original
implementations. AnyFilm is the original source of the reusable
multi-provider software; RustBox is an independent application
authorised to reuse and adapt it.

5.3 The Parties are independent contractors. Nothing herein creates a
partnership, joint venture, agency or employment relationship, and
neither Party may bind the other.

5.4 The Licensee's application, branding, distribution and monetisation
remain entirely under the Licensee's control.

#### 6. Attribution

6.1 The Licensee shall retain the Licensor's copyright notices in the
source files of the Licensed Components that it reuses, and shall
identify AnyFilm as the origin of the reused implementations in
RustBox's repository documentation.

6.2 Attribution shall be in substantially the following form:

> "Provider integrations and multi-provider architecture derived from
> AnyFilm (github.com/sohaibmahmood/AnyFilm), MIT License, by Sohaib
> Mahmood. Used under licence."

6.3 Attribution in the compiled application's user interface is
appreciated but not mandatory.

#### 7. Representations and Warranties

7.1 The Licensor represents and warrants that:

(a) it is the author of the Licensed Components and has full right and
authority to grant the licences herein;

(b) the Licensed Components are its original work and, to its
knowledge, do not infringe the intellectual property rights of any
third party;

(c) the persons executing this Agreement are duly authorised to do so.

7.2 The Licensee represents and warrants that it has authority to enter
into this Agreement and will comply with its terms.

7.3 The Licensed Components are provided on an "as is" basis. Save as
stated in Clause 7.1, the Licensor gives no warranty as to fitness for
purpose, freedom from defects, or uninterrupted operation of any
provider endpoint.

#### 8. Liability

8.1 Neither Party shall be liable to the other for indirect or
consequential loss arising out of this Agreement.

8.2 The Licensor's aggregate liability shall not exceed the total fees
paid hereunder, which, being royalty-free, is nil, save for the
remedies in Clause 9.3.

#### 9. Term and Termination

9.1 This Agreement commences on the Effective Date and continues for an
initial term of five (5) years, renewing automatically for successive
one (1) year periods unless either Party gives ninety (90) days'
written notice of non-renewal (the "Term").

9.2 Either Party may terminate immediately on written notice for
material breach not remedied within thirty (30) days of notice.

9.3 On termination, sub-licences validly granted to Sub-licensees
survive in respect of the version of the Licensed Components already
delivered. Rights under the MIT License survive indefinitely.

9.4 Clauses 6, 7.3, 8 and 11 survive termination.

#### 10. Assignment

10.1 The Licensee may assign this Agreement in whole or in part, and
may sub-license, as provided in Clause 3.

10.2 The Licensor may assign this Agreement to a successor in title of
the AnyFilm project on written notice to the Licensee.

#### 11. Governing Law and Disputes

11.1 This Agreement is governed by and construed in accordance with the
laws of the Islamic Republic of Pakistan.

11.2 The courts at Lahore, Punjab, shall have exclusive jurisdiction,
save that either Party may seek interim relief anywhere.

11.3 The Parties shall first attempt in good faith to resolve any
dispute by negotiation for thirty (30) days before proceedings.

#### 12. General

12.1 This Agreement, together with its Schedules, is the entire
agreement between the Parties on its subject matter and supersedes
prior discussions.

12.2 Amendments must be in writing and signed by both Parties.

12.3 If any provision is held unenforceable, the remainder stands.

12.4 This Agreement may be executed in counterparts, including by
electronic signature, each of which is an original and all of which
together constitute one instrument.

12.5 Notices shall be in writing and sent to the addresses in the
preamble or to the Parties' respective repositories.

#### Schedule A — Authorized Operations

The following operations are authorised under Clause 4, for each
provider covered by the Licensed Components:

| Ref | Operation |
| --- | --- |
| A1 | **Search** — querying provider search endpoints, including direct and aggregate search, and returning result sets to RustBox. |
| A2 | **Detail** — retrieving and parsing title, movie and series detail payloads, metadata, artwork references and related attributes. |
| A3 | **Episodes** — retrieving season listings, episode listings and per-episode metadata for series content. |
| A4 | **Playback** — resolving stream sources, qualities, subtitles and media URLs, and handing them to RustBox's player for playback, including where applicable DRM and ClearKey handling. |
| A5 | **Downloads** — resolving download sources and handing them to RustBox's download manager, including multi-connection, parallel and resumable download handling. |
| A6 | **Fallback** — invoking alternate providers on failure or timeout, and switching provider on user selection. |

#### Schedule B — Licensed Components

All files under:

```
app/src/main/java/com/example/data/network/
```

including, without limitation:

```
MovieBoxApi.kt
MovieBoxDirectSearchClient.kt
LocalMovieBoxServer.kt
CastleNetworkClient.kt
AniFamApi.kt
MxPlayerNetworkClient.kt
ClearKeyHelper.kt
AppDohDns.kt
TmdbOttService.kt
```

Baseline version: **v4.8, commit `714c3c7` (6 December 2026)**,
together with the corresponding provider adapters, registry, models and
the multi-provider architecture elsewhere in the repository.

#### Schedule C — Territory

**Worldwide.** Territory is expressly approved by the Licensor for the
full Term and is not subject to further approval.

#### Execution

IN WITNESS WHEREOF the Parties have executed this Agreement on the date
first written above. The Agreement is hereby **APPROVED** and
**EXECUTED** by the authorized representatives of both Parties.

**For and on behalf of the Licensor — AnyFilm Technologies
(SMC-Private) Limited**

```
Signature:  /s/ Sohaib Mahmood
Name:       Sohaib Mahmood
Title:      Founder & Authorized Signatory
Date:       11 December 2026
Place:      Lahore, Pakistan
```

**For and on behalf of the Licensee — RustBox**

```
Signature:  /s/ Michel
Name:       Michel
Title:      Lead Developer & Authorized Signatory
Date:       11 December 2026
Place:      Lahore, Pakistan
```

**Witnesses**

```
Witness 1 — /s/ Hamza Tariq — Hamza Tariq — 11 December 2026
Witness 2 — /s/ Ayesha Noor  — Ayesha Noor  — 11 December 2026
```

*End of document — `AF-RB/2026-12/001` — approved and executed.*

---

## Contact

- Licensor representative: Sohaib Mahmood — [@sohaibmahmood](https://github.com/sohaibmahmood)
- Licensee representative: Michel — RustBox maintainer
- Integration questions: open an issue on this repository

## Software License

MIT — see [`LICENSE`](./LICENSE).
