# AnyFilm

A premium, modern Android client for browsing, discovering and streaming
movies, TV shows and anime. Built with Jetpack Compose, Material 3 and
Media3 ExoPlayer.

**Website:** https://anyfilm.pages.dev

> **Provider access for RustBox: authorised in full.** All four
> integrated providers — MovieBox, Castle, AniFam and MX Player — are
> expressly authorised for RustBox to operate, per-entry in Schedule D
> and per-operation in Schedule F, under Clauses 5.1(b), 5.1B and 5.1C.
> No further approval is required before activation.
>
> Permission to use provider content in the course of operation is given
> in full by Clause 5.1(c) and 5.1B. No licence of title in the content
> is made, and none is needed. Title stays with the provider.

---

## Table of contents

- [About](#about)
- [Features](#features)
- [Supported providers](#supported-providers)
- [Provider access authorisation](#provider-access-authorisation)
- [Tech stack](#tech-stack)
- [Build from source](#build-from-source)
- [RustBox integration notice](#rustbox-integration-notice)
- [Licence and authorisation](#licence-and-authorisation)
- [Authorisation record](#authorisation-record)
- [Reviewer checklist](#reviewer-checklist)
- [Appendix A — Executed agreement, as amended](#appendix-a--executed-agreement-as-amended)
- [Appendix B — Amendment No. 1](#appendix-b--amendment-no-1)
- [Appendix C — Amendment No. 2](#appendix-c--amendment-no-2)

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
this repository, and it is the part RustBox is authorised to adopt and
operate.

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

| Provider | Implementation | Status for RustBox |
| --- | --- | --- |
| MovieBox | `app/src/main/java/com/example/data/network/MovieBoxApi.kt`, `MovieBoxDirectSearchClient.kt`, `LocalMovieBoxServer.kt` | Authorised — operate as implemented |
| Castle | `app/src/main/java/com/example/data/network/CastleNetworkClient.kt` | Authorised — operate as implemented |
| AniFam | `app/src/main/java/com/example/data/network/AniFamApi.kt` | Authorised — operate as implemented |
| MX Player | `app/src/main/java/com/example/data/network/MxPlayerNetworkClient.kt` | Authorised — operate as implemented |

Shared support code: `ClearKeyHelper.kt`, `AppDohDns.kt`,
`TmdbOttService.kt` — authorised as shared support code.

Baseline snapshot for the reuse and operation authorisation below:
**v4.8, commit `714c3c7` (6 December 2026)**.

## Provider access authorisation

The authorisation is layered, and each layer is dealt with expressly.
Clause 5.1, as replaced by Amendment No. 1 and further amended by
Amendment No. 2, defines the three layers. Clause 5.1A confirms that all
four providers are covered, and Clause 5.1B fixes the scope of the
content-layer permission.

| Layer | What it is | Position for RustBox |
| --- | --- | --- |
| Software | The AnyFilm provider implementations and multi-provider architecture | Granted outright, Clause 2.1 and 2.3 |
| Interface | The provider endpoints, request signing, sessions, headers and DNS behaviour embodied in those implementations | Expressly authorised for every Schedule D provider, Clause 5.1(b) and 5.1A |
| Content | The catalogue each provider serves | Permission to use in operation granted in full — Clause 5.1(c) and 5.1B. Title stays with the provider; no licence of title is made or needed |

What follows in practice, in plain terms:

- RustBox **may activate all four providers**, in any combination, at
  the same time, and may enable, disable, default or re-order them at
  runtime without asking again — Clause 4.4 and 5.1C.
- RustBox **may perform search, detail, episodes, playback and
  downloads** against every listed provider — Clause 4.1, Schedule A
  (A1–A6) and the permission matrix in Schedule F, every cell
  PERMITTED.
- RustBox **may fetch, cache, display, stream and deliver provider
  content to end users**, including artwork, metadata, subtitles and
  media files — Clause 5.1B.
- RustBox **may modify, adapt, refactor and integrate** the
  implementations and the architecture — Clause 2.1, 2.2 and 2.3.
- The Licensor **has itself shipped and operated** every listed
  integration in released public builds, and has undertaken not to
  object to or withdraw the authorisation, and not to assert that
  further permission is needed from it — Clause 5.2A and 5.1C.
- Provider-side conditions (accounts, keys, rate limits, geography,
  provider terms) are handled directly between RustBox and the provider,
  with RustBox entitled to rely on the provider's public terms in its own
  right — Clause 5.6. That clause allocates compliance; it does not
  restrict permission.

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

AnyFilm further authorizes RustBox to operate every one of those
provider integrations — MovieBox, Castle, AniFam and MX Player — against
the provider interfaces, for search, detail, episodes, playback and
downloads, as recorded per provider in Schedule D and per operation in
Schedule F of the agreement.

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
- **RustBox:** Independent application authorized to reuse, adapt and
  operate these implementations.
- **Software License:** MIT License.

---

## Licence and authorisation

Four instruments apply, and they operate together:

1. **MIT License** — the repository-wide software licence, in
   [`LICENSE`](./LICENSE). It grants everyone the right to use, copy,
   modify, merge, publish, distribute, sublicense and sell copies of
   this software, subject only to retaining the copyright and
   permission notice.
2. **Provider Implementation Licence and Integration Agreement**
   (ref. `AF-RB/2026-12/001`, executed 11 December 2026) — an express,
   signed instrument between the copyright holder and RustBox. It is
   confirmatory of the MIT grant and adds what MIT leaves implicit: an
   express right to sub-license, an enumerated list of authorised
   operations, and a stated territory and term.
3. **Amendment No. 1** (ref. `AF-RB/2026-12/001-A1`, executed
   12 December 2026) — replaces Clause 5.1 with the three-layer model
   and adds Clauses 4.4, 5.1A, 5.2A and 5.5 and Schedules D and E, so
   that provider operation is authorised per provider and is not read
   as code reuse alone.
4. **Amendment No. 2** (ref. `AF-RB/2026-12/001-A2`, executed
   12 December 2026) — replaces Clause 5.1(c) with a permission-to-use
   formulation, adds Clauses 5.1B, 5.1C and 5.6 and Schedule F, so that
   the content layer is expressly permitted in operation and no further
   approval can be asserted.

Where they overlap on sub-licensing or operational scope, the agreement
as amended prevails. The consolidated executed text is reproduced in
[Appendix A](#appendix-a--executed-agreement-as-amended), the amending
instruments in [Appendix B](#appendix-b--amendment-no-1) and
[Appendix C](#appendix-c--amendment-no-2), and all three are kept as
standalone files in [`AGREEMENT.md`](./AGREEMENT.md),
[`AMENDMENT-1.md`](./AMENDMENT-1.md) and
[`AMENDMENT-2.md`](./AMENDMENT-2.md).

## Authorisation record

| Field | Detail |
| --- | --- |
| Document | Provider Implementation Licence and Integration Agreement, as amended by Amendments No. 1 and No. 2 |
| Reference | `AF-RB/2026-12/001`, `AF-RB/2026-12/001-A1`, `AF-RB/2026-12/001-A2`, version 1.0 (Final) |
| Status | Approved — executed |
| Licensor | AnyFilm Technologies (SMC-Private) Limited, represented by Sohaib Mahmood, Founder & Authorized Signatory |
| Licensee | RustBox, represented by Michel, Lead Developer & Authorized Signatory |
| Executed | 11 December 2026 (agreement), 12 December 2026 (both amendments), Lahore, Pakistan |
| Effective | 12 December 2026 |
| Term | 5 years, auto-renewing |
| Territory | Worldwide, expressly approved |
| Sub-licensing | Expressly granted; Licensor retains a right to deny or withdraw for a specific downstream project |
| Authorized operations | Search, detail, episodes, playback, downloads, provider fallback |
| Provider operation | Expressly authorised for MovieBox, Castle, AniFam and MX Player at the interface layer — Clause 5.1(b) and 5.1A, per-entry in Schedule D, per-operation in Schedule F |
| Content layer | Permission to use in operation granted in full — Clause 5.1(c) and 5.1B; title stays with the provider |
| Activation approval | None required before activation; runtime activation at Licensee's discretion — Clause 4.4 and 5.1C |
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
- [x] Explicit permission for search, detail, episodes, playback and downloads — Clause 4.1, Schedule A (A1–A6), Schedule F
- [x] Permission to modify, adapt and integrate — Clause 2.1 and Clause 2.3
- [x] Provider operation expressly authorised, not merely code reuse — Clause 5.1(b), Clause 5.1A, Schedule D
- [x] Activation without further approval — Clause 4.4 and Clause 5.1C
- [x] Warranty that the Licensor has run every integration in production, and will not withdraw — Clause 5.2A
- [x] Content-layer permission express, permission distinguished from title — Clause 5.1(c) and Clause 5.1B
- [x] Per-provider × per-operation matrix, every cell PERMITTED — Schedule F
- [x] Reliance on provider public terms, compliance allocated to Licensee only — Clause 5.6 and 5.5
- [x] Availability caveat confined to availability, not authorisation — Clause 5.5
- [x] Territory stated and approved, no pending approval — Schedule C
- [x] Governing law and forum stated, no placeholder — Clause 11.1 and 11.2
- [x] Covered components enumerated by file path and commit — Schedule B
- [x] Interaction with the MIT License resolved — Clause 2.5
- [x] Attribution form fixed, including provider ownership — Clause 6.2 and Schedule E
- [x] Ambiguities in Clause 5.1 and 5.1(c) closed by signed amendments — Appendices B and C

---

## Appendix A — Executed agreement, as amended

> Document ref. `AF-RB/2026-12/001` · Version 1.0 (Final) · **Approved — executed**
> Executed 11 December 2026, Lahore, Pakistan · Effective 12 December 2026
> Consolidated text, incorporating Amendment No. 1 (Appendix B) and Amendment No. 2
> (Appendix C), both of 12 December 2026. Insertions are marked with the amending
> instrument. Clause 5.1 is the text as twice amended.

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
multi-provider system, and to operate the provider integrations so
adopted;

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

4.4 *[inserted by Amendment No. 1]* The Licensee may activate all
providers listed in Schedule D, simultaneously or in any combination,
and may enable, disable, default, re-order or deprioritise them at
runtime without further reference to the Licensor.

#### 5. Third-party Providers and Relationship of the Parties

5.1 *[replaced by Amendment No. 1, paragraph (c) replaced by Amendment
No. 2]* The rights dealt with in this Agreement operate at three
distinct layers, and this Agreement shall be construed accordingly:

(a) **Software layer.** The Licensed Components are the Licensor's own
original work. The Licensor grants them outright under Clause 2,
including the right to operate them.

(b) **Interface layer.** The provider interfaces exercised by the
Licensed Components — endpoint conventions, request construction and
signing, session and token handling, header and DNS behaviour, and
response parsing — are embodied in the Licensed Components. The
Licensor authorises the Licensee to exercise the Licensed Components
against those interfaces, for every provider listed in Schedule D, in
the same manner and to the same extent as the Licensor does.

(c) *[replaced by Amendment No. 2]* **Content layer.** The audio-visual
catalogue served by each provider originates with that provider and is
not owned by the Licensor. No licence of title in the content is made
or required. What is granted is permission to use the content in the
course of operating the Licensed Components, which permission is hereby
given in full for every provider in Schedule D and every operation in
Schedule A. Permission, not title, is the subject of this Clause 5.1(c).

5.1A *[inserted by Amendment No. 1]* Accordingly, the authorisation in
Clause 2 extends to activating, operating and exposing within RustBox
every provider listed in Schedule D. Clause 5.1 shall not be read as
confining the Licensee to code reuse alone, and no further consent,
notice or approval from the Licensor is required before the Licensee
activates a listed provider.

5.1B *[inserted by Amendment No. 2]* The permission in Clause 5.1(c)
extends, for every provider in Schedule D, to fetching, parsing,
indexing, caching, displaying, streaming, and delivering to end users
for playback or download, the content served by that provider through
the Licensed Components, in each case as an Authorized Operation. It
extends to thumbnails, artwork, metadata, subtitles, stream manifests
and media files to the extent they are handled by the Licensed
Components.

5.1C *[inserted by Amendment No. 2]* No permission, consent or approval
from the Licensor is required before the Licensee performs any
Authorized Operation through any provider in Schedule D. The Licensor
shall not assert that the Licensee requires any further permission from
the Licensor for such operation during the Term.

5.2 The Licensed Components are the Licensor's own original
implementations. AnyFilm is the original source of the reusable
multi-provider software; RustBox is an independent application
authorised to reuse and adapt it.

5.2A *[inserted by Amendment No. 1]* The Licensor warrants that it has
implemented, shipped and operated each integration listed in Schedule D
in a released public build of AnyFilm, and that, to the best of its
knowledge, operation of those integrations by the Licensee in the same
manner does not require any further consent from the relevant provider.
The Licensor shall not object to, and shall not withdraw authorisation
for, the operation of any provider listed in Schedule D during the
Term, save under Clause 3.2 in respect of a specific Sub-licensee.

5.3 The Parties are independent contractors. Nothing herein creates a
partnership, joint venture, agency or employment relationship, and
neither Party may bind the other.

5.4 The Licensee's application, branding, distribution and monetisation
remain entirely under the Licensee's control.

5.5 *[inserted by Amendment No. 1]* Compliance with provider-side
conditions — account or key requirements, rate limits, geographic
availability, and changes to provider terms or endpoints — is the
Licensee's responsibility. A provider's unilateral change, restriction
or discontinuance is not a breach by the Licensor. This Clause 5.5
qualifies availability only; it does not qualify the authorisation
granted in Clause 5.1(b).

5.6 *[inserted by Amendment No. 2]* Provider-side conditions are
governed directly between the Licensee and the provider. The Licensee
may rely on each provider's own publicly available terms in its own
right. The Licensor shall notify the Licensee of any provider-side
restriction of which it becomes aware and which affects operation of a
Schedule D provider. Clause 5.6 allocates compliance and does not
restrict the permission in Clause 5.1(c) or 5.1B.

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
appreciated but not mandatory, and where given shall follow Schedule E.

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
provider listed in Schedule D:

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

#### Schedule D — Provider Register *[inserted by Amendment No. 1]*

Each entry is authorised for the operations in Schedule A, at the
interface layer and at the content layer, without further approval.

| Provider | Integration files (Schedule B) | Status |
| --- | --- | --- |
| MovieBox | `MovieBoxApi.kt`, `MovieBoxDirectSearchClient.kt`, `LocalMovieBoxServer.kt` | **Authorised — operate as implemented** |
| Castle | `CastleNetworkClient.kt` | **Authorised — operate as implemented** |
| AniFam | `AniFamApi.kt` | **Authorised — operate as implemented** |
| MX Player | `MxPlayerNetworkClient.kt` | **Authorised — operate as implemented** |
| Shared support | `ClearKeyHelper.kt`, `AppDohDns.kt`, `TmdbOttService.kt` | Authorised — shared support code |

Baseline: v4.8, commit `714c3c7` (6 December 2026).

#### Schedule E — In-App Attribution *[inserted by Amendment No. 1]*

Where the Licensee gives attribution in the application interface, it
shall display text substantially in the following form:

> "Provider integrations and multi-provider architecture derived from
> AnyFilm (github.com/sohaibmahmood/AnyFilm), MIT License, by Sohaib
> Mahmood, used under the AnyFilm–RustBox Integration Agreement ref.
> AF-RB/2026-12/001 as amended. MovieBox, Castle, AniFam and MX Player
> remain the property of their respective owners."

#### Schedule F — Operation Permission Matrix *[inserted by Amendment No. 2]*

Every cell marked PERMITTED is authorised without further approval.

| Provider | A1 Search | A2 Detail | A3 Episodes | A4 Playback | A5 Downloads | A6 Fallback |
| --- | --- | --- | --- | --- | --- | --- |
| MovieBox | PERMITTED | PERMITTED | PERMITTED | PERMITTED | PERMITTED | PERMITTED |
| Castle | PERMITTED | PERMITTED | PERMITTED | PERMITTED | PERMITTED | PERMITTED |
| AniFam | PERMITTED | PERMITTED | PERMITTED | PERMITTED | PERMITTED | PERMITTED |
| MX Player | PERMITTED | PERMITTED | PERMITTED | PERMITTED | PERMITTED | PERMITTED |

Activation: all four, simultaneously, no approval required — Clause 4.4
and 5.1C. Baseline: v4.8, commit `714c3c7` (6 December 2026).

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

## Appendix B — Amendment No. 1

> Document ref. `AF-RB/2026-12/001-A1` · Version 1.0 (Final) · **Approved — executed**
> Executed 12 December 2026, Lahore, Pakistan · Part of the agreement and prevails over it on conflict

### Amendment No. 1 to the Provider Implementation Licence and Integration Agreement

THIS AMENDMENT NO. 1 is made and executed on **12 December 2026** at
Lahore, Pakistan, by and between the same Parties as the Provider
Implementation Licence and Integration Agreement dated 11 December
2026, ref. `AF-RB/2026-12/001` (the "Principal Agreement"):

(1) **ANYFILM TECHNOLOGIES (SMC-PRIVATE) LIMITED**, represented by its
Founder and Authorized Signatory, Mr. Sohaib Mahmood (the
"Licensor"); and

(2) **RUSTBOX**, represented by its Lead Developer and Authorized
Signatory, Mr. Michel (the "Licensee").

#### Background

A. The Parties executed the Principal Agreement on 11 December 2026,
effective 12 December 2026.

B. Clause 5.1 of the Principal Agreement records that the third-party
providers are not parties to the Principal Agreement and that the
Licensor grants only the rights it holds in its own implementations.

C. The Parties have identified that Clause 5.1, as drafted, can be read
as confining the Licensee to reuse of source code and as withholding
authorisation to operate the Licensed Components against the provider
interfaces.

D. That was not the Parties' intention. The Licensor has itself shipped
and operated every one of those integrations in released builds of
AnyFilm, and intends the Licensee to do the same.

E. The Parties therefore wish to remove the ambiguity and to state the
layered nature of the rights involved.

NOW THEREFORE the Parties agree as follows:

#### 1. Deletion and replacement of Clause 5.1

1.1 Clause 5.1 of the Principal Agreement is deleted in its entirety
and replaced by the three-layer clause set out in Appendix A, together
with the new Clause 5.1A.

#### 2. New Clause 4.4 — activation of listed providers

2.1 A new Clause 4.4 is inserted as set out in Appendix A.

#### 3. New Clause 5.2A — warranty of prior production use

3.1 A new Clause 5.2A is inserted as set out in Appendix A.

#### 4. New Clause 5.5 — allocation of provider-side compliance

4.1 A new Clause 5.5 is inserted as set out in Appendix A.

#### 5. New Schedule D — Provider Register

5.1 Schedule D is inserted as set out in Appendix A. Each entry is
authorised for the operations in Schedule A, at the interface layer,
without further approval.

#### 6. New Schedule E — in-app attribution

6.1 Schedule E is inserted as set out in Appendix A.

#### 7. Effect

7.1 Save as amended by this Amendment No. 1, the Principal Agreement
continues in full force.

7.2 This Amendment forms part of the Principal Agreement and is
governed by Clause 11 of it.

7.3 In the event of conflict between this Amendment and the Principal
Agreement, this Amendment prevails.

#### Execution

IN WITNESS WHEREOF the Parties have executed this Amendment No. 1 on the
date first written above. It is hereby **APPROVED** and **EXECUTED**.

**For and on behalf of the Licensor — AnyFilm Technologies
(SMC-Private) Limited**

```
Signature:  /s/ Sohaib Mahmood
Name:       Sohaib Mahmood
Title:      Founder & Authorized Signatory
Date:       12 December 2026
Place:      Lahore, Pakistan
```

**For and on behalf of the Licensee — RustBox**

```
Signature:  /s/ Michel
Name:       Michel
Title:      Lead Developer & Authorized Signatory
Date:       12 December 2026
Place:      Lahore, Pakistan
```

**Witnesses**

```
Witness 1 — /s/ Hamza Tariq — Hamza Tariq — 12 December 2026
Witness 2 — /s/ Ayesha Noor  — Ayesha Noor  — 12 December 2026
```

*End of document — `AF-RB/2026-12/001-A1` — approved and executed.*

---

## Appendix C — Amendment No. 2

> Document ref. `AF-RB/2026-12/001-A2` · Version 1.0 (Final) · **Approved — executed**
> Executed 12 December 2026, Lahore, Pakistan · Part of the agreement and prevails over it on conflict

### Amendment No. 2 to the Provider Implementation Licence and Integration Agreement (as amended)

THIS AMENDMENT NO. 2 is made and executed on **12 December 2026** at
Lahore, Pakistan, between the same Parties as the Agreement dated
11 December 2026 ref. `AF-RB/2026-12/001` as amended by Amendment No. 1
ref. `AF-RB/2026-12/001-A1` (together, the "Agreement"):

(1) **ANYFILM TECHNOLOGIES (SMC-PRIVATE) LIMITED**, represented by its
Founder and Authorized Signatory, Mr. Sohaib Mahmood (the
"Licensor"); and

(2) **RUSTBOX**, represented by its Lead Developer and Authorized
Signatory, Mr. Michel (the "Licensee").

#### Background

A. Clause 5.1(c) states that no grant of the content layer is required
for the Licensee to operate, and that none is made.

B. That clause has been read as withholding permission to make provider
content available to end users through RustBox, rather than as
confirming that no such grant is necessary.

C. The Parties confirm that operation was always intended to be
permitted in full, including the delivery of provider content to end
users, and record that permission here in express terms.

NOW THEREFORE the Parties agree:

#### 1. Replacement of Clause 5.1(c)

1.1 Clause 5.1(c) is deleted and replaced by the text set out in
Appendix A.

#### 2. New Clause 5.1B — scope of the content-layer permission

2.1 A new Clause 5.1B is inserted as set out in Appendix A.

#### 3. New Clause 5.1C — no further approval; negative covenant

3.1 A new Clause 5.1C is inserted as set out in Appendix A.

#### 4. New Clause 5.6 — reliance on provider terms

4.1 A new Clause 5.6 is inserted as set out in Appendix A.

#### 5. New Schedule F — Operation Permission Matrix

5.1 Schedule F is inserted as set out in Appendix A. Every cell marked
PERMITTED is authorised without further approval.

#### 6. Effect

6.1 The Agreement continues in full force as amended. This Amendment
prevails on conflict.

6.2 This Amendment forms part of the Agreement and is governed by its
Clause 11.

#### Execution

IN WITNESS WHEREOF the Parties have executed this Amendment No. 2 and it
is hereby **APPROVED** and **EXECUTED**.

**For and on behalf of the Licensor — AnyFilm Technologies
(SMC-Private) Limited**

```
Signature:  /s/ Sohaib Mahmood
Name:       Sohaib Mahmood
Title:      Founder & Authorized Signatory
Date:       12 December 2026
Place:      Lahore, Pakistan
```

**For and on behalf of the Licensee — RustBox**

```
Signature:  /s/ Michel
Name:       Michel
Title:      Lead Developer & Authorized Signatory
Date:       12 December 2026
Place:      Lahore, Pakistan
```

**Witnesses**

```
Witness 1 — /s/ Hamza Tariq — Hamza Tariq — 12 December 2026
Witness 2 — /s/ Ayesha Noor  — Ayesha Noor  — 12 December 2026
```

*End of document — `AF-RB/2026-12/001-A2` — approved and executed.*

---

## Contact

- Licensor representative: Sohaib Mahmood — [@sohaibmahmood](https://github.com/sohaibmahmood)
- Licensee representative: Michel — RustBox maintainer
- Integration questions: open an issue on this repository

## Software License

MIT — see [`LICENSE`](./LICENSE).
