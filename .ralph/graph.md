# Graph

## Iteration Snapshot
- Iteration: 0
- Graph delta summary: Initial graph seeded from PRD analysis. 4 goals, 4 constraints, 6 observations, 4 active opportunities.; compacted to <= 20 nodes, <= 30 edges, <= 5 active opportunities
- New nodes: 14
- New edges: 0
## Goals
- `goal:invoke-loop-magic` | notes=The Building Toward goal: Cmd+Shift+8 -> select -> prompt -> stream -> inject at cursor feels like magic in under 5 seconds
- `goal:context-quality` | notes=Interview extracts genuine writing context; synthesis proves it listened; generated text is visibly shaped by context
- `goal:demo-readiness` | notes=Full product loop demoable: Quick Invoke with seed contexts, interview creation, context preview, text insertion
- `goal:build-health` | notes=All validation passes: pnpm build:vite, biome check, tsc --noEmit, vitest run
## Constraints
- `constraint:electron-only` | notes=Electron + React + TypeScript. No Tauri, no Swift-only, no web-only. Fixed decision.
- `constraint:local-only` | notes=All data local (SQLite). No server, no cloud, no telemetry. API key in Keychain only.
- `constraint:fixed-interview` | notes=Exactly 5 follow-ups, no early exit, no extension, no regenerate on preview. One pass.
- `constraint:native-modules` | notes=better-sqlite3 and keytar must be externalized from Vite bundle. electron-rebuild as postinstall. Build smoke test required.
## Observations
- `obs:greenfield-repo` | notes=No source code, package.json, or tests exist. Everything built from scratch. Scaffold is the critical first step — all stories depend on it.
- `obs:p0-demo-priority` | notes=PRD allocates 35% effort to Quick Invoke seamlessness, 25% to context-shaped output quality, 25% to interview quality. The invoke loop is explicitly the "holy shit" moment for judges.
- `obs:focus-tracking-risk` | notes=Focus-tracking and restoration across macOS apps is the highest-risk technical component. AppleScript interaction with Electron window management is fragile. FR-7 is P0 but technically uncertain.
- `obs:overlay-spotlight-contract` | notes=The overlay must feel like Spotlight: appears instantly, accepts input immediately, disappears completely when done. Any app-like friction breaks the illusion. This is a design+engineering constraint, not just a feature.
- `obs:agent-prompt-exists` | notes=agent-prompt.md (22KB) defines all AI behavior contracts: Interview Agent, Context Synthesizer, Quick Invoke Generator. Prompts are pre-written — implementation references them, doesn't create them.
- `obs:context-preview-screenshot-moment` | notes=PRD calls the context preview card "the most designed moment in the app" and "the screenshot moment." Progressive disclosure with the user's own words as evidence. This is the experiential quality proof point.
## Active Opportunities
- `opp:first-token-optimization` | status=active | relevance=0.9 | impact=0.6 | confidence=0.3 | expected_value=0.0 | serves_building_toward=The Analysis states first-token latency "creates or destroys the feeling of magic." Sub-800ms streaming start makes the whole loop feel instant even with 3s total generation. Directly targets perceived speed of the invoke loop. | notes=Connection pre-warming, prompt structure optimization. Explore after basic generation works.
- `opp:clipboard-preservation` | status=active | relevance=0.8 | impact=0.5 | confidence=0.3 | expected_value=0.0 | serves_building_toward=The Analysis identifies clipboard clobbering as an invisible trust destroyer. Preserving clipboard removes a hidden side effect from the invoke loop, making it safe for reflexive use — core to the magic feeling. | notes=PRD doesn't mention save/restore. Low effort, high trust value. Explore after FR-7 injection works.
- `opp:regenerate-cycle-speed` | status=active | relevance=0.8 | impact=0.4 | confidence=0.3 | expected_value=0.0 | serves_building_toward=The Analysis calls Back->regenerate->re-insert "the Statement's escape valve." If retry is as fast as first invocation, a miss doesn't break the magic. This is about maintaining the invoke loop feeling even on imperfect first attempts. | notes=Back button returns to context selector per PRD. Opportunity is about optimizing the re-generation path so it feels instant.
- `opp:overlay-cursor-positioning` | status=active | relevance=0.7 | impact=0.5 | confidence=0.3 | expected_value=0.0 | serves_building_toward=The Analysis notes overlay positioning relative to cursor makes it feel like an extension of typing rather than a disconnected tool. screen.getCursorScreenPoint() is specified but edge cases (multi-monitor, screen edges) could break the illusion. | notes=Basic positioning is in FR-6 commitment. This opportunity covers edge-case polish.
## Promoted Opportunities
- (none)
## Dormant Opportunities
- (none)
## Lessons
- (none)
## Edges
- (none)
