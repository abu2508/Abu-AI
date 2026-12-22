# Implementation options: step-through animations and playable visualizations for beginner Python (free-tier, browser-only React 19 + Vite + TS)

Research date: 2026-12-22. ~14 tool calls; several primary pages 404'd or were not reachable, so many claims are marked unverified. Items from my own background knowledge, not fetched this session, are labelled "unverified (background)".

## 1. Step-through visualizers driven by a precomputed trace

### Takeaway
Python Tutor's trace format (code + ordered list of per-step snapshots with stack frames and a heap with REF pointers) is a proven, simple data model to copy for the renderer. Hand-author or pre-generate traces for fixed lessons, and use Pyodide-based tracing for learner-typed code with a step cap. Python Tutor's licence and the Pyodide-tracing feasibility were NOT verified.

### Cited Findings
- OPT trace = top-level `code` + `trace` (ordered list of execution points). Per-step fields: `line`, `event`, `func_name` (`<module>` = top level), `globals`, `ordered_globals` (stable display order), `stack_to_render` (frames with `frame_id`, `func_name`, `encoded_locals`, `ordered_varnames`, `is_highlighted`, `is_parent`, `is_zombie`, `parent_frame_id_list`, `unique_hash`; return value as `__return__`), `heap` (object id -> encoded compound object), `stdout` (cumulative), `exception_msg`. — [OPT trace-format doc (JuezUN fork of pgbovine/OnlinePythonTutor v3/docs/opt-trace-format.md)](https://github.qingwei-s.workers.dev/JuezUN/OnlinePythonTutor/blob/master/v3/docs/opt-trace-format.md)
- Event types: `step_line`, `call`, `return`, `exception`, `uncaught_exception`, `instruction_limit_reached` (stops runaway loops, message like "stopped after N steps"). — same source
- Encoding: primitives and null stored directly in JSON; `["REF", id]` pointer; `["LIST", ...]`, `["TUPLE", ...]`, `["DICT", [k,v],...]`, `["FUNCTION", "foo(x, y, z)", null]`; other types deferred to `pg_encoder.py` (not described in the doc; no INSTANCE encoding documented). — same source
- Doc notes cumulative `stdout` per step grows quadratically and suggests storing the buffer once with per-step indices. — same source
- The doc warns it may be out of date; canonical file is in pgbovine/OnlinePythonTutor. My direct fetches of the canonical github.com/raw URLs returned 404, so the canonical copy and the repo LICENCE were NOT verified. — same source
- Python Tutor's Ruby backend caps at 1000 steps (MAX_STEPS) — [pg_logger.rb mirror](https://glacier.andrew.cmu.edu/coding-vs-WE/pathrise-python-tutor-master/v4-cokapi/backends/ruby/pg_logger.rb) (a mirror, not canonical)
- Python's `bdb` supports `backend='settrace'` (broadest compatibility) or `'monitoring'` (sys.monitoring, Python 3.12+, more efficient). — [Python 3.14 bdb docs](https://docs.python.org/3.14/library/bdb.html)
- Pyodide stable docs show version 314.0.8 and Python 3.14 references. — [Pyodide FAQ](https://pyodide.org/en/stable/usage/faq.html) (page did not mention settrace or download size)
- A community write-up says `sys.settrace` was usable in Pyodide for line-by-line stepping in a debugging-practice site; no authoritative confirmation. — [DEV Community post](https://dev.to/viramchoksi/four-things-that-surprised-me-running-python-in-the-browser-4lci)
- Older thread says browser debuggers could not see Python frames inside Pyodide; dated. — [Anaconda forum](https://forum.anaconda.com/t/how-to-debug-and-set-breakpoints-i-browser/24835)

### Inferences
- Design `Step = {line, event, frames[], heap{}, stdout, note}` mirroring OPT; render frames/heap as SVG boxes with arrows from REF ids. Flat per-step snapshots (not diffs) keep next/back/slider trivially O(1) and let any step be rendered independently (good for reduced-motion and screen readers).
- Two-tier trace sourcing: (a) fixed lessons: pre-generate the trace at build time (run a small tracer script in CPython/Node build step, or in Pyodide once) and commit JSON; add a hand-written `note` per step ("what changed"), which can't be auto-generated well. (b) Code Studio "visualize my code": run tracer in the existing worker, collect the whole trace (not pause inside callback) with a step cap (~1000 like OPT) and output cap, then render. Collecting everything first avoids the "pause in trace callback" problem raised in the SO thread.
- Safety: only the learner's own code runs, in a Worker inside Pyodide's WASM sandbox, so no server risk; remaining risks are infinite loops/memory (use step cap + worker terminate with timeout) and XSS when rendering values (render as text nodes/SVG text, never innerHTML).
- Cost: tracer is a few dozen lines of Python (settrace or bdb) plus a JSON encoder; no new download as Pyodide is already cached. Trace JSON for a 20-step lesson is likely a few KB (estimate, unverified).
- Reference licence: OPT's licence is unverified here; copy the data model idea, not code, unless licence is checked (background belief: permissive open source, unverified).

### Gaps
- Canonical opt-trace-format.md and repo LICENCE not fetched (404s). No confirmed working Pyodide + settrace/bdb tracer example, nor confirmation that sys.monitoring works in Pyodide 314.x; must prototype.
- Real trace JSON sizes not measured.

## 2. Animation techniques

### Takeaway
For step-synchronised, pausable, interruptible animation, plain React state + SVG with CSS transitions (driven by the current step index) is the cheapest and most robust; Motion (via LazyMotion/useAnimate) is an optional small add-on; GSAP is now free but under a custom licence; Rive/Lottie are heavy or art-pipeline-bound; Motion Canvas/Manim remain video-authoring tools.

### Cited Findings
- GSAP, including former Club plugins (SplitText, MorphSVG), is free for commercial use under Webflow's standard "No Charge" licence effective April 30, 2025; Webflow may terminate for non-compliance; reportedly restricts use in competing visual animation tools; Pinegrow disputes the benefit for its own case. Search-derived; confirm licence text. — [GSAP standard licence](https://gsap.com/community/standard-license/), [Webflow announcement](https://webflow.com/blog/gsap-becomes-free)
- Motion (formerly Framer Motion): full `motion` component ~34 kB; LazyMotion + `m` as low as ~5 kB per official page (another mirror says 6 kB); 4.6 kB and useAnimate-mini 2.3 kB figures come from third-party pages only. MIT licence not confirmed by these results. — [motion.dev LazyMotion](https://motion.dev/motion/lazy-motion/), [Reduce bundle size](https://motion.dev/docs/react-reduce-bundle-size)
- Rive web runtime sizes (brotli): canvas-lite 222 KB (707 KB raw), canvas 567 KB, webgl2 648 KB; mostly WASM. — [Rive runtime sizes](https://rive.app/docs/runtimes/runtime-sizes.md); v2 WASM ~261 KB brotli — [Rive migration doc](https://rive.app/docs/runtimes/web/migrating-from-v1-to-v2)
- Motion Canvas listed as MIT by several directories (v3.17.2 mentioned); a GitHub discussion proposed switching to GPL, no evidence found it happened. Animations are generator functions authored in an IDE with a web editor preview; used to render video. — [Motion Canvas discussion #1015](https://github.com/orgs/motion-canvas/discussions/1015), [everydev listing](https://www.everydev.ai/tools/motion-canvas)
- lottie-web / dotlottie-web sizes and licences: not found.

### Inferences
- Step-synchronised model: animation is a pure function of `stepIndex` (state -> SVG). Transitions between steps use CSS `transition` on transform/opacity/stroke-dashoffset; interruption (user taps Next mid-transition) is free since the browser retargets transitions. Pause/seek need no animation library. Web Animations API (native, 0 kB; unverified here, background) adds `pause()/reverse()/currentTime` scrubbing if needed.
- Add Motion only if you want layout animations (arrows/boxes moving between positions) with `layout`/FLIP; use LazyMotion to stay ~5-6 kB. GSAP gives timeline scrubbing but its licence is custom (not OSI open source) and conflicts with a strict "open-source only" rule; skip unless needed.
- Rive/Lottie: 222 KB+ runtime and designer-authored assets are poor fit for many tiny, data-driven, dynamic visuals; Motion Canvas/Manim are video-render tools, not interactive; keep Manim for polished intro videos only.

### Gaps
- Motion's licence file, current version, and exact sizes not verified from repo/bundlephobia. lottie size/licence unverified. WAAPI browser support not fetched.

## 3. Narration ("teacher at whiteboard") and captions

### Takeaway
Best free path: pre-generate audio at build time with an open-licence TTS (Kokoro-82M weights Apache-2.0) or self-record, ship small audio files per step with WebVTT/JSON cues; do not depend on browser speechSynthesis on iPhone for timing.

### Cited Findings
- Kokoro-82M weights Apache-2.0; inference library described as Apache-2.0 by one source and MIT by another (conflict); depends on espeak-ng, which is GPLv3; last commit Aug 6, 2025, kokoro 0.9.4 on PyPI Apr 2025. Sources are mostly blogs/model mirrors; verify repo LICENSE. — [HF model card](https://huggingface.co/hexgrad/Kokoro-82M), [bestllmfor guide](https://bestllmfor.com/guides/kokoro-tts-guide/)
- Piper: active project OHF-Voice/piper1-gpl is GPL-3.0-or-later; older rhasspy/piper MIT but archived; voices carry their own licences from training data. Secondary-source summary; verify. — see search summary via [AssemblyAI roundup](https://www.assemblyai.com/blog/free-open-source-text-to-speech)
- Coqui: not researched.
- Web Speech API on Safari/iOS: `boundary` events unreliable (MDN notes Safari doesn't fire as expected); `cancel()` then immediate `speak()` can drop start/end events (WebKit bug 238189); onend regression on iOS 13.4.1; voices in Settings often missing from `getVoices()`, reported missing again after iOS 18; long utterances >~14 s buggy. Reports span iOS 13-18; current status unverified. — [WebKit 238189](https://auto-bugs.webkit.org/show_bug.cgi?id=238189), [WebKit 211776](https://bugs.webkit.org/show_bug.cgi?id=211776), [Apple forum 764438](https://developer.apple.com/forums/thread/764438), [Apple forum 723503](https://developer.apple.com/forums/thread/723503), [Readium notes](https://readium.org/speech/docs/WebSpeech.html), [MDN boundary](https://developer.mozilla.org/en-US/docs/Web/Events/boundary)
- Speech must start from a user gesture on iOS (secondary guide, unverified). — [TestMu guide](https://www.testmuai.com/learning-hub/speech-synthesis-api-browser-support/)

### Inferences
- Per-step audio clips (one short file per step, ~5-15 s, mono low-bitrate Opus/AAC; size estimate unverified) make sync trivial: the step owns its audio; `ended` can drive autoplay to the next step. Caption = the step's `note` text shown as live text; WebVTT optional if one long track is used.
- Kokoro offline at build time avoids runtime cost and the GPL espeak-ng issue stays at build time only (output audio is not a derivative in an obvious sense, but check licence; unverified). Self-recording is lowest risk and warmest "teacher" feel.
- Need a user tap to start audio on iOS anyway (autoplay policies, background knowledge unverified); that also satisfies WCAG auto-start concerns. Provide mute and "narration off" toggle.
- Write-on reveal: SVG `stroke-dasharray`/`stroke-dashoffset` transition on paths (standard technique, background knowledge, unverified here) with `pathLength="1"`; disable under reduced motion.

### Gaps
- Kokoro/Piper LICENCE files and voice quality comparisons not verified; Coqui licence status (company shutdown) not researched; audio file size per minute not measured; current iOS 26 Web Speech behaviour unknown.

## 4. Playable interactions on a phone

### Takeaway
Prefer tap-to-select/tap-to-place as the primary mechanic with drag as enhancement; if using dnd-kit, set sensors with delay/tolerance and `touch-action` carefully.

### Cited Findings
- dnd-kit Touch sensor docs: delay constraint useful for imprecise touch; recommends `touch-action: manipulation` on draggables. PointerSensor docs: `touch-action: none` is currently the only reliable way to prevent scrolling in iOS Safari (tension between the two). Newer docs mention touch default 250 ms delay with 5 px tolerance. — [dnd-kit touch sensor](https://docs.dndkit.com/api-documentation/sensors/touch), [pointer sensor](https://docs.dndkit.com/api-documentation/sensors/pointer), [Mintlify mirror](https://mintlify.com/clauderic/dnd-kit/concepts/sensors)
- dnd-kit also supports keyboard sensor and a touch-keyboard example (mirror). — [Mintlify example](https://mintlify.com/clauderic/dnd-kit/examples/touch-keyboard-support)
- MDN touch-action reference. — [MDN](https://developer.mozilla.org/Web/CSS/touch-action)
- Not found: react-aria drag-and-drop details, SortableJS, haptics (iOS Safari has no Vibration API; background belief, unverified), minimum target sizes (WCAG 2.2 SC 2.5.8 = 24x24 CSS px minimum; 2.5.7 Dragging Movements requires non-drag alternative; background knowledge, not fetched).

### Inferences
- WCAG 2.2 SC 2.5.7 (unverified here) means every drag must have a single-pointer alternative, so tap-to-place is not optional but required; build tap-select + tap-target first, add drag on desktop.
- Use 44x44 px targets for iPhone comfort (Apple HIG; background). range(start, stop) slider: native `<input type=range>` with step=1 is accessible, touch-friendly, no library; show the generated numbers live with `aria-live="polite"`.
- Aliasing toggle widget: two names, tap "b = a" then "b.append(4)" buttons, show arrows to one shared heap box; predict-then-reveal: radio choices -> "Check" -> reveals trace step. All plain React, 0 extra kB.
- A Parsons problem with dnd-kit adds roughly tens of kB (size unverified); with tap-to-place only, 0.

### Gaps
- dnd-kit current version/bundle size, react-aria DnD mobile behaviour, SortableJS licence/size, iOS haptics: not verified.

## 5. Accessibility minimum (WCAG 2.2)

### Takeaway
Step-through UI is user-driven, so most risk is autoplay and narration; supply Pause/Stop, keyboard operation, text equivalent of each step, reduced-motion, and no flashing.

### Cited Findings
- SC 2.2.2 (Level A): moving content that starts automatically, lasts >5 s and runs alongside other content needs pause/stop/hide; auto-updating content needs a control with no 5-s exception; "starts automatically" includes via focus/hover/scroll into view; essential-movement exception; techniques G4, G186; recommend one control to pause all motion. — [Understanding 2.2.2](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html)
- Flashing is Guideline 2.3; audio is SC 1.4.2. — same source
- Not fetched this session: 1.2.x captions/audio description, prefers-reduced-motion (MDN), live regions, 2.3.1.

### Inferences (checklist; WCAG numbers from background knowledge, unverified here)
1. Autoplay off by default; Play/Pause button; step changes only on user action or explicit Play (2.2.2).
2. Every control is a real `<button>`/range input, operable by keyboard (Left/Right arrows, Space) with visible focus (2.1.1, 2.4.7); 24x24 px min target (2.5.8).
3. Each step has a text description in a visible caption plus `aria-live="polite"` region announcing "Step 3 of 8: x becomes 5" (4.1.3); do not announce on slider drag per pixel (debounce).
4. SVG gets `role="img"` + title/desc or a hidden text table of variables, so the visual is not the only carrier.
5. `prefers-reduced-motion: reduce` -> jump between steps with no transitions/write-on; still functional.
6. No flashing; use color + shape/label, not color alone (1.4.1); contrast 4.5:1.
7. Narration: transcript = captions text; step audio is supplementary since text already conveys info (1.2.x covers prerecorded video; audio-only needs transcript).

### Gaps
- Primary W3C pages for 1.2.x, 2.5.7, 2.5.8, reduced-motion not fetched.

## 6. Performance and offline

### Takeaway
Core visualizer in React+SVG adds only a few kB; lazy-load route; reuse the worker's Pyodide; cache with the existing service worker setup.

### Cited Findings
- Sizes above (Motion ~5 kB lazy vs ~34 kB full; Rive 222-648 KB brotli) from [motion.dev](https://motion.dev/motion/lazy-motion/) and [Rive](https://rive.app/docs/runtimes/runtime-sizes.md).
- No sources found for Vite code-splitting numbers or bundlephobia data.

### Inferences
- Use `React.lazy` + dynamic import for the visualizer and interactive widgets so they ship only with lessons that use them; trace JSON per lesson as static assets fetched on demand and cached by the service worker (if present).
- Tracing for learner code reuses the loaded Pyodide worker: post code, get back the whole trace JSON; no second runtime. Replacing some ~250 KB MP4s with ~few-KB JSON + ~50-150 KB narration (estimate) can lower total transfer.
- Everything is static files, so Cloudflare free tier (no server) is unaffected.

### Gaps
- Real measurements (build analyzer, audio sizes) not done.

## Recommended fit (ranked)
1. Custom React+SVG step player driven by an OPT-style JSON trace, CSS transitions, native range input, zero/near-zero deps. Highest fit: tiny, accessible, interruptible, mobile-friendly.
2. Trace sources: hand-authored/pre-generated JSON for fixed lessons; Pyodide worker tracer (settrace first, bdb/monitoring after prototype) with step cap for "visualize my code".
3. Narration: self-recorded or build-time Kokoro (verify licence) per-step audio + on-screen captions; avoid speechSynthesis as primary on iPhone.
4. Interactions: tap-to-place Parsons first; dnd-kit optional enhancement (set touch delay, test on a real iPhone); native sliders; predict-then-reveal and aliasing toggles as plain React.
5. Optional: Motion LazyMotion for box/arrow layout animation. Avoid Rive/Lottie/GSAP for now; keep Manim videos only for intro clips.
