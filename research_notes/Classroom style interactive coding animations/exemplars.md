# Exemplars of classroom-style explainers and playable explanations of programming concepts

Scope note: about 15 tool calls were used. Several products in the brief (Khan Academy, CS50, Corey Schafer, Mosh, Computerphile, Crash Course, Scratch/Snap!, Code.org, Observable, Setosa, Seeing Theory, JS Visualizer 9000/Loupe, VisuAlgo, Algorithm Visualizer) were NOT fetched, so they have no cited facts here and are listed under Gaps. Fetch failures: github.com/pgbovine/OnlinePythonTutor and online-python-tutor/pythontutor returned 404; Runestone repo page did not state its licence.

## Classroom/whiteboard-style explainers: pacing and structure

### Takeaway
Only the 3Blue1Brown/Manim side could be partly verified. Manim and Motion Canvas are both MIT, so they are viable for programmatic explainer videos. I found no verified numbers on speaking rate, chunk length or pause points for any channel.

### Cited Findings
- Manim is an animation engine for explanatory math videos and is the tool behind 3Blue1Brown. The repo is double-licensed MIT (copyright 3blue1brown LLC and the Manim Community Developers). — [ManimCommunity/manim](https://github.com/ManimCommunity/manim)
- Manim Community Edition is a community fork of Grant Sanderson's original 3b1b/manim. The docs warn the two versions are incompatible, so code written for one may not run on the other. Grant still maintains his own repo. — [Manim docs](https://docs.manim.community/en/stable/), [ManimCommunity/manim](https://github.com/ManimCommunity/manim)
- Manim lets you control exactly how each animation runs because it is generated programmatically in Python. — [Manim docs](https://docs.manim.community/en/stable/)
- Motion Canvas is "a TypeScript library that uses generators to program animations", plus an editor with real-time preview. It targets informative vector animations that can be synchronised with voice-overs. Repo packages: core, 2d, ui, vite-plugin. Licence is MIT, per the repo sidebar. — [motion-canvas/motion-canvas](https://github.com/motion-canvas/motion-canvas)
- Grant Sanderson has a 2024 lesson on his site, "How I animate 3Blue1Brown | A Manim demo with Ben Sparks". I saw only the search listing, not the page. — [3blue1brown.com/lessons/manim-demo](https://www.3blue1brown.com/lessons/manim-demo/)
- A Stanford Daily article on his January 2020 Stanford talk quotes a "pause and ponder" phrase. I saw only a snippet. — [Stanford Daily](https://www.stanforddaily.com/2020/01/24/3blue1brown-creator-grant-sanderson-15-talks-engaging-with-math-using-stories-and-visuals)

### Inferences
- Because Manim and Motion Canvas are code, a lesson can be a script with timed reveals and "wait" beats. A hand-drawn, whiteboard-style reveal would need custom write-on effects (unverified, not checked in the docs).
- Motion Canvas's voice-over sync and its TypeScript/browser stack fit a web app better than Manim (Python rendering to video). This is my inference only.

### Gaps
- No verified data on speaking rate, chunk length, pause points or hand-drawn reveal for Khan Academy, CS50, Corey Schafer, Mosh, Computerphile, Crash Course CS or 3Blue1Brown. These were not fetched.
- Grant Sanderson's own words on pacing and "pause and predict" were not found. Next sources to try: the Lex Fridman #118 transcript (found in search results, not opened) and the manim-demo lesson.
- Khan Academy's pencil-and-pen style and its licence/cost were not checked.

## Interactive/playable exemplars (what, interaction, pacing, copy/avoid, licence)

### Takeaway
Python Tutor is the best verified model for variables, lists and aliasing. Nicky Case's work (Remember, Trust, Loopy) is the best model for play-and-predict pacing, and it is CC0 (public domain) at repo level. Bret Victor's two essays give design principles rather than code.

### Cited Findings

#### Python Tutor (pythontutor.com)
- What and interaction: it works like a self-updating trace table. A slider under each example moves execution forward and backward, and the current value of every variable is shown at each step. Function calls get their own frames with local variables, and the return value shows just before the frame disappears. — [Python Tutor article](https://pythontutor.com/articles/python-visualizer.html)
- Aliasing, exact interaction: `b = a` "doesn't copy anything", and the picture shows two arrows pointing to one list. `list(a)` makes a second, separate list. When a list is passed to a function and the local name is reassigned, the local arrow moves to a new list while the caller's name still points to the original. Nesting is drawn with pointers or by nesting objects, depending on a setting, and students can follow arrows to evaluate expressions like `s['scores'][0]`. — [Python Tutor article](https://pythontutor.com/articles/python-visualizer.html)
- Extras: a "User inputs" panel crosses off values as `input()` consumes them. For exceptions, a red arrow shows the jump to the handler. "Edit Code" opens the example in the editor. — [Python Tutor article](https://pythontutor.com/articles/python-visualizer.html)
- Limitations: the project's unsupported-features doc (seen via a third-party GitHub copy, so possibly out of date) says it is for small, self-contained code that runs for not too many steps (for example under about 1,000), and that code too long to fit on a blackboard or slide is poorly suited. Single-threaded only, no async, no multi-file projects. Reference arrows are off by default in some modes because they clutter the view. — [unsupported-features.md (copy)](https://github.com/loongyowl/OnlinePythonTutor/blob/master/unsupported-features.md), summarised via search
- Teacher/learner view: a 2025 arXiv study reports beginners still often feel overwhelmed, citing overly concrete memory diagrams. I saw only the snippet. — [arXiv 2509.26466](https://arxiv.org/html/2509.26466v1)
- Licence: the Pathrise fork's LICENSE.txt is MIT, with "Original work Copyright (C) Philip J. Guo", so the original is very likely MIT. The original upstream repo page could not be fetched, so treat the original's licence as unverified. Local run: `python bottle_server.py` in `v5-unity` (port 8003), and non-Python languages call the author's server by default. — [Pathrise fork LICENSE](https://github.com/pathrise-eng/pathrise-python-tutor/blob/master/LICENSE.txt), [Pathrise fork README](https://github.com/pathrise-eng/pathrise-python-tutor)
- Worth copying: step slider, arrows for references, "two arrows, one list" for aliasing, frames for calls. Avoid: long programs and too many objects at once.
- Embeddability and cost: pythontutor.com says teachers can get free ad-free mode (via search summary, unverified in full). Iframe embed was not verified.

#### Bret Victor, Learnable Programming (worrydream.com)
- Principles: "Programming is a way of thinking, not a rote skill" and "People understand what they can see." Environment principles: read the vocabulary, follow the flow, see the state, create by reacting, create by abstracting. — [Learnable Programming](https://worrydream.com/LearnableProgramming/)
- Exact interactions described: a slider scrubs a `while` loop backward and forward. Each executed line leaves a dot on a timeline. A timeline lists each `scaleFactor` value, with thumbnails of what each iteration drew. Hidden state (the current fill colour) is displayed above the canvas. A constant like 80 becomes a variable. A repeated house drawing becomes a loop and then a function. — [Learnable Programming](https://worrydream.com/LearnableProgramming/)
- Key line: "Visualize data, not code. Dynamic behavior, not static structure." — [Learnable Programming](https://worrydream.com/LearnableProgramming/)
- Licence of the essay and its demos: unverified. These are design principles to learn from, not a library.

#### Bret Victor, Up and Down the Ladder of Abstraction
- A car drives one pixel per step and turns away from road edges. A time slider scrubs, a turning-rate slider sets the algorithm parameter, and a bend-angle slider reshapes the road. Changes redraw instantly. Pointing at an abstract view shows the matching concrete car state. Principle: "step up" to see patterns across all values of a variable, "step down" to a concrete value to see causes. — [Ladder of Abstraction](https://worrydream.com/LadderOfAbstraction/)
- Worth copying: let learners vary a parameter and see the whole trajectory, then drop to one concrete step. Licence: unverified.

#### Nicky Case, How to Remember Anything Forever (ncase.me/remember)
- Five parts: intro, the science, the art, "Get Started Today!", credits. Interactions are sliders for decay/spacing, predict-then-flip-card, self-graded recall ("try again" or "onwards!"), embedded quizzes that recur, a personal flashcard builder, and a 64-day Leitner calendar. — [How to Remember Anything Forever](https://ncase.me/remember/)
- Pacing: short explanation alternates with an interactive check, with jokes and asides. Quizzes return later, so the piece uses its own method. — [How to Remember Anything Forever](https://ncase.me/remember/)
- The page states it is public domain and links its source. Created by Nicky Case, supported by Patreon. — [How to Remember Anything Forever](https://ncase.me/remember/)

#### Nicky Case, The Evolution of Trust and Loopy
- The Evolution of Trust repo is CC0-1.0, dedicated to the public domain, attribution appreciated not required. Third-party assets have their own licences (some sound effects are CC BY-NC or CC Sampling+). Plain static site: `index.html`, `words.html`, `assets/`, `css/`, `js/`. — [ncase/trust](https://github.com/ncase/trust)
- Loopy ("A tool for thinking in systems") is CC0-1.0 and can be mirrored by cloning the `gh-pages` branch. — [ncase/loopy](https://github.com/ncase/loopy)
- Worth copying: a static HTML/JS site that can be forked and hosted free. Check asset licences before reusing audio.

#### js-parsons and Parsons problems
- js-parsons is MIT. Parsons problems are "scaffolded program construction tasks" where learners assemble code fragments. js-parsons supports 2D problems (ordering plus indentation). The page did not mention distractors or feedback. — [js-parsons/js-parsons](https://github.com/js-parsons/js-parsons)
- Research summary: Parsons problems are typically faster to solve than writing code from scratch with equivalent learning gains, per a 2023 ITiCSE working group summarising earlier work. I saw only abstracts and snippets. — [ITiCSE 2023 report](https://falmouth-test.eprints-hosting.org/5216/1/ITiCSE_2023_WorkingGroup_Parsons_Report.pdf), [Parsons Problems and Beyond](https://acris.aalto.fi/ws/portalfiles/portal/131069230/Parsons_Problems_and_Beyond_-_Systematic_Literature_Review_and_Empirical_Study_Designs_.pdf)

#### Runestone Academy
- Open-source project; the monorepo has servers and interactives, with the principle "Every feature must support students doing—not just consuming". The repo page did not name its licence or list components (Parsons, ActiveCode, CodeLens), so licence and components are unverified. — [RunestoneInteractive/rs](https://github.com/RunestoneInteractive/rs)

### Inferences
- For the user's goal (classroom-style videos plus something playable), a hybrid is supported by the evidence: a short narrated step-through (Manim or Motion Canvas style) for each concept, followed by a Python Tutor-style stepper where the learner changes the code or a slider and predicts before the reveal (Nicky Case pattern).
- Loopy/Trust/Remember being CC0 means their code structure can be studied and forked with the asset caveat above.
- A custom stepper for variables, lists and aliasing would be small (state array per step, arrows between names and objects), and Python Tutor's MIT-derived code could be a reference. This is my inference, not tested.

### Gaps
- Not fetched, so no facts here: Khan Academy, CS50, Scratch/Snap!, Code.org, Observable, Setosa Explained Visually, Seeing Theory, Loupe/JS Visualizer 9000, VisuAlgo, Algorithm Visualizer, Computerphile, Crash Course CS, Corey Schafer, Mosh.
- Original Python Tutor repo licence and embed/iframe terms not verified. Runestone licence not verified. Motion Canvas licence rests on the repo sidebar only (licence text not read).
- Teacher and Hacker News discussion of limitations was not found beyond the Python Tutor docs and one arXiv snippet.
- Rive and Lottie not researched, so no licence verification.
- Manim's exact write-on / hand-drawn reveal support was not checked.
