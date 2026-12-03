# ADR-0016: System contract adoption

**Status:** Implemented — local verification complete; coordinated publication and operator review pending
**Date:** 2026-12-02

## Decision

Adopt Core ADR-0081 through public SDK contracts, retaining this system's rules,
source identities, UI and lifecycle ownership. The manifest declares kind system,
explicit native prerequisites and provider-linked packs where consumed. Native
minimum versions have no artificial upper ceiling; admission is not parity proof.

The native system remains Shadowdark >=4.0.0. Existing system packs are essential;
community monsters are supplemental, selected by default to preserve existing behavior,
and can be deselected in Admin. Missing or disabled community content never blocks
base support. Native permissions and the module's source filters still apply.
Community tokens remain optional artwork only; no token pack is invented.
The community category checks Actor name/type/system structure without claiming
native 4.1 mechanics parity. No native status interpretation is added here.
The parked ADR-0015 mechanics proposal is untouched and remains unimplemented.

## Compatibility and publication

Core minimum **0.22.3 → 0.24.0**; module API minimum **1.7.0 → 1.8.0**;
UI API minimum **3.6.0 → 3.6.0**; roll API remains 1.0.0.
Core's SDK baseline changes 3.8→3.9; this module does not own an SDK version.
The application/system release version is unchanged. Supporting
[Core 0.24.0](https://github.com/sheetdelver/sheetdelver/releases/tag/v0.24.0)
was published on December 3, 2026; CI's pinned tag now exists. The earlier candidate
verification below remains historical evidence, distinct from validation against
the published toolchain. Module publication and unrelated rules work remain separate.
Older hosts must reject the new required module contract, not ignore prerequisites.
Publication, pushes, tags and stable release numbers require separate approval.

## Verification

All maintained Core module checks pass against an isolated candidate workspace
whose package metadata is 0.24.0, using this branch's actual SDK and tooling.
This includes manifest, import boundaries, typing, styling and entry bundling.
Actual archives also build successfully from isolated source copies, including
Shadowdark migration compilation. These are local candidate artifacts with
unchanged release versions, not publishable replacement releases.
Compatibility checks accept that candidate and reject the real 0.23.0 host as
intended. The actual Core package metadata and user configuration are unchanged.

Affected presentation, system-index (16 groups), community-artwork (8 groups)
and migration-hook (21 tests) checks pass. Native mechanics and migration content
are unchanged. The separate adoption worktree preserves the original checkout's
uncommitted ADR-0015 planning. No new sheet screenshots are needed.

Updated manifest, compatibility assertions, CI/release pins, AGENTS, README,
architecture, changelog and owning audit index where present. CLAUDE delegates
to AGENTS. Local Markdown links and whitespace checks pass. Core public SDK/API,
UI, manifest and authoring guides already describe these contracts; this adoption
does not introduce further host exports. No remote CI, installed archive or live
Admin acceptance is claimed. Publication remains a separate authorized step.


## Operator review corrections — December 3

Treasure & Items was visible to Assistant GMs but rejected them because its
server guard used Core’s deliberately strict `isGM` projection. The tool now
admits verified native roles 3 and 4. Lower/missing roles remain denied even
with a contradictory GM flag. Caller-bound pack reads, recipient ownership,
write authority and per-user operation receipts remain unchanged. This does
not relax the full-GM service-account requirement or change SDK semantics.

Community Content uses a different default monster image. The exact community
placeholder now qualifies for optional artwork only with an origin in its own
monster pack. The installed Community Tokens 1.3 mapping contains 244 core and
250 community monster IDs. No name matching, arbitrary default substitution,
new transport or document mutation is introduced.

Both defects were reproduced by maintained source tests before correction.
Treasure tests cover Assistant catalog/preview/delivery and rejection of lower
roles; the artwork suite covers list/card projection, custom-image retention,
pack restrictions and existing context/access retirement. Native core-artwork
resolution and Aboleth’s module card were independently confirmed by the user;
the user then confirmed core portraits after Refresh sources and supplied a
rendered community-monster screenshot with artwork. The cause of the original
core-list fallback was not established; it is not attributed to the distinct
community placeholder defect. Temporary local tracing was removed. Public architecture and changelog updated; no
contract, compatibility-floor or version change.

## December 3 — released-host reconciliation

Core v0.24.0 is published. Against that exact tagged source, isolated module
contract checks (including typing and entry bundles), presentation, system-index, community artwork, migration hooks and Treasure regressions,
and distributable archive packaging pass. Module release versions remain unchanged;
these verification archives are not published releases. Earlier full-suite and
operator evidence retains its recorded scope. This checkpoint does not repeat
all browser/native checks or claim new gameplay coverage.

Current architecture and agent guidance now agree with the manifest/workflow
requirements instead of describing the former host floor. Historical evidence
remains dated. No configuration, native document or running service was changed.

### PR20 explicit typing correction

Node22 CI caught unknown JSON response types in the new Assistant treasure test.
The ordinary module contract check and executable source test had passed; the
separate explicit test/UI/migration typing gate had not been rerun at that
checkpoint. The fixture now asserts the response object shapes before accessing
review/state fields, retaining its authorization and write-count assertions. The
exact explicit typing command and treasure regression pass locally. Product code
and permissions are unchanged; remote CI must pass before merge.

### PR20 browser fixture correction

The mounted treasure workflow still supplied only `isGM`, unlike the verified
native-role request contract. CI correctly denied that incomplete fixture. Both
its session and access context now include native GM role 4; product authorization
remains unchanged. The same harness now uses Core0.24’s editor Cancel action
instead of the removed Close action. The isolated mounted workflow passes at 390, 1000 and 1440 pixels against
published Core0.24; remote CI remains the merge gate.
