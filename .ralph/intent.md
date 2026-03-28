# Intent

## Summary
- Project: Asterisk* — macOS system-level writing context layer. Electron app with React+TypeScript, SQLite, OpenAI API. Build personal writing contexts through guided 5-question interviews, then invoke them anywhere via Cmd+Shift+8 to generate text that sounds like you, inserted directly at your cursor.
- User outcome: A working, demoable V1 that proves the core thesis — personal context makes AI writing unmistakably better than generic output, and system-level invocation makes that context available at the speed of thought.

## Source Inputs
- PRD or spec files: PRD.md (55KB, comprehensive), agent-prompt.md (22KB, AI behavior contracts)
- Repository signals: greenfield — no source code, package.json, or tests yet. Only PRD, agent-prompt, .ralph state, and .env with OPENAI_API_KEY.
- Missing context: No existing codebase to preserve. All implementation from scratch.

## Original Spec Floor
- Non-negotiable outcomes: Quick Invoke loop works end-to-end (shortcut -> overlay -> select -> prompt -> stream -> inject at cursor). Interview creates a real context. Context preview proves the system listened. App launches from tray, runs in background. Build passes (biome + tsc + vitest + build:vite).
- Explicit scope floor: FR-1, FR-2, FR-3, FR-5, FR-6, FR-7, FR-9, FR-10 — all 8 functional requirements from the PRD.

## Required Criteria
- [ ] Functional requirements completion (FR-1 through FR-10) | weight=0.4 | current_score=0.0 | notes=8 FRs covering menu bar, interview, preview, shortcut, overlay, injection, onboarding, settings
- [ ] Invoke-to-insertion loop quality | weight=0.20 | current_score=0.0 | notes=The Building Toward goal — shortcut->select->prompt->stream->inject feels like magic, under 5s, Spotlight-like
- [ ] Interview and synthesis quality | weight=0.15 | current_score=0.0 | notes=5-question interview creates genuinely useful context; synthesis output proves it listened; messages persist per turn
- [ ] Experiential quality | weight=0.12 | current_score=0.0 | notes=Premium utility feel (Raycast/Things 3 quality), context preview as screenshot moment, progressive disclosure, overlay feels native to macOS, interview breathes
- [ ] Core behavior correctness and testing | weight=0.10 | current_score=0.0 | notes=Unit + integration tests pass, state transitions correct, AI retry logic works, seed data handled properly
- [ ] Non-functional reliability | weight=0.10 | current_score=0.0 | notes=Latency targets met (overlay <200ms, streaming start <1s, injection <200ms), SQLite WAL, crash-safe persistence, graceful degradation
- [ ] Build and tooling health | weight=0.05 | current_score=0.0 | notes=pnpm build:vite exits 0, biome check passes, tsc --noEmit passes, vitest run passes, native modules externalized
## Anti-Goals
- No auth, billing, analytics, telemetry
- No cloud sync, no server
- No context editing, reordering, or interview extension
- No shortcut customization or launch-at-login settings
- No voice input, export packs, auto-detection
- No public profiles, sharing, team features
- No iOS/mobile, Windows/Linux, browser extension
- No E2E tests in V1
## Budget
- Commitment budget: 12 (covers current commitment pool)
- Exploration budget: 2
## Thresholds
- Stable iterations required: 3
- Contract threshold: 0.9
- Divergence base: 0.08
- Divergence alignment factor: 0.25
- Remaining graph value threshold: 0.15
- Graph max nodes: 20
- Graph max edges: 30
- Active opportunity cap: 5
- Story max size: 2

## Building Toward
### Statement
A user hits Cmd+Shift+8, picks a context, types a prompt, and text appears at their cursor in under 5 seconds — if the invoke-to-insertion loop doesn't feel like magic, nothing else matters

### Analysis
- **The ICP is someone who writes across many apps daily and is tired of sounding generic.** They're not looking for "AI writing help" — they already use ChatGPT. What frustrates them is the ritual: re-explain yourself, re-paste context, re-prompt. The motivation is reclaiming authorship from generic AI slop without the overhead. They want to feel like themselves again, effortlessly.
- **The competitive moat is the system-level invocation, not the context.** Anyone can store a persona prompt. The defensible moment is that Asterisk* lives at the OS layer — it intercepts the moment of need (cursor in a text field) rather than requiring a tab switch. The moat is the shortcut-to-insertion pipeline, which is exactly what the Statement targets.
- **The "magic" moment is the 200ms between overlay-hide and text-appearing.** The user's mental model is: "I pressed a key, I told it what I want, and it just... wrote it for me, right here." If there's a visible gap between the overlay dismissing and text landing at the cursor — even 500ms of nothing — the illusion breaks. This transition is the single most critical UX moment in the entire product.
- **Focus-tracking and focus-restoration are the hidden P0.** The PRD specifies tracking the previously-focused app and restoring focus before paste simulation. If the wrong app receives the paste, or focus flickers visibly, the user sees the seams. This is an Electron-on-macOS problem that the PRD acknowledges but doesn't solve — it's the highest-risk technical component for the Statement.
- **Streaming start latency matters more than total generation time.** The Statement says "under 5 seconds" but the psychological contract is "instant response." If the user sees streaming text begin within 800ms of hitting Return, 3-4 seconds of generation feels fast. If there's a 2-second blank pause before the first token, the same total time feels broken. First-token latency is the metric that creates or destroys the feeling of magic.
- **The overlay must feel like Spotlight, not like an app.** Spotlight's UX contract is: appears instantly, accepts input immediately, disappears completely when done. If the Quick Invoke overlay has any app-like friction — a loading spinner, a transition animation, a moment where it's visible but not interactive — the Spotlight-like illusion fails. The Statement's "magic" depends on the overlay feeling like part of the OS, not a popup from an Electron app.
- **Context selection speed is a bottleneck the PRD underestimates.** The PRD allows click or number key selection. For the Statement's 5-second budget: ~200ms overlay appear + selection + typing prompt + ~1s to first token + ~2-3s generation + ~200ms injection = tight. If the user has 5+ contexts and needs to read previews to pick the right one, selection alone could eat 3-5 seconds. The numbered list needs to be scannable in under 1 second.
- **Clipboard clobbering is an invisible trust destroyer.** The injection method writes to the clipboard then simulates Cmd+V. If the user had something important on their clipboard, it's gone. The PRD doesn't mention saving/restoring clipboard state. For a "magic" feeling, the user must never notice a side effect. Clipboard loss is the kind of thing that erodes trust in exactly the tool you want people to use reflexively.
- **The "Back" (regenerate) flow is the Statement's escape valve.** If the first generation misses, the user needs to try again without re-invoking from scratch. The speed of the Back->regenerate->re-insert cycle determines whether a miss feels like "let me try again" (magic preserved) or "this thing doesn't work" (magic broken). This flow must be as fast as the first invocation.
- **Text injection will fail in some apps, and the fallback must not feel like failure.** Certain macOS apps (Electron apps ironically, some sandboxed apps) won't accept simulated paste. The clipboard-with-toast fallback is specified, but the Statement demands that even the fallback feels intentional, not broken. The toast copy needs to communicate "here you go" not "sorry, something went wrong."
- **The PRD doesn't mention overlay positioning relative to the cursor.** For the invoke loop to feel magical, the overlay should appear near where the user is typing — not centered on screen, not at a fixed position. This requires tracking the cursor/caret position, which is non-trivial on macOS across arbitrary apps. Getting this wrong makes it feel like a disconnected tool rather than an extension of the typing experience.
- **Accessibility permission is a one-time gate that could kill the first impression.** The onboarding flow requests Accessibility permission, but if the user skips it or it fails silently, the entire invoke-to-insertion loop breaks at the most critical moment (paste simulation). The first Quick Invoke attempt must either work perfectly or fail with crystal-clear guidance — a silent failure here means the user never experiences the magic at all.

### Open Questions
1. **What happens to the user's clipboard contents during text injection?** The PRD specifies clipboard+paste but doesn't address saving and restoring the previous clipboard. Does the magic feeling survive clipboard clobbering, or must we preserve it?
2. **How should the overlay position itself relative to the user's active cursor across different apps?** Fixed position is predictable but disconnected; cursor-relative is magical but technically hard. Which tradeoff serves the 5-second loop better?
3. **What's the maximum number of contexts before selection speed breaks the 5-second budget?** At what point does the numbered list need search, recency sorting, or a smarter default to keep selection under 1 second?
4. **What does the user see during the ~1-3 seconds of generation — in the overlay or after it hides?** Does text stream into the overlay first (user watches), or does the overlay hide immediately and text appears at cursor via streaming paste? The PRD says "streams into overlay preview, then inserts" — but this adds a full extra step to the loop.
5. **How do we handle the invoke loop when the user triggers it outside a text field?** No cursor to inject into, no text field to paste into. Does the overlay still appear? Does it generate and clipboard-only? Or does it refuse? This edge case could be 20%+ of real usage.
6. **What does "feels like magic" actually mean for the first-ever invocation?** The user has just finished onboarding, has one context, and tries Quick Invoke for the first time. What must that specific moment deliver to create the reflex of using it again?
7. **How fast must the Back->regenerate->re-insert cycle be to preserve the magic feeling?** If the first generation misses, the Statement lives or dies on whether retry feels effortless or tedious.

- Confirmed: true
