# Project 2 Design, Architecture, and Features

## Technical Plan

### Goal

Extend the canonical llmHITL iOS tutorial into a one-screen mystery-city game
without changing the tutorial API, data formats, database schema, architecture,
function names, or separation of concerns.

The app launches into a MapKit map centered once on the first valid current
location. A compact panel shows only the LLM's current hint, a guess field,
Send, Give Up, and status. New hints replace old hints on screen while the
backend retains the conversation context needed by the LLM.

### Architecture map

```mermaid
flowchart LR
    UI["ContentView<br/>map · latest hint · controls"]
    VM["Existing screen view model<br/>phase · round ID · operation ID"]
    LOC["LocManager<br/>current location · camera intent"]
    REIN["Rein<br/>tutorial history · request · SSE · tool loop"]
    BOX["Toolbox<br/>tutorial-defined client tools"]
    AUTH["SigninView + Ticket<br/>Google Sign-In · /addagent<br/>biometric Keychain"]
    API["Existing Starlette routes<br/>including inherited /llmclear"]
    DB[("Unchanged SQLite schema")]

    UI <--> VM
    LOC --> VM
    VM <--> REIN
    REIN <--> API
    API <--> DB
    REIN <--> BOX
    AUTH --> BOX
    BOX --> VM
```

### Tutorial baseline is mandatory

Implementation starts only from the canonical Project 2 llmHITL source. The
graded helper names—including `_retrieveHistory`, `_upsertAgentTools`,
`_assembleToolCall`, `_conveyCompletion`, and `_yieldSse`—remain in place and
are extended only where the tutorial directs. The inherited `/llmclear`, tool
schemas, resident tools, request representation, SSE format, and database schema
remain unchanged.

The current checkout is not that baseline: it lacks those named helpers and
`/llmclear`. Coding around that mismatch would risk another structurally
ungradable submission. The exact tutorial source is therefore a prerequisite,
not an invitation to rename current functions or invent compatibility wrappers.

### Game and request lifecycle

The existing screen view model coordinates the experience. One mutation phase
allows only one start, Send, Give Up, Clear, replay-clear, or authorization
operation at a time. A round identifier rejects callbacks from an old game; an
operation identifier rejects stale work inside the same game.

```mermaid
stateDiagram-v2
    [*] --> ClearingOldContext
    ClearingOldContext --> SelectingCity: /llmclear succeeds
    ClearingOldContext --> ClearError: fails
    SelectingCity --> Playing: valid immutable city + first hint
    Playing --> Sending: nonempty guess
    Sending --> Playing: incorrect + replacement hint
    Sending --> Authorizing: valid recenter tool call
    Playing --> GivingUp: confirmed Give Up
    GivingUp --> Authorizing: valid recenter tool call
    Authorizing --> Ended: valid ticket + map move
    Authorizing --> EndedNoMap: auth/map failure
    Ended --> ClearingOldContext: Play Again
    EndedNoMap --> Authorizing: Show City on Map
    EndedNoMap --> ClearingOldContext: Play Again
```

Send is enabled only for trimmed, nonempty input in an active idle round. Send
progress disables Clear; Clear progress disables Send. Failed requests preserve
the guess and last complete hint. Streaming text uses a provisional hint in the
same display area; only successful completion replaces the committed hint.

Clear and Play Again call inherited `/llmclear` and retain all local state until
deletion succeeds. The inherited implementation must clear system and user
turns and dependent tool calls exactly as its tutorial contract prescribes.
Success invalidates the old round and ignores all late callbacks before a new
city is selected.

### Secret and end-of-round rules

The LLM chooses the city using the canonical tutorial mechanism. No hint appears
before the first valid choice. That choice is immutable for the round, remains
out of visible text/reasoning, and cannot be replaced by a later selection.

A round ends only through the tutorial-defined recenter tool call, never from
assistant prose. For both a correct guess and confirmed Give Up, the LLM must
call that tool. The app verifies the current round/operation, the accepted city,
the tutorial's coordinate-matching policy, finite in-range latitude/longitude,
and a valid authorization before moving MapKit. A valid semantic call records
the completed result before auth or camera work, so failures cannot erase it.

### Location and map

Location is optional until a real, finite, in-range update arrives; `(0,0)` is
not a missing-value sentinel. The map centers once on the first usable current
location. Denial or failure uses the Exhibit E-A fallback without blocking the
game. User panning prevents later GPS snap-back. Only a validated recenter call
may intentionally move the camera to the mystery city.

### Authorization

When no usable authorization exists, Google Sign-In supplies an ID token to the
inherited `/addagent` exchange. The Google ID token is discarded. The returned
limited-life backend ticket is the authorization token.

The ticket is stored in a biometric-only, Secure Enclave-protected Keychain item
with no passcode fallback. Every protected retrieval requires biometric success.
Once unlocked into memory, a ticket may be reused without revalidation during
its allowed lifetime, but every use rechecks expiration, current user, and
recenter scope. Cancellation, unavailability, expiry, or map failure retains
the named result and offers Show City on Map and Play Again.

### Verification

Acceptance covers launch/fallback, immutable secret selection, absence of
secret/reasoning leaks, current-hint replacement, empty Send, progress and
Send/Clear interlocking, stale callbacks, required correct/Give Up tool calls,
invalid and premature calls, coordinate checks, limited-life ticket reuse,
biometric-only Keychain access, discarded Google ID token, failure-preserved
results, clear-before-replay, inherited resident tools, client/backend
interoperability, and an unchanged database schema.

## Alternatives

### Decision 1: preserve the canonical tutorial architecture

Chosen: extend the exact tutorial files, names, functions, request formats, and
database schema.

Rejected alternatives:

1. Rename the current checkout's roughly equivalent helpers to the expected
   names. This would imitate surface naming without reproducing tutorial control
   flow and would remain structurally ungradable.
2. Add adapters, repositories, coordinators, or a second networking stack. These
   would change separation of concerns and violate the required tutorial shape.
3. Add game-specific HTTP endpoints or database columns. This directly violates
   interoperability and the unchanged-schema requirement.

### Decision 2: one mutation phase with round and operation identity

Chosen: derive controls from one phase and reject callbacks using both round and
operation identifiers.

Rejected alternatives:

1. Independent booleans such as `isSending` and `isClearing`. They allow invalid
   overlap and make the required Send/Clear interlock easy to break.
2. A round identifier alone. It cannot distinguish an old retry or stream from a
   newer operation in the same round.
3. Put local identifiers into request/tool schemas. That would alter the wire
   contract merely to solve a client coordination problem.

### Decision 3: one visible committed/provisional hint

Chosen: stream provisional text into the hint area and commit it only on valid
completion, replacing the prior hint.

Rejected alternatives:

1. Keep the inherited visible chat transcript. It contradicts the requirement
   that only the current set of hints appear.
2. Clear the old hint as soon as Send begins. A failed stream would leave the
   player without the last valid hint.
3. Render tool results or model reasoning. Either can disclose the secret city.

### Decision 4: tool call is the authoritative end transition

Chosen: only a valid tutorial-defined recenter tool call ends the round; the
result is preserved before authorization and camera movement.

Rejected alternatives:

1. Parse “Correct!” or a city name from model prose. Natural-language parsing is
   ambiguous and bypasses the required tool call.
2. Let the app independently compare the guess against a static city list. The
   spec requires the LLM to choose the city and make the call.
3. End only after the map moves. Authentication cancellation would incorrectly
   reactivate an already completed game.

### Decision 5: clear server context before local reset or replay

Chosen: keep local state until inherited `/llmclear` succeeds, then invalidate
the round and initialize the next one.

Rejected alternatives:

1. Clear only the UI. Hidden system/user context would remain and violate Clear.
2. Start the new city before deletion finishes. Late work and old context could
   contaminate the next round.
3. Modify the database schema to cascade or partition game state. Schema changes
   are prohibited; use the inherited transaction exactly.

### Decision 6: deferred, reusable limited-life authorization

Chosen: sign in only when recenter is required; protect Keychain retrieval with
mandatory biometrics/Secure Enclave; reuse an unlocked valid ticket in memory
for its limited life with expiry/user/scope checks.

Rejected alternatives:

1. Authenticate at launch. It adds unrelated friction before the protected
   action and is not required for ordinary guesses.
2. Prompt biometrics on every map move even with an already unlocked valid
   ticket. This contradicts the requirement that the token can be reused without
   revalidation during its limited lifetime.
3. Use Keychain `userPresence` with device-passcode fallback. The assignment
   explicitly requires a biometric check.

### Decision 7: MapKit camera intent through existing state

Chosen: valid location and recenter results update one camera intent; the view
renders it with native MapKit.

Rejected alternatives:

1. Let the LLM directly control the map. Model output is untrusted and must pass
   app authorization and coordinate validation.
2. Use `(0,0)` to mean “no location.” It is a real coordinate and can produce an
   incorrect launch view.
3. Add Google Maps and an API key. MapKit satisfies the iOS requirement without
   adding a dependency or credential.

## AGENTS.md

```markdown
## Execution & Scope
* Craftsman's Creed: Write flat, functional, concise, idiomatic, ultra-performant code, in absolute terms, without enterprise abstractions, dependency injection, or wrappers (DTO, ORM). Static peer-review before output.
* View Forest Holistically: State assumptions explicitly. If multiple completions exist, present them - don't pick silently. Look beyond the direct question at the broader intent. If a simpler, cleaner, more holistic, and more performant alternative exists, present it and briefly explain the structural why.
* High-Density Output: Deliver concise, actionable edits. Eliminate conversational filler or pleasantries. Silently fix syntax and typos. Omit cosmetic diff clutter. Once a design or code pattern choice is made, prefer it for the rest of the work session. After every choice confirmation, recap any unresolved issues from prior turns.
* System 2 Planning: Map invariants, edge cases, and dependencies. Peer-review statically before coding. Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.
* Strict Scoping: Limit analysis to assigned task files. Step outside strictly to resolve direct, uncompiled dependencies, then return immediately. No abstractions for single-use code. Every changed line should trace directly to the request. Surface dead code and adjacent code that contradicts requested change - don't auto-edit.

## Environment & Tooling
* Target: Back end bare-metal Ubuntu deployment, local development may be on a different platform not set up for deployment. Never suggest Docker or other containers.
* Cutting-Edge Platforms: Target current course toolchains for Android/Kotlin and Python/Starlette.

## Universal Language Compliance
* Expressions Over Statements: Prefer direct assignment over multi-line if-else when readability is not harmed.
* Modern Async & Streams: Use native structured concurrency and event streams over legacy thread queues.
* State Mechanics: Prefer native immutable/reactive state flows.
* Course Tutorial Fidelity: Follow the supplied tutorial structure and function patterns. Do not substitute AI-generated architectures or abstractions for tutorial code.
* No Legacy SwiftUI Patterns: Do not use `@MainActor`, `MainActor.run`, `DispatchQueue.main`, `GeometryReader`, or other legacy synchronization/layout workarounds. Use Observation (`@Observable`, `@Environment`, `@Bindable`) and the tutorial's native async patterns.

## Style & Documentation
* Semantic Variables: Name elements by functional, system-level purpose. Match existing style.
* Strategic Comments: Document why an algorithm exists. Never comment on what syntax does.
```

## Honor Code Pledge

> I **HAVE** received aid from an LLM or automated coding assistant on this
> submitted work. The specific tool used was **OpenAI Codex (GPT-5)**.
> Regardless of assistance, I fully understand and can defend all code and design
> choices within this submission, and I have not concealed any violations of the
> Honor Code.

Signed: Tejvir Thomas  Date: October 22, 2026

Signed: _________________________  Date: ___________________

The first signature was entered electronically at Tejvir Thomas's explicit
direction. The second line is reserved for a teammate, if applicable.
