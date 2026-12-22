# Learning-science evidence on designing animated/video explanations for novices (adult beginner learning Python alone, phone + laptop)

Method note: ~14 tool calls (search snippets plus two full-text reads: Guo et al. 2014 PDF and a Mayer chapter PDF). Most effect sizes below come from search summaries of primary papers, not from the papers' full text, and are flagged. Items I could not verify are in the Gaps sections. Programming-specific vs general-science evidence is labelled [PROG] or [GENERAL].

## 1. Which multimedia/cognitive-load principles apply, and how strong is the evidence?

### Takeaway
Mayer's principles that reduce extraneous load or manage essential load (coherence, signaling, spatial and temporal contiguity, modality, segmenting, pre-training, personalization) have medium-to-large median effects, but these are medians of lab studies, mostly on short science lessons with college students. Redundancy (captions on narrated graphics) is the one near zero. Almost none of it was tested on programming.

### Cited Findings
- Mayer's chapter reports median effect sizes (Cohen's d) from his own corpus (Mayer, 2021 meta-analysis), counting experiments that supported the principle: coherence 0.86 (18 of 19 tests); signaling 0.70 (26 of 28); redundancy 0.10 (8 of 12); spatial contiguity 0.82 (9 of 9); temporal contiguity 1.31 (8 of 8); segmenting 0.67 (7 of 7); pre-training 0.78 (10 of 10); modality 1.00 (18 of 19); personalization/conversational style 1.00 (13 of 15); voice (human rather than machine) 0.74; embodiment (human-like gestures) 0.58; static "image" of the agent on screen 0.19 (4 of 7, with 3 negative); generative activity 0.71 (37 of 44). The chapter treats d > 0.40 as educationally important (following Hattie). [GENERAL: mostly short narrated science animations such as lightning, tire pump, electric motor] — [Mayer, Research-Based Principles for Designing Multimedia Instruction (PDF)](https://www.unh.edu/teaching-learning-resource-hub/sites/default/files/media/2023-06/itow-research-based-principles-for-designing-multimedia-instruction-mayer.pdf)
- Mayer's own definition of segmenting is "learner-paced parts": the 0.67 median is for lessons broken into pieces the learner advances, not merely cut into scenes. Same source as above.
- Mayer's chapter says contiguity effects may be strongest for low prior-knowledge learners, complex lessons, and long lessons. Same source as above.
- Signaling meta-analyses give smaller numbers than Mayer's median: Alpizar, Adesope and Wong (2020) found d = .38 overall and noted "mixed findings"; Richter, Scheiter and Eitel (2016) found r = 0.17 for text-picture signaling, moderated by prior knowledge (both as reported in a search summary, not read in full). Mayer's 0.70 is therefore probably optimistic — [Alpizar et al. 2020 / Richter et al. 2016 via search summary of the signaling meta-analysis literature](https://rex.libraries.wsu.edu/esploro/outputs/journalArticle/A-meta-analysis-of-signaling-principle-in/99900601052901842)
- Segmenting meta-analysis: Rey, Beege, Nebel, Wirzberger, Schmitt and Schneider (2019), Educational Psychology Review 31:389-419; 56 investigations, 88 pairwise comparisons; significant segmenting effect, small to medium for retention and transfer; learners with high prior knowledge benefited more for retention than low prior-knowledge learners (a surprising result for novice-focused theory) — [Rey et al. 2019 record](https://is.tuebingen.mpg.de/publications/rey2018segmenting)
- Meta-analysis of Mayer-style multimedia research overall: g = 0.37, with effect sizes declining by year (reported in a search summary; I did not open the paper). A meta-meta-analysis (Noetel and colleagues) found 11 multimedia design principles with significant positive effects (also from a summary only) — see search summary at [Mayer 2020 query results, Frontiers/PMC links](https://pmc.ncbi.nlm.nih.gov/articles/PMC7940870)
- Expertise reversal: instructional assistance that helps novices can reduce gains for experts (Sweller, Ayres, Kalyuga and Chandler 2003; Kalyuga 2007 review; Tetzlaff et al. meta-analysis with 5,924 participants exists — I could not read its effect size) — [Kalyuga 2007, Educational Psychology Review](https://www.doi.org/10.1007/S10648-007-9054-3)
- Seductive details: Rey (2012) meta-analysis, as cited later, found a small-to-moderate harm, larger under limited study time; a recent multilevel meta-analysis reports a significant but small negative effect (secondary reports only; I could not retrieve Rey 2012 itself) — [Seductive details overview](https://en.wikipedia.org/wiki/Seductive_details); [Springer 2023 article on seductive details](https://link.springer.com/article/10.1007/s11251-023-09632-w)

### Inferences
- For a novice coding animation, the best-supported design moves are: delete decoration (coherence), highlight the line/variable being discussed (signaling), put explanation next to the code it refers to (spatial contiguity), narrate or explain at the same moment the visual changes (temporal contiguity), and use spoken or adjacent-text explanation rather than a wall of text plus captions duplicating audio.
- On phones, audio may not be on; Mayer's redundancy (captions + narration = about d 0.10) and modality results are about narration versus printed text competing with graphics. A phone fallback of short on-screen text placed beside the thing it describes is consistent with spatial contiguity, but this exact situation was not tested in the sources I read.
- Medians from the Mayer corpus are likely inflated relative to independent meta-analyses (signaling 0.70 vs d 0.38 / r 0.17; overall g 0.37 with decline over time). Treat the principles as "probably helpful, modest" rather than "large".

### Gaps
- I could not open the full text of the Rey 2019 segmenting meta-analysis, so moderator numbers (effect sizes by outcome) are not verified.
- No effect sizes retrieved for personalization or pre-training from independent meta-analyses (only Mayer's median, which comes from his own corpus).
- The expertise reversal meta-analysis effect size was not retrieved (Chen, Kalyuga and Sweller 2017 did not surface in search; do not cite it from this note).
- None of the Mayer-corpus studies are programming lessons.

## 2. Do animations beat static diagrams? When does animation help?

### Takeaway
On average animation beats static pictures only slightly (g about 0.2 in the newest meta-analyses; d 0.37 in the 2007 one), and the benefit depends on what is being learned: it helps when the learner must understand how something changes over time, and is much less helpful otherwise. Animation's transience (it disappears) is the standard explanation for failures, and controls/pacing are the standard remedy.

### Cited Findings
- Höffler and Leutner (2007), Learning and Instruction 17:722-738: 26 primary studies, 76 pairwise comparisons; overall d = 0.37 (95% CI 0.25-0.49) favoring animation; d = 0.40 for representational (not decorative) animation; d = 0.76 for highly realistic (video-based) animation. Studies covered 1973-2003 — [Höffler and Leutner 2007](https://fis.leuphana.de/de/publications/instructional-animation-versus-static-pictures-a-meta-analysis/)
- Berney and Bétrancourt (2016), Computers & Education 101:150-167: 140 pairwise comparisons; overall g = 0.226 favoring animation (per a later paper summarizing it) — [Berney and Bétrancourt 2016 record](https://archive-ouverte.unige.ch/unige:92234); numbers as reported in [Ploetzner, Berney and Bétrancourt 2021](https://link.springer.com/article/10.1007/s11251-021-09541-w)
- Castro-Alonso et al. (2019): 82 pairwise comparisons, overall g about 0.23 — same Ploetzner et al. summary.
- Re-analysis (Castro-Alonso et al. 2020), as reported by Ploetzner et al. 2021: animation was significantly better than static graphics when learners had to learn simple features of change (g = 0.340) or complex features of change (g = 0.647). Overall benefit "rather limited" otherwise — [Ploetzner et al. 2021, "When learning from animations is more successful than learning from static pictures: learning the specifics of change"](https://link.springer.com/article/10.1007/s11251-021-09541-w)
- Tversky, Morrison and Bétrancourt (2002), "Animation: Can it facilitate?", Int. J. Human-Computer Studies 57:247-262 (review): many apparent animation advantages come from animated versions carrying more information or interactivity than the static one; animations are often too fast or complex to be accurately perceived; judicious interactivity may overcome both problems; animation may be best for real-time change and reorientation — [Tversky et al. 2002](https://hci.stanford.edu/courses/cs448b/papers/Tversky_AnimationFacilitate_IJHCS02.pdf) (read via search summary only)

### Inferences
- Code execution is change over time (variables updating, loop iterations, call stack), which matches the condition under which animation beat static graphics in the re-analysis. Static pictures are likely sufficient for things that do not change (syntax anatomy, a diagram of a list).
- Because many animation advantages disappear when content and interactivity are equated, the practical comparison for this product is "step-through with controls" versus "static step snapshots with the same annotations", not "animation versus nothing".

### Gaps
- No meta-analysis specific to programming/code-execution animation was found. The re-analysis moderators are about "features of change" in general science/mechanical content.
- Noted discrepancy: one source calls d = 0.37 "small", the 2007 abstract calls it medium; Hedges g vs Cohen d are not identical measures. Not resolved.
- I did not retrieve the original "transience" or "apprehension" supporting experiments beyond the Tversky review summary.

## 3. Pacing and learner control (pause, step, replay)

### Takeaway
Learner-paced segmenting has one of the more consistent effects in the multimedia literature, and system-paced fast animation is the classic failure mode. The strongest evidence is for segmenting; direct, clean evidence on "pause/step/replay" controls as such is weaker than the principle suggests.

### Cited Findings
- Mayer's segmenting principle (learner-paced parts) median d = 0.67, 7 of 7 tests; illustrative study Mayer and Chandler (2001) — [Mayer chapter](https://www.unh.edu/teaching-learning-resource-hub/sites/default/files/media/2023-06/itow-research-based-principles-for-designing-multimedia-instruction-mayer.pdf)
- Rey et al. (2019) meta-analysis: segmenting effect significant, small to medium; high prior knowledge learners benefited more for retention — [Rey et al. 2019](https://is.tuebingen.mpg.de/publications/rey2018segmenting)
- Tversky et al. (2002): animations are often too fast to perceive; interactivity may help — [Tversky et al.](https://hci.stanford.edu/courses/cs448b/papers/Tversky_AnimationFacilitate_IJHCS02.pdf)
- Guo et al. (2014, edX): students often re-play earlier portions of videos before finishing, and "75% of sessions lasted over three quarters" (that sentence is partially cut in my text extraction, so do not quote it) — [Guo, Kim and Rubin 2014](https://www.cs.rochester.edu/hci/pubs/pdfs/edX-MOOC-video-production-and-engagement_LAS-2014.pdf)

### Inferences
- A step button (next/previous), a replay-this-step control, and a speed control are consistent with segmenting plus learner-paced theory. Auto-play with no controls is the pattern the evidence cautions against.
- Rey et al. found high-prior-knowledge learners gained more in segmenting for retention; this does not mean novices are harmed, but the "segmenting helps novices most" claim is not clearly supported by that meta-analysis.

### Gaps
- No meta-analysis of "learner-control vs system-paced" for animations was retrieved (my search returned nothing on that). Not verified: any claim that learner control per se has an effect size.
- Novices sometimes choose poorly when given control (a known caution in the literature); I did not find a source to cite for it.

## 4. Worked examples, self-explanation, predict-before-reveal (and application to short coding explanations)

### Takeaway
Worked examples, self-explanation prompts, and generating or predicting before seeing the answer all have medium-sized average benefits in general studies. For programming specifically, I found only subgoal-labeled worked examples (Margulieux/Catrambone), with details unverified. Evidence for "predict before reveal" in code animation is indirect.

### Cited Findings
- Worked examples, mathematics: Barbieri, Miller-Cotto, Clerjuste and Chawla (2023), Educational Psychology Review 35:11; average g = 0.48 (RVE); effect medium for both practice and initial skill acquisition; correct-only examples gave larger effects than incorrect or mixed; adding self-explanation prompts was reported as a moderator with a negative effect versus examples without prompts (search summary; a 2022 poster by the same group reported g = 0.43, I2 = 94%) — [Barbieri et al. 2023](https://link.springer.com/content/pdf/10.1007/s10648-023-09745-1.pdf) [GENERAL: algebra/geometry, school students]
- Self-explanation: Bisra et al. (2018), Educational Psychology Review; g = 0.55 overall, 64 reports / 69 effect sizes; mostly undergraduate participants (subgroup values from a clearinghouse summary, unverified) — [Bisra et al. 2018](https://doi.org/10.1007/s10648-018-9434-x); [summary](https://www.clearinghouse.edu.tum.de/wp-content/uploads/2023/09/CHU-KR-25_ENG_Bisra_2018_Selbsterklaerungen.pdf) [GENERAL]
- Generative activities in Mayer's chapter: overall generative activity median d = 0.71 (37 of 44); self-explaining d = 0.61 (54 tests); self-testing d = 0.57 (76 tests); drawing 0.40; mapping 0.62; summarizing 0.50; teaching 0.77 — [Mayer chapter](https://www.unh.edu/teaching-learning-resource-hub/sites/default/files/media/2023-06/itow-research-based-principles-for-designing-multimedia-instruction-mayer.pdf)
- Prequestions: a preregistered meta-analysis (Psychonomic Bulletin & Review) found specific prequestions g = 0.54 (k = 97) but a virtually negligible general effect (i.e., benefit is for the answered material, not for the rest of the lesson). Pan and Sana (2021), cited in a review, reported pretesting memory advantages (d = 0.30 over retrieval practice in four experiments); pretesting effect persists with delayed feedback — [Psychonomic Bulletin & Review prequestion meta-analysis](https://doi.org/10.3758/s13423-023-02353-8) [GENERAL: text passages / memory tests, not programming]
- Programming: Margulieux and Catrambone's subgoal-labeled worked examples are reported to improve novice problem solving; a course-scale pilot in Java CS1 (ITiCSE 2019) and a withdrawal/failure-rate follow-up (International Journal of STEM Education 2020) exist; I only saw excerpts, with no effect sizes — [Margulieux et al. 2020, IJ STEM Ed](https://link.springer.com/content/pdf/10.1186/s40594-020-00222-7.pdf) [PROG, unverified numbers]
- Chi and Wylie (2014), see section 6, for the broader frame.

### Inferences
- A 20-60 second coding explainer could follow: show worked example step -> pause on "what will this line print / what is x now?" (prediction) -> reveal with highlighted state -> one-line "why" prompt. Each part has some support; the combination for code has not been tested in anything I retrieved.
- Prequestion benefit being specific to the asked-about material suggests asking about the exact thing you are about to show, not general warm-up questions.
- The worked-example result that self-explanation prompts were a negative moderator in math (Barbieri) conflicts with the positive self-explanation meta-analysis (Bisra); likely because prompts add load for novices or are compared against different baselines; unresolved here.

### Gaps
- No programming-specific effect sizes for predict-then-reveal, prequestions, or self-explanation in code were retrieved.
- Productive failure (Kapur) was not searched; not covered.
- No source retrieved on prediction in program-tracing tools (e.g. Python Tutor/Sorva-type visualizers) with outcomes.
- Brod's work on explicit prediction was found only as a mention that how prediction affects memory is "less clear"; no effect size.

## 5. Video-specific findings: length, drawing vs slides, presence, conversational style

### Takeaway
The best large-scale data (Guo et al., observational, edX) favor short (< 6 min) videos, informal personal style, tablet-drawing tutorials over slides/code screencasts, and faster-than-average speech. But it measures engagement, not learning, and it is correlational.

### Cited Findings
- Data: 6.9 million watching sessions, four edX courses (including 6.00x, Introduction to Computer Science and Programming, MIT), interviews with six edX production staff; engagement = time watched and whether a problem was attempted afterward — [Guo, Kim and Rubin 2014](https://www.cs.rochester.edu/hci/pubs/pdfs/edX-MOOC-video-production-and-engagement_LAS-2014.pdf)
- Length: median engagement time was at most 6 minutes regardless of video length; students often did not get halfway through videos longer than 9 minutes; recommendation: segment into chunks shorter than 6 minutes. Shorter videos may also be better planned (authors' hypothesis, untested). Same source.
- Khan-style: across all four courses, tablet-drawing tutorials had 1.5x to 2x the engagement time of PowerPoint/code screencast tutorials; 40% of Khan-style tutorial sessions led to a problem attempt versus 31% for other tutorials. Authors note this conclusion rests on tutorial videos (step-by-step walkthroughs). Same source.
- Talking head + slides/code in 6.00x (programming course): 46% attempted the problem after talking-head videos versus 33% for other videos; informally filmed (office desk) 6.00x videos got about 2-3x the engagement of the studio-filmed PH207x on videos longer than 6 minutes, but there is only one such course pair and instructor and subject differ (authors flag this). Same source.
- Speaking rate: ranged 48 to 254 wpm (mean 156); engagement rose (up to 2x) with speaking rate (fast-speaking instructors most engaging). Same source. NOTE: this finding is about engagement and not comprehension, and conflicts with the idea that slow pacing is better for novices.
- Pre-production planning was judged by edX producers as most influential; CS188.1x lectures planned as short chunks were more engaging than 3.091x lectures chopped up post hoc (one instructor, a single contrast). Same source.
- Instructor drawing live: Fiorella's lab found that watching an instructor draw during the lesson is more beneficial than seeing a finished drawing (reported in a university news/research page, not a primary paper); a Mayer-led study summary suggests live drawing segments a complex graphic and may add social connection; a small talking head alongside slides did not improve learning in that summary — [UGA research page](https://oibr.uga.edu/advancing-evidence-based-video-instruction-in-stem-learning); [Teaching@Sydney summary](https://educational-innovation.sydney.edu.au/teaching@sydney/five-ways-to-make-online-videos-better-for-student-learning/) (secondary sources)
- Conversational style: personalization median d = 1.00 (13 of 15); human voice over machine voice d = 0.74 — [Mayer chapter](https://www.unh.edu/teaching-learning-resource-hub/sites/default/files/media/2023-06/itow-research-based-principles-for-designing-multimedia-instruction-mayer.pdf)

### Inferences
- "Classroom/whiteboard teacher" pacing is supported by: segmenting + learner pacing, live-drawn emphasis (signaling + segmenting), conversational narration, and short chunks. The Guo data support the drawing-style format for step-by-step tutorials specifically (engagement only).
- Guo's speaking-rate result should not be read as "talk faster": it is engagement for MOOC viewers (largely not pure beginners), and viewers can already adjust playback speed. Learner-controlled speed seems the safer design.
- For a phone: the 6-minute figure is a MOOC median; for a short coding concept 1-3 minutes per chunk appears consistent, but that exact number is an inference.

### Gaps
- No primary Fiorella/Mayer handwriting-vs-slides paper with effect size was retrieved; the drawing-benefit claims are from secondary pages. No effect size for "instructor presence" was found.
- The Guo study has no learning outcome and is observational; 6.00x did include programming content, but the findings are not split out as "programming effects".
- Video-length optimum has no experimental, learning-outcome evidence in my sources.

## 6. Active vs passive: ICAP, and what it implies for "watch" vs "play with"

### Takeaway
ICAP predicts interactive > constructive > active > passive learning, and is the main theoretical argument that "play around" beats "watch". The framework is influential but its mapping from overt behavior to cognition is criticized, and "playing with" an animation only helps if the manipulation forces constructive thinking.

### Cited Findings
- Chi and Wylie (2014), Educational Psychologist 49(4): modes classified by overt behavior; passive (receiving), active (physically manipulating, e.g. underlining), constructive (producing new output beyond the material, e.g. self-explaining), interactive (co-generative dialogue with a partner) — [Chi and Wylie 2014](https://csi.asu.edu/wp-content/uploads/2018/01/ChiWylie2014ICAP.pdf)
- Critiques: classification by overt behavior may miss covert deep processing in "passive" learners; one experimental test reportedly found passive learners performed best (the ordering contradicted), per a search-result summary I could not trace to a specific primary paper; the authors' own follow-up found constructive beat active but teachers struggled to design constructive/interactive activities — [Chi et al. 2018, Cognitive Science](https://education.asu.edu/sites/default/files/lcl/chi_et_al-2018-cognitive_science.pdf) and [PMC critique/response](https://pmc.ncbi.nlm.nih.gov/articles/PMC10652002/)
- Program visualization engagement taxonomies (Naps et al. 2002/2003; Myller et al. 2009: no viewing, viewing, controlled viewing, entering input, responding, changing, modifying, constructing, presenting, reviewing; Sorva, Karavirta and Malmi 2013 criticized them and proposed a two-dimensional version). Sorva et al.'s review of generic program visualization systems says research to date is insufficient for nuanced conclusions about engagement — [Sorva et al. 2013 TOCE](https://www.doi.org/10.1145/2490822); [Naps et al. summary](https://scholars.duke.edu/publication/796177) [PROG] (taxonomy descriptions from search summaries; I did not read the papers)
- Mayer's generative-activity result (d = 0.71, 37 of 44) is the multimedia-literature counterpart — [Mayer chapter](https://www.unh.edu/teaching-learning-resource-hub/sites/default/files/media/2023-06/itow-research-based-principles-for-designing-multimedia-instruction-mayer.pdf)

### Inferences
- "Play with it" interactions differ in ICAP level: dragging a slider or pressing Next is mostly "active" (low expected gain); predicting an output, changing code and explaining the result are "constructive" (higher expected gain). The design implication is to make interaction require a prediction, a modification, or an explanation, not just a click.
- A solo learner cannot do "interactive" (partner dialogue); an AI or tutor chat could in principle, but no evidence retrieved on that.

### Gaps
- I could not locate quantified learning gains for ICAP levels in programming. ICAP evidence in my sources is mostly classroom and lab studies of general content.
- The source of the "passive learners performed best" contradiction was not identified.

## 7. Cautions: seductive details, decorative animation, fun that hurts, illusions of understanding

### Takeaway
Interesting-but-irrelevant material tends to reduce learning modestly, and fluent fast video can make learners feel they understand when they do not; fun is only safe when it is itself the instructional content.

### Cited Findings
- Seductive details: small-to-moderate harm in Rey (2012) as summarized later, stronger under limited study time; a recent multilevel meta-analysis reports a small but significant negative effect; another paper reports seductive details hamper learning even when they do not disrupt processing — [Seductive details overview](https://en.wikipedia.org/wiki/Seductive_details); [PMC article](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10176302/) (secondary sources / unverified numbers)
- Coherence median d = 0.86 (18 of 19) for removing extraneous material — [Mayer chapter](https://www.unh.edu/teaching-learning-resource-hub/sites/default/files/media/2023-06/itow-research-based-principles-for-designing-multimedia-instruction-mayer.pdf)
- Decorative vs representational animation: Höffler and Leutner found d = 0.40 for representational and (by implication) less for decorative — [Höffler and Leutner 2007](https://fis.leuphana.de/de/publications/instructional-animation-versus-static-pictures-a-meta-analysis/)
- Learners remain unaware of the pretesting benefit even after experiencing it (Kent State study as summarized) — [pretesting metacognition summary](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9839203/)
- Guo et al.: engagement measures differ from learning; shorter and Khan-style videos were more engaging but no learning measure was used — [Guo et al.](https://www.cs.rochester.edu/hci/pubs/pdfs/edX-MOOC-video-production-and-engagement_LAS-2014.pdf)

### Inferences
- Reward animations, mascots with jokes, confetti are plausibly seductive details unless they are separated from the explanation (shown after completion). Not tested in coding-learning contexts in any source I retrieved.
- The "illusion of understanding from watching video" (fluency) is a widely discussed idea, but I did not retrieve a primary study to cite; I treat the following as a design inference: add checks (predict, then compare) so the learner discovers what they do not know. Pretest/prediction evidence above supports the mechanism of prompting but not the fluency claim itself.

### Gaps
- No primary source on the "illusion of knowing from video" retrieved (e.g. Kornell/Bjork/Salomon-type studies were not searched).
- No programming-specific seductive-details evidence retrieved.
- Rey 2012 and the recent meta-analysis effect sizes remain unverified.

## Overall caveats for the report writer
- Almost all effect sizes are from short, single-session lab studies of science/maths content with students, typically testing retention or transfer shortly afterward; real-world solo, phone-based programming learning is an extrapolation.
- Mayer-corpus medians (author-reported, his own lab and collaborators) are higher than independent meta-analyses (signaling, animation overall); prefer the independent figures when stating how large effects are.
- Only programming-specific items found: Guo et al. 2014 (includes 6.00x, engagement only), Margulieux/Catrambone subgoal-labeled examples (numbers unverified), and Sorva et al. program-visualization review (no firm conclusions). The rest is general-domain evidence.
- Items not verified at all: Chen, Kalyuga and Sweller 2017; Rey 2012 (primary); Schneider et al. 2018 signaling meta-analysis title and figures; any learner-control meta-analysis; handwriting-vs-slides primary study effect sizes.
