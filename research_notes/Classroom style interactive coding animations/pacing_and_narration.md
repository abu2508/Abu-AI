# Pacing and narration for classroom-style step-by-step coding animations (English, beginner)

## Speaking rate for novice narration

### Takeaway
The best primary evidence (Guo, Kim & Rubin 2014, edX) found faster instructors (up to ~254 wpm) were MORE engaging, but that is an engagement measure on video lectures where visuals carried the content, not a comprehension test for novices or non-native listeners. Rates of about 130-160 wpm are conventional and defensible; the evidence for "slow for novices" is weak and mixed, so make the rate a tunable setting.

### Cited Findings
- Guo et al. measured speaking rate as spoken words / in-video speaking time from subtitles. Rates ranged 48-254 wpm (mean 156, sd 31). Within a length bucket, engagement usually rose (up to 2x) with speaking rate. For 6-12 min videos, the middle bucket (145-165 wpm) dipped; slower videos beat mid-speed ones. — [Guo, Kim & Rubin 2014 PDF](https://www.cs.rochester.edu/hci/pubs/pdfs/edX-MOOC-video-production-and-engagement_LAS-2014.pdf) (read locally via pdftotext)
- Authors note the oft-cited 160 wpm optimum (from 1967) was for live lectures. They saw fast speakers as more energetic/enthusiastic, had "no trouble understanding even the fastest-speaking videos (254 wpm), since the same information was also presented visually in PowerPoint slides." — same source
- The slowest videos (48-130 wpm) were slow because the instructor was writing on a blackboard while talking; the authors suggest the continuous writing motion may have helped engagement. — same source
- Authors' caution: speaking rate is "merely a surface feature that correlates with enthusiasm"; recommendation is not to force fast speech but to bring out enthusiasm and not slow down artificially. Engagement = watch time and problem attempts, not learning. — same source
- Evidence on slowing speech for non-native listeners is mixed: Derwing & Munro (2001, as cited in a secondary paper) found slower rates were preferred but no significant comprehension effect; an Interspeech 2019 paper reports slower playback aids intelligibility; a Virginia Tech dissertation (28 participants) found speech rate interacted with duration for L1-Chinese listeners of online L2 English lectures; a thesis with ESL learners got non-significant results (small n, low reliability). — [Interspeech 2019](https://www.evl.uic.edu/documents/interspeech2019jnovak.pdf), [VT dissertation](https://vtechworks.lib.vt.edu/items/5d418635-5afa-4514-a2ae-5722a6ebd5fa), [ISU thesis](https://dr.lib.iastate.edu/entities/publication/3007a6a2-58d7-4015-89ad-434c0e712bf8) (all via search summaries, not read in full)
- Khan Academy learning-science write-up: conversational narration beats formal narration (research-based). — [Khan Academy blog](https://blog.khanacademy.org/how-khan-academy-videos-are-made-to-help-you-learn/) (search snippet only)
- BBC subtitle reading-speed guidance is about 160-180 wpm for subtitle text (secondary source). — [Clevercast summary of BBC guidelines](https://clevercast.com/bbc-subtitling-guidelines)

### Inferences
- Spec suggestion: default narration ~140-150 wpm (near Guo's mean of 156, slightly below for a non-native-English-leaning learner), user-adjustable 0.8x-1.25x. This is my judgment, not a sourced number.
- Because the learner reads and listens in English as a second language, pair narration with a short caption and keep sentences short (8-15 words); this matters more than the wpm figure.
- Guo's "writing while talking" slowest bucket supports write-on animation timed to speech, which naturally lowers rate.
- Not verified: Grant Sanderson / 3Blue1Brown wpm. I found no sourced figure; do not quote one.

### Gaps
- No controlled study found giving an optimal wpm for novice learners of code or for Indian-English-first listeners.
- Khan/3b1b typical wpm: no reliable source found.
- Netflix/BBC rates are for subtitles, not narration.

## Segment length, video length, and new elements per step

### Takeaway
Guo et al.: median engagement is at most 6 minutes regardless of length, so keep videos under 6 minutes; tutorials drew only 2-3 minutes of engagement. Mayer's segmenting principle (learner-paced chunks) is 7/7 tests, median d = 0.67. A 4-6 step lesson of ~60-90 s per step fits both, with at most ~1-2 new elements per step.

### Cited Findings
- "Video length was by far the most significant indicator of engagement"; median engagement at most 6 min regardless of length; students often did not reach halfway in videos longer than 9 min; shortest (0-3 min) videos: 75% of sessions lasted over three quarters of the video. Recommendation: chunks ideally under 6 min. — [Guo 2014](https://www.cs.rochester.edu/hci/pubs/pdfs/edX-MOOC-video-production-and-engagement_LAS-2014.pdf)
- Problem-attempt rates after videos by length bucket (short to long): 56%, 48%, 43%, 41%, 31%. — same
- Tutorials (step-by-step walkthroughs): students engaged for only 2-3 minutes regardless of video length; Khan-style tablet tutorials engaged students 1.5x to 2x as long as slide-based ones. — same
- Segmenting principle: 7 of 7 tests, median effect size 0.67; example: narrated animation broken into 16 ten-second segments with a "continue" button (Mayer & Chandler 2001); stronger when material is complex and otherwise fast-paced. — [Mayer overview (UNH PDF)](https://www.unh.edu/teaching-learning-resource-hub/sites/default/files/media/2023-06/itow-research-based-principles-for-designing-multimedia-instruction-mayer.pdf)
- Pre-training principle: 10 of 10 tests, d = 0.78 (introduce names/characteristics of key concepts first). Modality (spoken rather than printed words): 18 of 19, d = 1.00. Coherence (delete extraneous material): 18 of 19. — same
- Cowan (2001): working-memory capacity about four chunks on average. — [Cowan 2001, BBS](https://www.cambridge.org/core/journals/behavioral-and-brain-sciences/article/magical-number-4-in-shortterm-memory-a-reconsideration-of-mental-storage-capacity/44023F1147D4A1D44BDC0AD226838496)
- Cognitive load theory (Sweller): learning suffers when a task exceeds working memory; novices, lacking schemas, are most affected. — [Wikipedia summary / Springer entry](https://link.springer.com/article/10.1007/S11251-009-9110-0) (secondary)

### Inferences
- Spec suggestion: whole lesson 3-5 min; each step 30-90 s (my judgment); each step introduces at most 1 new concept plus at most 1-2 new visual objects, leaving room under the ~4 chunk limit for what is already on screen (previously introduced items count unless they have become familiar chunks).
- Make each step learner-paced (Next / Back / Replay), not auto-run only, per segmenting evidence.
- Mayer's 10-second example is a lab animation; do not treat 10 s as a target for coding steps.

### Gaps
- No source gives an "ideal step duration"; the 30-90 s range is an inference.
- "4 plus or minus 1" is Cowan's average estimate; applying it to count screen elements is an inference, and the numbers are contested in the literature (not examined here).

## Pause points, silence, pause-and-predict

### Takeaway
Direct evidence exists that prompting learners to explain or answer at pauses helps (Bisra et al. meta-analysis g = .55 for self-explanation prompts), but results are mixed and prompts can add load. I found no citable figure for how long to hold a final state or for 3Blue1Brown's pause timings.

### Cited Findings
- Meta-analysis (Bisra et al. 2018): medium average effect g = .55 across 69 comparisons favoring self-explanation prompts. — [search summary citing Bisra et al.](https://link.springer.com/10.1186/s41239-023-00383-9) (not verified against original)
- Explaining after pauses in a video lecture can be effective, but students need support to produce comprehensive explanations. — [Springer, Instructional Science](https://link.springer.com/article/10.1007/s11251-024-09693-5) (abstract-level)
- Mixed: a 2x2 study found no effect of self-explanation prompts and higher intrinsic and extraneous load; Hefter et al. (2023): prompt type did not affect outcomes, but self-explanation quality did; interruptions can harm. — [Educational Technology Journal](https://Educationaltechnologyjournal.springeropen.com/counter/pdf/10.1186/s41239-023-00383-9.pdf)
- Guo: normalized engagement can exceed 1.0 when students pause to check understanding or replay; edX found no significant difference in play/pause counts by speaking rate. — [Guo 2014](https://www.cs.rochester.edu/hci/pubs/pdfs/edX-MOOC-video-production-and-engagement_LAS-2014.pdf)
- 3Blue1Brown: "pause and ponder" in the Stanford Daily article is a student's phrase (Josh Gross), not Sanderson's. Sanderson quote: "When we put the visuals first, then start to articulate the meaning, you can get a sense of ownership over it." — [Stanford Daily](https://www.stanforddaily.com/2020/01/24/3blue1brown-creator-grant-sanderson-15-talks-engaging-with-math-using-stories-and-visuals)

### Inferences
- Spec suggestion: show the visual first, then narrate (supported by the Sanderson quote and temporal contiguity/signaling); after each reveal add a brief silent beat (my suggestion ~1-2 s) before the next element; hold each step's final state until the learner presses Next; add one "predict what happens" tap prompt per lesson, not per step, to limit load. All durations here are unsourced judgments.

### Gaps
- Lex Fridman #118 transcript was not read; no verified Sanderson statement on pause length or pacing found.
- No source for how long to hold a final state.

## Signalling and reveal style

### Takeaway
Signalling (highlights, arrows) is strongly supported; spatial contiguity (labels next to the thing they describe, code and diagram together) is 9/9 with d = 0.82. Khan-style handwritten tutorials outperformed slides in Guo's data, though that was observational, not a write-on vs fade experiment.

### Cited Findings
- Signaling: 26 of 28 tests, median d about 0.70; visual signaling (arrows, spotlighting, pointing) 11 of 12, d = 0.71; verbal signaling 15 of 16, d = 0.69. May apply most for low prior knowledge learners and when signals are used sparingly. — [Mayer overview (UNH PDF)](https://www.unh.edu/teaching-learning-resource-hub/sites/default/files/media/2023-06/itow-research-based-principles-for-designing-multimedia-instruction-mayer.pdf)
- Spatial contiguity: 9 of 9 tests, d = 0.82; may be strongest for low prior knowledge learners, complex lessons, interactive formats. — same
- Guo recommendation: record Khan-style tutorials; if slides or code must be shown, add emphasis by sketching over them with a tablet; plan layout so the canvas is not overcrowded. — [Guo 2014](https://www.cs.rochester.edu/hci/pubs/pdfs/edX-MOOC-video-production-and-engagement_LAS-2014.pdf)

### Inferences
- Spec: reveal one line of code / one object at a time; highlight the current line only; fixed colour per variable across code, diagram and captions (a design convention, not directly tested in the sources above); place arrows/labels beside the object; use write-on or draw-in for key items, simple fade for minor ones. Evidence does not compare write-on vs fade.
- "Sparingly" boundary condition: at most one active highlight at a time.

### Gaps
- No source found on fixed colour-coding per variable, or write-on vs fade experiments.

## Captions: line length, reading speed, redundancy

### Takeaway
Use one short caption line (at most 42 characters/line, 2 lines max, about 17-20 chars/second). Mayer's redundancy principle says full on-screen text duplicating narration can hurt (8/12 tests, d = 0.10), but the effect shrinks or reverses for short or reworded text, slow-paced or learner-controlled lessons, and second-language learners, which fits our case.

### Cited Findings
- Netflix English (USA): 42 characters per line, max 2 lines, up to 20 chars/second adult, 17 for children's programs. — [Netflix English style guide](https://partnerhelp.netflixstudios.com/hc/en-us/articles/217350977)
- Netflix: 42 chars/line is a recommendation for most languages and not auto-enforced. — [Netflix FAQ](https://backlothelp.netflix.com/hc/en-us/articles/215274938-What-is-the-maximum-number-of-characters-per-line-allowed-in-Timed-Text-assets)
- BBC: about 160-180 wpm, about 15-17 chars/second per secondary summary; BBC line-length figures conflict across secondary sources (one says ~38 chars online, another says no fixed limit). Official BBC page could not be fetched. — [Clevercast](https://clevercast.com/bbc-subtitling-guidelines)
- WCAG 1.2.2 requires captions for prerecorded synchronized media (Level A); the Understanding page gives no reading speed or line-length numbers. — [W3C WCAG 2.2 Understanding 1.2.2](https://www.w3.org/WAI/WCAG22/Understanding/captions-prerecorded.html)
- Redundancy principle: 8 of 12 tests, d = 0.10 favoring no on-screen text; effect "diminished or even reversed" when lesson is slow-paced or learner-controlled, text is short or reworded, the words are in the learner's second language, or material lacks graphics. — [Mayer overview](https://www.unh.edu/teaching-learning-resource-hub/sites/default/files/media/2023-06/itow-research-based-principles-for-designing-multimedia-instruction-mayer.pdf)

### Inferences
- Spec: caption toggle (default on, given second-language listening); caption is a short paraphrase (not verbatim script), roughly 6-10 words, shown for at least len/17 seconds; code and labels themselves stay on screen. Because the redundancy effect is small and is weakest in our conditions, accessibility benefit outweighs the risk.

### Gaps
- Netflix/BBC reading speeds are for entertainment subtitles; no instructional-caption-specific study found.
- Official BBC guideline text not verified; WCAG contrast figures not checked.

## Free narration options for a solo creator

### Takeaway
Best free path: pre-render narration to audio files (self-recorded, or Kokoro/Piper offline) and play them with the animation; do not rely on browser speechSynthesis on iPhone. No Indian-English voice found in Piper or Kokoro; use British/American English voices or record yourself.

### Cited Findings
- Kokoro-82M: Apache-2.0, 82M parameters, trained on permissive/non-copyrighted audio (a few hundred hours, including some synthetic audio from closed commercial TTS, CC BY sources Koniwa tnc and SIWIS). — [Kokoro-82M on Hugging Face](https://huggingface.co/hexgrad/Kokoro-82M); repo license Apache-2.0 per [GitHub](https://github.com/hexgrad/kokoro)
- Kokoro voice grades (author's own estimates): American af_heart A, af_bella A-, af_nicole B-; British bf_emma B-, others C or D. Hindi voices hf_alpha, hf_beta, hm_omega, hm_psi graded C; no Indian English voice listed. Voices work best on about 100-200 tokens, rushed above about 400. — [Kokoro VOICES.md](https://huggingface.co/hexgrad/Kokoro-82M/blob/main/VOICES.md)
- kokoro-js runs Kokoro in-browser via Transformers.js (WASM or WebGPU; q8/q4 quantized for WASM); I found no official statement that it works fully offline; model files must be downloaded and cached. — [kokoro-js on npm](https://www.npmjs.com/package/kokoro-js) (search summary)
- Piper (rhasspy): MIT license per page; repository archived Oct 6, 2025, development moved to OHF-Voice/piper1-gpl (name suggests a GPL licence; not verified). — [rhasspy/piper](https://github.com/rhasspy/piper)
- Piper English voices: en_GB (alan, alba, aru, cori, jenny_dioco, northern_english_male, semaine, southern_english_female, vctk) and en_US (amy, arctic, bryce, danny, hfc_female, hfc_male, joe, john, kathleen, kristin, kusal, l2arctic, lessac, libritts, libritts_r, ljspeech, norman, reza_ibrahim, ryan, sam). No en_IN voice. — [Piper VOICES.md](https://github.com/rhasspy/piper/blob/master/VOICES.md)
- Per-voice dataset licences for Piper are not stated on that page and need checking per voice. — same
- Indian-English options found were cloud/other: Azure en-IN neural voices (cloud, paid-tier terms apply) and a community XTTS v2 Indian-English fine-tune. — [Microsoft blog](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/announcing-ga-of-new-indian-voices/4247044), [HF XTTS fine-tune](https://huggingface.co/jeevav62/xtts-v2-indian-en) (not evaluated; licence not checked)
- iOS Safari speechSynthesis problems reported: voice list missing/low-quality only since iOS 18 in some reports, getVoices may be incomplete until `voiceschanged`, empty voice names on iOS 14, unreliable onstart/onend events after cancel(), silent when device is soft-muted, ducks/interrupts other audio. All iOS browsers use Safari's engine. — [Apple forums iOS 18](https://developer.apple.com/forums/thread/764438), [WebKit bug 238249](https://bugs.webkit.org/show_bug.cgi?id=238249), [Readium WebSpeech notes](https://readium.org/speech/docs/WebSpeech.html) (via search summary)

### Inferences
- Recommend: generate audio files per step offline (Kokoro af_heart or bf_emma, or own voice), ship as static mp3/m4a, and drive step timing from audio `ended` events or fixed durations; keep speechSynthesis only as optional fallback. This also avoids iOS quirks and keeps zero cost.
- Self-recording tips (my general knowledge, not sourced here): quiet room, close mic, record each step as a separate take of 20-60 s, script at a conversational pace. I did not research mic or noise-gating guidance.
- Piper licensing is murky after the archive; Kokoro (Apache-2.0) is the safer choice, but check the model card for any voice-specific restrictions before bundling.

### Gaps
- No Indian-English open-licence offline voice found.
- Did not verify whether the iOS user-gesture requirement for speak() applies; did not test sample quality (no listening done).
- Kokoro quality for beginner-coding vocabulary (e.g., "variable", "loop", symbols) untested.
