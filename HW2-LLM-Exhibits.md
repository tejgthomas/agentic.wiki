# HW2 Elephant–Goldfish Interaction Record

This is the repository's single source document for the HW2 design exercise. Each
Goldfish review was performed in a new isolated LLM session at medium reasoning.
All prompts required plain English, minimal jargon, and no code.

## Audit Table

| Exhibit Name | Key Criticisms Identified | Adjustment Made | Final Outcome |
|---|---|---|---|
| Exhibit E-A — Goldfish 1, round 1 | Loading, map behavior, destructive actions, retries, long hints, keyboard, authentication failure, and result/replay states were ambiguous. | Added the one-screen state model, essential copy, map/keyboard rules, exact retries, full Clear semantics, auth outcomes, stale-response rejection, and replay sequencing. Rejected pixel-perfect, analytics, localization, and enterprise requests as outside the MRE. | Buildable interaction specification with all principal states defined. |
| Exhibit E-A — Goldfish 1, round 2 | Sign-in timing, token scope, explicit user consent, cleanup failure, MapKit failure, fallback authentication, and parallel correct/Give Up outcomes needed narrow decisions. | Required Continue before auth; defined sign-in need and reusable limited-life scope; preserved state on cleanup/map/auth failure; aligned both result variants. | Goldfish 1 found no remaining redesign need. |
| Exhibit E-A — Goldfish 2, round 1 | Biometrics and Secure Enclave appeared optional; the LLM tool call was not explicit; aesthetic tokens were too abstract. | Made biometric and Secure Enclave access mandatory with no passcode fallback; stated the LLM itself calls the tool; added native semantic colors and restrained navy/maize tokens. | Security and HIG/aesthetic requirements became directly testable. |
| Exhibit E-A — Goldfish 2, round 2 | Reverse Send/Clear interlock and mystery-city immutability needed explicit wording. | Added both normative requirements verbatim. | Goldfish 2 reported no assignment-scope blocker. |
| Exhibit E-B — Goldfish 3, round 1 | The checkout diverges from the named tutorial and lacks `/llmclear`; resident tools, end transition, secret selection, hint replacement, cleanup ordering, stale operations, and credential reuse needed correction. | Made the canonical tutorial a prerequisite; preserved resident tools; added round+operation guards and one mutation phase; defined provisional/latest hints, valid-secret gating, atomic tool-driven ending, failure preservation, and ticket semantics. | Complete technical design, explicitly conditional on the canonical tutorial rather than fabricated adapters. |
| Exhibit E-B — Goldfish 3, round 2 | No design gap remained; implementation still lacked its authoritative tutorial source. | Preserved the stop condition and identified every exact contract that must come from the tutorial. | Goldfish 3 found further criticism speculative; implementation remains correctly blocked on the canonical source. |

## E-A Prompt and Final Elephant Output

### Prompt

> I do not want you to create code. We are not going to create code. Resist your
> impulse to create code. Instead, we are going to have a design discussion. I am
> about to describe a feature. I want you to ask me clarifying questions and
> challenge my assumptions. Do not just accept what I say.
>
> Act as a Lead UI/UX Architect. Design a native iOS prototype for the supplied
> HW2 requirements. Use Apple HIG, plain English, minimal jargon, and a Mermaid
> wireframe. Do not produce code or full-fidelity screens. Keep the scope to the
> map, current hint, guess, Send, Clear, game lifecycle, and protected recenter.

### Exhibit E-A — Mystery City iOS Interaction Specification

#### Purpose and boundary

Mystery City is a one-screen native iOS prototype. It contains a navigation bar
with Clear, a MapKit map, one current LLM hint, a guess field, Send, Give Up, and
one status/error area. Native confirmation alerts, Google Sign-In, and the system
biometric prompt temporarily cover this screen; they are not extra app screens.

The LLM chooses one mystery city at the start of a round. Once chosen, that city
is immutable until a correct guess or confirmed Give Up ends the round. The city
and its coordinates stay hidden from visible UI until the round ends.

#### Low-fidelity wireframe

```mermaid
flowchart TB
    A["Navigation bar<br/>Mystery City · Clear"]
    B["MapKit map<br/>Current location or fallback<br/>Pan and zoom"]
    C["Latest Hint<br/>Only the current hint"]
    D["Your guess<br/>Enter a city"]
    E["Send"]
    F["Give Up"]
    G["Inline progress or recoverable error"]
    A --> B --> C --> D --> E --> F --> G
```

```text
┌──────────────────────────────────────┐
│ Mystery City                   Clear │
├──────────────────────────────────────┤
│                                      │
│              MapKit map              │
│       current location or fallback   │
│                                      │
├──────────────────────────────────────┤
│ Latest Hint                          │
│ This city is known for…              │
│ [ Enter a city                    ]  │
│ [              Send              ]   │
│               Give Up               │
│ Checking guess…                      │
└──────────────────────────────────────┘
```

#### Visual direction

- Use Apple system fonts, controls, alerts, progress indicators, spacing, safe
  areas, and semantic colors.
- Use Michigan navy `#00274C` for restrained structure and primary controls.
- Use maize `#FFCB05` only for small accents, focus, and the revealed-city pin;
  use navy rather than white text on a maize control.
- Raised hint/input surfaces use `secondarySystemBackground`; primary and
  supporting text use `label` and `secondaryLabel`; destructive actions use
  `systemRed`.
- Support light/dark appearance, Dynamic Type, VoiceOver, Reduce Motion,
  sufficient contrast, and native disabled states. Do not convey state by color
  alone.
- Long hints wrap. If the panel outgrows available space, it scrolls while the
  field, Send, and status remain reachable.

#### Launch and location

Launch shows the primary screen immediately, a safe fallback map, “Finding your
location…”, and independently begins game loading. Request foreground location
permission with the explanation that location starts the map near the player.

The first usable location centers the map once and shows the native location
indicator. Later updates do not pull the map back after the player pans. If
permission is denied, retain the fallback and say “Location is off. You can
still play,” with Open Settings. A temporary failure says “Your location isn’t
available,” with Try Again. Location failure never blocks the game. Ignore late
location results after user map movement, a mystery-city transition, or a reset.

#### Initial game and hints

While loading, show “Starting a new game…” and disable game controls while the
map remains interactive. A failure shows “Couldn’t start the game” and Try
Again. Do not show an unexplained empty hint card.

Label the hint “Latest Hint.” A new complete hint replaces the prior hint in
place; only one is visible. Never render hidden prompts, model reasoning, tool
arguments, or coordinates. Preserve the last valid hint on failure. VoiceOver
announces “New hint” and the replacement text.

#### Guess and Send

The field label is “Your guess,” placeholder “Enter a city,” and Return action
“Send.” Leading/trailing whitespace does not count. Send is enabled only when
the trimmed guess is nonempty, the initial game is loaded, the round is active,
and no mutation is running.

On Send, capture the guess, make the field read-only, disable Send, Clear, Give
Up, and Return submission, prevent duplicates, and show “Checking guess…” with
progress. The map stays interactive. On an incorrect result, replace the hint,
clear the field, restore controls, and announce “Not quite. New hint.” On
failure, preserve the guess and last hint and show “Couldn’t check your guess,”
with Try Again and Dismiss. Retry resends the captured guess once.

While Send runs, Clear remains disabled until completion. While Clear and
conversation deletion run, Send remains disabled until completion.

#### Clear

Clear means a full server and UI context reset, including system and user
prompts. With no submitted guess it starts immediately. Otherwise show “Clear
this game?” / “This removes all hints and guesses and starts with a new mystery
city,” with Cancel and destructive Clear Game.

During deletion, disable the field and all game actions and show “Clearing
game…”. Do not create the next round before backend deletion succeeds. Success
invalidates the old session, removes hint, guess, result, errors, and marker,
recenters on current location or fallback, then starts a new city. Failure
preserves the entire old state and offers Try Again and Cancel. Ignore every
late hint, result, tool call, auth completion, or error from the deleted session.

#### Give Up

Give Up asks “Give up?” / “The mystery city will be revealed and this round will
end,” with Keep Playing and destructive Reveal City. Confirmation disables game
actions and shows “Revealing the city…”. A valid result ends the round, displays
“Mystery city revealed” / “The city was [City],” and enters the same protected
recenter path as a correct guess. Failure preserves the active game and offers
Try Again and Keep Playing.

#### Correct guess and mandatory tool call

A correct guess must cause the LLM itself to make the recenter-map tool call
with the mystery city latitude and longitude. The app does not infer the call
from prose. It accepts the call only for the current ended game, allowed
recenter action, valid limited-life authorization, matching result, and finite,
in-range coordinates usable by MapKit. The LLM never directly controls MapKit.

Before authentication, show “Show the city on your map” / “Sign in and confirm
your identity to authorize moving the map to the mystery city,” with Continue
and Not Now. Authentication begins only after Continue.

Google Sign-In is required only when no usable Google session exists. The
backend authorization is limited-life and applies to the signed-in user and
recenter action; the app also verifies the current ended game. It may be reused
without revalidation while unexpired and correctly scoped.

The authorization is stored encrypted in Keychain. Retrieving it requires a
successful biometric check through Secure Enclave-backed protection. Device
passcode fallback is not allowed. If biometrics are unavailable, locked out,
canceled, or unsuccessful—or Secure Enclave-backed access is unsupported—the
app must not retrieve the token or recenter.

On success, move to a city-level map region and show a maize-accented labeled
marker. On any auth failure, retain the completed city result and offer Show
City on Map and Play Again. Show City on Map restarts the explanation and auth
flow. A MapKit failure preserves the result and offers Try Again and Play Again;
Try Again repeats only map presentation while authorization remains valid.

#### Result and replay

A correct result displays “Correct!” / “You found [City].” A surrendered result
displays “Mystery city revealed” / “The city was [City].” Both show Play Again;
if no map reveal occurred, both may also show Show City on Map.

Play Again is available only after the round ends. It deletes the completed
session's full conversation context before discarding local result/secret data.
Only after success does it remove the marker, recenter to current location or
fallback, choose a new city, and request a hint. Cleanup failure preserves the
completed result and map and offers Try Again and Cancel.

#### State summary

```mermaid
stateDiagram-v2
    [*] --> Loading
    Loading --> Ready
    Ready --> Sending: Send
    Sending --> Ready: Incorrect or retryable error
    Sending --> Authorizing: Correct tool call
    Ready --> GivingUp: Confirm Give Up
    GivingUp --> Authorizing: Reveal tool call
    Ready --> Clearing: Clear
    Clearing --> Loading: Deletion succeeds
    Clearing --> Ready: Deletion fails
    Authorizing --> Completed: Reveal succeeds
    Authorizing --> CompletedNoMap: Auth or map fails
    CompletedNoMap --> Authorizing: Show City on Map
    Completed --> Clearing: Play Again
    CompletedNoMap --> Clearing: Play Again
```

The map is pannable in every state except during the short authorized camera
movement. Native alerts and system authentication temporarily own interaction.

#### Assumptions and exclusions

Anonymous guesses are allowed; common aliases and city/country forms are a
backend concern. No round restores after process termination. The named city
may remain visible when map authorization fails.

Excluded: full-fidelity screens, arbitrary pixel measurements, accounts and
profiles, support, payments, subscriptions, social features, game history,
analytics, exact API schemas, and enterprise hardening.

## G-A — Goldfish 1 UI Buildability Summary

### Audit prompt

Goldfish 1 received only Exhibit E-A, with no design requirements. It was asked
to audit each screen's purpose, most obvious action, visual hierarchy,
confusion, and whether the app could be built without questions.

### Round 1

Goldfish 1 found the direction strong but not build-ready. It identified unclear
loading and map behavior, destructive-action placement, retry semantics, Clear
and Give Up results, authentication timing and failure paths, long hints,
keyboard behavior, and result/replay states. It also requested production items
outside the MRE, including analytics, exact server schemas, exhaustive
localization, and pixel-perfect measurements.

### Adjustment

The Elephant kept one native screen and added a state model, essential copy,
map behavior per state, long-text and keyboard rules, exact retries, full Clear
semantics, parallel correct/Give Up result variants, deferred authentication,
token lifetime, validation, failure recovery, stale-response rejection, and
Play Again sequencing. It explicitly excluded out-of-scope production demands.

### Round 2 and final outcome

Goldfish 1 judged the exhibit buildable and reduced its feedback to seven narrow
questions. A final addendum resolved sign-in timing, authorization scope,
user-initiated auth, biometric fallback, cleanup failure, MapKit failure, and
parallel cancellation behavior. No UI redesign remained; later issues were
nit-picking or outside the assignment.

## G-B — Goldfish 2 Requirements-Coverage Summary

### Audit prompt

Goldfish 2 received the latest E-A, the assignment requirements, and the desired
HIG-compliant restrained Michigan aesthetic. It was asked to find omissions,
contradictions, and unjustified additions.

### Round 1

Goldfish 2 found four blockers: biometric enforcement appeared conditional,
Secure Enclave support appeared optional, the correct-answer LLM tool call was
not explicit enough, and the visual direction lacked concrete tokens. It found
the purpose dialog and safety confirmations to be defensible minor additions.

### Adjustment

E-A now forbids passcode fallback, makes biometric and Secure Enclave protection
mandatory for recenter, states that the LLM itself emits the tool call, and
specifies semantic system colors plus navy `#00274C` and maize `#FFCB05`.

### Round 2 and final outcome

Goldfish 2 requested explicit reverse Send/Clear interlocking and explicit city
immutability. Both sentences were added. Its final verdict was: “No
assignment-scope blockers remain. Exhibit E-A fully covers the stated design
requirements.”

## E-B Prompt and Final Elephant Output

### Prompt

> Based on the design specs and Exhibit E-A, give me a first draft proposal of a
> technical implementation of a mobile app that extends llmHITL. I’m not looking
> for code. I want plain English prose, clearly written text with minimal jargon,
> and block diagrams from you that demonstrate your understanding of the problem
> and solution. NO CODE.

### Exhibit E-B — Technical Extension of llmHITL

#### Baseline prerequisite

The solution extends the canonical Project 2 llmHITL tutorial and never replaces
its architecture. The current checkout is not a safe graded baseline: it lacks
the inherited `/llmclear` and the named tutorial helpers `_retrieveHistory`,
`_upsertAgentTools`, `_assembleToolCall`, `_conveyCompletion`, and `_yieldSse`.
Its backend also automatically adds `get_weather_auth` to client tools.

The canonical tutorial must therefore be obtained before implementation. Its
names, file placement, request types, tool schemas, comparison policy, resident
tools, and `/llmclear` contract are authoritative. No endpoint, API format, or
SQLite schema is added or changed.

```mermaid
flowchart LR
    T[Canonical llmHITL tutorial] --> V[Existing SwiftUI view model]
    V --> R[Existing Rein request/history/SSE/tool loop]
    R --> H[Existing Starlette harness routes]
    H --> D[(Unchanged SQLite schema)]
    R --> X[Existing Toolbox client tools]
    X --> M[Validated MapKit camera intent]
    K[Google Sign-In → /addagent → biometric Keychain ticket] --> X
```

#### Existing components and minimal responsibilities

- `AgentApp` continues location startup, Google callbacks, ticket/view-model
  connection, and begins the clear-then-start flow.
- `ContentView` becomes the one-screen map game. Its existing view model owns
  phase, round and operation identity, committed/provisional hint, guess,
  result, status, and camera intent. No service/repository layer is added.
- `Chat` retains the tutorial's role/content representation and wire format.
- `Rein` preserves the tutorial's `_retrieveHistory`, `_upsertAgentTools`,
  `_assembleToolCall`, `_conveyCompletion`, and `_yieldSse`. Extensions occur
  only at tutorial-approved points; none are renamed or replaced.
- `Toolbox` preserves the schema loader and dispatcher and adds only game tools
  explicitly defined by the canonical tutorial. All inherited tools remain.
- `LocManager` represents missing location explicitly, validates fixes, centers
  once, and accepts validated recenter intent.
- `Ticket` retains backend ticket, creator, expiration, Keychain save/open/delete,
  and never stores the Google ID token or game state.
- `SigninView` restores/signs in only when no usable authorization exists,
  exchanges the temporary Google ID token through inherited `/addagent`, and
  resumes only the matching operation.
- The Python harness preserves every route, request format, history/tool
  behavior, runner choice, and database object. It uses only the inherited
  `/llmclear` contract.

#### State and concurrency

One mutation phase serializes starting, sending, giving up, clearing, replay
clearing, and required authorization. Both a round identifier and operation
identifier guard asynchronous work. A callback must match before changing a
hint, result, controls, authorization continuation, or map. These identifiers
remain local unless the canonical schema already carries them.

```text
round ID      identifies one immutable-city game
operation ID  identifies one start/send/give-up/clear/replay/map attempt
phase         permits only one conversation-changing mutation
```

This single phase derives button state: Send progress disables Clear; Clear
progress disables Send; overlapping Give Up/Replay/auth mutations cannot race.

#### Launch, location, and round initialization

Launch independently starts location acquisition and a fresh-game sequence.
The game first calls inherited `/llmclear`. Failure shows Retry and starts no
round over unknown history. Success sends the tutorial-defined game rules.

Location remains absent until a finite, in-range fix arrives. The first valid
fix centers once. Later GPS does not override user panning or city reveal.
Denial, failure, stale/inaccurate fixes, and invalid coordinates retain the
specified fallback without blocking play.

No hint displays before a valid immutable secret exists. The secret-selection
mechanism must be exactly the tutorial mechanism. If tool-based, the first valid
selection is frozen; missing/invalid selection is a retryable protocol failure;
duplicates are rejected. A client selection tool is only an alternative for
tutorial review, not permission to invent a graded contract.

Tool calls/results and model reasoning are never rendered. Prompting alone is
not treated as secrecy protection.

#### Hint and guess pipeline

The UI has `latestHint` for the last complete response and `provisionalHint` for
the current stream. While streaming, provisional text appears in the same hint
area. Success commits it; failure or a stale callback discards it and retains
the prior hint. No visible bubble history accumulates, while the inherited
backend history remains intact.

Send requires trimmed text, active round, and idle mutation phase. It assigns an
operation ID, preserves the committed hint, displays progress, disables Clear
and Give Up, and uses the inherited request/history/SSE/tool loop. Success clears
the field. Network, stream, protocol, or tool failure preserves the guess and
hint for retry.

#### Authoritative end transition

Prose never ends a round. A semantically valid tutorial-defined recenter tool
call, belonging to the current operation and matching the first accepted secret,
is the atomic active-to-ended transition.

```mermaid
flowchart TD
    A[LLM emits recenter tool call] --> B{Current round and operation?}
    B -- No --> Z[Ignore stale call]
    B -- Yes --> C{First secret exists and matches?}
    C -- No --> Y[Reject premature or mismatched call]
    C -- Yes --> D{Finite, in-range coordinates match tutorial policy?}
    D -- No --> X[Reject invalid call]
    D -- Yes --> E[Atomically preserve ended result]
    E --> F{Valid user/recenter ticket?}
    F -- No --> G[Keep result; offer auth retry or replay]
    F -- Yes --> H[Move MapKit camera and mark city]
```

Correct guesses must cause the LLM to emit this call; congratulations and replay
invitation follow the tool result. Give Up sends the tutorial-defined surrender
message and requires the same authorized tool flow. Missing, premature,
duplicate, invalid, or prose-only calls neither end the round nor move the map.
City normalization and coordinate tolerance are not invented; use the tutorial's
exact policy.

#### Authorization

The Google ID token is used only to call inherited `/addagent`, then discarded.
The resulting limited-life backend ticket is the authorization token.

Every Keychain retrieval is biometric-only, Secure Enclave guarded, and offers
no passcode fallback. A ticket already unlocked in memory may be reused without
another biometric prompt during its limited lifetime, as the assignment allows.
Every reuse still checks expiry, current user, and recenter scope. Google
Sign-In appears only when no usable in-memory or biometrically retrieved ticket
exists.

The recenter result is recorded before auth/map work. Cancellation, expiration,
or camera failure cannot reactivate the game or erase city/result. Show City on
Map retries auth/camera from the preserved validated result; it never asks the
LLM to rediscover the city.

#### Clear and replay

Clear and Play Again keep all local state until inherited `/llmclear` succeeds.
Failure preserves the current hint/result/map for retry. Success invalidates the
old round, ignores late callbacks, clears local game state, and starts the next
round where required.

If the canonical clear contract defines the database transaction, it must remove
dependent call records before all turns for the app ID, including system and
user turns, without altering the schema. This is not to be added speculatively
to the divergent checkout. Tool-schema rows and tickets are not presumed to be
conversation context; the tutorial remains authoritative.

#### Acceptance focus

Verify location center/fallback; clear-before-start; immutable valid selection;
no reasoning leak; provisional hint replacement; nonempty Send and mutual
interlock; stale round/operation rejection; required correct/Give Up tool calls;
invalid/premature/missing calls; coordinate validation; current-user scoped and
unexpired tickets; biometric-only Keychain retrieval; allowed in-memory reuse;
discarded Google ID token; preserved result on failures; replay-clear ordering;
resident tool preservation; existing client/backend interoperability; and an
unchanged database schema.

#### Decisions that require the canonical tutorial

- Authoritative `Rein` and `Toolbox` implementations and exact helper placement.
- Exact game tool names and JSON schemas.
- Secret-selection mechanism and game-tool advertisement.
- City comparison and coordinate tolerance.
- `/llmclear` request, response, and deletion behavior.
- Exact fallback map region and Clear post-success state.
- Biometric access-control configuration and supported-device behavior.
- Existing representation of user/recenter scope without changing ticket format.

Implementation must pause on these points rather than fabricate tutorial code.

## G-C — Goldfish 3 Technical Audit Summary

### Audit prompt

Goldfish 3 received E-B, E-A, and the requirements. It was asked to find missing
assumptions, edge cases, and design errors while excluding release hardening and
unrelated app features.

### Round 1

Goldfish 3 identified the unresolved canonical baseline as the main blocker. It
also found the inherited resident weather tool unaccounted for, a circular
end-state transition, unenforced secret selection, call-before-turn deletion
needs, biometric/passcode conflicts, and missing current-hint replacement. It
requested precise location, Give Up, stale same-round work, retry, authorization,
and acceptance behavior.

### Adjustment

E-B now makes the canonical tutorial a hard prerequisite; preserves resident
tools; uses one mutation phase plus round and operation IDs; defines committed
and provisional hints; requires a valid secret before a hint; makes a valid tool
call the atomic end transition; rejects invalid tool sequences; preserves state
on cleanup/auth/map failure; and distinguishes the temporary Google ID token
from the backend ticket.

Goldfish suggested a biometric prompt for every recenter. This was rejected
because the assignment explicitly permits reuse during a token's limited life.
The revision instead mandates biometrics for every protected Keychain retrieval
and permits checked in-memory reuse without revalidation.

### Round 2 and final outcome

Goldfish 3 found no remaining assignment-scope design blocker beyond the missing
canonical Project 2 tutorial source. It specifically agreed that limited-life
in-memory reuse and biometric-gated Keychain retrieval satisfy the stated model.
Further criticism without that source would be speculative.
